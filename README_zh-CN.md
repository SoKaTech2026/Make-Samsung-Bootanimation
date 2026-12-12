[简体中文](README_zh-CN.md)|[English](README.md)|[日本語](README_jp.md)
# 如何制作三星开机动画
一份制作三星开机动画（TouchWiz 和 OneUI）的教程  
视频教程：[在此观看（仅中文）](https://www.bilibili.com/video/BV1bkwkewE9k/)
## 关于三星开机动画文件的一些信息
三星开机动画文件与其他 Android 系统不同。它们由存储在 **/system/media** 中的 **bootsamsung.qmg**、**bootsamsungloop.qmg** 和 **shutdown.qmg** 组成。  
它们**不是** Zip 压缩包。  
**bootsamsung.qmg** 在 bootloader 之后加载。  
**bootsamsungloop.qmg** 在 bootsamsung.qmg 之后、进入系统之前加载。  
**shutdown.qmg** 在关机时加载。  
三星开机动画为 **13 FPS**，最多 **255 张图片**。
## 准备工作
准备少于 255 张图片，且图片的水平和垂直分辨率低于你手机屏幕的分辨率。
## 安装 Samsung Theme Designer
从[上方链接](Samsung_Theme_Designer_2.0.4.exe)安装 Samsung Theme Designer。  
## 在 Samsung Theme Designer 中制作开机动画
安装后打开 Samsung Theme Designer，你会看到如下界面：  
<img width="2276" height="1466" alt="1" src="https://github.com/user-attachments/assets/4431f473-7db0-484c-ac26-90a93be6d8d1" />  
选择 **Feature(NonTouch) Phone**。  
<img width="1172" height="944" alt="2" src="https://github.com/user-attachments/assets/31ef20e3-316e-42db-afdf-d2540c40d392" />  
选择 **GT-B2710(Makalu)** 和 **Default** 展示方案。其名称只能包含字母、数字和下划线（_），且不能以数字开头。然后点击 Ok。  
<img width="2276" height="1466" alt="3" src="https://github.com/user-attachments/assets/9c9a5522-98bf-455c-b92c-f60127af8920" />  
然后点击锁屏壁纸，你会在右侧看到一些菜单。  
<img width="2276" height="1466" alt="4" src="https://github.com/user-attachments/assets/438eaf8f-bd7c-4706-ba2e-fcfa2a5ce882" />  
将 **Background Type** 改为 **animated**，并修改 **Frame** 的数量。  
<img width="2276" height="1466" alt="5" src="https://github.com/user-attachments/assets/b2ad2cea-4d66-4a6b-bcdd-53d671fb3f0f" />  
从资源管理器导入图片。  
> [!TIP]
> 你可以选中所有图片，将第一张图片拖到第一帧，然后所有选中的图片将按顺序导入。

导入后，点击 **Export Theme**。  
<img width="946" height="552" alt="6" src="https://github.com/user-attachments/assets/2d7f7e8f-43fa-422c-9cee-f3d79168a675" />  
点击 **Export**。  
<img width="958" height="350" alt="7" src="https://github.com/user-attachments/assets/31641323-b9ab-4a1b-ac3b-9db3a0e3377f" />  
勾选并点击 **Confirm**。  
<img width="946" height="1102" alt="8" src="https://github.com/user-attachments/assets/b8745cd8-a8d3-40da-9f81-f88eaeea533c" />  
点击 **OK** 并打开导出文件夹。  
<img width="2145" height="1436" alt="9" src="https://github.com/user-attachments/assets/48edee93-b942-47b8-8cea-1b3676a56010" />  
用 7-Zip 等 ZIP 文件查看器打开 .smt 文件。  
<img width="1855" height="1056" alt="10" src="https://github.com/user-attachments/assets/ec1ec5f4-9acd-48d2-825b-88c5571550b4" />  
解压 **IdleBgAnimObj.qmg** 并将其重命名为 **bootsamsung.qmg**。  
然后用同样的方法制作 **bootsamsungloop.qmg** 和 **shutdown.qmg**，并在拥有 root 权限的情况下替换三星手机中的原始文件。
