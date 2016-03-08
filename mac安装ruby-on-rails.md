    1、安装rvm：curl -sSL https://get.rvm.io | bash -s stable  
    可能出现提示：Upgrading the RVM installation in /Users/cs/.rvm/  
    可以执行：source /Users/cs/.rvm/scripts/rvm 或者：source ~/.rvm/scripts/rvm
    再执行：rvm －v 可以显示版本号

    2、查看可安装版本：rvm list known和已安装版本rvm list  

    3、安装指定版本：rvm install 2.2.1  
    由于网络问题，中间可能会出现gems安装失败人情况，可以使用：rvm reinstall ruby－2.2.1 重新安装  

    4、安装成功后：ruby －v gem －v  

    5、更换源地址：gem sources --add https://ruby.taobao.org/ --remove https://rubygems.org/  
    查看指令：gem sources -l  

    6、创建gemset：rvm gemset create rails  
      rvm use 2.2.1@rails --default

    7、安装gem：gem install rails --no-ri --no-rdoc  
    跳过ri天doc文档，可以减少安装时间。如果需要安装bundler，则之行：gem install bundler  
    
    
 
    