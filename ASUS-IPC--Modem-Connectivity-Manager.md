# Version Table

* **OS version table for modem connectivity manager tools:**  

    |Tool \ Model-OS|  PE100A - Yocto 2.5 (sumo) | PE100A - Yocto 3.2 | PV100A - Yocto 2.5 (sumo)   | PV100A - Yocto 3.2  |
    |:-:|:-:|:-:|:-:|:-:|
    |Quectel-CM   | version < 1.0.11            | version < 0.0.3    | version < 0.0.21            | version = 0.0.1     | 
    |ModemManager | 1.0.11 <= version <= 1.0.15 | --                 | 0.0.21 <= version <= 0.0.23 | --                  |     
    |ASUS-CM      | 1.0.15 < version            | 0.0.3 < version    | 0.0.23 < version            | 0.0.1 < version     | 

    You can check the current release version number by `cat /etc/os-release` and make sure that the SOP or document is correct for your OS version.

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
    |-|-|-|
    |Yocto 2.5 (sumo) | version < 1.0.11 | version < 0.0.21 | 
    |Yocto 3.2        | version < 0.0.3  | version = 0.0.1  |

    We use **Quectel-CM** to establish cellular data connection, and also provide additional tool to setup connection settings. With **AUTO_CONNECT** enabled, your device will execute **Quectel-CM** with the settings located at `/etc/lte/lte.conf` after device boot up.

    **Default settings:**

    ```
    APN=internet
    PIN=0000
    AUTO_CONNECT=y
    ```

* **Setup APN:**
    ```
    lte.sh set-apn <apn>
    ```
* **Setup PIN lock:**
    ```
    lte.sh set-pin <pin>
    ```
* **Setup Auto-Connect:**
    ```
    lte.sh set-auto <y/n>
    ```
* **Reset settings to default:**
    ```
    lte.sh reset
    ```
* **Execute quectel-CM tool individually:**
    ```
    quectel-CM –s <apn> -p <pin>
    ```

# LTE SOP - ModemManager

* **Please be noticed that this guide is only for version listed below:**

    | OS version      | PE100A  | PV100A |
    |-|-|-|
    |Yocto 2.5 (sumo) | 1.0.11 <= version <= 1.0.15 | 0.0.21 <= version <= 0.0.23 | 
    |Yocto 3.2        | --                          | --                          |

    We use modem manager to establish cellular data connection, and also provide additional tool to setup and remain data connection. With **AUTO_CONNECT** enabled, your device will automatically establish data connection once it registered to the mobile network.

    For modem manager usage and details, please visit https://www.freedesktop.org/wiki/Software/ModemManager/

    **Default settings:**

    ```
    PIN=0000
    AUTO_CONNECT=y
    ```

* **Setup PIN lock:**
    ```
    lte.sh set-pin <pin>
    ```
* **Setup Auto-Connect:**
    ```
    lte.sh set-auto <y/n>
    ```
* **Reset settings to default:**
    ```
    lte.sh reset
    ```

# ASUS Connectivity Manager