1、文件转码
iconv -f utf-8 -t gb2312 1.txt > 2.txt  
2、RHLE7/centos7 默认安装防火墙为 firewall  
开关服务   
`systemctl start firewalld.service`  
`systemctl stop firewalld.service`  

应急模式：断网  
`firewall-cmd  --panic-on`  开启  
`firewall-cmd  --panic-off` 关闭  
`firewall-cmd --list-services`  查看所有服务  
firewall-cmd 
命参参数  
--list      -all，-service  
--status  状态  
--reload  重新加载防火墙配置文件  
--get-zones 获取支持的区域列表  
--get-service  获取所有支持的服务  

例子:  
添加端口  
`firewall-cmd  --permanent --zone=public --add-port=80/tcp`  
添加服务  
`firewall-cmd --add-service=dhcp`  
端口映射  
`firewall-cmd --permanent --add-forward-port=port=33:proto=tcp:toport=22:toaddr=172.16.7.8`  
`{:toport=<port>[-<port>]}  | :toaddr=<address>|   {:toport=<port>[-<port>]:totoaddr=<address>}`  

软链文件上传和下载的目录  
`ln -s /usr/local/university/upload/ /usr/local/apache-tomcat-7.0.63/webapps/university/assets/upload`  
