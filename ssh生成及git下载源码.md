    1、$ssh-keygen -t rsa -C "youremail@example.com"  
      生成的文件会在~/.ssh/目录下。  
  
    2、将目录下的id_rsa.pub内容复制一份到git服务器的sshkeys里面。  
    
    3、使用git指令下载：git clone git@github.com:ddm/test.git  

    4、工程下载之后执行：rails s  
      这是可能会提示“不能找到某某”，请执行bundle intsall。那就执行试试。  

    5、由于用到了数据库，所以可能会提示pg或其他相关问题。  
      for Ubuntu systems: sudo apt-get install libpq-dev  
      on RHEL systems: yum install postgresql-devel  
      for Mac: brew install postgresql  

    6、还可能出现需要安装command line tools的要求，可以执行指令：  
      xcode-select --install  

    7、启动工程前应该先初始化数据库：rake db:migrate  
      此时可能会提示没有role之类的。需要创建用户及数据库，指令如下：  
      启动：pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start  
      创建用户：createuser username -P  
      创建库：createdb dbname -O username -E UTF8 -e

    8、再次rake，可能会提示：permission denied to create extension "uuid-ossp"  
      此时可以使用系统用户登陆pg：sudo -u username psql postgres  
      然后再执行：ALTER USER mydb_user WITH SUPERUSER;  
      
    9、还可能需要：rake bower:install。如果提示指令不对。则安装npm  
      brew install node会安装node和npm。  
      之后再：npm install bower -g 和 rake bower:install。

10、

手动创建rsa密钥及测试链接git服务器指令：  
git config --global user.name Charlie  
git config --global user.email charlie@qq.com  
git config --global --list   

ssh-keygen -b 2048 -t rsa -C "charlie@qq.com"  

ssh-agent bash  
ssh-add ~/.ssh/id_rsa  
clip < ~/.ssh/id_rsa.pub  

ssh -T git@gogs.jwops.cn  
yesy  





      