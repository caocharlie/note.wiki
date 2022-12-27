1、安装java7  
地址：http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html  
下载后直接安装。安装完成后可在命令行执行：java -version

2、安装eclipse  
地址：http://www.eclipse.org/downloads/packages/all  
可以选择一个成熟的版本进行下载。下载后的文件是tar.gz格式。  
使用tar -xzvf进行安装。安装完成后，可以将生成的eclipse应用拖拽到程序或者自己喜欢的地方。  

3、安装tomcat7  
地址：http://tomcat.apache.org/download-70.cgi#7.0.63  
选择一个tar.gz的包进行安装，同样使用tar -xzvf指令。  
安装之后，执行：bin/startup.sh或shutdown.sh启动或停止tomcat。  

4、安装maven3.3.3  
地址：http://maven.apache.org/download.cgi  
安装：http://maven.apache.org/install.html  
或者下载后，执行：tar -xzvf指令。解压到指定目录。  
然后再执行：export PATH=/Users/jfq002/dev-tools/apache-maven-3.3.3/bin:$PATH    
最好还是修改~/.zprofile文件。这样每次打开终端窗口都生效。    
安装之后，执行：mvn -v可查看安装情况。  
另，此时可以将<localRepository>修改为自定义的本地目录“/Users/jfq002/Documents/worksp4mvn”。    '
<localRepository>/Users/jfq002/Documents/worksp4mvn</localRepository>    

5、安装egit插件  
地址：http://download.eclipse.org/egit/updates/  
按此网站的说明进行安装。  
或者打开eclipse的Help > Install New Software... >点ADD，添加名称和上面的URL。  
之后一路全选和next，最后重启就可以了。  
配置帐号：  
Preferences > Team > Git > Configuration  
里面增加：user.name和user.email。  

6、安装git    
先安装homebrew：    
/bin/zsh -c "$(curl -fsSL https://gitee.com/cunkai/HomebrewCN/raw/master/Homebrew.sh)"      
如果出现Checksum mismatch的错误提示，是说ruby包的md5值不对，可以删除指定的ruby tar包。     
然后再执行一下homebrew的指令，比如：brew ls 就重新下载安装了。    
最后再安装git：brew install git。执行完成后试试git --version指令。能出来版本号就行了。    

7、总结：  
mac上安装看似简单于win7，但移植起来似乎不是很爽。
