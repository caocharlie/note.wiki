**eclipse更改主题**  

1、Eclipse LUNA 之后的版本已经自带了一个黑色的主题。  
Window—>Preferences—>General—>Apperance选择主题为Dark  

2、配置代码编辑区的样式：  
如果不喜欢自带的样式，也可以自己去下载喜欢的主题。下载地址：eclipsecolorthemes.org  
选择一个自己喜欢的主题，然后进入下载。这里我选择Sublime Text2的主题进入。  
进入之后大概是这个样子，选择EPF文件下载。  
然后再项目区邮件—>import选择General—>Preferences  
选择之前下载的epf文件—>Finish  

**Eclipse插件配置**

如为特殊说明，配置方式均为link文件。
links文件夹在eclipse安装目录。里面存放所有的link文件。
link文件内容格式为：path=myplugins/xxx
插件的jar包保存在myplugins/xxx/eclipse/plugins文件夹中。

1、easyexplore
虽然路径和名称都是easyexplore，但实际使用的jar包是ExploreFS_1.0.0.jar。
不知道为什么，使用其他文件和路径名，就不能显示。

2、maven
需要同时在eclipse中进行maven的添加和本地maven库的关联。

配置完插件后，记得重启eclipse以使插件生效。

**设置eclipse的注释模板**

1、菜单位置：Window --> Preferences --> Java --> Code Style --> Code Templates

2、类注释
Comment ==> Types  
```
/**  
 * @ClassName: ${type_name}
 * @Description: ${todo}
 * @author email@sohu.com  
 * @date ${date} ${time}
 * @since V1.0 
 */
 ```
3、方法注释
Comment ==> Methods  
```
/**
 * @Title: ${enclosing_method}
 * @Description: ${todo}
 * ${tags}
 */
```
4、新文件的注释
Code ==> New Java File  
```
/**  
 * @ClassName: ${type_name}
 * @Description: ${todo}
 * @author email@sohu.com  
 * @date ${date} ${time} 
 * @since V1.0 
 */  
```
