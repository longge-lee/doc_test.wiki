# **Tinker Config Application**

## **Introduction**

Tinker Config is an Android-based application that offers flexibility
and an easy way to configure I/O interfaces on 40pin header, DSI/CSI
connectors as well as Linux kernel Devicetree overlays while using
Tinker Board 2S.

![1](https://user-images.githubusercontent.com/51226852/159633579-886fcfa4-9a02-47a4-bbcb-6f727fcd23fa.png)

## **Prerequisites**

Tinker Board 2S with Android OS v.2.0.6 (or later) installed. For image
installation, please visit Tinker Board's [wiki
page](https://github.com/TinkerBoard/TinkerBoard/wiki/User-Guide#flash-image)
on Github.

Optional: hardware accessories such as LED modules, monitors ... etc.

Tinker Config is built-in and can be found in the app list.

![2](https://user-images.githubusercontent.com/51226852/159661220-dda03c39-22ac-48f6-9547-56386e2c91a6.png)

## **Features**

-   ***Interfaces:** allows users to configure functions for 40 pin GPIO
    header. The complete GPIO config table can be found on [Github
    wiki](https://github.com/TinkerBoard/TinkerBoard/wiki/User-Guide#gpio-config-table-for-tinker-board-2-series).
    Below are the supported functions:*

> UART Settings: UART0, UART4
>
> I2C Settings: I2C6, I2C7
>
> I2S Settings: I2S0
>
> SPI Settings: SPI1, SPI5
>
> PWM Settings: PWM0, PWM1, PWM3A

![3](https://user-images.githubusercontent.com/51226852/159636738-1c8c4ca7-14a3-4e0f-b6f6-e9e16b40fdb5.png)

> *Note: Changes will not take effect immediately, please reboot the
> board each time after changes are made.*

-   ***Linux Kernel Devicetree Overlays:** The display controller of
    Tinker Board 2S is called VOP (Visual Output Processor) and it's
    used to transfer image data from video memory to different types of
    interface.*

*There are two VOPs in Tinker Board 2S:* VOPB supports up to 4K
resolution, and VOPL supports up to 2560x1440 resolution.

*The default setting for HDMI is VOPB, and it can be configured to VOPL
by checking "HDMI_VOPL" in Tinker Config; the default setting for DP is
VOPL, and it can be configured to VOPB by checking "DP_VOPB" in Tinker
Config. For other DSI such as MIPI or DAC, simply tick the box (one at a
time) to change configuration.*

> Device tree blob (DTB) supported include: DP_VOPB, HDMI_VOPL,
> console-uart-overlay, hifiberry-dacplus-overlay, mipi2edp_G156HAB02,
> mipi2lvds_G133HAN01, mipi2lvds_G156BGE-L01, mipi2lvds_G185XW01,
> mipi2lvds_G240HVT01, mipi2lvds_LM215WFF3-SLN1
>

![4](https://user-images.githubusercontent.com/51226852/159636899-fae02698-bf77-4c91-87cb-1e3ec644683c.png)

>
> *Note: Changes will not take effect immediately, please reboot the
> board each time after changes are made.*

-   ***Application Whitelisting:** allows users to prevent running
    applications being terminated when out of memory (OOM) occurred.
    Applications ticked in the Whitelist will be allowed running when
    OOM.*

![5](https://user-images.githubusercontent.com/51226852/159637299-87234860-9442-4963-aa5b-abedfe3edda3.png)

> *Note: Changes will not take effect immediately, please reboot the
> board each time after changes are made.*

-   ***Power Management:** users can scale the CPU and GPU frequency in
    order to either save power or enhance improvement. Below are the
    supported options of power policies:*

CPU:

Governor: interactive, performance, powersave

Little Core Min Frequency: 408000, 600000, 816000, 1008000, 1200000,
1416000, 1512000

Little Core Max Frequency: 408000, 600000, 816000, 1008000, 1200000,
1416000, 1512000

Big Core Min Frequency: 408000, 600000, 816000, 1008000, 1200000,
1416000, 1512000

Big Core Max Frequency: 408000, 600000, 816000, 1008000, 1200000,
1416000, 1512000

GPU:

Governor: simple_ondemand, performance, powersave

![6](https://user-images.githubusercontent.com/51226852/159637718-b2077846-f61f-4d1e-9547-5494476fddb2.png)
![7](https://user-images.githubusercontent.com/51226852/159637728-4b89c071-fa88-48f7-bf1f-c80ba6f91498.png)

> *Note: Changes will not take effect immediately, please reboot the
> board each time after changes are made.*

-   ***Boot Logo: This feature allows user to change the image shown
    when the board is booting.***

*Select an image (size limit: 233k pixels / 700KB), click "Change
image", and click "Apply".*

![8](https://user-images.githubusercontent.com/51226852/159638114-2e8d8b1a-80f6-438b-8d67-54ec7344987c.png)
![9](https://user-images.githubusercontent.com/51226852/159638133-8069fc58-e80b-495c-924c-a3b6671df4e9.png)

*Reboot to make the change take effect.*

![10](https://user-images.githubusercontent.com/51226852/159637967-6b4ec2d6-db7e-404a-8ffe-9e6dc4a39fd3.png)

*The boot image change stays even when the board is reset to factory
settings. Please wipe and re-flash the OS image to change boot logo back
to default settings.*


[tinker_board_read_sn.zip](https://github.com/longge-lee/doc_test/files/8450551/tinker_board_read_sn.zip)

