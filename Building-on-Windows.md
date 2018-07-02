## Building on Windows

### Install Qt

Download  online or offline Qt installer from [Qt download page](https://www.qt.io/download-qt-installer). Version 5.9.x is recomennded for stable(0.5.x) branch. Also, if you are not familiar with VS, install MinGW(possible highest version) using same installer. And don't forget Qt Creator ;)

### Install CMake
Download CMake from [CMake official site](https://cmake.org/download/), install it and add to Qt Creator(Parameters -> Build & Run -> CMake)

### Configure Qt Creator
Check available kits and compilers.

### Getting the source code

Clone with git **recursively** `git clone --recursive https://github.com/MishkaRogachev/JAGCS.git`
or just update submodules manualy running `git submodule init` and `git submodule update`.

### Build sources
Open root CMakeList.txt file as project in Qt Creator, run cmake and build th project. It's easy. 
Before deployment, use **release** build type running `cmake .. -DCMAKE_BUILD_TYPE=Result`

### Deployment
Use [windeployqt](http://doc.qt.io/qt-5/windows-deployment.html) to collect all dynamic libraries. In command promt from Qt binary directory(usualy <path-to-Qt>\<complier>\bin) run `windeployqt.exe --release --qmldir <path to JAGCS>\sources\presentation\qml <path to JAGCS>\result` 