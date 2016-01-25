对于官网没有的jar包，maven向本地仓库导入jar包用如下命令   
mvn install:install-file  
-DgroupId=包名  
-DartifactId=项目名  
-Dversion=版本号  
-Dpackaging=jar  
-Dfile=jar文件所在路径  
例如：  
1、将pinyin4j-2.5.0.jar文件放在“E:\workspace4lib”目录下（该目录任意）  

2、执行指令：mvn install:install-file  -Dfile=E:\workspace4lib\pinyin4j-2.5.0.jar -DgroupId=net.sourceforge.pinyin4j -DartifactId=pinyin4j -Dversion=2.5.0 -Dpackaging=jar  -DgeneratePom=true -DcreateChecksum=true  

3、增加pom.xml文件配置： 
Xml代码  

`<dependency>`   
    `<groupId>net.sourceforge.pinyin4j</groupId\>`  
    `<artifactId>pinyin4j</artifactId>`  
    `<version>2.5.0</version>`  
`</dependency>`  
