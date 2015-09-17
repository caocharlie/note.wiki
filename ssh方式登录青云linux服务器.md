1、在青云中将自己的 ssh key 加入到服务器的 root 用户中  
登录青云后，选择：安全—>SSH密钥。点创建，使用已有公钥生成一个自己的SSH密钥。  
之后在密钥列表选中自己的密钥，点击加载到需要登录的服务器。  
这时，青云会在linux服务器root用户的.ssh目录的authorized_keys文件中添加自己的公钥。  

2、使用ssh root@ip登录linux服务器，可以查看自己的公钥是否添加到对应的文件中。  
执行su deploy，切换用户。执行 cd ~/.ssh/进入密钥保存目录，执行vi authorized_keys，  
打开deploy用户的密钥文件，将自己的公钥添加进去。  

3、之后退出，就可以退出用deploy用户登录。  