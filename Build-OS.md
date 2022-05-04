## Build OS, Kernel & Uboot instruction
### Build and Install Kernel  

**Tinker Board 2 and Tinker Board 2S**
  
  * **Installing the build tools**  
    ````
    $ sudo apt-get install git-core gitk git-gui gcc-arm-linux-gnueabihf device-tree-compiler gcc-aarch64-linux-gnu mtools parted libssl-dev
    ````  
  * **Build Kernel**
    ````
    $ cd [source code]
    $ make ARCH=arm64 tinker2_defconfig
    $ make ARCH=arm64 rk3399-tinker_board_2.img CROSS_COMPILE=aarch64-linux-gnu- -j8

    ````   
    You will get boot.img in the directory of kernel after build success.


## Android