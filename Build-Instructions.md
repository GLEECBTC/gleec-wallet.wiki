## How do I build atomicdex-desktop?

### Prerequisites

- Visual Studio 2019 (Windows) with [Desktop development with C++](https://docs.microsoft.com/en-gb/cpp/build/vscpp-step-0-installation?view=vs-2019).
- Clang C++ 17 compiler (clang-12 minimum)
    - on macOS Catalina/BigSur, Apple Clang 12.0 is picked by default 
- CMake 3.18 minimum (https://cmake.org/download/)

## Install Requirements

### Install Qt Windows

```powershell
# Could also be pip3 depending of your python installation
pip install aqtinstall
python -m aqt install -O C:\/Qt 5.15.2 windows desktop win64_msvc2019_64 -b https://qt-mirror.dannhauer.de/ -m qtcharts qtwidgets debug_info qtwebview qtwebengine
```

### Install Qt Linux

```bash
# Could also be pip3 depending of your python installation
pip install aqtinstall
python3 -m aqt install -O $HOME/Qt 5.15.2 linux desktop -b https://qt-mirror.dannhauer.de/ -m qtcharts qtwidgets debug_info qtwebengine qtwebview
```

### Install Qt MacOS

```bash
# Could also be pip3 depending of your python installation
pip install aqtinstall
python3 -m aqt install -O $HOME/Qt 5.15.2 mac desktop -b https://qt-mirror.dannhauer.de/ -m qtcharts qtwidgets debug_info qtwebview qtwebengine
```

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

Persistent:
`[Environment]::SetEnvironmentVariable
     ("QT_INSTALL_CMAKE_PATH", "C:\Qt\5.15.0\msvc2019_64", [System.EnvironmentVariableTarget]::Machine)`

### Install macOS requirements

Ensure you have [brew](https://brew.sh) and the macOS [command line tools](https://developer.apple.com/downloads) installed.

```shell
brew install nim cmake ninja git gcc autoconf automake libtool
```

Installing OSX SDK's (optional if you want to build for older systems):

```bash
git clone https://github.com/phracker/MacOSX-SDKs.git ~/MacOSX-SDKs
```

Installing wally:

```bash
git clone https://github.com/KomodoPlatform/libwally-core.git
cd libwally-core
./tools/autogen.sh
./configure --disable-shared
sudo make -j2 install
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

Please clone with submodules initialization: `git clone --recurse-submodules https://github.com/KomodoPlatform/atomicDEX-Desktop.git`

Install vcpkg from within the `ci_tools_atomic_dex` folder:

```
nimble build
cd vcpkg-repo
# Windows
.\bootstrap-vcpkg.bat
# Linux / OSX
./bootstrap-vcpkg.sh
```

Install vcpkg deps (replace AtomicDEX path, e.g. /home/username/atomicDEX-Desktop) 

`./vcpkg install --recurse @../../.github/workflows/osx_response_file.txt --overlay-ports=<PATH TO ATOMICDEX FOLDER>/ci_tools_atomic_dex/vcpkg-custom-ports/ports
`
### Windows

In your x64 Visual Studio command prompt, from within the `ci_tools_atomic_dex` folder, type:

```bash
nimble build
./ci_tools_atomic_dex.exe --install_dependencies
cd ..
mkdir build
cd build
cmake ../ #add -GNinja if you are on windows
cmake --build . --config Release --target atomicdex-desktop
```

### macOS & Linux

In your command line, from within the `ci_tools_atomic_dex`, run:

```bash
nimble build
./ci_tools_atomic_dex --install_dependencies
cd ..
mkdir build
cd build
cmake ../
cmake --build . --config Release --target atomicdex-desktop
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