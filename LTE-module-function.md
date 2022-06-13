# LTE module hot-plug function
* **For PE100A**
* To enable the hot-plug function of your LTE module, click the weston-terminal icon in the upper left corner of your screen, and type the first command below when prompted:

    ```
    mm_cli sim-detect 1 (enable hot-plug function)
    mm_cli sim-detect 0 (disable hot-plug function)
    mm_cli sim-detect (display current setting)
    ```
# LTE module wakeup function
* **For PV100A**
* To... 
   ```
   mm_cli set-wakeup 1
   mm_cli set-wakeup 0
   ```