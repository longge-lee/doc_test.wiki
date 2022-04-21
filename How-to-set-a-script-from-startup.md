## How to set a script from startup

**For Tinker Board 2 and Tinker Board 2S - Debian**

**Sample setting for starting up the applications when into Debian**  
This is a sample for the RTC clock, to set the applications will automatically run when into the Debian system.  

1. Create rtc_clock_init.sh or copy rtc_clock_init.sh file into `/usr/local/bin/` folder   
  ![image](https://user-images.githubusercontent.com/51226852/164404490-b7dfffa4-41a1-4b46-84bc-87802a56d17b.png)  
  Add above green parts in rtc_clock_init.sh file  

2. Setting the permission  
  ![image](https://user-images.githubusercontent.com/51226852/164405524-7475207c-b1f3-4a7f-aa74-f66078aaa4b4.png)

3. Create rtc-ds3231.service or copy rtc-ds3231.service into `/lib/systemd/system/` folder  
   ![image](https://user-images.githubusercontent.com/51226852/164405577-faff6072-68e2-46fa-9517-f92335f6f3bb.png)  
  Add above green parts in rtc_clock_init.sh file.  

4. Execute below command to enable RTC  
  ![image](https://user-images.githubusercontent.com/51226852/164406103-a85aaf7c-cce7-4711-833d-20ee2a134e17.png)  

5. Reboot the Debian system  
