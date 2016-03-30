### 一、脚本
```
vim /opt/myshells/backupbd_test.sh

#!/bin/sh  
# 判断文件是否存在  
# link：www.mycompany.com
# date：2016/03/03  

#设置mysqldump路径
PATH=/bin:/sbin:/usr/bin:/usr/sbin:/usr/local/bin:/usr/local/sbin:/opt/mysql-5.6.29/bin

mysqlPath="/usr/backup/mysql" 
mysqlHistoryPath=$mysqlPath"/history" 
#判断mysql目录是否存在  
if [ ! -x "$mysqlPath" ]; then  
    echo "mysql folder is not exists."  
    cd /usr/backup  
    mkdir mysql   
    echo "mysql folder create success."   
fi 

#判断history目录是否存在
if [ ! -x "$mysqlHistoryPath" ]; then
    echo "history folder is not exists."
    cd $mysqlPath
    mkdir history
    echo "history folder create success."
fi
  
#切换到工作目录
cd ${mysqlPath}

#判断mysql里是否有日志文件
oldSqlFiles="backup-*.sql"
oldSqlFileSize=$(ls $oldSqlFiles 2> /dev/null | wc -l
if [ "$oldSqlFileSize" != "0" ]; then
    for file in ${oldSqlFiles}; do
        fileName=${file/%.sql/.zip}
        echo "fileName is : " ${fileName}
        zip ${mysqlHistoryPath}"/"${fileName} ${file}
        rm ${file}
        echo ${file} " move to " ${mysqlHistoryPath}
    done
fi
currTime=$(date +"%y%m%d%H%M%S")
newFile="backup-"${currTime}".sql"

mysqldump -uroot test > ${newFile}
echo "database:test backup success."
```
###二、crontab
```
vim /etc/crontab

#add by caoshuo at 20160303 for backup mysqldb
#每天早上6点备份一次数据库
0 6 * * * root /opt/myshells/backupdb_test.sh  

service crond restart
```
