# PV100A - Yocto 2.5 Kernel 4.14.98

## Flash image

* **ASUS PV100A - Yocto 2.5 BSP flash image SOP**

### 1. Getting an image

1. Get Yocto-2.5 pre-release image from ASUS contact window

2. Build an image from source code:  
    Please refer to "PV100A Yocto-2.5 BSP build SOP" for instructions  

* **Note:**
    * If you build from **build.sh**, then you can find bootloader, raw image, and flash boot in `Image-imx8mq-pv100a2g_DEBUG` folder.
    * If you build from manual command, you can find image and tool in below folder:

        - **Bootloader:**

            ````
            build_imx8mq-pv100a2g_DEBUG/tmp/deploy/images/imx8mq-pv100a2g/imx-boot-imx8mq-pv100a2g-2G.bin-flash_evk
            ````
        - **Raw Image:**

            ````
            build_imx8mq-pv100a2g/tmp/deploy/images/imx8mq-pv100a2g/fsl-image-qt5-validation-imx-imx8mq-pv100a2g.sdcard.bz2
            ````
        - **flash tool:**

            ````
            sources/meta-asus-local/tools/flash_tool/*
            ````  
        Please copy all of them to another folder and rename  

&nbsp;


### 2. Flash image to eMMC

* **Case 1. Device without an OS image (Open Box)**

    Although PV100A is shipped without any OS by default, it enters into fastboot mode when it’s booted up.  

    **Flash image:**
    1. Power the device with an adaptor.
    2. The device will stay in fastboot mode as shown below.

        ![image](https://user-images.githubusercontent.com/51226852/168949723-d7264773-9192-45dd-ac8a-89a8fb838c46.png)

    3. Connect the device and host computer (PC or NB) with USB Type-C® cable.
    4. Enter image folder and double click **flashall.cmd** (Windows) / **flashall.sh** (Linux) to start image flashing.

        ![image](https://user-images.githubusercontent.com/51226852/168949848-7be2f879-31e5-481b-bf6a-936ccbe4a933.png)

        If you use Ubuntu and **flashall.sh** to download image, your Ubuntu server may encounter this problem:
        ````
        error while loading shared libraries: libssl.so.10: cannot open shared object file: No such file or directory
        ````
        * Solution:  
            1. Edit the source list ` sudo nano /etc/apt/sources.list ` to add the following line:

                ````
                deb http://security.ubuntu.com/ubuntu xenial-security main
                ````
            2. Then ` sudo apt update ` and ` sudo apt install libssl1.0.0 `.

            Ref: https://itectec.com/ubuntu/ubuntu-ubuntu-20-04-libssl-so-1-0-0-cannot-open-shared-object-file-no-such-file-or-directory/


    5. The device will reboot to Yocto OS automatically once the process is completed.

        ![image](https://user-images.githubusercontent.com/51226852/168949965-700591ba-ecc3-46a4-8c89-68becf71274e.png)


&nbsp;


* **Case 2. Flash an image in fastboot mode**  

    Use “reboot-bootloader” command to make device enter fastboot mode so then the OS image can be flashed directly.  

    **Flash image:**
    1. Power the device with an adaptor, and wait for the device to boot into Debian OS.
    2. Open a terminal windows and enter `reboot-bootloader` command

        ![image](https://user-images.githubusercontent.com/51226852/169430173-6d1690e0-c457-4cd3-8674-b179e56ff94b.png)

    3. The device will stay in fastboot mode

        ![image](https://user-images.githubusercontent.com/51226852/169430188-a0de5a62-8b6b-4dd2-9ff6-2a55a7de4a47.png)

    4. Connect the device and host computer (PC or NB) with USB Type-C® cable.
    5. Enter image folder and double click **flashall.cmd** (Windows) / **flashall.sh** (Linux) to start image flashing.

        ![image](https://user-images.githubusercontent.com/51226852/169430234-17c17712-6600-41a7-b167-225bd1a7eaac.png)
        
        If you use Ubuntu and **flashall.sh** to download image, your Ubuntu server may encounter this problem:
        ````
        error while loading shared libraries: libssl.so.10: cannot open shared object file: No such file or directory
        ````
        * Solution:
            1. Edit the source list `sudo nano /etc/apt/sources.list` to add the following line:

                ````
                deb http://security.ubuntu.com/ubuntu xenial-security main
                ````
            2. Then `sudo apt update` and `sudo apt install libssl1.0.0`.  

            Ref: https://itectec.com/ubuntu/ubuntu-ubuntu-20-04-libssl-so-1-0-0-cannot-open-shared-object-file-no-such-file-or-directory


&nbsp;


* **Case 3. Flash an image in serial download mode (For unbricking)**  

    If device is in brick state or is with an empty eMMC, we can use “serial download mode” to flash an image.  

    **Flash image**
    1. Toggle boot_mode switch to “Serial downloader” + “eMMC boot ”

        | DIP | 1 | 2 | 3 | 4 |
        |:-:|:-:|:-:|:-:|:-:|
        |ON/OFF| OFF | ON | OFF | ON |  

        ![image](https://user-images.githubusercontent.com/51226852/173790159-0aa7a2e1-da65-44f0-a64f-bd9d6e58780c.png)


    2. Power the device with an adapter.
    3. Connect the device and host computer (PC or NB) with USB Type-C® cable
    4. Enter image folder and double click **flashall.cmd** (Windows) / **flashall.sh** (Linux) to start image flashing.

        ![image](https://user-images.githubusercontent.com/51226852/169433781-54ce9fc4-48ac-49ff-b1c8-1f8298f223f5.png)

        If you use Ubuntu and **flashall.sh** to download image, your Ubuntu server may encounter this problem:
        ````
        error while loading shared libraries: libssl.so.10: cannot open shared object file: No such file or directory
        ````
        * Solution:
            1. Edit the source list `sudo nano /etc/apt/sources.list` to add the following line:  

                ````
                deb http://security.ubuntu.com/ubuntu xenial-security main
                ````
            2. Then `sudo apt` update and `sudo apt install libssl1.0.0`.  

            Ref: https://itectec.com/ubuntu/ubuntu-ubuntu-20-04-libssl-so-1-0-0-cannot-open-shared-object-file-no-such-file-or-directory/


    5. Remove the power adapter and toggle boot mode switch to “Internal boot” + “eMMC boot”

        | DIP | 1 | 2 | 3 | 4 |
        |:-:|:-:|:-:|:-:|:-:|
        |ON/OFF| ON | OFF | OFF | ON | 

        ![image](https://user-images.githubusercontent.com/51226852/173791259-3c76b676-457b-4190-b71d-c2fc2ce313fd.png)


    6. The device will reboot to Debian OS automatically once the process is completed.

        ![image](https://user-images.githubusercontent.com/51226852/169434518-14c102ba-20c0-4dd0-bc55-a97cc08685ae.png)


&nbsp;


## Build image SOP

* **ASUS PV100A - Yocto 2.5 BSP build SOP**

1. **Create an Ubuntu machine environment**  

    Using one of the following versions is recommended: 16.04/18.04/20.04

2. **Download Yocto source code from github** (https://github.com/ASUS-IPC/manifest)

    ````
    $ git config --global user.name "Your Name"
    $ git config --global user.email "Your Email"
    ````
    This step may not be needed if the bin folder already exists
    ````
    $ mkdir ~/bin
    ````
    ````
    $ curl https://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
    $ chmod a+x ~/bin/repo
    $ export PATH=~/bin:$PATH
    $ mkdir ~/asus-yocto-sumo
    $ cd ~/asus-yocto-sumo
    ````
    ````
    $ repo init -u https://github.com/ASUS-IPC/manifest.git -m $manifest_name
    ````
    Ex. for _asus-pv100a-4.14.98-1.0.3.xml_
    ````
    $ repo init -u https://github.com/ASUS-IPC/manifest.git -m asus-pv100a-4.14.98-1.0.3.xml
    $ repo sync -j4
    ````

3. **Setup Docker**
    * **Uninstall old versions**

        ```
        $ sudo apt-get remove docker docker-engine docker.io containerd runc
        ```

    * **Install Docker Engine - Community** https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/

        ```
        $ sudo apt-get update
        $ sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
        $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
        $ sudo apt-key fingerprint 0EBFCD88
        $ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
        $ sudo apt-get update
        $ sudo apt-get install docker-ce docker-ce-cli containerd.io
        $ sudo docker run hello-world
        ```
    * **Manage Docker as a non-root user** https://docs.docker.com/install/linux/linux-postinstall/  
        If you don’t want to preface the docker command with sudo, create a Unix group called docker and add users to it.

        ```
        $ sudo groupadd docker
        $ sudo usermod -aG docker $USER
        $ sudo reboot
          
        $ docker run hello-world
        ```

4. **Docker build:**
    * Go to to the directory where the downloaded the code base is located in, and execute the script. This will take a while as it installs the necessary packages on the host and builds the Docker image.

        ```
        $ cd ~/asus-yocto-sumo
        $ ./docker_builder/docker-builder-run.sh
        ```
    * Once the step above is finished, you are in the shell of the newly started Docker container. You can issue the following command to build all the images for yocto. Below was sample command for ASUS PV100A, If you want to build image for other HW device, please change the MACHINE name (ex. imx8mq-pe100a for ASUS PE100A)

        ```
        $ DISTRO=fsl-imx-xwayland MACHINE=imx8mq-pv100a2g EULA=1 source fsl-setup-release.sh -b build_imx8mq-pv100a2g
        $ bitbake fsl-image-qt5-validation-imx
        ```

5. **After build successfully, you can find all image at below path**  
    
    Bootloader Image:
    
    ```
    $ build_imx8mq-pv100a2g /tmp/deploy/images/imx8mq-pv100a2g/imx-boot-imx8mq-pv100a2g-2G.bin-flash_evk
    ```
    Full Raw Image:

    ```
    $ build_imx8mq-pv100a2g/tmp/deploy/images/imx8mq-pv100a2g/fsl-image-qt5-validation-imx-imx8mq-pv100a2g.sdcard.bz2
    ```


&nbsp;


# LTE module function for PV100A
## LTE module wakeup function

* **For PV100A**
* **Wakeup by SMS and RING**
* To enable the wakeup function of your LTE module, click the weston-terminal icon in the upper left corner of your screen, and type the first command below when prompted:

    * **Enable wakeup function**
        ```
        mm_cli set-wakeup 1
        ```
    * **Disable wakeup function**
        ```
        mm_cli set-wakeup 0
        ```


&nbsp;


# G-sensor enable/disable
1. **G-Sensor disable**
    ```
    Open adb shell or Terminal
    $ /MCU_test_tool/gsensor_test disable
    PASS
    ````
2. **G-Sensor enable**
    ````
    Open adb shell or Terminal
    $ /MCU_test_tool/gsensor_test enable
    PASS
    ````
3. **G-Sensor read**
    ````
    Open adb shell or Terminal
    $ /MCU_test_tool/gsensor_test read
    (x1, y2, z3)
    (x2, y2, z2)
    ...
    ````


&nbsp;


# Thermal sensor detect
1. **SOC Thermal Sensor**
    * **Check CPU Zone:**
        ```
        Open adb shell or Terminal
        CPU thermal:
        # cat /sys/class/thermal/thermal_zone0/temp
        38157 (about 38.157 'C)
        ```
2. **MCU Thermal sensor**
    * **Main Board near USB connector:**
        ```
        Open adb shell or Terminal
        $ /MCU_test_tool/sensor_read 1
        --> tempture = 43.000 Degrees C, Completion code = 0x00
        ```
    * **Near LTE component:**
        ```
        Open adb shell or Terminal
        $ /MCU_test_tool/sensor_read 2
        --> tempture = 42.000 Degrees C, Completion code = 0x00
        ```
    * **Near WiFi component:**
        ```
        Open adb shell or Terminal
        $ /MCU_test_tool/sensor_read 3
        --> tempture = 39.000 Degrees C, Completion code = 0x00
        ```


&nbsp;


# Console debug thru USB Type C

* For PV100A

* How to use Android Debug Bridge (adb)

1. Prepare an USB Type-C to Type-A cable.

2. Connect your device with USB: Connect cable Type-C side to **PV100A** and Type-A side to PC.

3. You can verify that your device is connected by check Device Manager.

    ![image](https://user-images.githubusercontent.com/51226852/173759074-d9bc22cb-e857-45e7-aab8-c7b654240c04.png)

    **NOTE**: If you have ever installed the ASUS_Android_USB_drivers_for_Windows, the device will appear as ASUS Android device.

    ![image](https://user-images.githubusercontent.com/51226852/173759122-c567ee10-314c-425d-bb94-78b803f84783.png)

4. Executing adb devices from the android_sdk/platform-tools/ directory. If connected, you'll see the device name listed as a device. The platform-tools can download from android website.

    ![image](https://user-images.githubusercontent.com/51226852/173759185-85096ecc-8548-4748-b8f7-4c0907ecd54a.png)

* Ref: [Android Debug Bridge (adb) | Android Developers](https://developer.android.com/studio/command-line/adb)


&nbsp;


# ASUS IoT API for PV100A

* [ASUS API Programming Guide](https://dlcdnets.asus.com/pub/ASUS/mb/Embedded_IPC/PV100A/Asus_API_Programming_Guide_v1.02_20220223.pdf)

* [ASUS API (Library, Header files, Sample code)](https://dlcdnets.asus.com/pub/ASUS/mb/Embedded_IPC/PV100A/asusapi_1.0.0-1_aarch64-linux-gnu.tgz.zip)

* [ASUS Connectivity Manager Command Line Interface User Manual V1.0](https://dlcdnets.asus.com/pub/ASUS/mb/Embedded_IPC/PV100A/Asus_Connectivity_Manager_v1.0_20220208.pdf)


&nbsp;
