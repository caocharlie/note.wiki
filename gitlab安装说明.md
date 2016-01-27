一、准备及安装

1、下载和安装

useradd  abc   

随便添加一个普通用户，别添加git用户，查看/etc/passwd文件，如果发现其中有git用户，用userdel命令删除，接下来用新添加的用户完成下列操作：

curl -O https://downloads-packages.s3.amazonaws.com/centos-7.0.1406/gitlab-7.4.3_omnibus.5.1.0.ci-1.el7.x86_64.rpm

或者直接用迅雷下载上面的链接。然后执行如下命令：sudo yum install git.x86_64

sudo yum install openssh-server

sudo systemctl enable sshd

sudo systemctl start sshd

sudo yum install postfix

sudo systemctl enable postfix

sudo systemctl start postfix

sudo rpm -i gitlab-7.4.3_omnibus.5.1.0.ci-1.el7.x86_64.rpm



2、配置并启动

sudo gitlab-ctl reconfigure

sudo firewall-cmd --permanent --add-service=http # open up the firewall for HTTP and SSH requests

sudo systemctl reload firewalld


二、可能出现的问题：

1、今天配邮件服务器，service postfix start总是FAILED.

最后没办法
vi /etc/postfix/main.cf
发现配置为：
inet_interfaces = localhost
inet_protocols = all
改成：
inet_interfaces = 127.0.0.1 #只能接受内部邮件，其它邮件不接受
inet_protocols = all
然后重启服务就好了，特此记录！

2、执行mail输出错误信息

sendmail: fatal: parameter inet_interfaces: no local interface found for ::1

原因是神马给忘了，记得是跟IPv6有关，解决办法就是让postfix只用IPv4。
打开文件：/etc/postfix/main.cf
把
inet_protocols = all
改成
inet_protocols = ipv4
完了之后执行
service postfix restart

3、gitlab-ctl reconfigure 报错（raise "External URL must include a FQDN"）

是因为/etc/gitlab/gitlab.rb文件中的内容是：
external_url 'hostname'
将其修改为：
external_url='hostname'
即可，只需要在原来的配置项中添加个 ‘=’ 即可，为了避免域名引起的问题，也可以直接配置ip，如下所示：
external_url='192.168.1.49'。

4、修改配置文件，改变工程生成的URL

/var/opt/gitlab/gitlab-rails/etc/gitlab.yml
/var/opt/gitlab/gitlab-rails/etc/resque.yml
/var/opt/gitlab/gitlab-rails/etc/database.yml
/var/opt/gitlab/gitlab-shell/config.yml



三、使用过程的问题

1、有分析但不能合并
可以执行以下指令：
cd /opt/gitlab
./bin/gitlab-rake cache:clear

2、ps -ef|grep gitlab 查看软件安装目录