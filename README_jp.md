[简体中文](README_zh-CN.md)|[English](README.md)|[日本語](README_jp.md)
# Samsung 起動アニメーションの作り方
Samsung 起動アニメーション（TouchWiz & OneUI）を作成するためのチュートリアル  
動画チュートリアル：[ここで視聴（中国語のみ）](https://www.bilibili.com/video/BV1bkwkewE9k/)
## Samsung 起動アニメーションファイルに関する情報
Samsung の起動アニメーションファイルは他の Android OS とは異なります。これらは **/system/media** に保存された **bootsamsung.qmg**、**bootsamsungloop.qmg**、**shutdown.qmg** で構成されています。  
これらは **Zip アーカイブではありません**。  
**bootsamsung.qmg** は bootloader の後に読み込まれます。  
**bootsamsungloop.qmg** は **bootsamsung.qmg** の後、システムに入る前に読み込まれます。  
**shutdown.qmg** はシャットダウン時に読み込まれます。  
Samsung の起動アニメーションは **13 FPS** で、最大 **255 枚**の画像を使用できます。
## 準備
スマートフォンの画面解像度より低い水平・垂直解像度を持つ、255 枚未満の画像を用意します。
## Samsung Theme Designer をインストール
[上記](Samsung_Theme_Designer_2.0.4.exe)から Samsung Theme Designer をインストールします。  
## Samsung Theme Designer で起動アニメーションを作成
インストール後に Samsung Theme Designer を開くと、次の画面が表示されます：  
<img width="2276" height="1466" alt="1" src="https://github.com/user-attachments/assets/4431f473-7db0-484c-ac26-90a93be6d8d1" />  
**Feature(NonTouch) Phone** を選択します。  
<img width="1172" height="944" alt="2" src="https://github.com/user-attachments/assets/31ef20e3-316e-42db-afdf-d2540c40d392" />  
**GT-B2710(Makalu)** と **Default** ショーケースを選択します。その名前には英字、数字、アンダースコア（_）のみ使用でき、数字で始めることはできません。その後、Ok をクリックします。  
<img width="2276" height="1466" alt="3" src="https://github.com/user-attachments/assets/9c9a5522-98bf-455c-b92c-f60127af8920" />  
次にロック画面の壁紙をクリックすると、右側にいくつかのメニューが表示されます。  
<img width="2276" height="1466" alt="4" src="https://github.com/user-attachments/assets/438eaf8f-bd7c-4706-ba2e-fcfa2a5ce882" />  
**Background Type** を **animated** に変更し、**Frame** の数を変更します。  
<img width="2276" height="1466" alt="5" src="https://github.com/user-attachments/assets/b2ad2cea-4d66-4a6b-bcdd-53d671fb3f0f" />  
エクスプローラーから画像をインポートします。  
> [!TIP]
> すべての画像を選択し、最初の画像を最初のフレームにドラッグすると、選択したすべての画像が順番にインポートされます。

インポート後、**Export Theme** をクリックします。  
<img width="946" height="552" alt="6" src="https://github.com/user-attachments/assets/2d7f7e8f-43fa-422c-9cee-f3d79168a675" />  
**Export** をクリックします。  
<img width="958" height="350" alt="7" src="https://github.com/user-attachments/assets/31641323-b9ab-4a1b-ac3b-9db3a0e3377f" />  
チェックを入れて **Confirm** をクリックします。  
<img width="946" height="1102" alt="8" src="https://github.com/user-attachments/assets/b8745cd8-a8d3-40da-9f81-f88eaeea533c" />  
**OK** をクリックし、エクスポート先フォルダーを開きます。  
<img width="2145" height="1436" alt="9" src="https://github.com/user-attachments/assets/48edee93-b942-47b8-8cea-1b3676a56010" />  
7-Zip などの ZIP ファイルビューアで .smt ファイルを開きます。  
<img width="1855" height="1056" alt="10" src="https://github.com/user-attachments/assets/ec1ec5f4-9acd-48d2-825b-88c5571550b4" />  
**IdleBgAnimObj.qmg** を展開し、**bootsamsung.qmg** に名前を変更します。  
次に、同じ方法で **bootsamsungloop.qmg** と **shutdown.qmg** を作成し、root 権限で Samsung 端末内の元のファイルを置き換えます。
