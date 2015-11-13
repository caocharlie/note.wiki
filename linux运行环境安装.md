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

1、准备  
系统版本：centos7.0 4核16G 64位操作系统   
下载地址：http://dev.mysql.com/downloads/mysql/  
数据库版本：mysql-5.6.27-linux-glibc2.5-x86_64.tar.gz  
据说此包不再需要make编译源代码,之前有些低版本的需要先cmake,再make & make install  

2、解压到/opt目录  
cd /opt  
tar -zxvf mysql-5.6.27-linux-glibc2.5-x86_64.tar.gz  
mv mysql-5.6.27-linux-glibc2.5-x86_64 mysql-5.6.27  

3、添加用户与组  
groupadd mysql  
useradd -r -g mysql mysql  
chown -R mysql:mysql mysql-5.6.27  

4、安装数据库  
su mysql  
cd /opt/mysql-5.6.27/scripts  
./mysql_install_db --user=mysql --basedir=/opt/mysql-5.6.27 --datadir=/opt/mysql-5.6.27/data  
exit  

5、修改配置文件  
cd /opt/mysql-5.6.27/support-files  
cp my-default.cnf /etc/my.cnf  
cp mysql.server /etc/init.d/mysql  
vim /etc/init.d/mysql          #若mysql的安装目录是/usr/local/mysql,则可省略此步  
修改文件中的两个变更值  
basedir=/opt/mysql-5.6.27  
datadir=/opt/mysql-5.6.27/data  

6、配置环境变量  
vi /etc/profile  
export MYSQL_HOME="/opt/mysql-5.6.27"  
export PATH="$PATH:$MYSQL_HOME/bin"  
保存退出  

7、添加到自启服务  
chkconfig --add mysql  
chkconfig mysql on  

8、启动  
service mysql start  

9、登录mysql及改密码与配置远程访问  
mysqladmin -u root password 'your_password'     #修改root用户密码  
mysql -u root -p     #登录mysql,需要输入密码  
mysql>GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'your_password' WITH GRANT OPTION;     #允许root用户远程访问  
mysql>FLUSH PRIVILEGES;     #刷新权限  
mysql>exit  

10、创建新用户并授权   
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
