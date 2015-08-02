##字符串类型(string)
字符串类型是Redis中最基本的数据类型，它能存储任何形式的字符串，包括二进制数据，可以用其存储用户的邮箱、JSON对象甚至是一张图片，一个字符串键允许存储的数据的最大容量是512MB（3.0版本后可能会放宽限制）

**命令**
```
1、设置greeting键的值为hello
redis> SET greeting hello
OK

2、获取greeting的值
redis> GET greeting
"hello"

3、递增数字
redis> INCR num
integer(1)

redis> INCR num
integer(2)

4、递减数字
redis> DECR num
integer(1)

5、带步长的递增
redis> INCR num 2
integer(3)

6、带步长的递减
redis> DECR num 2
integer(1)

7、向尾部追加值
redis> SET greeting hello
OK
redis> APPEND greeting " hank"
integer(10)
redis> GET greeting
"hello hank"

8、获取字符串长度
redis> STRLEN greeting
(integer) 10

9、同时获得/设置多个键值
redis> MSET key1 v1 key2 v2 key3 v3
OK
redis> GET key2
"v2"
redis> MGET key1 key3
1) "v1"
2) "v3"

redis> EXISTS key1
(integer) 1
redis> EXISTS key4
(integer) 0

```
Redis对于键的命名并没有强制的要求，比较好的实践是用“对象类型:对象ID:对象属性来命名一个键，如使用键user:1:friends来存储ID为1的用户的好友列表

**生成自增ID**

如果将文章的信息存在Redis数据库中，那么怎样为每篇文件生成一个唯一ID呢？
```
不能像关系数据库那样，将该字段设为AUTO_INCREMENT来达到目的，Redis采用另一种模式来实现：
对于每一类对象使用名为对象类型（复数形式）:count的键(如users:count)来存储当前类型对象
的数量，每增加一个新对象时调用INCR命令递增该键值

```

##散列类型(hash)
散列类型的键值是一种字典结构，其存储了字段(field)和字段值的映射，但字段值只能为字符串，一个散列类型键可以包含至多2^32 - 1个字段

散列类型适合存储的对象：使用对象类别和ID构成键名，使用字段表示对象的属性，而字段值则存储属性值。比如要存储ID为2的汽车对象，可以分别使用color、name和price 3个字段来存储该汽车的颜色、名称和价格，存储结构如图所示：
![hash存储结构示例图](https://github.com/CoderHank/CoderHank.github.io/blob/master/images/hash_example_1.png)

**命令**
```
HSET key field value
HGET key field
HMSET key field value [field1 value1 ...]
HMGET key field [field1 field2 ...]
HGETALL key
HEXISTS key field
HINCREBY key field increment
HDEL key field [field1 field2 ...]

只获取key键的所有字段
HKEYS key
只获取key键的所有字段值
HVALS key
获取key键的字段数量
HLEN key

HSETNX命令和HSET命令类似，不同点在于如果字段已存在，HSETNX不做任何操作
HSETNX key field value

redis> HSET car price 500
(integer) 1

HSET命令不区分插入和更新操作，field不存在则构建，存在则更新其值
redis> HSET car name BMW
(integer) 1

redis> HGET car name
"BMW"

redis>HMGET car price name
1) "500"
2) "BMW"

redis> HGETALL car
1) "price"
2) "500"
3) "name"
4) "BMW"

redis> HEXISTS car model
(integer) 0
redis> HSET car model c200
(integer) 1
redis> HEXISTS car model
(integer) 1

```

##列表类型(list)
列表类型可以存储一个有序的字符串列表，常用的操作是向列表两端添加元素，或者获得列表的某一个片段。列表类型内部是使用双向链表实现的，所以向列表两端添加元素的实践复杂度为O（1），获取越接近两端的元素速度就越快，不过使用链表的代价是通过索引访问元素比较慢，借助列表类型，Redis还可以作为队列使用。一个列表类型键最多能容纳2^32 - 1个元素

**命令**
```
1、向列表两端增加元素
LPUSH key value [value1 value2 ...]
RPUSH key value [value1 value2 ...]

redis> LPUSH numbers 1
(integer) 1
redis> LPUSH numbers 2 3
(integer) 3
redis> RPUSH numbers 4 5
(integer) 5

2、向列表两端弹出元素
LPOP key
RPOP key

redis> LPOP numbers
"3"
redis> RPOP numbers
"5"

3、获取列表中元素个数
LLEN key

redis> LLEN numbers
(integer) 3

4、获取列表片段
LRANGE key start stop

redis> LRANGE numbers 0 2
1) "2"
2) "1"
3) "4"

5、LRANGE支持负索引，-2表示最右边第二个元素，-1表示最右边第一个元素
redis> LRANGE numbers -2 -1
1) "1"
2) "4"

redis> LRANGE numbers 0 -1
1) "2"
2) "1"
3) "4"

6、删除列表中指定的值
LREM key count value
LREM命令会删除列表前count个值为value的元素，返回值是实际删除的元素个数，
根据count值不同，执行方式如下：
1）当count>0时，LREM命令会从列表左边开始删除前count个值为value的元素
2）当count<0时，LREM命令会从列表右边开始删除前|count|个值为value的元素
3）当count=0时，LREM命令会删除所有值为value的元素

redis> LREM numbers -1 1
(integer) 1
redis> LRANGE numbers 0 -1
1) "2"
2) "4"

7、获得/设置指定索引的元素值
LINDEX key index
LSET key index value

redis> LINDEX numbers 0
"2"
redis> LINDEX numbers -1
"4"
redis> LSET numbers 1 7
OK
reids> LINDEX numbers 1
"7"

8、只保留列表指定片段
LTRIM key start end
该命令可以删除指定索引范围之外的所有元素

redis> LTRIM numbers 1 1
OK
reids> LRANGE numbers 0 -1
1) "2"

9、向列表中插入元素
LINSERT key BEFORE|AFTER pivot value
该命令会在列表中从左到右查找值为pivot的元素，然后根据第二个参数来决定将value插入该元素的前面还是后面

reids> LRANGE numbers 0 -1
1) "2"
redis> LINSERT numbers AFTER 2 3
(integer) 2
reids> LRANGE numbers 0 -1
1) "2"
2) "3"
redis> LINSERT numbers BEFORE 2 1
(integer) 3
redis> LRANGE numbers 0 -1
1) "1"
2) "2"
3) "3"

10、将元素从一个列表转到另外一个列表
RPOPLPUSH source destination
该命令会先从source列表的右边弹出一个元素，然后将其加入到destination列表的左边并返回这个元素的值，
整个过程是原子的，当source和destination相同时，RPOPLPUSH命令会不断地将队尾的元素移到队首

redis> RPOPLPUSH numbers numbers
"3"
redis> LRANGE numbers 0 -1
1) "3"
2) "1"
3) "2"


```

##集合类型(set)
在集合中每个元素都是不同的，且没有顺序，一个集合类型键可以存储至多2^32 - 1个字符串，集合类型在Redis内部是使用值为空的散列表(hash table)实现的，所以这些操作的实践复杂度都是O（1），多个集合类型键之间可以进行并集、交集和差集的运算

**命令**
```
1、增加/删除元素
SADD key member [member1 member2 ...]
SREM key member [member1 member2 ...]

如果键不存在则会自动创建，如果已存在则会忽略
redis> SADD letters a
(integer) 1
redis> SADD letters a b c
(integer) 2
redis> SREM letters c d
(integer) 1

2、获得集合中的所有元素
SMEMBERS key

redis> SMEMBERS letters
1) "b"
2) "a"

3、判断元素是否在集合中
SISMEMBER key member

值存在返回1，不存在或键不存在返回0
redis> SISMEMBER letters a
(integer) 1
redis> SISMEMBER letters d
(integer) 0

4、集合间运算
差集
SDIFF key [key1 key2 ...]
交集
SINTER key [key1 key2 ...]
并集
SUNION key [key1 key2 ...]

redis> SADD setA 1 2 3
(integer) 3
redis> SADD setB 2 3 4
(integer) 3
redis> SDIFF setA setB
1）"1"
redis> SDIFF setB setA
1) "4"
redis> SINTER setA setB
1) "2"
2) "3"
redis> SUNION setA setB
1) "1"
2) "2"
3) "3"
4) "4"

5、获得集合中元素个数
SCARD key

redis> SMEMBERS letters
1) "b"
2) "a"
redis> SCARD letters
(integer) 2

6、进行集合运算并将结果存储
SDIFFSTORE destination key [key1 key2 ...]
SINTERSTORE destination key [key1 key2 ...]
SUNIONSTORE destination key [key1 key2 ...]
这些命名和SDIFF,SINTER和SUNION功能相同，只是它们会将结果保存到destination键中

7、随机获得集合中的元素
SRANDMEMBER key [count]
不指定count时，随机获取一个元素，当指定count时，如果count为正数，返回count个不重复元素
如果count为负数，返回|count|个可能存在重复的元素

8、从集合中弹出一个元素
SPOP key
该命令会从集合中随机选择一个元素弹出

redis> SPOP letters
"b"


```

##有序集合类型(sorted set)
有序集合使得我们不仅可以完成插入、删除和判断元素是否存在等集合类型支持的操作，还能够获得分数最高（或最低）的前N个元素、获得指定分数范围内的元素等相关操作，虽然集合中每个元素都是不同的，但是它们的分数却可以相同

有序集合和列表类型的相同点：
1、二者都是有序的
2、二者都可以获得某一范围的元素

有序集合和列表类型的不同点：
1、列表类型通过链表实现，获取靠近两端的数据极快，而当元素增多后，访问中间数据的速度会较慢，比较适合实现“新鲜事”、“日志”这样很少访问中间元素的应用
2、有序集合类型是使用散列表和跳跃表(Skip list)实现的，所以即使读取位于中间部分的数据速度也很快（O(log(N)))
3、列表中不能简单地调整某个元素的位置，但是有序集合可以（通过更改这个元素的分数）
4、有序集合要比列表类型更耗内存

**命令**
```
1、增加元素
ZADD key score member [score1 member1 ...]
该命令向有序集合加入一个元素和该元素的分数，如果该元素已经存在则会用新的分数替换原有的分数
返回值为新加入集合中的元素个数，分数不仅可以是整数，还支持双精度浮点数，+inf和-intf分别
表示正无穷和负无穷

redis> ZADD scoreboard 89 Tom 67 Peter 100 David
(integer) 3
redis> ZADD scoreboard 76 Peter
(integer) 0


2、获得元素的分数
ZSCORE key member

redis> ZSCORE scoreboard Tom
"89"

3、获得排名在某个范围的元素列表
ZRANGE key start stop [WITHSCORES]
该命令会按照元素分数大小的顺序返回索引从start到stop之间的元素（包括两端元素）
索引部分规则和LRANGE命令相同
redis> ZRANGE scoreboard 0 2
1) "Peter"
2) "Tom"
3) "David"
redis> ZRANGE scoreboard 1 -1
1) "Tom"
2) "David"
redis> ZRANGE scoreboard 0 -1 WITHSCORES
1) "Peter"
2) "76"
3) "Tom"
4) "89
5) "David"
6) "100"

ZREVRANGE key start stop [WITHSCORES]
该命令与ZRANGE命令相同，不同在于按照元素分数从大到小给出结果

4、获取指定分数范围的元素
ZRANGEBYSCORE key min max [WITHSCORES] [LIMIT offset count]
redis> ZRANGEBYSCORE scoreboard 80 100
1) "Tom"
2) "David"
不包含100分
redis> ZRANGEBYSCORE scoreboard 80 (100
1) "Tom"
分数范围为80到无穷大，不包含80
redis> ZRANGEBYSCORE scoreboard (80 +inf
1) "Tom"
2) "David"
想获得分数高于60分的从第二个人开始的2个人
redis> ZRANGEBYSCORE scoreboard 60 +inf LIMIT 1 2
1) "Tom"
2) "David"
想获得分数低于或等于100分的前3个人
redis> ZREVRANGEBYSCORE scoreboard 100 0 LIMIT 0 3
1) "David"
2) "Tom"
3) "Peter"

5、增加某个元素的分数
ZINCRBY key increment member
redis> ZSCORE scoreboard Tom
"89"
redis> ZINCRBY scoreboard 4 Tom
"93"
redis> ZINCRBY scoreboard -4 Tom
"89"

6、获得集合中元素的数量
ZCARD key
redis> ZCARD scoreboard
(integer) 3

7、获得指定分数范围内的元素个数
ZCOUNT key min max
redis> ZCOUNT scoreboard 90 100
(integer) 1
redis> ZCOUNT scoreboard (88 +inf
(integer) 2

8、删除一个或多个元素
ZREM key member [member1 ...]
redis> ZREM scoreboard Peter
(integer) 1
redis> ZCARD scoreboard
(integer) 2

9、按照排名范围删除元素
ZREMRANGEBYRANK key start stop
命令按照元素分数从小到大的顺序删除指定排名范围内的所有元素，并返回删除的元素个数
redis> ZADD testRem 1 a 2 b 3 c 4 d 5 e 6 f
(integer) 6
redis> ZREMRANGEBYRANK 0 2
(integer) 3
redis> ZRANGE testRem 0 -1
1) "d"
2) "e"
3) "f"

10、按照分数分为删除元素
ZREMRANGEBYSCORE key min max
redis> ZREMRANGEBYSCORE testRem (4 5
(integer) 1
redis> ZRANGE testRem 0 -1
1) "d"
2) "f"

11、获得元素的排名
ZRANK key member
ZREVRANK key member
ZRANK命令会按照元素分数从小到大顺序获得指定的元素排名（从0开始）
redis> ZRANGE scoreboard 0 -1
1) "Tom"
2) "David"
redis> ZRANK scoreboard Tom
(integer) 0
ZREVRANK命令则相反（分数最大的元素排名为0）
redis> ZREVRANK scoreboard Tom
(integer) 1


```
