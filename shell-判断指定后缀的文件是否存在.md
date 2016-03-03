    #方法一：  
    if ls *.c >/dev/null 2>&1;then  

    #方法二：  
    files=$(ls *.log 2> /dev/null | wc -l)  
    if [ "$files" != "0" ]; then
        #do something
    fi  

    #当使用mysqldump指令备份mysql数据库时，5.6之后的版本会提示不安全。   
    此时可以在my.cnf内指定，于是打开我的my.cnf，在[mysqldump]下增加：  
    user=root  
    password=root  