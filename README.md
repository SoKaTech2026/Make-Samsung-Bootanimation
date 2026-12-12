[简体中文](README_zh-CN.md)|[English](README.md)|[日本語](README_jp.md)
# How to make Samsung boot animation
A tutorial to make Samsung boot animation (TouchWiz &amp; OneUI)  
Video tutorial: [Watch here (Chinese only)](https://www.bilibili.com/video/BV1bkwkewE9k/)
## Some information about Samsung boot animation files
Samsung boot animation files are different from other Android OSes. They consists of **bootsamsung.qmg**, **bootsamsungloop.qmg** and **shutdown.qmg** stored in **/system/media**.  
They are **NOT** Zip Archive.  
**bootsamsung.qmg** is loaded after bootloader.  
**bootsamsungloop.qmg** is loaded after bootsamsung.qmg before enter system.  
**shutdown.qmg** is loaded when shuting down.  
Samsung boot animation is **13 FPS** and up to **255 images**.
## Preparations
Less than 255 pictures whose horizontal and vertical resolution is lower than your phone screen's.
## Install Samsung Theme Designer
Install Samsung Theme Designer from [above](Samsung_Theme_Designer_2.0.4.exe).  
## Make boot animation in Samsung Theme Designer
Open Samsung Theme Designer after installation, and you will see below:  
<img width="2276" height="1466" alt="1" src="https://github.com/user-attachments/assets/4431f473-7db0-484c-ac26-90a93be6d8d1" />  
Select **Feature(NonTouch) Phone**.  
<img width="1172" height="944" alt="2" src="https://github.com/user-attachments/assets/31ef20e3-316e-42db-afdf-d2540c40d392" />  
Select **GT-B2710(Makalu)** and **Default** showcase. Its name can only include alphabet, number and underline(_) and can't start with number. Then click Ok.  
<img width="2276" height="1466" alt="3" src="https://github.com/user-attachments/assets/9c9a5522-98bf-455c-b92c-f60127af8920" />  
Then click lockscreen wallpaper and you will see some menus in the right.  
<img width="2276" height="1466" alt="4" src="https://github.com/user-attachments/assets/438eaf8f-bd7c-4706-ba2e-fcfa2a5ce882" />  
Change **Background Type** into **animated**, and modify the number of **Frame**.  
<img width="2276" height="1466" alt="5" src="https://github.com/user-attachments/assets/b2ad2cea-4d66-4a6b-bcdd-53d671fb3f0f" />  
Import pictures from Explorer.  
> [!TIP]
> You can select all pictures and drag first picture into the first frame, and then all selected pictures will be imported in order.

After imported, click **Export Theme**.  
<img width="946" height="552" alt="6" src="https://github.com/user-attachments/assets/2d7f7e8f-43fa-422c-9cee-f3d79168a675" />  
Click **Export**.  
<img width="958" height="350" alt="7" src="https://github.com/user-attachments/assets/31641323-b9ab-4a1b-ac3b-9db3a0e3377f" />  
Tick and click **Confirm**.  
<img width="946" height="1102" alt="8" src="https://github.com/user-attachments/assets/b8745cd8-a8d3-40da-9f81-f88eaeea533c" />  
Click **OK** and open export folder.  
<img width="2145" height="1436" alt="9" src="https://github.com/user-attachments/assets/48edee93-b942-47b8-8cea-1b3676a56010" />  
Open .smt file with ZIP file viewer such as 7-zip.  
<img width="1855" height="1056" alt="10" src="https://github.com/user-attachments/assets/ec1ec5f4-9acd-48d2-825b-88c5571550b4" />  
Unzip **IdleBgAnimObj.qmg** and rename it as **bootsamsung.qmg**.  
Then use same method to make **bootsamsungloop.qmg** and **shutdown.qmg**, and change original files in your Samsung phone with root permission.
