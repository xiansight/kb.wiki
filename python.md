# Python  

### 帮助文档  
[Python3.6官方开发文档手册](https://docs.python.org/3.6/)  

### 语言包  
* NLTK  
* Numpy  
NumPy是一个科学计算库。  
* pandas  
[官网](http://pandas.pydata.org),开源数据分析库。  

### 编程语法  
* 模块Modules  
一个模块就是一个文件,以.py结尾。  
  * 模块引用  
import fibo  
fibo.fib(1000)  
1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987  
fibo.__name__    //__name__是模块缺省的一个成员，其值为该模块的名字  
也可以通过另一种方式引用模块：  
from fibo import fib, fib2  
fib(500)   
  * 模块执行  
python3 fibo.py <arguments>  
  * 标准模块  
python解释器自带一些标准模块。import sys ，import builtins，  
  * dir()函数  
 dir(modulename)列出指定模块中所有的命名列表。dir()列出当前模块中所有的命名列表。  
  * 包Packages  
包是模块的路径，模块相当于java的类文件，包相当于java的包名。如下echo是模块名字。  
import sound.effects.echo  
sound.effects.echo.echofilter(input, output, delay=0.7, atten=4)  
或者  
from sound.effects import echo  
echo.echofilter(input, output, delay=0.7, atten=4)  
或者  
from sound.effects.echo import echofilter  
echofilter(input, output, delay=0.7, atten=4)  


