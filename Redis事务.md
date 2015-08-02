Redis中事务(transaction)是一组命令的集合，事务同命令一样都是Redis的最小执行单位，一个事务中的命令要么都执行，要么都不执行

事务执行：
```
redis> MULTI
OK
redis> SADD "user:1:following" 2
QUEUED
redis> SADD "user:2:followers" 1
QUEUED
redis> EXEC
1) (integer) 1
2) (integer) 1

```

##当事务中的部分命令执行错误时，Redis会如何处理？
有两种原因会导致命令执行错误，语法错误和运行错误，两种错误下Redis的处理不同，分别来看
###1、语法错误
语法错误指命令不存在或命令参数的个数不对

> 对于这种情况，执行EXEC命令后Redis会直接返回错误，连语法正确的命令也不会执行

###2、运行错误
运行错误指在命令执行时出现的错误，比如使用散列类型的命令操作操作集合类型的键

> 对于这种错误，如果事务里的一条命令出现了运行错误，事务里其他的命令依然会继续执行（包括出错命令之后的命令）
Redis不支持回滚功能，要尽量避免出现运行错误

##WATCH命令
WATCH命令可以监控一个或多个键，一旦其中有一个键被修改（或删除），且不管修改的键是不是在接下来的事务中有用到，之后的事务就不会执行，监控一直持续到EXEC命令
```
redis> SET key 1
OK
redis> WATCH key
OK
redis> SET key 2
OK
redis> MULTI
OK
redis> SET key 3
QUEUED
redis> EXEC
(nil)
redis> GET key
"2"

```

> **由于WATCH命令的作用只是当被监控的键值被修改后阻止之后一个事务的执行，而不能保证其他客户端不修改这一键值，所以我们需要在EXEC执行失败后重新执行整个函数**

执行EXEC命令后会取消对所有键的监控，也可以通过**UNWATCH**命令来取消监控