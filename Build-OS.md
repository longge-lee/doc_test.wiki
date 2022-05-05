## Build OS, Kernel & Uboot instruction
### Debian Build Instruction

**For Tinker Board 2 and Tinker Board 2S**  
&nbsp;  
**Kernel 4.4**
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

**Kernel 4.19**  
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