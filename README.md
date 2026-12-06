# WH-1000XM3
# 说明

本仓库用于Sony WH-1000XM3固件刷写 ，注意到网上的教程及相关文件不够详尽，故这里汇总一份极其详尽的教程

固件来源：[lzghzr/MDR_Proxy: 索尼无线耳机更新程序 SoundConnect 本地代理工具](https://github.com/lzghzr/MDR_Proxy)

原教程：[Sony WH-1000XM3 固件降级教程_蓝牙耳机_什么值得买](https://post.smzdm.com/p/a997pdz5/)

**警告：刷机有风险，后果需自负！**

# 原理

通过Windows+局域网模拟一个sony[服务器](https://www.smzdm.com/fenlei/fuwuqi/)，劫持app发送的请求进行“更新”，这样我们就可以刷自己的固件了

# 准备材料

## 需要的设备

1台安卓手机，1台Windows电脑

## 下载所需文件

https://github.com/LeonZ03/WH1000XM3/releases/download/v1/com.sony.songpal.mdr_5.0.0-50000_minAPI21.armeabi.armeabi-v7a.nodpi._apkmirror.com.zip

压缩包包含windows模拟软件+老版本索尼apk

# 步骤

## 1、Android手机安装老版本headphone app

安卓手机下载release中的apk，确保耳机满电，耳机蓝牙连接app

## 2、关闭所有防火墙及杀毒软件

![image-20261206232742839](README.assets/image-20261206232742839.png)

![image-20261206232824987](README.assets/image-20261206232824987.png)

如果有安装第三方杀毒软件（如火绒），也需要关闭

## 3、双击运行run.cmd

![Sony WH-1000XM3 固件降级教程](https://qnam.smzdm.com/201907/17/5d2e82c296e884616.png_e1080.jpg)

注意：固件（后缀.bin）放在了custom文件夹，若想要刷写别的固件版本，也是放进这个文件夹

## 4、按如下方式选择

![image-20261206234215016](README.assets/image-20261206234215016.png)

固件根据自己所需要的进行选择，这里选择的是2.0.0版本的

另外记住这里的端口号，后面有用

## 5、修改手机中的 Wi-Fi 代理服务器为电脑内网 IP

### 5.1 查看电脑ip

![image-20261206234818247](README.assets/image-20261206234818247.png)

记下这串IPv4地址

### 5.2 手机Wi-Fi设置

![image-20261206235156936](README.assets/image-20261206235156936.png)

## 6、打开headphone客户端

![Sony WH-1000XM3 固件降级教程](https://qnam.smzdm.com/201907/17/5d2e84bc369317522.png_e1080.jpg)

此时Windows上显示已捕捉到请求，说明我们已经成功伪装了sony更新服务器

打开客户端，应当弹出更新提示

此时可以更新

**注意：根据本人刷写xm3经验，更新过程中失败，或是中途选择“放弃”，耳机一般不会变砖，不必担心**