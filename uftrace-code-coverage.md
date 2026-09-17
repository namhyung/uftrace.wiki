This document is written by [Minchul Kang](https://github.com/kangtegong) for gcov and lcov case, [Yunseong Kim](https://github.com/yskzalloc) for llvm-profdata and llvm-cov.

# 1. When using GCC with *gcov* and *lcov*


lcov is a code coverage tool for linux.  


  
**1. Download lcov**
```
$ sudo apt-get install lcov
```
or 
```
$ git clone https://github.com/linux-test-project/lcov.git
```


**2. Build lcov**
```
$ make clean
$ make COVERAGE=1
```
if you want to reset coverage, you can use command below:
```
$ make reset-coverage
```

**3. compile test code with `-pg`option**
```
$ gcc -pg -o t-abc tests/s-abc.c  # or using clang
```

**4. record the object data with uftrace**

record t-abc file with uftrace.

```
$ ./uftrace record --libmcount-path=. t-abc
```
Note that as we want to load necessary internal libraries from this path 
for testing purpose, `-L` option is given.

**5. run script for lcov**

Command below will generate `coverage.html` file.

```
./misc/run-lcov.sh
```

**6. Check the generated html**
```
$ cd coverage.html
```

**7. Run a web server**

In this case, we used SimpleHTTPServer as a simple web server
with port number 18080.

```
$ python -m SimpleHTTPServer 18080
```

--------------------------------

you can get some data sample in link down below:  
open index.html in [coverage.html.zip](https://github.com/kosslab-kr/uftrace/files/3746699/coverage.html.zip)

<p align="center">
<img src="https://user-images.githubusercontent.com/47781146/67145686-41040000-f2be-11e9-9d6e-60c83453782f.png" alt = "lcov screenshot" width ="80%">
</p>

# 2. When using Clang with *llvm-profdata* and *llvm-cov*

llvm-cov is the code coverage tool that ships with LLVM/Clang. Coverage
information can be gathered with most compilers; with the Clang C/C++ compiler
it is achieved by:

- compiling and linking the code with `-fprofile-instr-generate -fcoverage-mapping`,
- running the desired executable,
- collecting and presenting the data with LLVM tools such as `llvm-profdata` and
  `llvm-cov` (instead of `gcov` and `lcov`).

Because uftrace runs traced programs across multiple processes, the raw profile
data would be overwritten by each process. This is avoided by setting the
`LLVM_PROFILE_FILE` environment variable to a pattern (e.g. containing `%p`, the
PID) so each process writes its own file.

uftrace's `make COVERAGE=1` build (see the `COVERAGE` block in the `Makefile`)
adds gcc-style `--coverage` flags. With clang that still emits GCC-compatible
`*.gcno`/`*.gcda` files, but the system `gcov`/`lcov` cannot read notes produced
by clang. This guide therefore covers two paths:

- Path A (recommended for clang): native source-based coverage with
  `llvm-profdata` + `llvm-cov`.
- Path B: reuse the existing `make COVERAGE=1` flow, but drive `lcov` with
  `llvm-cov gcov` as its gcov backend.

The two paths use different, incompatible data formats. Path A produces
`*.profraw` and needs a `-fcoverage-mapping` build; Path B produces `*.gcda` and
needs the `--coverage` build. Do not mix them: running the source-based
`llvm-cov ... -instr-profile` tools against a `make COVERAGE=1` build fails with
`error: failed to load coverage: no coverage data found`, because that binary
has no coverage-mapping section.

This mirrors the gcov/lcov workflow in `lcov.md`, adapted for clang.

**1. Install the tools**

`llvm-cov` and `llvm-profdata` come with the clang/LLVM toolchain. `lcov`/
`genhtml` are only needed for Path B.
```
$ sudo apt-get install clang llvm lcov
```
Verify:
```
$ clang --version
$ llvm-cov --version
$ llvm-profdata --version
```
If your distro installs versioned binaries (e.g. `llvm-cov-21`), either use those
names below or put `llvm-cov`/`llvm-profdata` symlinks on your `PATH`.

## Path A. source-based coverage (recommended for clang)

<p align="center">
<img width ="90%" alt="native source-based coverage with llvm-profdata + llvm-cov" src="https://github.com/user-attachments/assets/43bb1a32-6712-43b1-9f06-bdc8a2f60b93" />
</p>

**A2. Configure with clang and the instrumentation flags**

This path does not use `COVERAGE=1`; pass the instrumentation via `configure`
so it applies to uftrace and its libraries.

Correct order (options first):
```
$ make clean
$ ./configure --cflags="-fprofile-instr-generate -fcoverage-mapping" \
              --ldflags="-fprofile-instr-generate" \
              CC=clang
$ make
```
Confirm the flags were actually recorded in `.config` (this is the check that
prevents the "no coverage data found" error later):
```
$ grep -E 'override (CC|CFLAGS|LDFLAGS)' .config
override CC     := clang
override CFLAGS  = -fprofile-instr-generate -fcoverage-mapping
override LDFLAGS = -fprofile-instr-generate
```
If `CFLAGS`/`LDFLAGS` are empty, the option ordering was wrong; re-run
`configure` with the options first and rebuild.

**A3. Compile the test program**

```
$ clang -pg -o t-abc tests/s-abc.c
```
Or s-abc coverage itself,
```
$ clang -pg -fprofile-instr-generate -fcoverage-mapping -o t-abc tests/s-abc.c
```

**A4. Record with uftrace (one profile per process)**

`--libmcount-path=.` loads the freshly built (instrumented) internal libraries
from the current directory. `LLVM_PROFILE_FILE` with `%p` keeps each process's
data from overwriting the others.
```
$ rm -f *.profraw
$ LLVM_PROFILE_FILE="uftrace-%p.profraw" \
      ./uftrace record --libmcount-path=. t-abc
$ ls *.profraw
```

**A5. Merge and report**

Report against the binary that was instrumented. To see coverage of the
`uftrace` program itself, pass `./uftrace`:
```
$ llvm-profdata merge -sparse uftrace-*.profraw -o uftrace.profdata
$ llvm-cov report ./uftrace -instr-profile=uftrace.profdata
$ llvm-cov show   ./uftrace -instr-profile=uftrace.profdata
```
`LLVM_PROFILE_FILE` is inherited by the traced child too, so a `.profraw` may
belong to `t-abc` rather than `uftrace`. If a report shows no matching data,
try reporting against the other binary:
```
# if you enable the coverage flag for the target program
$ llvm-cov report ./t-abc -instr-profile=uftrace.profdata
```
To include the instrumented shared libraries in the `uftrace` report, add them
as extra binaries with `-object`:
```
$ llvm-cov report ./uftrace \
      -object libmcount/libmcount.so \
      -instr-profile=uftrace.profdata
```
For a browsable HTML report:
```
$ llvm-cov show ./uftrace -instr-profile=uftrace.profdata \
      -format=html -output-dir=coverage.html
```

---

## Path B. reuse `make COVERAGE=1` with llvm-cov gcov

**B2. Configure with clang**

```
$ ./configure CC=clang
```
Confirm `.config` picked up clang (stored as `override CC := clang`):
```
$ grep CC .config
override CC     := clang
```

**B3. Build with coverage enabled**

```
$ make clean
$ make COVERAGE=1
```
`make clean` matters: mixing objects/notes from a previous non-coverage or gcc
build produces mismatched `*.gcno` files and broken reports.

To reset the accumulated run-time counters between runs (removes `*.gcda`):
```
$ make reset-coverage
```

**B4. Compile the test program with `-pg`**

```
$ clang -pg -o t-abc tests/s-abc.c
```

**B5. Record the object data with uftrace**

```
$ ./uftrace record --libmcount-path=. t-abc
```

**B6. Generate the HTML report**

`misc/run-lcov.sh` calls plain `lcov`, which defaults to the system `gcov` and
produces empty/failed data for clang-built objects. Point `lcov` at
`llvm-cov gcov` via a small wrapper (its first argument must be the `gcov`
subcommand, so `--gcov-tool llvm-cov` alone does not work):
```
$ printf '#!/bin/sh\nexec llvm-cov gcov "$@"\n' > llvm-gcov.sh
$ chmod +x llvm-gcov.sh
$ lcov --capture --directory . \
       --gcov-tool ./llvm-gcov.sh \
       --output-file coverage.info
$ genhtml coverage.info --output-directory coverage.html
$ rm -f coverage.info
```
For branch coverage, add `--rc lcov_branch_coverage=1` to `lcov` and
`--branch-coverage` to `genhtml` (matching the `-b` option of
`misc/run-lcov.sh`).

**Inspect the report directory**

```
$ cd coverage.html
```

**Serve the report**

```
$ python3 -m http.server 18080
```
Then open `http://localhost:18080/` in a browser.

<p align="center">
<img width ="90%" alt="lcov with llvm-cov gcov as its gcov backend" src="https://github.com/user-attachments/assets/be24e873-c72b-4d56-bc8a-9640e9b08cc3" />
</p>
