================================================安装JDK================================================
第一步：下载jdk-7-linux-i586.tar.gz

    wget -c http://download.oracle.com/otn-pub/java/jdk/7/jdk-7-linux-i586.tar.gz  

(注：如果下载不下来，建议使用迅雷下载，然后拷贝到Linux系统上。)
 

第二步：解压安装

    sudo tar zxvf ./jdk-7-linux-i586.tar.gz  -C /usr/lib/jvm  
    cd /usr/lib/jvm  
    sudo mv jdk1.7.0/ java-7-sun  

第三步：修改环境变量

    vim ~/.bashrc  

添加：
 

    export JAVA_HOME=/usr/lib/jvm/java-7-sun  
    export JRE_HOME=${JAVA_HOME}/jre  
    export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib  
    export PATH=${JAVA_HOME}/bin:$PATH  

保存退出，输入以下命令使之立即生效。

    source ~/.bashrc  

——————————————————————————————————————————上下是不同的方式————————————————————————————————————————————
一、安装

创建安装目录，在/usr/java下建立安装路径，并将文件考到该路径下：

# mkdir /usr/java

1、jdk-6u45-linux-x64.bin 这个是自解压的文件，在linux上安装如下：

# chmod 755 jdk-6u45-linux-x64.bin

# ./jdk-6u45-linux-x64.bin （注意，这个步骤一定要在jdk-6u45-linux-x64.bin所在目录下）

在按提示输入yes后，jdk被解压。

出现一行字：Do you aggree to the above license terms? [yes or no]

 安装程序在问您是否愿意遵守刚才看过的许可协议。当然要同意了，输入”y” 或 “yes” 回车。
 
 二、配置
#vi /etc/profile

 在里面添加如下内容

export JAVA_HOME=/usr/java/jdk1.6.0_45

export JAVA_BIN=/usr/java/jdk1.6.0_45/bin

export PATH=$PATH:$JAVA_HOME/bin

export CLASSPATH=.:$JAVA_HOME/lib/dt.jar:$JAVA_HOME/lib/tools.jar

export JAVA_HOME JAVA_BIN PATH CLASSPATH

让/etc/profile文件修改后立即生效 ,可以使用如下命令:

# . /etc/profile或source /etc/profile

注意: . 和 /etc/profile 有空格.

================================================安装Tomcat================================================
方法一：

1）下载apache-tomcat-6.0.41.tar.gz

2）#tar -zxvf apache-tomcat-6.0.41.tar.gz ；//解压

3）#cp -R apache-tomcat-6.0.41 /usr/local/tomcat ；//拷贝apache-tomcat-6.0.41到/usr/local/下并重命名为tomcat


方法二：

1、安装zip和unzip服务：yum install -y unzip zip

2、下载apache-tomcat-6.0.41.zip

3、解压：unzip apache-tomcat-6.0.41.zip

启动：（中间可能有需要chomd 755的地方）
/usr/local/tomcat/bin/startup.sh； //启动tomcat

显示 Using CATALINA_BASE: /usr/local/tomcat
Using CATALINA_HOME: /usr/local/tomcat
Using CATALINA_TEMDIR: /usr/local/tomcat/temp
Using JAVA_HOME: /usr/java/jdk1.6.0_01

到此tomcat已经安装完成，现在使用浏览器访问 http://localhost:8080，出现tomcat默认页面，说明已经安装成功。

================================================安装MYSQL================================================


mysql从5.5版本开始，不再使用./configure编译，而是使用cmake编译器，具体的cmake编译参数可以参考mysql官网文档(※ 非常重要)
http://dev.mysql.com/doc/refman/5.6/en/source-configuration-options.html

mysql-5.6.16.tar.gz源码包下载地址：
http://dev.mysql.com/get/Downloads/MySQL-5.6/mysql-5.6.15.tar.gz

我的mysql目录配置如下：
安装路径：/opt/mysql-5.6.10
数据库路径：/opt/mysql-5.6.10/data/mysql
源码包存放位置：/user/setup

准备工作：安装基本依赖包，先用yum安装cmake、automake 、autoconf ，另MySQL 5.6.x需要最少安装的包有：bison,gcc、gcc-c++、ncurses-devel
[root@localhost ~]# yum install cmake make -y
[root@localhost ~]# yum install gcc gcc-c++ autoconf bison automake zlib* fiex* libxml* ncurses-devel libmcrypt* libtool-ltdl-devel* -y
[root@localhost ~]# cd /user/setup
开始编译安装
[root@localhost ~]# tar -zxvf mysql-5.6.10.tar.gz
[root@localhost ~]# cd mysql-5.6.15
[root@localhost ~]# cmake -DCMAKE_INSTALL_PREFIX=/opt/mysql-5.6.10 \
        -DMYSQL_UNIX_ADDR=/opt/mysql-5.6.10/data/mysql/mysql.sock \
        -DDEFAULT_CHARSET=utf8 \
        -DDEFAULT_COLLATION=utf8_general_ci \
        -DWITH_EXTRA_CHARSETS:STRING=utf8,gbk \
        -DWITH_INNOBASE_STORAGE_ENGINE=1 \
        -DWITH_READLINE=1 \
        -DENABLED_LOCAL_INFILE=1 \
        -DMYSQL_DATADIR=/opt/mysql-5.6.10/data/mysql/ \
        -DMYSQL_USER=mysql \
        -DMYSQL_TCP_PORT=3306
[root@localhost ~]# make && make install

这里需要一些时间执行。
mysql官网英文文档简单翻译说明一下
The MyISAM, MERGE, MEMORY, and CSV engines are mandatory (always compiled into the server) and need not be installed explicitly.
（说明：mysql默认支持的数据库引擎有MyISAM, MERGE, MEMORY, CSV，无需在编译时再声明）
所以上面的编译条件省掉了如下两行
-DWITH_MYISAM_STORAGE_ENGINE=1 \
-DWITH_MEMORY_STORAGE_ENGINE=1 \
但INNODB一定要声明式安装，所以多了这一行
-DWITH_INNOBASE_STORAGE_ENGINE=1 \

查看mysql.mysql的用户及组是否存在

[root@localhost ~]# cat /etc/passwd |grep mysql
如果有会显示：
mysql:x:501:503::/home/mysql:/bin/bash

[root@localhost ~]# cat /etc/group |grep mysql
如果有会显示：
mysql:x:503:

不OK就执行以下两行命令（否则跳过这一步）
[root@localhost ~]# groupadd mysql                                 #添加mysql用户组
[root@localhost ~]# useradd mysql -g mysql -s /sbin/nologin        # 添加mysql用户

以下带红色字体的命令非常非常，必须要执行
[root@localhost ~]# cd /opt/mysql-5.6.10
[root@localhost ~]# chown mysql.mysql -R .                              #将mysql目录赋予mysql用户的执行权限
[root@localhost ~]# chown mysql.mysql -R ./opt/mysql-5.6.10/data/mysql
[root@localhost ~]# cp support-files/my-default.cnf /etc/my.cnf  #mysql配置文件
[root@localhost ~]# chmod 755 scripts/mysql_install_db              #赋予mysql_install_db执行权限

以下命令为mysql 启动及自启动配置
[root@localhost ~]# scripts/mysql_install_db  —user=mysql  —basedir=/opt/mysql-5.6.10 —datadir=/opt/mysql-5.6.10/data/mysql/   

输出如下信息：
InnoDB信息，you can ……

[root@localhost ~]# cp support-files/mysql.server /etc/init.d/mysqld
[root@localhost ~]# chmod 755 /etc/init.d/mysqld
查看mysqld服务是否设置为开机启动
[root@localhost ~]# chkconfig —list|grep mysqld
设置为开机启动
[root@localhost ~]# chkconfig mysqld on

启动mysql数据库，会输出一系列有用的信息，告诉你接下去如何初始化mysql

[root@CentOS mysql]# service mysqld start

按照上述英文，我们来初始化管理员root的密码

[root@localhost ~]# /opt/mysql-5.6.10/bin/mysqladmin -u root password ‘yourpassword’ 

众所周知，mysql有两种帐号类型，即localhost和%，前者限本机连接mysql，后者可用于其它机器远程连接mysql

最后，处理帐号登录问题，让root帐号密码可以本地和远程连接使用

[root@localhost ~]# /opt/mysql-5.6.10/bin/mysql -u root -p         #敲入该命令后，屏幕会提示输入密码，输入上一步设置的yourpassword

删除root密码为空的记录

mysql> use mysql;

mysql> delete from user where password=‘’;

mysql> flush privileges;

配置mysql允许root远程登录                                  #登录

mysql> grant all privileges on *.* to root@‘%’ identified by “manager”;

mysql> flush privileges;

mysql> select User,Password,Host from user;


上述命令如果执行成功

mysql> quit
 

至此，mysql安装已经全部结束.

——————————————————————————————————————————上下是不同的方式————————————————————————————————————————————

1、系统版本：centos7.0 4核16G 64位操作系统

安装环境：使用shell 命令

2、在http://dev.mysql.com/downloads/mysql/上面下载系统对应的rpm包。目前只需要server、client、devel三项。

下载后，在服务器上执行指令：rpm -ivh MySQL-server(client、devel)-***-[version].rpm

安装时会有进度条，显示“正在安装…”等信息。

3、安装完成后，执行指令：service mysql status，应该会显示[FALIED]或其他未启动的提示信息。

执行：service mysql start。之后会显示启动状态为[OK]。

4、启动后可执行指令：cat /root/.mysql_secret  #查看root账号密码

5、然后本地登录mysql：mysql -uroot -p[刚才查看到的随机密码]

进入“mysql>”界面，只能执行：SET PASSWORD=PASSWORD('mypassword');

然后：quit; 退出。


6、再次进入“mysql>”界面，配置MySQL允许远程登录:

mysql -uroot -pmypassword;
use mysql;
grant all privileges on *.* to root@'%' identified by 'mypassowrd';
flush privileges;
select Host, User, Password from user;

7、创建新用户并授权
create user jfq_admin identified by 'jfq0707';
grant all privileges on jfq_online.* to jfq_admin@'%' identified by 'jfq0707';
flush privileges;
create user jfq001 identified by '20150707';
grant select, insert, update, delete on jfq_online.* TO jfq001@'%' identified by '20150707';
flush privileges;


======================================================================

一、从服务器下载文件到本机

　　1、修改文件所属
　　由于只能下载文件所属为自己的文件，所以要做修改文件所属的操作。
　　chown hudelei /opt/logs/tomcat/app/tomcat_stk_nm/stk-time.log
　　2、下载到本机
　　scp hi@10.10.30.10:/opt/logs/tomcat/app/tomcat_stk_nm/stk-time.log /Users/hvvi/Desktop
　　3、输入密码

二、上传文件夹到服务器

　　1、scp -r /Users/hddvvi/Desktop/load hi@10.10.30.10:/opt/logs/tomcat/app/tomcat_stk_nm/
　　注意：加上 -r，否则会报错：not a regular file
　　2、输入密码3、文件移动上上层 mv filename.java 。。/
　　注：本文使用的是mac本机和linux服务器。

三、在服务器上查找文件的指令

在确定好这之后，需要执行命令：find / -name mysql   来寻找mysql-server的安装位置
