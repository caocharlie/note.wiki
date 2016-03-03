#方法一：  
if ls *.c >/dev/null 2>&1;then  

#方法二：  
files=$(ls *.log 2> /dev/null | wc -l)  

if [ "$files" != "0" ] ;  

then  