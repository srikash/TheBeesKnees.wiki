## Prerequisites
1. **_git_** (`sudo apt install -y git`)
2. **_build-essentials_** (`sudo apt install -y build-essentials`)
3. **_ccache_** (`sudo apt install -y ccache`)
4. **_cmake_** ([How-To install/upgrade cmake](https://github.com/srikash/TheBeesKnees/wiki/Upgrade-CMake-version-on-Ubuntu))

## Compilation
1. Navigate to the directory where you want to download the ANTs repo (e.g. ~/Code/Sources)
2. `git clone https://github.com/ANTsX/ANTs.git`
3. `mkdir ANTs/Build`
4. `mkdir /opt/ANTs` (may require sudo)
5. `cd ANTs/Build`
6. `cmake -DBUILD_TESTING=OFF -DCMAKE_INSTALL_PREFIX=/opt/ANTs ../ 2>&1 | tee cmake.log`
7. `make -j 4 2>&1 | tee build.log`
8. `cd ANTS-build`
9. `make install 2>&1 | tee install.log` (if it fails, try with sudo).
10. add to PATH by running `echo 'export ANTSPATH=/opt/ANTs/bin' >> ~/.bashrc` and `echo 'export PATH=${ANTSPATH}:$PATH' >> ~/.bashrc`

## Check install
Open a new terminal and run `antsRegistration -h`  

<img src="https://github.com/srikash/TheBeesKnees/raw/main/imgs/thats-how-you-get-ants.jpg" width="500">

