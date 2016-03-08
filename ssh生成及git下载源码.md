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

      
