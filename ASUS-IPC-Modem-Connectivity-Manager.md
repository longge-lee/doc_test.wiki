# Version Table

* **OS version table for modem connectivity manager tools:**  

    |Model-OS | PE100A Yocto 2.5 (sumo) | PE100A Yocto 3.2 | PV100A Yocto 2.5 (sumo) | PV100A Yocto 3.2 |
    |:-:|:-:|:-:|:-:|:-:|
    |Quectel-CM   | ver < 1.0.11            | ver < 0.0.3 | ver < 0.0.21            | ver = 0.0.1 |
    |ModemManager | 1.0.11 <= ver <= 1.0.15 | --          | 0.0.21 <= ver <= 0.0.23 | --          |
    |ASUS-CM      | 1.0.15 < ver            | 0.0.3 < ver | 0.0.23 < ver            | 0.0.1 < ver |

    * You can check the file name of release image to get the verion number:
        * **PE100A_YOCTO_1.0.13**_202109150127_UTC_RELEASE: **PE100A Yocto 2.5 (sumo)**, ver = **1.0.13**
        * **PE100A_YOCTO-3.2_1.0.5**_202203180514_UTC_RELEASE: **PE100A Yocto 3.2**, ver = **1.0.5**
        * **PV100A**-2G_**YOCTO_1.0.3**_202203250606_UTC_RELEASE: **PV100A Yocto 2.5 (sumo)**, ver = **1.0.3**
    * You can also check the current release version number by `cat /etc/os-release` and make sure that the SOP or document is correct for your OS version:  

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


# Quectel-CM
* **LTE SOP for Quectel-CM**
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


# ModemManager
* **LTE SOP for ModemManager**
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
* **ASUS Connectivity Manager Command Line Interface User Manual**
* **Introduction**

    ASUS Connectivity manager is a tool on user space that helps user to establish data connection through modem manager and network manager easily. It also provide features for auto reconnect on cellular network and failover with all network interfaces to ensure that device is always online.

    **Supported functions:**
    * Auto generate cellular network settings based on SIM card info
    * Retrive register status, signal, cell location, SIM card info from modem
    * Power and flight mode control on modem
    * Failover through different network interfaces
    * Auto connect to cellular network when available

* **Usage**

    The basic ASUS Connectivity manager command pattarn is as followed:
    ```
        asus_cmcli [COMMAND] [PARAMS]
    ```
    Which **COMMAND** means different function and **PARAMS** are depanded on what command needs.
In addition to termainal, logs will also printed at /var/log/syslog while executing asus_cmcli.

1. **Get modem info**
    ```
        asus_cmcli get_modems
    ```
    **Description**  
    Get the information of modems. 
 
    **Return**  
    ```
        sh-5.0# asus_cmcli get_modems
        Index: 0
        Path: /org/freedesktop/ModemManager1/Modem/0
        Manufacturer: QUALCOMM INCORPORATED
        Name: QUECTEL Mobile Broadband Module
        Version: EC25JFAR06A05M4G
    ```

2. **Start network**
    ```
        asus_cmcli start
    ```
    **Description**  
    Start the cellular network connectivity. 
 
    **Return**  
    ```
        sh-5.0# asus_cmcli start
        no previous settings, create new by sim's mcc mnc
        modem detected
        check profile with mcc=466 and mnc=92
        use connection settings with apn=internet, user=, password=
        connecting...
    ```

3. **Stop network**
    ```
        xxx
    ```
    **Description**  
    xxx 
 
    **Return**  
    ```
        xxx
    ```

4. **Power on**
    ```
        xxx
    ```
    **Description**  
    xxx 
 
    **Return**  
    ```
        xxx
    ```

5. **Power off**
    ```
        xxx
    ```
    **Description**  
    xxx 
 
    **Return**  
    ```
        xxx
    ```

6. **Power cycle**
7. **Keep alive**
8. **Get status**
9. **Get attached status**
10. **Switch SIM**
11. **Unlock SIM**
12. **Flight mode**
13. **Set APN**
14. **Set user**
15. **Set password**
16. **Set IP Type**
17. **Get profile**
18. **Reset profile**
19. **Switch carrier**
20. **Check carrier**
21. **Get ICCID**
22. **Get IMSI**
23. **Get signal strength**
24. **Get advanced signal info**
25. **Get cell location info**
26. **Set failover**
27. **Get failover status**