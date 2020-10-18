## How do I build atomicdex-desktop?

### Prerequisites

- Visual Studio 2019 (Windows) with [Desktop development with C++](https://docs.microsoft.com/en-gb/cpp/build/vscpp-step-0-installation?view=vs-2019).
- Clang C++ 17 compiler (clang-8 minimum)
    - on macOS Catalina, Apple Clang 12.0 is picked by default 
- CMake 3.14 minimum (https://cmake.org/download/)

## Install Requirements

### Install QT

PS: This step is obsolete if you want to use [conan](https://conan.io/)

Follow the [QT installation (5.15) instructions](https://www.qt.io/download).

#### Install Windows requirements

In your powershell (as admin) execute: 

```
Set-ExecutionPolicy RemoteSigned -scope CurrentUser
Invoke-Expression (New-Object System.Net.WebClient).DownloadString('https://get.scoop.sh')

scoop install nim --global
scoop install llvm --global
scoop install ninja --global
scoop install cmake --global
scoop install git --global
```

- Next, add a `QT_INSTALL_CMAKE_PATH` environment variable pointing to the msvc_2019x64 location

e.g.: `$Env:QT_INSTALL_CMAKE_PATH = "C:\Qt\5.15.0\msvc2019_64"`

### Install macOS requirements

Ensure you have [brew](https://brew.sh) and the macOS [command line tools](https://developer.apple.com/downloads) installed.

```shell
brew install nim cmake ninja git gcc autoconf automake libtool
```

Installing OSX SDK's (optional if you want to build for older systems):

```bash
git clone https://github.com/phracker/MacOSX-SDKs.git ~/MacOSX-SDKs
export CPPFLAGS="-isysroot $HOME/MacOSX-SDKs/MacOSX10.13.sdk/"
```

Installing wally:

```bash
git clone https://github.com/KomodoPlatform/libwally-core.git
cd libwally-core
./tools/autogen.sh
./configure --disable-shared
sudo make -j2 install
```

PS: The end of step is obsolete if you want to use [conan](https://conan.io/)

Installing curl:

```bash
git clone https://github.com/curl/curl.git
cd curl
git checkout curl-7_70_0
./buildconf
./configure --disable-shared --enable-static --without-libidn2 -without-ssl --disable-ldap --with-darwinssl
make install
```

Add the following environment variables to your `~/.bashrc` or `~/.zshrc` profile:
 * `QT_INSTALL_CMAKE_PATH` equal to the CMake QT path
 * `QT_ROOT` equal to the QT root installation folder

e.g.:

```bash
export QT_INSTALL_CMAKE_PATH=/Users/SatoshiNakamoto/Qt/5.15.0/clang_64/lib/cmake
export QT_ROOT=/Users/SatoshiNakamoto/Qt/5.15.0
```

### Install Linux dependencies

In your terminal (shell,...) execute:

```shell
sudo apt-get install -y ninja-build cmake git gcc-9 g++-9

curl https://nim-lang.org/choosenim/init.sh -sSf | sh

# get llvm
wget https://apt.llvm.org/llvm.sh
chmod +x llvm.sh
sudo ./llvm.sh 10

# set clang version
sudo update-alternatives --install /usr/bin/clang++ clang++ /usr/bin/clang++-10 777
sudo update-alternatives --install /usr/bin/clang clang /usr/bin/clang-10 777
sudo apt-get update
sudo apt-get install libc++abi-10-dev libc++-10-dev -y
export CXXFLAGS=-stdlib=libc++
export LDFLAGS=-stdlib=libc++
export CXX=clang++-10
export CC=clang-10

git clone https://github.com/KomodoPlatform/libwally-core.git
cd libwally-core
./tools/autogen.sh
./configure --disable-shared
sudo make -j2 install
```

PS: The end of step is obsolete if you want to use [conan](https://conan.io/)

Add the following environment variables to your `~/.bashrc` or `~/.zshrc` profiles:
 * `QT_INSTALL_CMAKE_PATH` equal to the CMake QT path
 * `QT_ROOT` equal to the QT root installation folder

e.g.:
```bash
export QT_INSTALL_CMAKE_PATH=~/Qt/5.15.0/gcc/lib/cmake
export QT_ROOT=~/Qt/5.15.0
```

## Set Nim official packages list to our fork packages list (optional)

```
nimble refresh https://raw.githubusercontent.com/KomodoPlatform/nim_kmd_package_list/master/packages.json
cd ~/.nimble
mv packages_commandline.json packages_official.json
cd -
```

## Build AtomicDEX Desktop (With the CI Tools)

Please clone with submodules initialization: `git clone --recurse-submodules --remote-submodules https://github.com/KomodoPlatform/atomicDEX-Desktop.git`

Install vcpkg from within the `ci_tools_atomic_dex` folder:

```
nimble build
cd vcpkg-repo
# Windows
.\bootstrap-vcpkg.bat
# Linux / OSX
./bootstrap-vcpkg.sh
cd -
```

### Windows

In your x64 Visual Studio command prompt, from within the `ci_tools_atomic_dex` folder, type:

```bash
nimble build
./ci_tools_atomic_dex.exe build release
./ci_tools_atomic_dex.exe build debug
```

### macOS & Linux

In your command line, from within the `ci_tools_atomic_dex`, run:

```bash
nimble build
./ci_tools_atomic_dex build debug
./ci_tools_atomic_dex build release
```

## Bundle AtomicDEX Desktop (With the CI tools)

### Windows

In your x64 Visual Studio command prompt, from within the `ci_tools_atomic_dex` folder, type:

```
nimble build
ci_tools_atomic_dex.exe build release
ci_tools_atomic_dex.exe bundle release
ci_tools_atomic_dex.exe build debug
ci_tools_atomic_dex.exe bundle debug
```

### OSX

In your command line, from within the `ci_tools_atomic_dex`, run:

```
nimble build
./ci_tools_atomic_dex bundle release
./ci_tools_atomic_dex bundle debug
```

## Build + Bundle AtomicDEX Desktop (With CMake + Conan)

Please clone without submodules initialization: `git clone https://github.com/KomodoPlatform/atomicDEX-Desktop.git`

In your command line, from within the `atomicDEX-Desktop`, run:

```bash
pip install conan
mkdir build
cd build

# On Linux
export CXX=clang++-10
export CC=clang-10

conan remote add bincrafters https://api.bintray.com/conan/bincrafters/public-conan

# Here you can replace by another profile depending on your plaftorm or use a default one
conan install --profile ../conan_profiles/osx_clang_release --build=missing ../

## On Linux/OSX
cmake  -DCMAKE_BUILD_TYPE=Release ../

## On Windows
cmake -GNinja -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_COMPILER=clang++ -DCMAKE_C_COMPILER=clang ../

## If you want to build (OSX/Linux)
make

## If you want to bundle (OSX/Linux)
make install

## If you want to build (Windows)
ninja

## If you want to bundle (Windows)
ninja install
```