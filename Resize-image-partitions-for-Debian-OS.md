## Resize image/partitions for Debian OS

**Purpose:**

This section demonstrates how create a minimized image from an existing storage.
The image can be restored back to the storage (either eMMC or SD card) of the next board.  
Note: This instruction is for Tinker Board/Tinker Board S/Tinker Board R2.0/Tinker Board S R2.0/Tinker Board 2/Tinker Board 2S

**Environment:**

Board: Tinker Board S

OS: Tinker_Board-Debian-Stretch-V2.1.11-20200310.img

microSD card: With another Debian installed 

(It could be flashed an image thru Etcher or Win32DiskImager under Windows environment or dd under Linux.)

**Instruction:**

 1. Hardware setting: (this step is for Tinker Board S only)  
Insert microSD card to the Tinker Board S and setting the jumper as Maskrom Mode (It will disable eMMC booting priority and force boot from the microSD card)  
as shown below:

    ![Tinker_maskrom_mode](https://user-images.githubusercontent.com/89904531/154900689-e52d2583-cae5-400e-9286-42562eff6274.png)

 2. Power on the Tinker Board S and it would boot from microSD card

 3. Install gparted by the following command: (Ensure the Ethernet/WIFI is workable)  
    ````
    $ sudo apt-get install gparted
    ````
 4. There’re 3 methods to run Gparted app:  
  
    a. Execute it with following command on Terminal:  
    ````
    $ sudo gparted-pkexec
    ````
    b. Execute it from “Run” app and key-in “**Gparted- pkexec**” on the popped-up window:

     ![Tinker_gparted-pkexec](https://user-images.githubusercontent.com/89904531/154901692-ccde08a6-742d-4ec2-ae4d-aec91c4fcfc1.png)

    c. Execute it from Gparted icon as shown below:

    ![Tinker_gparted](https://user-images.githubusercontent.com/89904531/154902250-018064b3-3b2b-4665-aa34-f40fd053107e.png)

 5. It would pop-up a window to request the permission as below: (the password is **linaro**)

    ![Tinker_auth_linaro](https://user-images.githubusercontent.com/89904531/154902431-c90942a9-d27a-4155-a59a-3ed073ef441e.png)

 6. Following steps to resize eMMC thru GParted:  

    a. Select a partition from mmcblk0 to mmcblk1 (the live partition cannot be resized)

    ![Tinker_eMMCtogparted_a](https://user-images.githubusercontent.com/89904531/154902616-3a8cff0c-f56d-46e3-96a5-b4f906786a96.png)

    b. Click the green arrow 

    c. Pop-up a resize window-- You can set the size from either of the ovals.
    If you set the new size as the minimum size, it might not work as it needs some space to process resizing.

    d. After setting resize, it would be like below shown, then click “Resize/Move” to 
confirm the size -- After setting the size, click “Resize/Move”. (This step just confirms the size, resizing's not been executed yet.)

    ![Tinker_eMMCtogparted_c+d](https://user-images.githubusercontent.com/89904531/154903712-9d3b8f58-a5af-4381-943f-25092f263508.png)

    e. Click the green arrow again

    ![Tinker_eMMCtogparted_e](https://user-images.githubusercontent.com/89904531/154904756-35ebcc63-f345-40c4-bbfe-f782b7a20b14.png)

    f. A warning window will pop up; click “Apply” to execute resize

    g. Click “Close” to finish the procedure once resizing is done

    ![Tinker_eMMCtogparted_g](https://user-images.githubusercontent.com/89904531/154905075-812dc992-24b6-43db-8cd2-f92efe766d02.png)

    The result shows that the the eMMC capacity was resized from 14.61GB to 4.88GB

    ![Tinker_eMMCtogparted_h](https://user-images.githubusercontent.com/89904531/154905357-c80b407d-5d9a-4513-8155-3a2ecb98b62d.png)

 7. Run the following command before creating image:

    ````
    $ sudo systemctl enable resize-helper
    ````
    **[NOTE]: This step provides recovering whole capacity when restoring the created image back to the storage.**

 8. Now, this eMMC is ready to be created as an image by **dd**

 9. Then the created image could be restored back to the whole storage of the next board, without resizing the capacity again.



***



### For Tinker Board 2S

1. Requirement: 

    a. 1 x Tinker Board 2S

    b. 1 x Micro SD card with at least 8GB capacity

2. Setting Up:

    a. Flash Tinker OS on the Micro SD card (Tinker Board 2 Debian 10 V2.0.4).

    b. Insert the Micro SD card into Tinker Board 2

    c. Power on Tinker Board 2

3. Procedures:

    a. Install gparted package

    `$ sudo apt-get install gparted`

    b. Launch Gparted app
    
    ![image](https://user-images.githubusercontent.com/5523365/155053845-9c0bcbc4-c1c4-4d5f-a4c8-6ca0adeee724.png)

    c. It would pop-up a dialog to request the authentication below, then enter the password “linaro”.

    ![image](https://user-images.githubusercontent.com/5523365/155054319-65f7b04e-f36b-40fd-a0af-09970fa428f7.png)

    d. Following steps to resize rootfs through GParted

    Select partition to /dev/mmcblk1

    ![image](https://user-images.githubusercontent.com/5523365/155054863-a8e0c844-7deb-42e5-b409-394dae1ed7df.png)

    Click Right-key on /dev/mmcblk1p9, then click “unmount”

    ![image](https://user-images.githubusercontent.com/5523365/155056627-c1039256-3a19-4a88-8d13-baebe417ec6c.png)

    Click Resize button
    
    ![image](https://user-images.githubusercontent.com/5523365/155056684-7dab6a00-ddf4-4614-8e07-e4c2baf118fc.png)

    You can set the new size for this partition, ex: resize rootfs size to 10GB

    ![image](https://user-images.githubusercontent.com/5523365/155056753-c7bbc390-071f-41ee-9269-c1684513d0ec.png)

    After setting the size, click “Resize/Move” button.

    Click “Apply” button.
    
    ![image](https://user-images.githubusercontent.com/5523365/155057246-9b70cb10-5efb-4892-8418-57c1439a0fda.png)

    Pop-up a warning, and click “Apply” to execute resize.

    ![image](https://user-images.githubusercontent.com/5523365/155057357-02553b0d-c10d-41f2-b2f6-20abca112cae.png)

    Finally, the rootfs capacity was resized from 14.37GB to 10GB

    e. Power off Tinker Board 2S, then remove the Micro SD card.
