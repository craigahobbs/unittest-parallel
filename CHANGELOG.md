# Changelog

## 1.9.2 (2026-12-30)

- [3b64949](https://github.com/craigahobbs/unittest-parallel/commit/3b64949) - require coverage 7.0 or later - earlier versions misreport coverage on the supported Python versions

- [566f2e7](https://github.com/craigahobbs/unittest-parallel/commit/566f2e7) - a test suite with no coverage data, such as a skipped module, isn't an error with "python -W error"

## 1.9.1 (2026-12-29)

- [a4d67f0](https://github.com/craigahobbs/unittest-parallel/commit/a4d67f0) - error on coverage options without --coverage or --coverage-branch \(#30\)

## 1.9.0 (2026-12-23)

- [4da50a1](https://github.com/craigahobbs/unittest-parallel/commit/4da50a1) - report modules that raise SkipTest at import as skipped instead of crashing

- [c80a9db](https://github.com/craigahobbs/unittest-parallel/commit/c80a9db) - --level=fixture keeps modules with custom suites together and runs cleanups registered by tests

- [5c8a45b](https://github.com/craigahobbs/unittest-parallel/commit/5c8a45b) - add --level=fixture to run tests in parallel while keeping shared fixtures together \(#29\)

## 1.8.6 (2026-08-22)

- [3d15e02](https://github.com/craigahobbs/unittest-parallel/commit/3d15e02) - error on --buffer with --thread

## 1.8.5 (2026-08-21)

- [828aef6](https://github.com/craigahobbs/unittest-parallel/commit/828aef6) - update readme

## 1.8.4 (2026-08-21)

- [2a37386](https://github.com/craigahobbs/unittest-parallel/commit/2a37386) - pass failfast Event to workers via Pool initializer

- [1f2fd48](https://github.com/craigahobbs/unittest-parallel/commit/1f2fd48) - stop in-flight failfast suites after the current test

- [ab0ae5b](https://github.com/craigahobbs/unittest-parallel/commit/ab0ae5b) - error on --runner/--result without a module

- [beff570](https://github.com/craigahobbs/unittest-parallel/commit/beff570) - say workers in the run banner and -j help

- [950520d](https://github.com/craigahobbs/unittest-parallel/commit/950520d) - do not reprint errors when --result is set

- [5bf305d](https://github.com/craigahobbs/unittest-parallel/commit/5bf305d) - print unexpected success test names

- [80b0373](https://github.com/craigahobbs/unittest-parallel/commit/80b0373) - ignore --buffer with --thread

- [6838f5e](https://github.com/craigahobbs/unittest-parallel/commit/6838f5e) - use map chunksize 1 so suites are not batched

- [067356e](https://github.com/craigahobbs/unittest-parallel/commit/067356e) - report coverage even when tests fail

- [169ff69](https://github.com/craigahobbs/unittest-parallel/commit/169ff69) - cap failure exit status at 255

## 1.8.3 (2026-08-06)

- [5807dfd](https://github.com/craigahobbs/unittest-parallel/commit/5807dfd) - migrate package metadata from setup.cfg to pyproject.toml

## 1.8.2 (2026-05-01)

- [7d7e27e](https://github.com/craigahobbs/unittest-parallel/commit/7d7e27e) - improve comment

- [a169410](https://github.com/craigahobbs/unittest-parallel/commit/a169410) - further simplify test suite runner process and thread functions

## 1.8.1 (2026-05-01)

- [2f01e9d](https://github.com/craigahobbs/unittest-parallel/commit/2f01e9d) - simplify test suite runner process/thread function

- [114b9ab](https://github.com/craigahobbs/unittest-parallel/commit/114b9ab) - unittest-parallel 1.8

## 1.8.0 (2026-04-30)

- [1aff1d0](https://github.com/craigahobbs/unittest-parallel/commit/1aff1d0) - add --thread argument to parallelize using a thread pool

## 1.7.6 (2025-12-01)

- [e65c597](https://github.com/craigahobbs/unittest-parallel/commit/e65c597) - ArgumentParser color=False

## 1.7.5 (2025-08-03)

- [903874f](https://github.com/craigahobbs/unittest-parallel/commit/903874f) - Use consistent MP-context to avoid bugs and hangs

## 1.7.4 (2025-07-02)

- [023f031](https://github.com/craigahobbs/unittest-parallel/commit/023f031) - update readme

## 1.7.3 (2025-06-30)

- [d4ef985](https://github.com/craigahobbs/unittest-parallel/commit/d4ef985) - update readme

## 1.7.2 (2025-05-09)

- [bfeaded](https://github.com/craigahobbs/unittest-parallel/commit/bfeaded) - add Python 3.14

- [26adaaf](https://github.com/craigahobbs/unittest-parallel/commit/26adaaf) - remove setup.cfg license classifier

## 1.7.1 (2024-12-18)

- [3ed316a](https://github.com/craigahobbs/unittest-parallel/commit/3ed316a) - add --result argument to specify a custom test result class

## 1.7.0 (2024-11-27)

- [f8a4a9a](https://github.com/craigahobbs/unittest-parallel/commit/f8a4a9a) - add --runner argument to specify a custom test runner

## 1.6.2 (2024-10-02)

- [20a07cc](https://github.com/craigahobbs/unittest-parallel/commit/20a07cc) - add Python 3.13, remove Python 3.8 \(end-of-life\)

## 1.6.1 (2023-07-28)

- [8faa353](https://github.com/craigahobbs/unittest-parallel/commit/8faa353) - fix API usage for coverage 7.2

- [aeab410](https://github.com/craigahobbs/unittest-parallel/commit/aeab410) - remove useless pylint suppressions

## 1.6.0 (2023-06-28)

- [f7d4f66](https://github.com/craigahobbs/unittest-parallel/commit/f7d4f66) - add --level option \(defaults to 'module'\), remove --class-fixtures and --module-fixtures options

## 1.5.4 (2023-06-28)

- [9991244](https://github.com/craigahobbs/unittest-parallel/commit/9991244) - add python 3.12 support, remove python 3.7 support \(end-of-life\)

## 1.5.3 (2022-10-31)

- [b4ebdb4](https://github.com/craigahobbs/unittest-parallel/commit/b4ebdb4) - add pyproject.toml and setup.cfg, remove setup.py

## 1.5.2 (2022-06-22)

- [f42eb48](https://github.com/craigahobbs/unittest-parallel/commit/f42eb48) - add -k option

## 1.5.1 (2022-04-10)

- [3db999b](https://github.com/craigahobbs/unittest-parallel/commit/3db999b) - remove extra newline prior to total coverage report

- [d4af98d](https://github.com/craigahobbs/unittest-parallel/commit/d4af98d) - fix tests under python 3.11 broken by https://bugs.python.org/issue14265

- [94dd448](https://github.com/craigahobbs/unittest-parallel/commit/94dd448) - add python 3.11 support, remove python 3.6

## 1.5.0 (2021-09-30)

- [9cc1952](https://github.com/craigahobbs/unittest-parallel/commit/9cc1952) - Use spawn to start processes and add an option to use new processes.

## 1.4.6 (2021-09-21)

- [c83ecd3](https://github.com/craigahobbs/unittest-parallel/commit/c83ecd3) - add start-test report in verbose mode for long-running tests

## 1.4.5 (2021-08-24)

- [192eac2](https://github.com/craigahobbs/unittest-parallel/commit/192eac2) - update readme

## 1.4.4 (2021-08-18)

- [51f4d79](https://github.com/craigahobbs/unittest-parallel/commit/51f4d79) - updates from python-package-template

## 1.4.3 (2021-07-22)

- [d3c59cb](https://github.com/craigahobbs/unittest-parallel/commit/d3c59cb) - remove version argument

## 1.4.2 (2021-06-11)

- [dfa12b2](https://github.com/craigahobbs/unittest-parallel/commit/dfa12b2) - update readme

## 1.4.1 (2021-06-06)

- [616535b](https://github.com/craigahobbs/unittest-parallel/commit/616535b) - update readme

## 1.4.0 (2021-06-05)

- [8708156](https://github.com/craigahobbs/unittest-parallel/commit/8708156) - add --failfast argument

## 1.3.1 (2021-05-26)

- [595cffa](https://github.com/craigahobbs/unittest-parallel/commit/595cffa) - update command line help

## 1.3.0 (2021-05-25)

- [3903dae](https://github.com/craigahobbs/unittest-parallel/commit/3903dae) - add --class-fixtures and --module-fixtures options

## 1.2.1 (2021-05-20)

- [8da77c2](https://github.com/craigahobbs/unittest-parallel/commit/8da77c2) - add example output to readme

## 1.2.0 (2021-05-19)

- [f74e637](https://github.com/craigahobbs/unittest-parallel/commit/f74e637) - parallelize all test cases, not just top-level test suites

## 1.1.3 (2021-05-19)

- [0c7fe1e](https://github.com/craigahobbs/unittest-parallel/commit/0c7fe1e) - coverage report to stderr

## 1.1.2 (2021-05-19)

- [7285299](https://github.com/craigahobbs/unittest-parallel/commit/7285299) - add blank line above coverage report

## 1.1.1 (2021-05-19)

- [25674d8](https://github.com/craigahobbs/unittest-parallel/commit/25674d8) - streamline reporting code

## 1.1.0 (2021-05-17)

- [c86f809](https://github.com/craigahobbs/unittest-parallel/commit/c86f809) - more closely match Python unittest tool's output

## 1.0.7 (2021-05-05)

- [d9ee8b8](https://github.com/craigahobbs/unittest-parallel/commit/d9ee8b8) - manage coverage start/stop with contextmanager
