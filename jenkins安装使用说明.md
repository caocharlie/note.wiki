首先，我们从Jenkins官方网站https://jenkins.io/下载最新的war包。  
虽然Jenkins提供了Windows、Linux、OS X等各种安装程序，但是，这些安装程序都没有war包好使。  
只需要运行命令： java -jar jenkins.war  
  
启动成功后，会指定/root/.jenkins目录为jenkins的根目录。  
初始的账号和密码会在users文件夹的config.xml文件中。  
123456加密后： #jbcrypt:$2a$10$MiIVR0rr/UhQBqT.bBq0QehTiQVqgNpUGyWW2nJObaVAM/2xSQdSq  
修改 /users/admin/comfig.xml 文件后，保存重新启动Jenkins程序。  
再以用户名admin 密码123456 成功登录。  
  
进入“系统管理”-“全局工具配置”，依次配置“JDK”，“GIT”，“MAVEN”。  
  
插件“Generic Webhook Trigger”  
进入“系统管理”-“插件管理”，可安装或更新。  
“Generic Webhook Trigger”的回调URL规则：  
http://jenkins帐号:jenkins密码@jenkinsIP:jenkinsPort/generic-webhook-trigger/invoke  




