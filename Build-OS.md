## Build OS, Kernel & Uboot instruction
### Debian build instruction for Tinker Board 2
**( For Tinker Board 2 / Tinker Board 2S )**
#### Kernel 4.4  
  1. **Installing the build tools**  
      ````
      $ sudo apt-get install git-core gitk git-gui gcc-arm-linux-gnueabihf device-tree-compiler gcc-aarch64-linux-gnu mtools parted libssl-dev
      ````
  2. **Build Kernel**
      ````
      $ cd [source code]
      $ make ARCH=arm64 tinker2_defconfig
      $ make ARCH=arm64 rk3399-tinker_board_2.img CROSS_COMPILE=aarch64-linux-gnu- -j8
      ````
      You will get boot.img in the directory of kernel after build success.

  3. **Install Kernel**  
      Copy the boot.img to Tinker Board 2.  
      Use the command to install boot.img.
      ````
      $ sudo dd if=boot.img of=/dev/sdd4 status=progress && sync
      $ sudo reboot
      ````
      Ex:  
      ![image](https://user-images.githubusercontent.com/51226852/166638757-c057a622-6996-45ea-a65f-f947a8ae6688.png)

&nbsp;  

#### Kernel 4.19  
1. **Install Docker environment**
    * Uninstall old versions
      ````
      $ sudo apt-get remove docker docker-engine docker.io containerd runc
      ````
    * Install Docker Engine – Community
      ````
      $ sudo apt-get update
      $ sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
      $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
      $ sudo apt-key fingerprint 0EBFCD88
      $ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
      $ sudo apt-get update
      $ sudo apt-get install docker-ce docker-ce-cli containerd.io
      $ sudo docker run hello-world
      ````
      Reference: https://docs.docker.com/engine/install/ubuntu/
  
    * Manage Docker as a non-root user
      ````
      $ sudo groupadd docker
      $ sudo usermod -aG docker $USER
      $ newgrp docker
      $ docker run hello-world
      ````
      Reference: https://docs.docker.com/engine/install/linux-postinstall/

  2. **Code compiling**  
      * Go to the directory where you have downloaded the code base and execute the script. This will take a while to install the necessary packages on the host and build the Docker image.
        ````
        $ ./docker_builder/docker-builder-run.sh
        ````
        Once the above is done, you are in the shell of the newly started Docker container as the following.  
        You can start to issue commands as usual.
        ````
        Successfully built 702bff5a9b3f
        Successfully tagged asus/tinker_2-linux-builder:latest
        Options to run docker: --privileged --rm -it --volume /DIRECTORY_PATH_TO_SOURCE:/source
        your_usernmae@292c696527f6:/source$
        ````
      * You can issue the following command to build all the images for Debian. All the images will be saved in the directory rockdev.
        ````
        $ ./build.sh
        ````
        It will generate a file which named sdboot.img and located at [source tree]/rockdev/sdboot.img  

  3. **Compiling u-boot/Kernel/Debian separately**  
      * u-boot
        ````
        $ ./build.sh uboot
        ````
        It will generate a file which named uboot.img and located at [source tree]/u-boot/uboot.img
      * Kernel
        ````
        $ ./build.sh kernel
        ````
        It will generate a file which named boot.img and located at [source tree]/kernel/boot.img
      * Debian
        ````
        $ ./build.sh debian
        ````
        It will generate a file which named linaro-rootfs.img and located at [source tree]/debian/linaro-rootfs.img

&nbsp;  

### Android Build Instruction

#### Establish a build environment
Please refer to [Install Docker Engine](https://docs.docker.com/engine/install/) to install Docker engine.
#### Download the Android source
Please refer to [Installing Repo](https://source.android.com/setup/develop#installing-repo) to install the Repo Launcher and [Downloading the Source](https://source.android.com/setup/build/downloading) to understand how to download the Android source.  
##### Initiale a Repo client
Run repo init to get the latest version of Repo with its most recent bug fixes. You must specify a URL for the manifest, which specifies where the various repositories included in the Android source are placed within your working directory. For different projects, you must also specify the manifest branch or revision with option "-b REVISION".
````
repo init -u https://github.com/TinkerBoard-Android/manifest.git -b REVISION
````
Optionally, you can also specify the initial manifest file with the option "-m NAME.xml" for the specific release for that project.
````
repo init -u https://github.com/TinkerBoard-Android/manifest.git -b REVISION -m NAME.xml
````
  * **Android N:**  
    **( For Tinker Board / Tinker Board S / Tinker Board R2.0 / Tinker Board S R2.0)**
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb
    ````
    or
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.23.xml
    ````
    or
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.22.xml
    ````
    or
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.18.xml
    ````
    or
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.14.xml
    ````
    or
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b n-mr1-rk3288-tb -m 14.4.0.5.xml
    ````
  * **Android 10:**  
    **( For Tinker Board 2 / Tinker Board 2S )**
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android10-rk3399
    ````
    or
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android10-rk3399 -m tinker_board_2-android10-0.0.3.xml
    ````
    or
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android10-rk3399 -m tinker_board_2-android10-1.0.0.xml
    ````
  * **Android 11:**  
    **( For Tinker Board R2.0 / Tinker Board S R2.0 / Tinker Board 2 / Tinker Board 2S )**
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip
    ````
    or
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip -m tinker_board-android11-1.0.0.xml
    ````
    or
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip -m tinker_board_2-android11-2.0.1.xml
    ````
    or
    ````
    repo init -u https://github.com/TinkerBoard-Android/manifest.git -b android11-rockchip -m tinker_board_2-android11-2.0.3.xml
    ````
##### Download the Android source tree
To download the Android source tree to your working directory from the repositories as specified in the default manifest, run:
````
repo sync
````

#### Build Android
Go to to the directory where you have downloaded the Android source and execute the script as the following. This will take a while to install the necessary packages on the host, build the Docker image, and start the container:

    ./docker_builder/docker-builder-run.sh
Once it is done. You are in the shell of this newly started Docker container and you are ready to build Android.

  * **Android N:**  
    **( For Tinker Board / Tinker Board S / Tinker Board R2.0 / Tinker Board S R2.0 )**
    ````
    ./build.sh
    ````
    The image will be stored as the following in the directory where you have downloaded the source.

    ./IMAGE/Tinker_Board-AndroidN-eng-YYYYMMDD.HHMM/IMAGES/update.img

    Please download the [SpiImageTools](https://gitlab.com/rockchip-group/RKTools/-/blob/rk3399/mid/develop9.0/windows/SpiImageTools_v1.41.zip) for Windows.  
    Execute the file SpiImageTools.exe and click on the top-left button to load the file update.img. Then, click on the bottom-left button to generate the image which is able to be flashed to the board via UMS mode. The image is stored as data.in along with the file SpiImageTools.exe.  

  * **Android 10:**  
    **( For Tinker Board 2 / Tinker Board 2S )**
    ````
    source build/envsetup.sh
    lunch WW_Tinker_Board_2-userdebug
    ./build.sh -UKAu
    ````
    The image which is able to be flashed to the board via UMS mode will be stored as the following in the directory where you have downloaded the source.  

    ./rockdev/Image-WW_Tinker_Board_2/WW_Tinker_Board_2-raw.img

  * **Android 11:**  
    **( For Tinker Board R2.0 / Tinker Board S R2.0 / Tinker Board 2 / Tinker Board 2S )**
    ````
    source build/envsetup.sh
    lunch WW_Tinker_Board-userdebug
    ./build.sh -UCKAu
    ````
    The image which is able to be flashed to the board via UMS mode will be stored as the following in the directory where you have downloaded the source.

    ./rockdev/Image-WW_Tinker_Board/WW_Tinker_Board-raw.img

  * **Android 11:**  
    **( For Tinker Board 2 / Tinker Board 2S )**
    ````
    source build/envsetup.sh
    lunch WW_Tinker_Board_2-userdebug
    ./build.sh -UCKAu
    ````
    The image which is able to be flashed to the board via UMS mode will be stored as the following in the directory where you have downloaded the source.

    ./rockdev/Image-WW_Tinker_Board_2/WW_Tinker_Board_2-raw.img
