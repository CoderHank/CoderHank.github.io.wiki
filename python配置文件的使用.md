一些常量在不同地方都使用到，为了维护方便，我们一般要将它们聚集到一个地方进行维护，以下是两种常见做法

###1、将它们放在单独的python文件中

如新建一个config.py文件假如config.py中定义了常量PI=3.14，那么在其他模块可以通过如下导入要使用的常量：
```python
from config import PI
```
如果用户想修改PI的值，直接在config.py中修改即可

###2、使用标准库ConfigParser

它使用了一种相对合理的标准配置文件，它可以接受标准的Python赋值语法，如：
```python
 greeting = 'hello,world'
```

也可以采用下面这种赋值方式：

```
 greeting:hello,world
```
通过ConfigParser的方式，需要使用[files]或者[colors]这样的数据头将配置文件分为

几个区段(section)，名称可以随意设定，但需要将它们用方括号括起来

下面是一个简单的配置文件config.txt
```
[numbers]
PI:3.14159

[messages]
greeting:Welcome to the area calculation program!
question:Please enter the radius:
result_message:The area is:
```
下面是使用config.txt的程序
```python
from ConfigParser import ConfigParser

CONFIG_FILE = "config.txt"
config = ConfigParser()
#读取配置文件
config.read(CONFIG_FILE)

#获取messages区段的greeting常量信息，打印欢迎信息
print config.get('messages','greeting')

#读取配置文件中messages区段的question常量信息,提示输入
radius = input(config.get('messages','question') + ' ')

#读取配置文件中messages区段的result_message常量，打印结果信息（以,号结束，以在一行显示）
print config.get('messages','result_message'),

#读取numbers区段的PI,通过getfloat()将config的值转换为float类型
print config.getfloat('numbers','PI') * radius**2

```
注意：使用配置文件具有两面性，一方面，配置功能很有用，便于集中管理常量值，但对整个项目使用集中、共享的变量库会让项目的模块性下降




