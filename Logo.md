**This instruction is for Tinker Board on Debian OS**

Download 
> Kernel Code 
> ````
> $ git clone https://github.com/TinkerBoard/debian_kernel.git
> ````    
> GCC  
> ````
> $ wget http://releases.linaro.org/components/toolchain/binaries/6.3-2017.05/aarch64-linux-gnu/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu.tar.xz
> $ tar Jxvf gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu.tar.xz -C ~
> ````
Tinker Board logo: /kernel/logo.bmp

Execute instructions as follows on PC
> ````
> $ git clone https://github.com/TinkerBoard/debian_kernel.git
> $ cd debian_kernel
> $ git checkout -b tinker_board-debian-3.0.11
> $ cd debian_kernel
> $ make ARCH=arm tinker_board_defconfig
> $ make ARCH=arm CROSS_COMPILE=~/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- rk3288-tinker_board.img -j48
> $ make ARCH=arm CROSS_COMPILE=~/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- rk3288-tinker_board.img modules -j48
> ````
When compilation has finished, copy "debian-kernel/zboot.img" to the tinker board
> ````
> $ sudo dd if=zboot.img of=/dev/mmcblk1p4
> $ sudo reboot
> ````

**This instruction is for Tinker Board on Android OS (Android M/N)**

* Static boot logo

Requirement  
1. Please prepare the 24 bit bmp file and the length/width must be divisible by 4.\
    For example : 1000x400, 1920x1080 are OK, but 1921x1000 is not allowed\
    We recommended that you can use the Microsoft paint to save the picture as the 24 bit bmp.\
    Let's assume the picture name is logo.bmp

2. Use the linux tool "convert" to change the format

    ```
    $ convert -compress rle -colors 256 logo.bmp logo_kernel.bmp
    ```
    logo.bmp is the file which is came from step 1 and logo_kernel.bmp is the file which is after convert.

3. Android M: Replace the logo.bmp and logo_kernel.bmp which is came from step 1 and step 2 to the kernel folder  
Android N: Use the logo_kernel.bmp which is came from step 2 to replace the logo.bmp and logo_kernel.bmp at kernel folder

4. Rebuild kernel image
    How to rebuild kernel:  
    [https://tinkerboarding.co.uk/wiki/index.php?title=Software#Android_6.0.1_kernel](https://web.archive.org/web/20210729150747/https://tinkerboarding.co.uk/wiki/index.php?title=Software#Android_6.0.1_kernel)  

* NOTE:  
Please notice that the version of \"convert\" is also importance. The version of convert must be equal to the below

    ```
    $ convert -version
    Version: ImageMagick 6.6.9-7 2017-03-14 Q16 http://www.imagemagick.org
    Copyright: Copyright (C) 1999-2011 ImageMagick Studio LLC
    Features: OpenMP
    ```
    If your OS is Ubuntu 12.04，just use apt to get the convert package
    ```
    $ sudo apt-get install imagemagick
    ````
    If you have no Ubuntu 12.04, you can use the Tinker Board with [Tinker-OS V2.0.3](https://github.com/TinkerBoard/debian_kernel/releases/download/2.0.3/20170928-tinker-board-linaro-stretch-alip-v2.0.3.img.zip)
    ```
    $ sudo apt-get install graphicsmagick-imagemagick-compat
    ```
* Dynamic boot logo  
You can reference the bootanimation.zip and replaced the png file
inside. The Android framework will play the picture from 0.png to the last png file one by one. And it will
look like an animation.  
After you finish the zip file, please put the bootanimation.zip to /system/media/bootanimation.zip  
The zip file name must be bootanimation.zip. You can download the example from below link  
[https://bitbucket.org/TinkerBoard_Android/rk-device-rockchip-rk3288/raw/e57382fe021e651a01d3b3f6b3df21a6f5ed19d1/rk3288_vr/bootanimation.zip](https://bitbucket.org/TinkerBoard_Android/rk-device-rockchip-rk3288/raw/e57382fe021e651a01d3b3f6b3df21a6f5ed19d1/rk3288_vr/bootanimation.zip)

* Wallpaper  
Please check the following 2 commits. One is for HDMI and the other is for DSI.  
[https://bitbucket.org/TinkerBoard_Android/rk-device-rockchip-rk3288/commits/a5a00b724063b3992a1e6ad711e69e0f4ecd63ce?at=sbc/tinkerboard/asus/Android-6.0.1](https://bitbucket.org/TinkerBoard_Android/rk-device-rockchip-rk3288/commits/a5a00b724063b3992a1e6ad711e69e0f4ecd63ce?at=sbc/tinkerboard/asus/Android-6.0.1)  
[https://bitbucket.org/TinkerBoard_Android/rk-device-rockchip-rk3288/commits/0a382ad572b909d758553c43a6b6c929aacbadc6?at=sbc/tinkerboard/asus/Android-6.0.1](https://bitbucket.org/TinkerBoard_Android/rk-device-rockchip-rk3288/commits/0a382ad572b909d758553c43a6b6c929aacbadc6?at=sbc/tinkerboard/asus/Android-6.0.1)  


**This instruction is for Tinker Board 2 and Tinker Board 2S on Debian OS**
  
  * Download the apk file [Tinker Config App](https://github.com/TinkerBoard/TinkerBoard/files/8110293/TinkerConfig_1.0.2_20220210.apk.zip)
  * Use the following command install app
    ```
    $ adb install TinkerConfig_1.0.2_20220210.apk
    ```
