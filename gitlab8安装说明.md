### 写在前面
  这里执行的指令都是copy自[gitlab官网](https://about.gitlab.com/downloads)或者[gitlab中文网](http://www.gitlab.cc/downloads)。  

一、安装依赖  
```
sudo yum install curl policycoreutils openssh-server openssh-clients
sudo systemctl enable sshd
sudo systemctl start sshd
sudo yum install postfix
sudo systemctl enable postfix
sudo systemctl start postfix
sudo firewall-cmd --permanent --add-service=http
sudo systemctl reload firewalld
```
说明：  
1、安装postfix时可能会提示已经安装，但启动时出错，提示  
```
Job for postfix.service failed. See 'systemctl status postfix.service' and 'journalctl -xn' for details.
```
可能IPv6的问题，使用vim打开/etc/hosts文件，将里面关于的IPV6的设定注释掉后，启动成功。
```
#::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
```
