在python中，print语句算是一种最简单的日志记录形式，可以通过将print流重定向到log文件，使用方式如下：
```python
log = open('logfile.txt','w')

#省略代码
.....

print >> log, ('Downloading file from URL %s' % url)
text = urllib.urlopen(url).read()
print >> log, 'File downloaded successfully'
```
在实际项目中，一般使用标准库中的logging模块，它的用法也很简单，如下：
```python
import logging
#配置日志level为INFO，mylog.log为日志文件
logging.basicConfig(level=logging.INFO, filename='mylog.log')
logging.info('Starting program')
logging.info('Trying to divide 1 by 0)
print 1 / 0
logging.info('The division succeeded')
logging.info('Exit program')

```
运行上述程序，如下信息会出现在mylog.log里面
```
INFO:root:Starting program
INFO:root:Trying to divide 1 by 0
```

