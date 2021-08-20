寫深度學習程式的時候經常會使用運算能力比較強的server，如果想要顯示遠端python程式的圖片，我們可以利用matplotlib搭配xerver來顯示圖片。
步驟如下:
1. 安裝Xserver並啟用
* 確認執行X Window system而不是Wayland
```
# echo $XDG_SESSION_TYPE x11
```
回傳值應該要是x11，如果是wayland進行以下設定
```
nano /etc/gdm3/custom.conf 
```
```
# Uncomment the line below to force the login screen to use Xorg
WaylandEnable=false
```
2. 設定ssh並允許x11 forwarding
* 啟用ssh
* 開通X11 forwarding
```
nano /etc/ ssh/ssh_config
```
將ForwardX11反註解並且設為yes
```
.
.
Host *
#   ForwardAgent no
    ForwardX11 yes
.
.
```
* 重啟ssh服務
3. 將matplotlib backend設定為使用支援x11的


參考:  
https://www.answertopia.com/ubuntu/displaying-ubuntu-applications-remotely-x11-forwarding/  
https://www.answertopia.com/ubuntu/configuring-ssh-key-based-authentication-on-ubuntu/  
https://pycairo.readthedocs.io/en/latest/  
https://pygobject.readthedocs.io/en/latest/getting_started.html#ubuntu-getting-started  
https://stackoverflow.com/a/3453527  
https://matplotlib.org/2.0.2/faq/usage_faq.html  


