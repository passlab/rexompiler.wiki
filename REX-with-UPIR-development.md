# Build

```bash
cd $REX_ROOT
git clone -b upir git@github.com:passlab/rexompiler.git rex_src
mkdir rex_build
cd rex_src
git submodule update --init
./build
cd ../rex_build
cmake -Denable-c=ON -Denable-fortran=ON -DCMAKE_INSTALL_PREFIX=../rex_install ../rex_src
cmake --build . -j6
make install
```