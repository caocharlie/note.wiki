1、安装必备工具：  
	
$ yum -y install gcc gcc-c++ autoconf automake  
 
$ yum -y install zlib zlib-devel openssl openssl-devel pcre-devel  

说明：  

pcre: 用来作地址重写的功能。  

zlib：nginx 的gzip模块,传输数据打包，省流量（但消耗资源）。  

openssl：提供ssl加密协议。   

2、Nginx编译安装：  

下载Nginx：http://nginx.org/en/download.html  

解压：  
	
$ tar -zxvf nginx-1.9.7.tar.gz  
 
$ cd nginx-1.9.7/  

3、设置一下配置信息  

./configure --prefix=/opt/nginx-1.9.7   

4、编译和安装  

make && make install  

5、启动操作  

/opt/nginx-1.9.7/sbin/nginx (/opt/nginx-1.9.7/sbin/nginx -t 查看配置信息是否正确)  


6、停止操作  

停止操作是通过向nginx进程发送信号（什么是信号请参阅linux文 章）来进行的  
步骤1：查询nginx主进程号  
ps -ef | grep nginx  
在进程列表里 面找master进程，它的编号就是主进程号了。  
步骤2：发送信号  
从容停止Nginx：kill -QUIT 主进程号  
快速停止Nginx：kill -TERM 主进程号  
强制停止Nginx：pkill -9 nginx  
另外， 若在nginx.conf配置了pid文件存放路径则该文件存放的就是Nginx主进程号，如果没指定则放在nginx的logs目录下。  
有了pid文件，我们就不用先查询Nginx的主进程号，而直接向Nginx发送信号了，命令如下：  
kill -信号类型 '/opt/nginx-1.9.7/logs/nginx.pid'  


7、平滑重启  
如果更改了配置就要重启Nginx，要先关闭Nginx再打开？不是的，可以向Nginx 发送信号，平滑重启。  
平滑重启命令：kill -HUP 住进称号或进程号文件路径  

或者使用  

/opt/nginx-1.9.7/sbin/nginx -s reload  

最后：  

参考：http://my.oschina.net/liucao/blog/470241
