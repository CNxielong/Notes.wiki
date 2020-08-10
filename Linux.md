## Linux相关

标签（空格分隔）： 操作系统和网络

---

### 一、相关软件安装
#### 1、VMware WorkStaticon安装
 参考链接：https://jingyan.baidu.com/article/86fae346ce751b3c48121a6d.html
 磁盘路径："D:\Development Software\VMware14\vmware.exe"
 密    钥: CG54H-D8D0H-H8DHY-C6X7X-N2KG6 
 密钥链接:https://blog.csdn.net/qq_26954773/article/details/78128662?locationNum=9&fps=1
 
**MarkdownPad2.5/2 注册码**

    User：
    Soar360@live.com
    
    授权：
    GBPduHjWfJU1mZqcPM3BikjYKF6xKhlKIys3i1MU2eJHqWGImDHzWdD6xhMNLGVpbP2M5SN6bnxn2kSE8qHqNY5QaaRxmO3YSMHxlv2EYpjdwLcPwfeTG7kUdnhKE0vVy4RidP6Y2wZ0q74f47fzsZo45JE2hfQBFi2O9Jldjp1mW8HUpTtLA2a5/sQytXJUQl/QKO0jUQY4pa5CCx20sV1ClOTZtAGngSOJtIOFXK599sBr5aIEFyH0K7H4BoNMiiDMnxt1rD8Vb/ikJdhGMMQr0R4B+L3nWU97eaVPTRKfWGDE8/eAgKzpGwrQQoDh+nzX1xoVQ8NAuH+s4UcSeQ== 

#### 2、CentOS安装
安装信息：
账户名：root/xielong  密码：xielong
TP安装路径：D:\Development Software\CentOS
XPS安装路径：D:\Development\VirtualMachine\CentOS 7 64 位
![](C:\Users\Xielong\Desktop\Linux截图)


##### 错误1:
    VMWare运行时报错“此主机支持 Intel VT-x，但 Intel VT-x 处于禁用状态”。
解决方案：
https://blog.csdn.net/BestandW1shEs_lsy/article/details/78163291
##### 错误2:“is not in the sudoers file”
解决方案：
https://blog.csdn.net/yuanlu837/article/details/8434710
#### 3、SecureCRT 8.0安装
链接:https://www.cnblogs.com/yjd_hycf_space/p/7729796.html

#### 4、Linux网卡配置
##### 版本1 
    1. 步骤1：输入 vi /etc/sysconfig/network-scripts/ifcfg- 按两下TAB键
![1.png-9.2kB][3]

    2. 步骤1：进去上文目录，按I键修改，1、把 on boot 改成yes 2、name 改成 eth0        
    3、输入wq!保存退出
![2.png-24.2kB][4]

    3. 进入 cd /etc/sysconfig/network-scripts/   输入命令  mv ifcfg-ens33 ifcfg-eth0
![3.png-6.1kB][5]
    

    4. 进入 vi /etc/default/grub  编辑文件。倒数第二行，引号内最前面新加如下内容 cmdline——linux=" net.ifnames=0 biosdevname=0"之后保存退出
![4.png-9.5kB][6]    

    5.执行: grub2-mkconfig -o /boot/grub2/grub.cfg 
![5.png-9.5kB][7]
    6.执行reboot命令，重启电脑，输入 ip a命令。结果如下
![重启后结果.png-39.8kB][8]


##### 版本2 康哥的可以用

    一、配置系统网络环境
    点击虚拟机左侧，选中安装的系统，右键，设置，查看网络连接信息,【硬件】页签，选择【网络适配器】，网络连接选择【NAT...】，点击【确定】按钮。
![配置系统网络环境.gif-328.8kB][9]

    二、在虚拟机中，选中安装的系统，点击工具条中的【编辑】-选择【虚拟网络编辑器】
    
    选中【VMnet8】，点击【NAT设置】，查看本地IP网段
    点击【DHCP设置】，查看IP起始段，方便设置IP地址 
![DHCP和NAR设置.gif-875.6kB][10]

    进入命令窗口，切换到root的根目录，输入命令：vi /etc/sysconfig/network-scripts/ifcfg-ens33
![vi.gif-113.4kB][11]

    点击键盘【i】键，修改并增加如下内容信息，完成之后，点击键盘【Esc】键，输入【:wq!】,点击回车键，保存退出 
    TYPE=Ethernet
    PROXY_METHOD=none
    BROWSER_ONLY=no
    BOOTPROTO=static
    DEFROUTE=yes
    IPV4_FAILURE_FATAL=no
    IPV6INIT=yes
    IPV6_AUTOCONF=yes
    IPV6_DEFROUTE=yes
    IPV6_FAILURE_FATAL=no
    IPV6_ADDR_GEN_MODE=stable-privacy
    NAME=ens33
    UUID=默认即可
    DEVICE=ens33
    ONBOOT=yes
    IPADDR=192.168.168.226
    GATEWAY=192.168.168.2
    NETMASK=255.255.255.0
    DNS1=114.114.114.114 #这个是默认DNS信息 如果不行改成下面的
    # DNS1=170.20.10.1  #改为你自己的外网信息：本地连接--详细信息
![修改.gif-317kB][12]
![9ab591d6b9d29f1cc5954bedfa528bb.png-34.7kB][13]
    
    输入命令，使配置有效service network restart 
    
![image.png-27.2kB][14]    

    配置完毕后，查询IP信息，并确认是否网络畅通
    ping 192.168.168.1
    ping 192.168.168.2
    ping www.baidu.com
![image.png-35.3kB][15]

    至此，安装完成
    
#### 5、CentOS 7安装Mysql57数据库
    账号:root
    密码:xielong 
参考URL: https://blog.csdn.net/maxsky/article/details/51171474
##### 1、软件要求
    
    虚拟机：VMware Workstation
    系统版本：CentOS-7-x86_64(Linux)
    Mysql版本：mysql57-community-release-el7-11.noarch.rpm
    安装工具：SSH客户端

##### 2、安装步骤
本教程，使用在线安装模式，请保持外网络畅通
    

 - 使用root用户登录系统，并切换到根目录
 - 进入opt文件下，创建文件目录mysql57，并进入

![image.png-19.2kB][16]


 - 在/opt/mysql57/，目录下，输入命令,下载mysql的安装文件，使用rpm安装:

         wget http://repo.mysql.com/mysql57-community-release-el7-11.noarch.rpm

 - 如果提示wget命令未找到，则在保持外网网络畅通下执行命令：
![image.png-6.9kB][17]

        cd /
        yum install wget -y
![image.png-35.9kB][18]

 - 再次切换到/opt/mysql57目录下，执行下载命令：

        wget http://repo.mysql.com/mysql57-community-release-el7-11.noarch.rpm
![image.png-37kB][19]

 - 下载完毕之后，执行如下命令：

        sudo rpm -ivh mysql57-community-release-el7-11.noarch.rpm
![image.png-14.9kB][20]

 - 执行如下命令，安装mysql数据库

      sudo yum install mysql-server
 - 安装过程中提示如下信息，输入y，然后回车即可
![image.png-10.5kB][21]
![image.png-20.3kB][22]

 - 至此，mysql基本安装已经成功，接下来配置mysql一些相关信息
![image.png-43.7kB][23]


 - 输入如下命令，登录数据库客户端

        mysql -u root
 - 提示如下信息：
![image.png-6.6kB][24]


 - 是因为此目录，没有对应的操作权限问题，执行如下命令修改目录权限

        sudo chown -R root:root /var/lib/mysql
 - 重新启动数据库，执行如下命令：

        service mysqld restart
 - 再次登录，执行如下命令：

        mysql -u root -p
        初始化密码查看：
        通过命令：more /var/log/mysqld.log   获取随机密码：1#;htwi(e>Bw
![image.png-87.9kB][25]
 - 或者用WinSCP工具进入：/var/log目录下--双击mysqld.log文件--打开日志文件--选择编码格式UTF-8--查看mysql临时密码
![mysqld日志.png-135.7kB][26]
![临时密码.png-193.1kB][27]
 - 再次登录，执行如下命令：
        mysql -u root -p
![image.png-17.9kB][28]

 - 修改登录密码
alter user user() identified by 'xielong';

 - 提示密码安全问题
![image.png-7kB][29]

 - 执行如下命令，修改密码安全策略后，再次修改密码
        set global validate_password_policy=0;//设置密码安全策略
        set global validate_password_length=4;//设置密码长度最小为4
![image.png-8.5kB][30]

 - 重启mysql数据库，测试密码登录

        service mysqld restart
![image.png-24.6kB][31]

 - 如果此时需要远程客户端访问数据库，则还需要进行如下配置

- 开启3306默认端口，并保存


             /sbin/iptables -I INPUT -p tcp --dport 3306 -j ACCEPT

- 设置远程连接信息



            mysql -u root -p
            
            use mysql;
            
            update user set host='%' where user ='root' and host='localhost';
            
            select host,user from user;
            
            set global validate_password_policy=0;
            
            grant all privileges on *.* to root@'%' identified by 'Likang123qwe' with grant option;

- 重启mysql服务

            service mysqld restart
![image.png-102.8kB][32]

取消mysql默认分区表、字段的大小写

    修改配置文件/etc/my.conf
    lower_case_table_names=1  不区分大小写
    lower_case_table_names=0  默认、区分大小写



  [1]: http://static.zybuluo.com/cnxielong/v6rogxixiownayenlrhmumsq/%E8%99%9A%E6%8B%9F%E6%9C%BA%E4%BF%A1%E6%81%AF.png
  [2]: http://static.zybuluo.com/cnxielong/yclppbsxbpswihy906lf1eqk/LINUX.png
  [3]: http://static.zybuluo.com/cnxielong/hskfyjqvlw45t11zpjy2mnzm/1.png
  [4]: http://static.zybuluo.com/cnxielong/aptijw2ux8tqkpazjcg8fmav/2.png
  [5]: http://static.zybuluo.com/cnxielong/rylwj5wy2vrk0h9ppitev5cw/3.png
  [6]: http://static.zybuluo.com/cnxielong/q4ldw4yduykggu1r0x6o6gwm/4.png
  [7]: http://static.zybuluo.com/cnxielong/2r85pm65q7kqjio9iu0799l0/5.png
  [8]: http://static.zybuluo.com/cnxielong/xoqn8kz1gfjeg1hd455mg4bp/%E9%87%8D%E5%90%AF%E5%90%8E%E7%BB%93%E6%9E%9C.png
  [9]: http://static.zybuluo.com/cnxielong/5m26rnzhb7etxm3uw3uwzjz3/%E9%85%8D%E7%BD%AE%E7%B3%BB%E7%BB%9F%E7%BD%91%E7%BB%9C%E7%8E%AF%E5%A2%83.gif
  [10]: http://static.zybuluo.com/cnxielong/zuc5ww415otnvmwu5smh0b8p/DHCP%E5%92%8CNAR%E8%AE%BE%E7%BD%AE.gif
  [11]: http://static.zybuluo.com/cnxielong/gd81ozllauj0lk1chmkmhxtb/vi.gif
  [12]: http://static.zybuluo.com/cnxielong/nht1sj03dxbmew727y56hov4/%E4%BF%AE%E6%94%B9.gif
  [13]: http://static.zybuluo.com/cnxielong/edclneu3zw0jvk4qglj16v8x/9ab591d6b9d29f1cc5954bedfa528bb.png
  [14]: http://static.zybuluo.com/cnxielong/dbwb5yakldzmb6pr63e32qyo/image.png
  [15]: http://static.zybuluo.com/cnxielong/1840imn5crdpkhf3fpq2u6h2/image.png
  [16]: http://static.zybuluo.com/cnxielong/woz4jlhkv107ilocpbquw5az/image.png
  [17]: http://static.zybuluo.com/cnxielong/taalmb7oks0zr8b3vgfdos09/image.png
  [18]: http://static.zybuluo.com/cnxielong/kakruntld92uqr6gpr1zxk5l/image.png
  [19]: http://static.zybuluo.com/cnxielong/tigwwu8afedot3o8xtku3z24/image.png
  [20]: http://static.zybuluo.com/cnxielong/bamnaaao5vyuzkuo2q8yiynn/image.png
  [21]: http://static.zybuluo.com/cnxielong/fe27xk1l23647xq1qoe74fzz/image.png
  [22]: http://static.zybuluo.com/cnxielong/7wfkxabipvzc0qwwuookwm35/image.png
  [23]: http://static.zybuluo.com/cnxielong/x6xdmlrg5zy5k5tflt0kxtkz/image.png
  [24]: http://static.zybuluo.com/cnxielong/sis2i2utfygh3vc08r7vhltc/image.png
  [25]: http://static.zybuluo.com/cnxielong/hrgdrlwc2470zrrhj9u6oxm1/image.png
  [26]: http://static.zybuluo.com/cnxielong/kzxhq5bvrlvud1sbiobdkl92/mysqld%E6%97%A5%E5%BF%97.png
  [27]: http://static.zybuluo.com/cnxielong/ez87lqvtm5b81mvziwtwh0rz/%E4%B8%B4%E6%97%B6%E5%AF%86%E7%A0%81.png
  [28]: http://static.zybuluo.com/cnxielong/tzola4kxeu0clw2z2azxn2i9/image.png
  [29]: http://static.zybuluo.com/cnxielong/btux9uh73845dpjz6odu59qp/image.png
  [30]: http://static.zybuluo.com/cnxielong/kzheppsncey6nglqu48qx9d6/image.png
  [31]: http://static.zybuluo.com/cnxielong/0r0pujfe1ygp3mxbw2cwbkyk/image.png
  [32]: http://static.zybuluo.com/cnxielong/8zjih4vfogxigfy23q05zcze/image.png
  
### 二、常见命令
[Linux命令:](http://man.linuxde.net/) http://man.linuxde.net/

    tab键自动补全功能
    
    cd /opt                    进入/opt目录，支持多级目录
    cd ..                      切换到上一级目录
    cd /                       切换到根目录
    ll                         显示当前目录下文件信息
    ls/dir                     显示当前目录下文件信息
    mkdir XXX                  创建文件夹
    touch XXX                  创建文件
    rm -f XXX                  删除文件(最后一级文件，如果存在上一级，则不能删除)-支持表达式
    rm -rf XXX                 删除文件(如果存在下一级目录，则一起删除)-支持表达式（慎用）
    mv 老目录 新目录            移动文件到另一个目录
    mv 老文件名 新文件名         重命名
    cp 文件目录 新文件目录       复制文件到新目录
    vi 文件名                   编辑文件
    vim 文件名                  编辑文件（按esc键之后，输入“：wq！”代表保存退出）
    ./start.sh                 启动tomcat（在bin目录下运行）
    ./shutdown.sh              停止tomcat（在bin目录下运行）
    ps -ef|grep tomcat/端口号   查看当前tomcat运行的进程列表
    kill 进程号                 杀死进程
    kill -9 进程号              强制杀死进程
    more 文件名                 按照百分比查看文件内容，按空格键或者回车键继续
    tail -n -200 -f 文件名      动态的查看文件内容
    cat 路径/文件名			   动态查看
    chomd  777                 授权
    sudo su root               切换root用户
    ifconfig                   查看当前服务器IP信息
    pwd						   查看当前目录
    find -name 文件名		   全分区查找文件名
    ctrl+c					   结束
    exit                       退出
    
     
    
    
    wget  http://               在线下载
    yum install XXX -y          使用yum安装XXX命令(在线)
    service mysqld stop         停止mysql服务
    service mysqld start        启动mysql服务
    service mysqld restart      重新启动mysql服务
    mysql -u root -p            登录mysql数据库
    ssh  IP地址                  切换服务器
    rz -be                      上传本地文件到服务器（首先授权）
    
    
    top                         查看linux系统性能
    
### 三、相关问题
#### 1、修改密码
 - 参考链接：https://jingyan.baidu.com/article/f3ad7d0f1dbc7b09c2345b76.html

        命令：
        一、登陆进去以后，再输入：passwd
        或者是：sudo passwd root(用户名)
        回车
        二、此时会提示输入新的密码。你输入新的密码回，再确认输入一次密码回车，就可以完成root密码的修改。
        三、若提示密码不能少于八个字符，则修改密码安全策略
 - 参考链接：https://blog.csdn.net/wh211212/article/details/53992772
#### 2、Linux命令--su与sudo
 - 参考链接: https://www.cnblogs.com/zhengyihan1216/p/6639236.html
 - su（或是su - root）切换到超级权限用户root后，权限无限制，可以使用root的所有权限
 -       通过sudo，我们能把某些root账号拥有的权限针对性的赋权给普通用户，并且不需要普通用户知道root密码
      所以sudo 相对于权限无限制性的su来说，还是比较安全的，因此sudo被称为受限制的su或授权许可的su
