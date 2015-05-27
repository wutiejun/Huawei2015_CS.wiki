# 虚拟机通过增强功能与主机共享目录

上一篇：[如何安装虚拟机](https://github.com/wutiejun/Huawei2015_CS/wiki/How_To_Setup_VB)

虚拟机安装完成以后（[安装过程](https://github.com/wutiejun/Huawei2015_CS/wiki/How_To_Setup_VB)），可以通过VirtualBox自带的增强功能，直接将主机与虚拟共享目录。

#### 安装VB的增强功能来与主机共享目录

* 选择“安装增强功能”加载增强功能的光驱：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/011.setup_addtion.png)

* 使用root/huawei登录以后，使用mount命令挂载光驱到/media/cdrom(mkdir命令创建这个目录)目录中，并执行里面的脚本来安装增强功能：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/013.setup_addtions.png)

* 安装完成以后，再选择“共享文件夹”来增加共享目录：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/014_01.setup_share_folder.png)

* 选择共享主机目录：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/014_02.select_share_folder.png)<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/015.select_share_folder2.png)

* 设置完成以后，<font color=red>重启虚拟机</font>，并使用root/huawei登录，查看主机共享的目录：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/016.mount_host.png)

    * 此时，已经可以使用root来访问/media/sf_CS目录了，但不建议使用root来编程，而是使用普通的game用户，因此，还需要修改一下权限，让game用户可以访问/media/sf_CS目录。
    * 另外，CS目录是我取的名字，读者可以自己随便取一个名字，但要注意目录。

* 使用root登录以后，使用usermod使用修改game用户的组信息（将game添加到vboxfs组中）：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/017.AddUserGroup.png)

* 完成以后，退出root，使用game/game登录，查询目录中的文件，与windows中看到的一样：<br>
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/018.check_dir.png)
![](https://raw.githubusercontent.com/wutiejun/Huawei2015_CS/master/images/019.check_dir_win.png)

OK，到此就完成了共享了！之后就可以直接在WINDWOS里编写代码，直接在虚拟机里编译并运行了。


