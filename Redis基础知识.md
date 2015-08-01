1、Redis是一个开源的高性能键值对数据库

2、截止目前，Redis数据库支持的键值数据类型有：
> * 字符串类型 string
> * 散列类型 hash
> * 列表类型 list
> * 集合类型 set
> * 有序集合类型 zset

3、Redis数据库中所有的数据都存储在内存中，读写速度会很快，不过它也提供了对持久化的支持，可以将内存中的数据异步写入硬盘中，同时不影响提供服务

4、在性能上Redis是单线程模型，而Memcached支持多线程，在多核服务器上后者的性能更高一些

5、作为缓存系统，Redis可以限定数据占用的最大内存空间，在数据达到空间限制后可以按照一定的规则自动淘汰不需要的键

6、Redis的列表类型键可以用来实现队列，并且支持阻塞式读取，可以很容易地实现一个高性能的优先级队列，在更高层面，Redis还支持“发布/订阅”的消息模式，可以基于此构建聊天室等系统

7、Redis服务器的启动，默认启动端口为6379
```
在默认端口启动Redis服务器
$ redis-server

指定端口启动Redis服务器
$ redis-server --port 6380

指定配置文件启动
$ redis-server /path/to/redis.conf

指定配置文件启动，同时覆盖配置文件中的一些参数
$ redis-server /path/to/redis.conf --loglevel warning
```

8、Redis服务器的关闭，考虑到有可能正在讲内存中的数据同步到硬盘中，强行终止Redis进程可能会导致数据丢失，正确停止Redis的方式应该是向Redis发送SHUTDOWN命令，如
```
$ redis-cli SHUTDOWN
```

9、Redis客户端的连接
```
指定服务器地址和端口的方式
$ redis-cli -h 127.0.0.1 -p 6379

直接连接，其默认连接的主机为127.0.0.1，端口为6379
$ redis-cli
```

10、Redis运行时通过CONFIG SET命令可以在不重新启动Redis的情况下动态修改**部分**Redis配置
```
动态设置Redis的配置项
redis> CONFIG SET loglevel warning
OK

获取配置项信息,返回的第一行是配置项名，第二行是配置项的值
redis> CONFIG GET loglevel
1) "loglevel"
2) "warning"

```


11、获取目前数据库中已有的所有键，这个键会遍历整个Redis库，不建议在生产环境下使用
```
redis> KEYS *
```

12、Redis支持多数据库，每个数据库对外都是以一个从0开始的递增数字明明，Redis默认支持16个数据库，可以通过配置参数databases来修改这一数字，客户端与Redis建立连接后会自动选择0号数据库，不过可以随时通过使用SELECT命令更换数据库，如：
```
选择1号数据库
redi> SELECT 1
OK

在1号数据库下获取键foo的值
redis [1]> GET foo
(nil)
```

