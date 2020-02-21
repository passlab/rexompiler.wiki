## To add a test case

1. Add the test file (e.g. parallelfor.c) in `rex_src/tests/nonsmoke/functional/CompileTests/OpenMP_tests`

1. Add the file name in `tests/nonsmoke/functional/CompileTests/OpenMP_tests/Makefile.am`

1. Recompile
    ```
      cd ../rex_build
      ../rex_src/configure --prefix=$REX_ROOT/rex_install --with-boost=/usr --with-boost-libdir=/usr/lib/x86_64-linux-gnu/ --enable-languages=c,c++,fortran --disable-tests-directory --disable-tutorial-directory --disable-projects-directory --with-ompparser=$REX_ROOT/ompparser_install
      make core -j6
      make install-core
   ```
1. Each test case needs a reference output (expected output) for the testing to validate the feature. All the reference output should be put manually in `rex_src/tests/nonsmoke/functional/CompileTests/OpenMP_tests/referenceResults`. Reference output only needs to include those lines for OpenMP constructs, not the full output. 

     For the first time, you can go to `rex_build/tests/nonsmoke/functional/CompileTests/OpenMP_tests` and use command `make rose_parallelfor.c.output` to generate the output file. Check the output file and if it is correct, copy it to `rex_src/tests/nonsmoke/functional/CompileTests/OpenMP_tests/referenceResults`.

1. To test the specific file, e.g. parallelfor.c, in `rex_build/tests/nonsmoke/functional/CompileTests/OpenMP_tests` folder, `make rose_parallelfor.c.output.diff` command will do the test to see whether the translation of parallefor.c test file generates the expected output as specified in the `referenceResults/rose_parallelfor.c.output`. 

    In the build tree, `tests/nonsmoke/functional/CompileTests/OpenMP_tests` folder, `make check` will produce output and then compare each output with the reference output to do all the test cases.