### 写在前面
  这里执行的指令都是copy自[gitlab官网](https://about.gitlab.com/downloads)或者[gitlab中文网](http://www.gitlab.cc/downloads)。  
卸载旧版本gitlab  
```
rpm -qa | grep -i gitlab
gitlab-ce-7.14.3-ce.1.el7.x86_64
rpm -e --nodeps gitlab-ce-7.14.3-ce.1.el7.x86_64
rpm -qa | grep -i gitlab
ps -ef|grep gitlab
可能会有日志和剩余文件残留，可以手动删除
find / -name gitlab
```

###一、安装依赖  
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
1、安装postfix时可能会提示已经安装，但启动时出错，提示:
Job for postfix.service failed. See 'systemctl status postfix.service' and 'journalctl -xn' for details.  
可能IPv6的问题，使用vim打开/etc/hosts文件，将里面关于的IPV6的设定注释掉后，启动成功。  
```
#::1         localhost localhost.localdomain localhost6 localhost6.localdomain6  
```
2、重启防火墙可能会提示未启动。  
此时可以先使用start启动防火墙，再执行add-service，之后再reload即可。  

###二、下载gitlab安装包  
指令1：  
```
curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash
sudo yum install gitlab-ce
```
指令2：
```
curl -LJO https://mirror.tuna.tsinghua.edu.cn/gitlab-ce/yum/el7/gitlab-ce-8.6.2-ce.0.el7.x86_64.rpm
rpm -i gitlab-ce-8.6.2-ce.0.el7.x86_64.rpm
```
说明：
1、执行指令1时，不管是按照官网还是中文网都显示连接超时或者404，所以采用网站推荐的第二种方法，即指令2的方式。  
2、指令2去掉的url后面的download，理由未知，原因是加上download每次都下载失败。  

###三、安装并配置gitlab
`sudo gitlab-ctl reconfigure`  
说明：  
1、安装后的位置应该是：/opt/gitlab  
2、安装后可以使用以下帐号登录：root/5iveL!fe  

###四、配置工程生成的url和监听端口的配置文件如下：
```
/var/opt/gitlab/gitlab-rails/etc/gitlab.yml
/var/opt/gitlab/gitlab-rails/etc/resque.yml
/var/opt/gitlab/gitlab-rails/etc/database.yml
/var/opt/gitlab/gitlab-shell/config.yml
```
重启指令：`gitlab-ctl restart`   

###五、使用腾讯企业邮发邮件(7.5版本以后适用，不过我测试的时候有各种问题)
`vim /etc/gitlab/gitlab.rb`  

修改上面的文件，内容如下：
```
gitlab_rails['smtp_enable'] = true
gitlab_rails['smtp_address'] = "smtp.exmail.qq.com"
gitlab_rails['smtp_port'] = 25
gitlab_rails['smtp_user_name'] = "发送邮件的帐号"
gitlab_rails['smtp_password'] = "发送邮件帐号的密码"
gitlab_rails['smtp_domain'] = "smtp.qq.com"
gitlab_rails['smtp_authentication'] = :plain
gitlab_rails['smtp_enable_starttls_auto'] = true

gitlab_rails['gitlab_email_from'] = "与发送邮件的帐号相同"
user["git_user_email"] = "与发送邮件的帐号相同"
```

###六、GitLab头像无法正常显示  
原因：gravatar被墙  
解决办法：  
编辑 /etc/gitlab/gitlab.rb，将  
`#gitlab_rails['gravatar_plain_url'] = 'http://www.gravatar.com/avatar/%{hash}?s=%{size}&d=identicon'`  

修改为：  
`gitlab_rails['gravatar_plain_url'] = 'http://gravatar.duoshuo.com/avatar/%{hash}?s=%{size}&d=identicon'`  

然后在命令行执行：
```
sudo gitlab-ctl reconfigure 
sudo gitlab-rake cache:clear RAILS_ENV=production
```
###备注
1、有分支但不能合并，可以执行以下指令：  
`/opt/gitlab/bin/gitlab-rake cache:clear`  

