 - 下载安装包：
```
curl -L -O https://artifacts.elastic.co/downloads/logstash/logstash-5.2.2.tar.gz
```
 - 安装：
```
tar -zxvf logstash-5.2.2.tar.gz
```
 - 根据官方指南在bin目录下创建logstash-simple.conf文件，内容如下：
```
input { stdin { } }
output {
  elasticsearch { hosts => ["localhost:9200"] }
  stdout { codec => rubydebug }
}
```
- 启动：
```
bin/logstash -f logstash-simple.conf
```

- 安装logstash-input-jdbc插件：
```
yum install gem
gem sources --add https://gems.ruby-china.org/ --remove https://rubygems.org/
gem sources -l
```
 - 修改Gemfile的数据源地址：
```
vim /**/logstash-5.2.2/Gemfile
source改为：https://gems.ruby-china.org/
```
 - 执行安装指令：
```
bin/logstash-plugin  install logstash-input-jdbc
```
 - 增加mysql的驱动到config目录下：
```
mysql-connector-java-5.1.40.jar
```
 - bin目录下增加conf文件
```
input {                                                                                                                                                                                   
    
    jdbc {
        jdbc_driver_library => "/**/logstash-5.2.2/config/mysql-connector-java-5.1.40.jar"
        jdbc_driver_class => "com.mysql.jdbc.Driver"
        jdbc_connection_string => "jdbc:mysql://127.0.0.1:3306/test"
        jdbc_user => "root"
        jdbc_password => "123456"
	jdbc_paging_enabled => "true"
	jdbc_page_size => "1000"
	statement_filepath => "/**/logstash-5.2.2/config/mysql2es/sync_data.sql"
        schedule => "* * * * *"
        type => "mysql"
    }
}

filter {
    json {
        source => "message"
        remove_field => ["message"]
    }
}

output {
    elasticsearch {
        hosts => ["127.0.0.1:9200"]
        index => "test1"
        document_id => "%{id}"
    }
    stdout {
        codec => json_lines
    }
}
```
 - bin目录下增加sql文件
```
select 
    id, name
from 
    course 
```
 - 使用新建的conf文件启动logstash
```
nohup ./logstash -f xxx.conf > ../logs/logstash.log 2>&1 &
```

参考：  
[利用logstash的logstash-input-jdbc插件实现mysql增量导入ES的介绍](http://www.bbsmax.com/A/nAJv9BAYzr/)  
[ElasticSearch5+logstash的logstash-input-jdbc实现mysql数据同步](http://blog.csdn.net/yeyuma/article/details/50240595)  
[logstash input jdbc连接数据库](http://www.cnblogs.com/licongyu/p/5383334.html)  