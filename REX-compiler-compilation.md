# 1. Prerequisite

### 1.1 OS:
Ubuntu 18.04 & 20.04 LTS with GNU 7.x, and Ubuntu 16.04.6 LTS with GNU 5.x were tested 

### 1.2 Software:
```bash
sudo apt update && \
sudo apt install -y openjdk-8-jdk && \
sudo apt install -y \
        autoconf \
        automake \
        autotools-dev \
        bc \
        binutils \
        bison \
        build-essential \
        cmake \
        cpufrequtils \
        curl \
        device-tree-compiler \
        dkms \
        doxygen \
        flex \
        gawk \
        gcc-multilib \
        gdb \
        gfortran \
        ghostscript \
        git \
        gperf \
        graphviz \
        libboost-all-dev \
        libgmp-dev \
        libhpdf-dev \
        libmpc-dev \
        libmpfr-dev \
        libomp-dev \
        libtool \
        libxml2-dev \
        patchutils \
        perl-doc \
        python3-dev \
        sqlite \
        texinfo \
        unzip \
        vim \
        wget \
        zip \
        zlib1g \
        zlib1g-dev
```

If you are on Ubuntu 20.04, you will need to install GCC 7:

```bash
sudo apt install -y \
        gcc-7 \
        g++-7
```

### 1.3 Environment

The compilation requires that `CC` and `CXX` point to the same compiler version. For example, it won't work if `CC=gcc-5` and `CXX=g++-7`. We use the default GCC 7.4 on Ubuntu 18.04.

Ubuntu 20.04 ships with GCC 9; however, it is not necessary that you replace it, you can install GCC 7 alongside and point `CC` and `CXX` to it.

```bash
export CC=/usr/bin/gcc-7
export CXX=/usr/bin/g++-7
```

So far OpenJDK 8 is tested. Even we remove the limit to JDK, other versions may not work as expected.

```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
export LD_LIBRARY_PATH=$JAVA_HOME/jre/lib/amd64/server:$LD_LIBRARY_PATH
```

Assume we prepare a folder `$HOME/Projects/rexcompiler` for the compilation and installation. You could use other proper folder as well.
```bash
REX_ROOT=$HOME/Projects/rexcompiler
```
Now we'll build `ompparser` and `rexcompiler` in order.

### 1.4 Ubuntu 20.04 Header Fix

For some odd reason, an obscure GCC function was removed in Ubuntu 20.04. Both `ompparser` and `rexcompiler` will build without this fix, but the tests will fail. Fortunately, the fix is easy.

Edit `/usr/include/x86_64-linux-gnu/bits/byteswap.h` and add this code below after the two includes:

```c++
static inline unsigned short __builtin_bswap16(unsigned short a)
{
    return (a<<8)|(a>>8);
}
```

# 2. Ompparser

```bash
cd $REX_ROOT
git clone -b dev git@github.com:passlab/ompparser.git
cd ompparser
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=../../ompparser_install ..
make
make install
```

# 3. REX Compiler

```bash
cd $REX_ROOT
git clone git@github.com:passlab/rexompiler.git rex_src
mkdir rex_build
cd rex_src
git submodule update --init
./build
cd ../rex_build
../rex_src/configure --prefix=$REX_ROOT/rex_install --with-boost=/usr --with-boost-libdir=/usr/lib/x86_64-linux-gnu/ --enable-languages=c,c++,fortran --disable-tests-directory --disable-tutorial-directory --disable-projects-directory --with-ompparser=$REX_ROOT/ompparser_install
make core -j6
make install-core
```

Now the compilation is completed and `REXCompiler` is installed in `$REX_ROOT/rex_install`.
```bash
export LD_LIBRARY_PATH=$REX_ROOT/rex_install/lib:$LD_LIBRARY_PATH
export PATH=$REX_ROOT/rex_install/bin:$PATH
```

# 4. Tests

There are at least three locations we need to test, which are `/tests/nonsmoke/functional/CompileTests/OpenMP_tests`, `/tests/nonsmoke/functional/roseTests/astInterfaceTests`, and `/tests/nonsmoke/functional/roseTests/ompLoweringTests`. However, at this moment we only enable the tests in the first two locations because the last one hasn't been modified for `REXCompiler` yet.

**The following tests should be passed locally before committing.**

```bash
cd $REX_ROOT/rex_build/tests/nonsmoke/functional/CompileTests/OpenMP_tests
make check
cd $REX_ROOT/rex_build/tests/nonsmoke/functional/roseTests/astInterfaceTests
make check
```

# 5. Miscellaneous

Please notice that GitHub supports two ways to access the code using `https/password` and `git/SSH key`. In this tutorial, the `git/SSH key` is used. To use the other method, all the `git` link should be replaced with the `https` link. Check [here](https://help.github.com/en/github/using-git/which-remote-url-should-i-use) for more details.


