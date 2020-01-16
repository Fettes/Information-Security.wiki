### FTP
FTP服务本身存在不少漏洞。在以往版本的Windows下有默认开启匿名登录的漏洞，可以远程操控靶机ftp服务器。\
vsftpd3.0+的最新版本已经修复了很多漏洞，利用nmap已经查不到漏洞了。

### vsftpd2.3.4 Backdoor Vulnerability
攻击机：KaLi OfficeVM Linux 3.x|4.x ---- **IP:192.168.230.143**\
靶机：metasploitable2 ---- **IP:192.168.230.139**

##### 收集信息确认靶机ftp端口开放
使用netcat或者nmap进行确认

![Netcat check](https://upload-images.jianshu.io/upload_images/20683472-8466c4ca5d52f12d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![nmap check](https://upload-images.jianshu.io/upload_images/20683472-dd92170d3a16b1c9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

##### 远程登录FTP激发漏洞
登录的时候，这个漏洞最关键的点在于，用户名里面，加一个笑脸。。。\
也就是“**:)**"\
密码随便设，给自己用的。

![login](https://upload-images.jianshu.io/upload_images/20683472-c076599c022b924f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

##### 查看6200端口是否开放
6200端口普通扫描是不会出现的。一定要指定此端口进行扫描。

![Nmap check6200.png](https://upload-images.jianshu.io/upload_images/20683472-e6e9ba8be28701e6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

发现端口开放了。

##### 获取Shell，检查IP
netcat攻击获取shell，检查是否已经攻入靶机。

![attack](https://upload-images.jianshu.io/upload_images/20683472-3b4484cc694bcd9c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

![check ip](https://upload-images.jianshu.io/upload_images/20683472-685618a6678cfa75.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

攻击成功。


