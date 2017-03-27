1. 安装elasticsearch

 - 下载zip包，之后解压缩到本地
 - 执行bin下的elasticsearch.bat
 
 2. 安装logstash

 - 下载zip包，之后解压缩到本地
 - 按官方说明，在bin下创建logstash-simple.conf文件
 - 打开cmd，进入安装后的bin目录，执行“logstash -f logstash-simple.conf”

 3. 安装logstash的插件logstash-input-jdbc
 
 - 找到根目录的Gemfile文件，更改source 为"https://gems.ruby-china.org"
 - 打开cmd，进入bin目录，执行“logstash-plugin install logstash-input-jdbc”
 - 这时候可能会出错，显示为证书有问题。因为是windows环境，所以需要安装证书。
首先在这里下载证书 http://curl.haxx.se/ca/cacert.pem, 
然后再环境变量里设置 SSL_CERT_FILE 这个环境变量，并指向 cacert.pem文件。
或者cmd里执行“set SSL_CERT_FILE=C:\path\to\cacert.pem”

参考：  
[源自github上的前辈们的解决方案](https://gist.github.com/fnichol/867550)  
