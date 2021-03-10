# Server
Take Windows as an example.
## Operating System
The server has only been tested on Windows 10 platform, and it is not clear whether it can run on Linux or Mac OS.
## Python 3
Installation and environment variable configuration of Python 3 are omitted here.  
> The program runs successfully in Python 3.7.
## Flask module
Use pip provided by Python for installation.  
```
pip install flask
```
# Client
In order to make the URL redirection, there are many methods, including DNS hijacking, man in the middle attack, modifying the apk and so on. Here is a feasible scheme, using Charles.
## Charles
> I use Charles 4.5.6. Please find the cracked one by yourself if you need.

[Download address of official website](https://www.charlesproxy.com/download/latest-release/)  

The following operations are almost the same as those needed to capture packets on the mobile.  
1. After open Charles，find **Proxy Settings** in **Proxy** above, set port (default is 8888), and tick **Enable transparent HTTP proxying**.
2. Open the CMD and enter `ipconfig` to view the local IP address.
3. Make sure the phone can use the same WiFi as the computer, or the mobile phone can use the shared WiFi of the computer. Modify the WiFi you are connected to in the WLAN interface of the mobile phone. Select manual proxy in the advanced options. Write the IP address of the computer in the server host name and 8888(if you haven't changed it just now) in the server port. Save it to connect to WiFi again.
4. Click **Install Charles Root Certificate** in **Help-SSL proxying** at the top of Charles. Install certificate. In the **Certificate Import Wizard**, choose **Put all certificates in the following store(P)**(I don't know what that is in English) and then choose **Trusted Root Certification Authorities**.
5. Click **Install Charles Root Certificate on a Mobile Device or Remote Browser** in **Help-SSL Proxying**. Follow the prompts to visit **chls.pro/ssl** on the mobile browser, download, install and trust the certificate.
6. Find **SSL Proxy Settings** in **Proxy** at the top of Charles，tick **Enable SSL Proxying**，add in **Include**, fill in * for both Host and Port, and then save it.  

At this point, the mobile phone packet capture part is set. You can refer to: [CSDN-利用charles进行数据抓包和手机APP数据测试](https://blog.csdn.net/smalCat/article/details/79817398)（Chinese） 
 
> There is a problem. For Android 7 or above, only the system certificate can be trusted. SSL packet capture will no longer succeed. There are some solutions to this situation:
> 1. Reduce the targetSdkVersion of the Arcaea to 22. This requires the APK editor, which is the most recommended method.
> 2. Use Xposed's JustTrustMe module to trust all certificates, which requires root authority.
> 3. Change your mobile phone and make sure the Android version is lower than 7.
> 4. Use emulator and virtual space to ensure Android version is lower than 7.
> 5. Put the Charles certificate into the Android system trust certificate, which requires root authority.  
>
> You can refer to: [简书-Android 系统各个版本上https的抓包](https://www.jianshu.com/p/3b4cd6fdd8a9)（Chinese）

7. Find **Map Remote Settings** in **Tools** at the top of Charles, tick **Enable Map Remote**, and add one below. In **Map From**, select https in the first line, fill in arcapi.lowiro.com in the second line, and fill in 443 in the third line; In **Map To**, select http in the first line, fill in your server IP address in the second line, and casually in the third line. However, it is not allowed to cause port conflict. It is recommended to fill in 80, 81 or 8080, and at last save it.  

At this point, the URL redirection section is set.