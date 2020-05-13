一、Git工作流  
工作中，团队成员遵守的一种代码管理方案。常用的有以下4种：  

1.1、集中式工作流  
类似SVN，只有一个Master分支。  
合适个人开发者。  

1.2、功能开发工作流  
至少有2个分支，Master和Feature。  
Master分支不允许提交代码，只能从Feature合并。  
每个新功能或者bug都从Master分支拉取，开发完成后合并回Master，然后再进行测试。  
适合不太需要协作的团队和项目。  

1.3、Gitflow工作流  
有两个主要分支(Master、Develop)和多个辅助分支(Feature、Release、Hotfix)  
适合工程齐全、需要协作的团队和项目。  

1.3.1、Master分支：  
主分支，保持稳定，可以直接发布。  
不允许向这个分支提交代码，只允许Release分支和Hotfix分支向此分支Marge Request。  

1.3.2、Develop分支  
开发分支，相对稳定，保持最新。  
用于日常开发，包括代码优化、功能性开发  

1.3.3、Feature分支  
起源于develop分支，最终也会归于develop分支。  
用于下个迭代版本的功能特性开发  

1.3.4、Release分支  
起源于develop分支，最终归于“develop”或“master”分支。  
用于回归测试，bug修复  

1.3.5、Hotfix分支  
起源于master分支，最终归于“develop”或“master”分支。  
用于紧急修复上线版本的问题  

1.4、Forking工作流  
它有一个公开的中央仓库，其他贡献者可以Fork（克隆）这个仓库作为你自己的私有仓库，  
开源项目维护者可以直接往中央仓库push代码，而代码贡献者只能将代码push到自己的私有仓库，  
只有项目维护者接受代码贡献者往中央仓库发起的pull request才会真正合入。  

二、相关git指令  

2.1、工程初始化  
mkdir demo1
git init  

2.2、查看工作空间状态  
git status  

2.3、将指定文件增加到索引  
git add index.html 将指定文件提交到暂存区。  
git add . 他会监控工作区的状态树，使用它会把工作时的所有变化提交到暂存区，包括文件内容修改(modified)以及新文件(new)，但不包括被删除的文件。  
git add -u 他仅监控已经被add的文件（即tracked file），他会将被修改的文件提交到暂存区。add -u 不会提交新文件（untracked file）。（git add --update的缩写）  
git add -A 是上面两个功能的合集（git add --all的缩写）  

2.4、提交到本地仓库  
git commit -m "add index.html"  

2.5、连接并推送到远程仓库   
git remote add origin git@github.com:caocharlie/demo1.git    
git push [-u] origin master    

2.6、查看、创建、切换分支并检出代码  
git branch -a  
git fetch(用fetch命令更新remote索引)  
git checkout -b dev [origin/dev]    
git checkout -t origin/dev(等同于上面的指令)    
git checkout dev    

2.7、合并指定分支到当前分支   
git merge --no-ff -m "merge with dev" dev   

2.8、打标签并推送所有标签到远程    
git tag -a v1.0 -m "v1.0 develop"    
git push origin --tags    
git push origin :refs/tags/v1.0

2.9、删除分支  
git branch -r -d origin/branch-name    
git push origin :branch-name  

  

























