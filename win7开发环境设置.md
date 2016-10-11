**一、为减少因环境不同，而导致开发中出现各类奇葩问题，故统一开发环境及配置**


**二、开发环境说明**
所有开发工具都解压缩安装在"E:\dev-tools"目录下。

1、JDK
版本：jdk1.7.0_75 64位
存盘路径：E:\dev-tools\java\jdk1.7.0_75

2、Eclipse JEE
版本：Mars 64位
存盘路径：E:\dev-tools\eclipse

3、Tomcat 
版本：7.0.64 64位
存盘路径：E:\dev-tools\apache-tomcat-7.0.64

4、Maven
版本：3.2.1
存盘路径：E:\dev-tools\apache-maven-3.2.1

5、MySQL
版本：5.6.26 64位
存盘路径：E:\dev-tools\mysql-5.6.26-winx64


**三、java环境变量设置**

1、打开我的电脑--属性--高级--环境变量 

2、新建系统变量 JAVA_HOME 和 CLASSPATH 
变量名：JAVA_HOME 
变量值：E:\dev-tools\java\jdk1.7.0_75
变量名：CLASSPATH 
变量值：.;%JAVA_HOME%\lib\dt.jar;%JAVA_HOME%\lib\tools.jar;

3、在Path后追加：“;%JAVA_HOME%\bin;%JAVA_HOME%\jre\bin”

4、在CMD中执行 java -version指令，会出现如下内容。
java version "1.7.0_75"
Java(TM) SE Runtime Environment (build 1.7.0_75-b13)
Java HotSpot(TM) 64-Bit Server VM (build 24.75-b04, mixed mode)


**四、maven环境变量配置**

1、新建系统变量：M2_HOME
变量名：M2_HOME
变量值：E:\dev-tools\apache-maven-3.2.1
注意这里不含bin的路径。

2、在Path后追加：“;%M2_HOME%\bin”，注意这里到bin目录

3、在CMD中执行 mvn -v指令，会出现如下内容。
Apache Maven 3.2.1 (ea8b2b07643dbb1b84b6d16e1f08391b666bc1e9; 2014-02-15T01:37:52+08:00)
Maven home: E:\dev-tools\apache-maven-3.2.1
Java version: 1.7.0_75, vendor: Oracle Corporation
Java home: E:\dev-tools\java\jdk1.7.0_75\jre
Default locale: zh_CN, platform encoding: GBK
OS name: "windows 7", version: "6.1", arch: "amd64", family: "windows"

4、修改maven的工作空间
打开maven安装目录conf下的settings.xml文件，修改本地资源库地址：<localRepository>E:\workspace4mvn</localRepository>


**五、Eclipse插件配置**

如为特殊说明，配置方式均为link文件。
links文件夹在eclipse安装目录。里面存放所有的link文件。
link文件内容格式为：path=myplugins/xxx
插件的jar包保存在myplugins/xxx/eclipse/plugins文件夹中。

1、easyexplore
虽然路径和名称都是easyexplore，但实际使用的jar包是ExploreFS_1.0.0.jar。
不知道为什么，使用其他文件和路径名，就不能显示。

2、maven
需要同时在eclipse中进行maven的添加和本地maven库的关联。

配置完插件后，记得重启eclipse以使插件生效。

**六、安装MySQL**

1、修改MYSQL配置文件
打开mysql的my-devault.ini，在最下面添加如下内容：  
port = 3306  
basedir="E:/dev-tools/mysql-5.6.26-winx64"  
datadir="E:/dev-tools/mysql-5.6.26-winx64/data"  
character-set-server=utf8  
default-storage-engine=INNODB  

ps:如果是5.7及以上版本，可能需要使用以下指令生成data目录  
mysqld --initialize-insecure --user=mysql

2、安装MYSQL服务
以管理员身份运行cmd（一定要用管理员身份运行，不然权限不够）
执行指令：“cd E:\dev-tools\mysql-5.6.26-winx64\bin”和“e:”进入mysql的bin目录。
然后执行：“mysqld -install”。如果成功，会出现“Service successfully installed.”的字样。

3、启动MYSQL服务
net start mysql
如果成功，会出现如下内容：
MySQL 服务正在启动 .
MySQL 服务已经启动成功。

**七、设置eclipse的注释模板**

1、菜单位置：Window --> Preferences --> Java --> Code Style --> Code Templates

2、类注释
Comment ==> Types  
```
/**  
 * @ClassName: ${type_name}
 * @Description: ${todo}
 * @author email@sohu.com  
 * @date ${date} ${time}
 * @since V1.0 
 */
 ```
3、方法注释
Comment ==> Methods  
```
/**
 * @Title: ${enclosing_method}
 * @Description: ${todo}
 * ${tags}
 */
```
4、新文件的注释
Code ==> New Java File  
```
/**  
 * @ClassName: ${type_name}
 * @Description: ${todo}
 * @author email@sohu.com  
 * @date ${date} ${time} 
 * @since V1.0 
 */  
```