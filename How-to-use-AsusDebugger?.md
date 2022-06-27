## How to use ASUS Debugger? 

Support matrix: 

| - | Android N | Android 10 | Android 11 |
| --- | --- | --- | --- |
| ASUS Debugger v.3.03 | ✓ | - | - |
| ASUS Debugger v.3.10 | - | ✓ | - |
| ASUS Debugger v.3.11 | - | - | ✓ |

### Android N
* **ASUS Debugger v3.03**
* **For Tinker Board / Tinker Board S / Tinker Board R2.0 / Tinker Board S R2.0**  
* **This instruction describes behaviors with the version AsusDebugger v3.03**  

1. **Start AsusDebugger:**

    Please get into it from **"Settings"** Application  
    1. In Launcher, You can find Settings icon. Go to Settings and click **"About tablet"**.

        <img width="960" alt="AsusDebugger_v3 03_0" src="https://user-images.githubusercontent.com/51226852/167125163-54ae7209-d3ab-444d-88e9-908cbfff1d2f.png">

    2. Continuously click 7 times the preference of **“Kernel version”** and will get into AsusDebugger. When clicking, the Toast will be shown up the remaining times.

        <img width="960" alt="AsusDebugger_v3 03_1" src="https://user-images.githubusercontent.com/89904531/155081640-e6943c18-8df9-4d4a-bc74-4272c844eaf5.png">

        **NOTE:** There is a quick way. Please see **Section 6**.

2. **Set the configuration of logs:**
    1. The path of capturing logs is shown at **"Log file location"**, it is default set to **"/sdcard/Logs"**
    2. **"Logcat/kernel/tcpdump rotate number"** is used to decide the number of log rotation. It affects logcat, kernel, and tcpdump. 
    3. **"Logcat/kernel file size"** is used to decide the size of log files. It affects logcat, and kernel.

        ![AsusDebugger_v3 03_2](https://user-images.githubusercontent.com/89904531/155081912-671ac993-546c-4639-bfa6-e1c3a0f49b2a.png)

3. **Start to catch logs:**
    1. In Debugger, the logcat logs and kernel logs have been separated, if you need **"Enable capture logcat"** and **"Enable capture kernel"**, make sure those toggles are checked.

        ![AsusDebugger_v3 03_3](https://user-images.githubusercontent.com/89904531/155082208-c4be7420-5c73-43ab-a2d6-ec90ca74997a.png)

    2. To enable tcpdump log for debugging internet related issue, make sure **"Enable tcpdump"** toggle is checked.

        ![AsusDebugger_v3 03_4](https://user-images.githubusercontent.com/89904531/155082334-7f3643ea-30e3-403c-b681-8181cc1fa894.png)

4. **Collecting Logs:**
    1. When a bug is found, please press **"COLLECT LOGS"** button in AsusDebugger. You can describe your findings with short log or simply leave it blank.

        ![AsusDebugger_v3 03_5](https://user-images.githubusercontent.com/89904531/155082584-57353fd4-0137-41d7-8aa2-6f02c96cf889.png)

    2. AsusDebugger runs dumpstate automatically when you request collecting logs and it will take some time (2~3 minutes) to generate current system state and information.

        ![AsusDebugger_v3 03_6](https://user-images.githubusercontent.com/89904531/155082730-8275623c-d9b9-4db2-8c0e-c78406ff1add.png)

        Moreover, AsusDebugger collect logs you captured. Once collecting procedure is done, a dialog will be prompted to inform you of the path of the collected logs as follow.

        ![AsusDebugger_v3 03_7](https://user-images.githubusercontent.com/89904531/155082766-11b5a9fb-fde9-4479-b3c4-6eb07d42777c.png)

5. **Output Debugger files:**
    1. After connecting device to computer, drag the status bar and press **"USB drive"**. 

        <img width="807" alt="AsusDebugger_v3 03_8" src="https://user-images.githubusercontent.com/89904531/155083025-22f7a918-346f-4784-9ac7-ed4e82ddd3aa.png">

    2. Log files in **/sdcard/logs** are logs for current capture session.
    3. All collected logs go to **/sdcard/Logs_collected/** directory
    4. Copy collected log to USB drive

6. **Quickly enter AsusDebugger:**

    In **Section 3 - "Start to catch logs"**, if any log toggles are enabled, you can see a notification shown the Logging mode is Debugger. You can quickly get into AsusDebugger activity by clicking.

    ![AsusDebugger_v3 03_9](https://user-images.githubusercontent.com/89904531/155083251-16ddc2e1-14cd-4354-b748-99d4c4091d29.png)

7. **Other function:**

    1. **Detect reboot**

        If you want to detect whether the device is rebooted, make sure **"Detect reboot"** toggle is checked.
    
        ![AsusDebugger_v3 03_10](https://user-images.githubusercontent.com/89904531/155083419-813e03a7-0820-4c5c-871b-befac2edb583.png)

        If detect the device is rebooted, there is a full-screen floating window shown and display timestamp. Remove window by clicking it.

        ![AsusDebugger_v3 03_11](https://user-images.githubusercontent.com/89904531/155083490-2236e0eb-259b-4b35-8d82-fdf6c69d04ad.png)

    2. **Display usage**

        If you want to know the device’s usage, includes the information of CPU, GPU, Memory, and Battery, make sure **"Display CPU/GPU/MEM usage and battery level"** toggle is checked. A floating window displays information at right-bottom corner.

        ![AsusDebugger_v3 03_12](https://user-images.githubusercontent.com/89904531/155084082-ee6d6822-8a50-4e6f-9bc0-f3e94d9a42b3.png)
   
        **NOTE:** GPU usage cannot be shown on Tinker Board.

    3. **Ping test**

        If you want to test the network connection, can use **"Run PING test command"** to run ping test

        ![AsusDebugger_v3 03_13](https://user-images.githubusercontent.com/89904531/155084645-29bc4a47-057e-45d7-a737-d7c4431b8d04.png)






### Android 10 - ASUS Debugger v3.10
* **For Tinker Board 2 / Tinker Board 2S** 
* **This instruction describes behaviors with the version AsusDebugger v3.10**

1. **Start AsusDebugger:**

    You **CAN’T** find AsusDebugger icon in Launcher. Please get into it from "**Settings**" Application
    1. In Launcher, you can find the Settings icon. Click it to start Settings.
    2. Click **"About tablet"** at the bottom of the preference list.

        ![AsusDebugger_1_1](https://user-images.githubusercontent.com/51226852/167129333-43183416-d02d-4d1b-9627-69ebe6b3c1bf.png)

    3. Click the **“Android Version”** preference.

        ![AsusDebugger_1_2](https://user-images.githubusercontent.com/51226852/167129360-7f974e73-61fd-422f-8741-8dc08b70acb4.png)

    4. Continuously click the preference of **“Build number”** 10 times and will start open the AsusDebugger.

        <img width="574" alt="AsusDebugger_1_3" src="https://user-images.githubusercontent.com/51226852/167129504-b0bf6015-31df-40f5-a2e1-d5fe3cfd7146.png">
     
        **NOTE:** There is a quick way. Please see **Section 6**.

2. **Set the configuration of logs:**
    1. The path of capturing logs is shown at **"Log file location"**, it is default set to **"/sdcard/Logs"**.
    2. **"Logcat/kernel/tcpdump rotate number"** is used to decide the number of log rotation. It affects logcat, kernel, and tcpdump.
    3. **"Logcat/kernel file size"** is used to decide the size of log files. It affects logcat, and kernel.

        ![AsusDebugger_2](https://user-images.githubusercontent.com/89904531/154931142-34829d9b-7131-4ce5-977d-52410978695d.png)

3. **Start to catch logs:**
    1. In Debugger, the logcat logs and kernel logs have been separated, if you need "**Enable capture logcat**" and "**Enable capture kernel**", make sure those toggles are checked. 
    2. To enable tcpdump log for debugging internet related issue, make sure "**Enable tcpdump**" toggle is checked.

        ![AsusDebugger_3](https://user-images.githubusercontent.com/89904531/154935572-dcd6e5b7-3929-488b-8596-057cef13313c.png)

4. **Collecting Logs:**
    1. When a bug is found, please press **"COLLECT LOGS"** button in AsusDebugger. You can describe your findings with short log or simply leave it blank.

        ![AsusDebugger_4-1](https://user-images.githubusercontent.com/89904531/154931539-bfff8a3e-9698-43cd-a676-820bf2aab29f.png)

    2. AsusDebugger runs dumpstate automatically when you request collecting logs and it will take some time (2~3 minutes) to generate current system state and information. 

        ![AsusDebugger_4-2](https://user-images.githubusercontent.com/89904531/154931669-31d4ec9c-4872-46fc-8c96-9544aa7c21c6.png)

        Moreover, AsusDebugger collect logs you captured. Once collecting procedure is done, a dialog will be prompted to inform you of the path of the collected logs as follow.

        ![AsusDebugger_4-3](https://user-images.githubusercontent.com/89904531/154931755-0cb7b045-3fc0-46bc-bf60-6ed2d3cf97f8.png)

5. **Output Debugger files:**
    1. After connecting device to computer, drag the status bar and press **"USB connected"**. Then select **"File Transfer"**. 

        ![AsusDebugger_5_1](https://user-images.githubusercontent.com/51226852/167595142-acef1d94-2b2c-4915-9b57-629acc95d6d7.png)
        ![AsusDebugger_5_2](https://user-images.githubusercontent.com/51226852/167595190-393f7214-c28b-44db-95e7-238c61e5530c.png)

    2. Log files in **/sdcard/logs** are logs for current capture session.
    3. All collected logs go to **/sdcard/Logs_collected/** directory

6. **Quickly enter AsusDebugger:**  
    In **Section 3 - "Start to catch logs"**, if any log toggles are enabled, you can see a notification shown the Logging mode is Debugger. You can quickly get into AsusDebugger activity by clicking. 

    ![AsusDebugger_6](https://user-images.githubusercontent.com/89904531/154932645-b0fe7346-64ac-4e04-ab48-4ba3a573343d.png)

7. **Other function:**

    1. **Detect reboot:**

        If you want to detect whether the device is rebooted, make sure **"Detect reboot"** toggle is checked.

        ![AsusDebugger_7-1](https://user-images.githubusercontent.com/89904531/154932845-c50bd246-e170-40e3-abfe-f564ad025e7a.png)

        If detect the device is rebooted, there is a full-screen floating window shown and display timestamp. Remove window by clicking it.

         ![AsusDebugger_7-2](https://user-images.githubusercontent.com/51226852/167600424-58c30578-25ce-4843-9e1d-2ef97bb224ba.png)

    2. **Display usage:**

        If you want to know the device’s usage, includes the information of CPU, GPU, Memory, and Battery, make sure **"Display CPU/GPU/MEM usage and battery level"** toggle is checked. A floating window displays information at right-bottom corner. 

        ![AsusDebugger_7-3](https://user-images.githubusercontent.com/89904531/154933295-58300366-5de4-4a38-8cc6-f8a6b1a0d243.png)

    3. **Ping test:**

        If you want to test the network connection, can use **"Run PING test command"** to run ping test

        ![AsusDebugger_7-4](https://user-images.githubusercontent.com/89904531/154933618-24980ffb-17f1-4b55-9c0f-12648e62b81d.png)
        ![AsusDebugger_7-5](https://user-images.githubusercontent.com/89904531/154933632-2af4eedf-7fab-4b32-b73f-70aa8c8abbde.png)





### Android 11 - ASUS Debugger v3.11
* **For Tinker Board R2.0 / Tinker Board S R2.0 / Tinker Board 2 / Tinker Board 2S**  
* **This instruction describes behaviors with the version AsusDebugger v3.11**

1. **Start AsusDebugger:**  

    You **CAN’T** find AsusDebugger icon in Launcher. Please get into it from **"Settings"** Application
    1. In Launcher, you can find the Settings icon. Click it to start Settings.
    2. Click **"About tablet"** at the bottom of the preference list.

        <img width="539" alt="AsusDebugger_v3 11_1" src="https://user-images.githubusercontent.com/89904531/155090354-e3191c90-ac41-40b7-a4da-36bca63256fb.png">

    3. Click **“Android Version”** preference.

        <img width="556" alt="AsusDebugger_v3 11_2" src="https://user-images.githubusercontent.com/89904531/155090406-1281b48c-cfba-4715-a9ba-5a8fd7def640.png">

    4. Continuously click **“Kernel version“** preference 10 times and the AsusDebugger will start.

        <img width="494" alt="AsusDebugger_v3 11_3" src="https://user-images.githubusercontent.com/89904531/155090452-13188dd6-4769-4b32-bca4-46704932f809.png">

        **NOTE:** There is a quick way. Please see **Section 6.**

2. **Set the configuration of logs:**

    1. The path of capturing logs is shown at **"Log file location"**, it is default set to **"/sdcard/Logs"**.
    2. **"Logcat/kernel/tcpdump rotate number"** is used to decide the number of log rotation. It affects logcat, kernel, and tcpdump. 
    3. **"Logcat/kernel file size"** is used to decide the size of log files. It affects logcat, and kernel. 

        ![AsusDebugger_v3 11_4](https://user-images.githubusercontent.com/89904531/155090476-34a2db68-d77b-45a9-8a26-93cf437554bf.png)

3. **Start to catch logs:**

    1. In Debugger, the logcat logs and kernel logs have been separated, if you need **"Enable capture logcat"** and **"Enable capture kernel"**, make sure those toggles are checked.

        ![AsusDebugger_v3 11_5](https://user-images.githubusercontent.com/89904531/155090500-30e254a5-94ec-40a1-80c3-970054fa79e6.png)

    2. To enable tcpdump log for debugging internet related issue, make sure **"Enable tcpdump"** toggle is checked.

        ![AsusDebugger_v3 11_6](https://user-images.githubusercontent.com/89904531/155090523-a69cd5bc-5993-423f-a651-a1bc2eeca504.png)


4. **Collecting Logs:**

    1. When a bug is found, please press **"COLLECT LOGS"** button in AsusDebugger. You can describe your findings with short log or simply leave it blank.

        ![AsusDebugger_v3 11_7](https://user-images.githubusercontent.com/89904531/155090549-3c6d4f3e-9645-4a6f-8449-9b66bd984913.png)

    2. AsusDebugger runs dumpstate automatically when you request collecting logs and it will take some time (1~2 minutes) to generate current system state and information.

        ![AsusDebugger_v3 11_8](https://user-images.githubusercontent.com/89904531/155090582-682c4a27-fe8e-4b25-a292-2aeb08dd580f.png)

        Moreover, AsusDebugger collect logs you captured. Once collecting procedure is done, a dialog will be prompted to inform you of the path of the collected logs as follows.

        ![AsusDebugger_v3 11_9](https://user-images.githubusercontent.com/89904531/155090609-578afe18-7f9b-4b29-bb63-aab5e850e998.png)


5. **Output Debugger files:**

    1. After connecting device to computer, drag the status bar and press **"USB connected"**. Then select **"File transfers"**.

        ![AsusDebugger_v3 11_10](https://user-images.githubusercontent.com/89904531/155090663-784bc1b8-7a9b-42ec-871c-b7d4cb896d70.png)

        ![AsusDebugger_v3 11_11](https://user-images.githubusercontent.com/89904531/155090680-67738bf3-f82e-41f0-8329-23e886059ca5.png)


    2. Log files in **/sdcard/logs** are logs for current capture session.
    3. All collected logs go to **/sdcard/Logs_collected/** directory

6. **Quickly enter AsusDebugger:**

    In **Section 3 - "Start to catch logs"**, if any log toggles are enabled, you can see a notification shown the Logging mode is Debugger. You can quickly get into AsusDebugger activity by clicking.

    ![AsusDebugger_v3 11_12](https://user-images.githubusercontent.com/89904531/155090716-71ce3672-22e7-4ba0-b269-599e7ad7ade7.png)

7. **Other function:**

    1. **Detect reboot:**

        If you want to detect whether the device is rebooted, make sure **"Detect reboot"** toggle is checked.

        ![AsusDebugger_v3 11_13](https://user-images.githubusercontent.com/89904531/155090747-a4acd157-f199-40e4-827c-18312f7889cb.png)

        If detect the device is rebooted, there is a full-screen floating window shown and display timestamp. Remove window by clicking it.
 
        ![AsusDebugger_v3 11_14](https://user-images.githubusercontent.com/89904531/155090786-acbee000-a337-4af0-a35c-67407ef67715.png)


    2. **Display usage:**

        If you want to know the device’s usage, includes the information of CPU, Memory, and Battery, make sure **"Display CPU/GPU/MEM usage and battery level"** toggle is checked. A floating window displays information at right-bottom corner. 

        ![AsusDebugger_v3 11_15](https://user-images.githubusercontent.com/89904531/155090818-92699db3-d29a-4c6d-9caf-0060327ccf79.png)


    3. **Ping test:**

        If you want to test the network connection, can use **"Run PING test command"** to run ping test.

        ![AsusDebugger_v3 11_16](https://user-images.githubusercontent.com/89904531/155090832-6810c9f9-2032-443f-9dc4-f8b1c3891efb.png)



***
