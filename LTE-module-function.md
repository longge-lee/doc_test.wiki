# SIM hot-plug function

* **For PE100A**  

* To enable the hot-plug function of your LTE module, click the weston-terminal icon in the upper left corner of your screen, and type the first command below when prompted:
    * **Enable hot-plug function**
        ```
        mm_cli sim-detect 1
        ```
    * **Disable hot-plug function**
        ```
        mm_cli sim-detect 0
        ```
    * **Display current setting**
        ```    
        mm_cli sim-detect 
        ```
# LTE module wakeup function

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