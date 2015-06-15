Another simple step-by-step recipe from **DaVinci** (tested on Ubuntu 11.04-15.04 and XUbuntu 14.04):

**1** - Install your Ubuntu

**2** - If GIT is not installed - do it:
```
apt-get install git
```
**3** - Install CMake:
```
apt-get install cmake
```
Even though it pulls the latest 3.2.3 version, it works just fine.

**4** - Create a workspace for our project and cd into it. Simply put - create a directory we will work with. For example:
```
mkdir /home/altahir/evemu
cd /home/altahir/evemu
```

**5** - Clone the repository into this folder:
```
git clone git://github.com/evemuproject/evemu_server.git
```

**6** - Create a build directory and cd into it:
```
mkdir build
cd build
```

**7** - Run CMake through our repository:
```
cmake ..
```
the ".." means that CMake will run outside the current (build) folder, which is our "evemu" folder, which contains our sources.

**8** - If project generation went good, compile the server:
```
make
```
**9** - Viola! Wait for compilation to finish and get your binary in build/src/eve-server folder.