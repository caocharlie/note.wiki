#一、安装JDK  

1、下载jdk-7-linux-i586.tar.gz  
wget -c <code>http://download.oracle.com/otn-pub/java/jdk/7/jdk-7-linux-i586.tar.gz</code>  
(注：如果下载不下来，建议使用迅雷下载，然后拷贝到Linux系统上。)  

2、解压安装  
sudo tar zxvf ./jdk-7-linux-i586.tar.gz  -C /usr/lib/jvm  
cd /usr/lib/jvm  
sudo mv jdk1.7.0/ java-7-sun  

3、修改环境变量  
vim ~/.bashrc  
添加：
export JAVA_HOME=/usr/lib/jvm/java-7-sun  
export JRE_HOME=${JAVA_HOME}/jre  
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib  
export PATH=${JAVA_HOME}/bin:$PATH  
保存退出，输入以下命令使之立即生效。  
source ~/.bashrc  

——————上下是不同的方式——————  

1、创建安装目录，在/usr/java下建立安装路径，并将文件考到该路径下：  
    # mkdir /usr/java  

2、jdk-6u45-linux-x64.bin 这个是自解压的文件，在linux上安装如下：  
    # chmod 755 jdk-6u45-linux-x64.bin  
    # ./jdk-6u45-linux-x64.bin （注意，这个步骤一定要在jdk-6u45-linux-x64.bin所在目录下）  
在按提示输入yes后，jdk被解压。  
出现一行字：Do you aggree to the above license terms? [yes or no]  
安装程序在问您是否愿意遵守刚才看过的许可协议。当然要同意了，输入”y” 或 “yes” 回车。  
 
3、配置  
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

#二、安装Tomcat  

1、下载apache-tomcat-6.0.41.tar.gz  
2、    #tar -zxvf apache-tomcat-6.0.41.tar.gz ；//解压  
3、    #cp -R apache-tomcat-6.0.41 /usr/local/tomcat ；  
//拷贝apache-tomcat-6.0.41到/usr/local/下并重命名为tomcat  

—————上下是不同的方式—————-  

1、安装zip和unzip服务：yum install -y unzip zip  
2、下载apache-tomcat-6.0.41.zip  
3、解压：unzip apache-tomcat-6.0.41.zip  

4、启动：（中间可能有需要chomd 755的地方）  
/usr/local/tomcat/bin/startup.sh； //启动tomcat  

显示 Using CATALINA_BASE: /usr/local/tomcat  
Using CATALINA_HOME: /usr/local/tomcat  
Using CATALINA_TEMDIR: /usr/local/tomcat/temp  
Using JAVA_HOME: /usr/java/jdk1.6.0_01  

到此tomcat已经安装完成，现在使用浏览器访问 http://localhost:8080，出现tomcat默认页面，说明已经安装成功。  

#三、安装MYSQL  

1、系统版本：centos7.0 4核16G 64位操作系统  

安装环境：使用shell 命令  

2、在<code>http://dev.mysql.com/downloads/mysql/</code>上面下载系统对应的rpm包。目前只需要server、client、devel三项。  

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

#四、在服务器和本机之间传输文件  

1、从服务器下载  
scp hi@10.10.30.10:/opt/logs/tomcat/app/tomcat_stk_nm/stk-time.log /Users/hvvi/Desktop  

2、上传到服务器  
scp -r /Users/hddvvi/Desktop/load hi@10.10.30.10:/opt/logs/tomcat/app/tomcat_stk_nm/  

备注：  
-r 表示上传的是文件夹。  

#五、Linux的常用指令  

1、文件查询  
find / -name mysql   来寻找mysql-server的安装位置  

2、端口查看  
lsof -i:8080

3、停止pid对应的程序  
kill -9 pid    
