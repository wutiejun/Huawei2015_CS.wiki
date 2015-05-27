## 如何安装虚拟机

下一篇：[配置虚拟机增强功能，与主机共享目录](https://github.com/wutiejun/Huawei2015_CS/wiki/How_To_Share_Folder_With_Host)

在挑战赛的官方文档中，已经有一个详细的说明了，这里我自己安装时，截了些图，主要是做主机与虚拟机的共享使用，顺便也一起发出来。

#### 安装虚拟机：
* 安装好VirtualBox以后，选择新建一个虚拟机：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/001.new_vm.png)

* 输入虚拟机名，选择Linux和Ubuntu64：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/002.huaweiCS_2015.png)

* 设置虚拟机内存，建议设置成主机的一半，让虚拟机速度更快一点：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/003.set_mem.png)

* 选择从挑战赛官网上下载的虚拟机磁盘镜像文件：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/004.select_image.png)

* 安装完成以后，点击“设置”，对虚拟机进行简单的设置：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/005.setting.png)

* 删除软盘和光盘的启动，只保留从硬盘启动虚拟机：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/006.setting_boot.png)

* 设置网络，如果简单一点，选择HostOlny(仅主机与虚拟机通信)，或者桥接(虚拟机和主机在同一网段并访问外网)：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/007.setting_network.png)

    * 具体的网络配置可以百度下，这里推荐使用最简单的HostOly，保证环境OK

* 启动菜单，默认选择第一项，如果长时间没有反应，可以重启后选择第二项，再选择recovery恢复启动：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/008.startmenu.png)

* 网卡IP配置，启动成功以后，使用root/huawei登录，使用ifconfig命令将eth0的IP配置成与主机在同一网段中(NAT模式)，并使用ping命令，保证主机与虚拟机可以互通：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/009.ipconfig.png)<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/009.ipconfig.png)

    * 如果网络配置还有其它问题，请百度一下。

#### 常见错误：

* 无法启动一个虚拟机：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/error_001.png) 

解决办法：[百度一下](http://tieba.baidu.com/p/3369724797)