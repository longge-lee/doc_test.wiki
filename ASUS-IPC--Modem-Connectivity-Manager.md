# Version Table

* **OS version table for modem connectivity manager tools:**  

    | OS version  | PE100A-2.5 (sumo)          | PE100A-3.2      | PV100A-2.5 (sumo)          | PV100A-3.2 |
    |:-:|:-:|:-:|:-:|:-:|
    |Quectel-CM   | ver_no < 1.0.11            | ver_no < 0.0.3  | ver_no < 0.0.21            | ver_no = 0.0.1 | 
    |ModemManager | 1.0.11 <= ver_no <= 1.0.15 | X               | 0.0.21 <= ver_no <= 0.0.23 | X              | 
    |ASUS_CM      | 1.0.15 < ver_no            | 0.0.3 < ver_no  | 0.0.23 < ver_no            | 0.0.1 < ver_no | 

    You can check the current release version number by `cat /etc/os-release` and make sure that the SOP or document is correct to your OS version.

    ````
    sh-4.4# cat /etc/os-release
    ID="asus-imx-xwayland"
    NAME="NXP i.MX Release Distro"
    VERSION="4.14-sumo (sumo)"
    VERSION_ID="4.14-sumo"
    PRETTY_NAME="NXP i.MX Release Distro 4.14-sumo (sumo)"
    BUILD_ID="20210914081706"
    BUILD_VERSION="1.0.13_202109140813_UTC_DEBUG"
    ````


# LTE SOP - Quectel-CM
* **Please be noticed that this guide is only for version listed below:**

    | OS version      | PE100A  | PV100A |
    |:-:|:-:|:-:|
    |Yocto-2.5 (sumo) | ver_no < 1.0.11 | ver_no < 0.0.21 | 
    |Yocto-3.2        | ver_no < 0.0.3  | ver_no = 0.0.1  |

    We use **Quectel-CM** to establish cellular data connection, and also provide additional tool to setup connection settings. With **AUTO_CONNECT** enabled, your device will execute **Quectel-CM** with the settings located at `/etc/lte/lte.conf` after device boot up.

    Default settings:

    ```
    APN=internet
    PIN=0000
    AUTO_CONNECT=y
    ```

* Setup APN:
    ```
    lte.sh set-apn <apn>
    ```
* Setup PIN lock:
    ```
    lte.sh set-pin <pin>
    ```
* Setup Auto-Connect:
    ```
    lte.sh set-auto <y/n>
    ```
* Reset settings to default:
    ```
    lte.sh reset
    ```
* Execute quectel-CM tool individually:
    ```
    quectel-CM –s <apn> -p <pin>
    ```

# LTE SOP - ModemManager

# ASUS Connectivity Manager

* **ASUS PE100A Yocto-2.5**


* **ASUS PE100A Yocto-3.4**