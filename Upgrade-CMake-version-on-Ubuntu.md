1. Remove existing cmake by executing `sudo apt purge cmake`

2. Download the latest stable binaries from the [CMake Github](https://github.com/Kitware/CMake/releases/)

3. As of writing, is version [3.21.3](https://github.com/Kitware/CMake/releases/download/v3.21.3/cmake-3.21.3-Linux-x86_64.tar.gz)

4. Extract the archive `tar -xf cmake-3.21.3-Linux-x86_64.tar.gz`

5. Navigate into directory `cd cmake-3.21.3-Linux-x86_64`

6. Put the binaries into proper folders: `sudo cp -r bin /usr/ && sudo cp -r share /usr/ && sudo cp -r doc /usr/share/ && sudo cp -r man /usr/share/`

7. Navigate out of directory `cd ..`

8. Clean up `rm -rf cmake-3.21.3-Linux-x86_64 && rm cmake-3.21.3-Linux-x86_64.tar.gz`