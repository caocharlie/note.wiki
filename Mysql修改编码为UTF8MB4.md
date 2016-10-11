1.检查字符集  
`SHOW VARIABLES WHERE Variable_name LIKE 'character\_set\_%' OR Variable_name LIKE 'collation%';`  

2.修改my.cnf  
`## add by xxx at 20151218`  
`[client]`  
`default-character-set = utf8mb4`  

`[mysql]`  
`default-character-set = utf8mb4`  
`##dump时使用`  
`[mysqldump]`  
`user=root`  
`password=dbroot`  

`[mysqld]`  
`##忽略客户端字符集设置，不论客户端是何种字符集，都按照init_connect中的设置进行使用`  
`character-set-client-handshake = true`  
`character-set-server = utf8mb4`  
`collation-server = utf8mb4_unicode_ci`  
`init_connect='SET NAMES utf8mb4'`  
`max_allowed_packet = 50M`  

3.修改数据库字符集  
`ALTER DATABASE db_name CHARACTER SET = utf8mb4 COLLATE = utf8mb4_unicode_ci;`  

修改表字符集  
`ALTER TABLE table_name CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`  

修改字段字符集  
`ALTER TABLE table_name CHANGE column_name column_name VARCHAR(191) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;`  


4.查看数据库编码  
`SHOW CREATE DATABASE db_name;`

查看表编码  
`SHOW CREATE TABLE tbl_name;`

查看字段编码  
`SHOW FULL COLUMNS FROM tbl_name;`

5.修改jdbc配置文件  
`url=jdbc:mysql://127.0.0.1:3306/test?useUnicode=true&allowMultiQueries=true`