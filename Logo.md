## Changing the Boot Logo

### Changing the Android 11 Boot Animation
This instruction is applicable for Tinker Board and Tinker Board 2 with Android 11 OS
1. Requirements  

      a. adb connection  
      * for Tinker Board 2/Tinker Board 2S : Type-C USB cable
      * for Tinker Board/Tinker Board S/Tinker Board R2.0/Tinker Board S R2.0/Tinker Board 2/Tinker Board 2S : WIFI available

      b. bootanimation.zip file 
      You can create a bootanimation.zip by yourself or download it from the [Internet](https://forum.xda-developers.com/t/bootanimations-collection.3721978/).  

2. Connect Tinker Board 2 to PC with Type-C USB cable or connect to the device over WIFI `$ adb connect <Tinker IP address>`  
3. Push bootanimation.zip to Tinker Board 2/S  

      ````
      $ adb root
      $ adb remount 
      $ adb push bootanimation.zip product/media/bootanimation.zip 
      $ adb reboot
      ````
4. After reboot, you can get your own Android boot animation.  

### Tinker Board on Debian OS

* Download

  Kernel Code 
  ````
  $ git clone https://github.com/TinkerBoard/debian_kernel.git
  ````    
  GCC  
  ````
  $ wget http://releases.linaro.org/components/toolchain/binaries/6.3-2017.05/aarch64-linux-gnu/gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu.tar.xz
  $ tar Jxvf gcc-linaro-6.3.1-2017.05-x86_64_aarch64-linux-gnu.tar.xz -C ~
  ````
  Tinker Board logo: /kernel/logo.bmp

* Execute instructions as follows on PC
  ````
  $ git clone https://github.com/TinkerBoard/debian_kernel.git
  $ cd debian_kernel
  $ git checkout -b tinker_board-debian-3.0.11
  $ cd debian_kernel
  $ make ARCH=arm tinker_board_defconfig
  $ make ARCH=arm CROSS_COMPILE=~/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- rk3288-tinker_board.img -j48
  $ make ARCH=arm CROSS_COMPILE=~/gcc-linaro-6.3.1-2017.05-x86_64_arm-linux-gnueabihf/bin/arm-linux-gnueabihf- rk3288-tinker_board.img modules -j48
  ````
* When compilation has finished, copy "debian-kernel/zboot.img" to the tinker board
  ````
  $ sudo dd if=zboot.img of=/dev/mmcblk1p4
  $ sudo reboot
  ````

### Tinker Board on Android OS (Android M/N)

* Static boot logo

  Requirement

1. Please prepare the 24 bit bmp file and the length/width must be divisible by 4.  
    For example : 1000x400, 1920x1080 are OK, but 1921x1000 is not allowed  
    We recommended that you can use the Microsoft paint to save the picture as the 24 bit bmp.  
    Let's assume the picture name is logo.bmp

2. Use the linux tool "convert" to change the format

    ```
    $ convert -compress rle -colors 256 logo.bmp logo_kernel.bmp
    ```
    logo.bmp is the file which is came from step 1 and logo_kernel.bmp is the file which is after convert.

3. Android M: Replace the logo.bmp and logo_kernel.bmp which is came from step 1 and step 2 to the kernel folder  
Android N: Use the logo_kernel.bmp which is came from step 2 to replace the logo.bmp and logo_kernel.bmp at kernel folder

4. Rebuild kernel image: [How to rebuild kernel](https://web.archive.org/web/20210729150747/https://tinkerboarding.co.uk/wiki/index.php?title=Software#Android_6.0.1_kernel)  

>   **NOTE** : Please notice that the version of \"convert\" is also importance. The version of convert must be equal to the below  
> ````
>  $ convert -version
>  Version: ImageMagick 6.6.9-7 2017-03-14 Q16 http://www.imagemagick.org
>  Copyright: Copyright (C) 1999-2011 ImageMagick Studio LLC
>  Features: OpenMP
> ````
> If your OS is Ubuntu 12.04，just use apt to get the convert package
> ````
>  $ sudo apt-get install imagemagick
> ````
> If you have no Ubuntu 12.04, you can use the Tinker Board with [Tinker-OS V2.0.3](https://github.com/TinkerBoard/debian_kernel/releases/download/2.0.3/20170928-tinker-board-linaro-stretch-alip-v2.0.3.img.zip)
> ````
>  $ sudo apt-get install graphicsmagick-imagemagick-compat
> ````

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
  
  
### Tinker Board 2 on Debian OS

* Method 1:

1. Convert the logo file to 24 bit BMP file. It is recommended to use Window Paint for conversion.

    Note: After converting to 24 bit BMP file, the BMP file MUST less than 700K bytes.

2. Rename the BMP file to logo.bmp

3. Copy logo.bmp and rename it to logo_kernel.bmp

4. Replace logo.bmp and logo_kernel.bmp with logo.bmp and logo_kernel.bmp under sourcecode/kernel.

5. Build kernel image and flash kernel image.

* Method 2:

1. Convert the logo file to 24 bit BMP file. It is recommended to use Window Paint for conversion

    Note: After converting to 24 bit BMP file, the BMP file MUST less than 700K bytes.

2. Rename the BMP file to logo.bmp

3. Copy logo.bmp to sourcecode/kernel/scripts/

4. Execute the following command on the ubuntu server:

    `./bmpconvert logo.bmp`

5. You will see the following message after the command is successful

    ![image](https://user-images.githubusercontent.com/5523365/156532686-49227918-771c-4b4d-a414-41bd66b7710e.png)

6. Powering on device, and open terminal. 

    Enter “reboot-bootloader” in terminal to enter fastboot mode

7. Execute command to flash logo.bmp into splash partition

    `fastboot flash splash logo.bmp`


### Tinker Board 2 on Android OS

1. Download and Install Tinker Config App

    Download the apk file [Tinker Config App](https://github.com/TinkerBoard/TinkerBoard/files/8110293/TinkerConfig_1.0.2_20220210.apk.zip) and use the following command to install app
    ````
    $ adb install TinkerConfig_1.0.2_20220210.apk
    ````
2. Launch Tinker Config App

![Tinker Board 2_ChangeBootLogo_1](https://user-images.githubusercontent.com/89904531/154982475-6bb758fc-57af-4eb1-a409-d296f376ab5f.png)

3. Press “Boot Logo” button.

![Tinker Board 2_ChangeBootLogo_2](https://user-images.githubusercontent.com/89904531/154982497-1f22acd3-f013-4b44-92d6-76179bf8dae9.png)

4. Press “Change Image” button.

![Tinker Board 2_ChangeBootLogo_3](https://user-images.githubusercontent.com/89904531/154982505-2f8a8abc-d01c-48ee-8752-c110386917b1.png)

5. Select the image you want to set, and press “Apply” button.

![Tinker Board 2_ChangeBootLogo_4](https://user-images.githubusercontent.com/89904531/154982511-9e8227f8-8fbf-4e8a-bcc3-d3d2e816b20f.png)

6. Reboot the device, and you can get your own boot logo.



***

