 - 下载5.X的安装包：
```
CURL -L -O https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.2.2.tar.gz
```

 - 安装并执行：
```
tar -zxvf elasticsearch-5.2.2.tar.gz
./elasticsearch-5.2.2/bin/elasticsearch
```

 - 可能会出现如下错误：
```
cannot run elasticsearch as root
```

 - 这是出于系统安全考虑设置的条件。由于ElasticSearch可以接收用户输入的脚本并且执行，  
为了系统安全考虑， 建议创建一个单独的用户用来运行ElasticSearch

 - 创建elsearch用户组及elsearch用户
```
groupadd elsearch
useradd elsearch -g elsearch -p elasticsearch-5.2.2
```

 - 更改elasticsearch文件夹及内部文件的所属用户及组为elsearch:elsearch
```
chown -R elsearch:elsearch  elasticsearch-5.2.2
```
 - 切换到elsearch用户再启动
```
su elsearch 
cd elasticsearch-5.2.2/bin
./elasticsearch
```
 - 后台启动
```
nohup ./elasticsearch > ../logs/elasticsearch.log 2>&1 &
```


参考：  
[安装](https://endymecy.gitbooks.io/elasticsearch-guide-chinese/content/index.html)  
[root用户](https://my.oschina.net/topeagle/blog/591451?fromerr=mzOr2qzZ)  




