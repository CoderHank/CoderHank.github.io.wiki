除了使用有序集合，Redis提供的SORT命令也可以解决排序问题。SORT命令可以对列表类型、集合类型和有序集合类型键进行排序，并且可以完成与关系数据库中的连接查询相类似的任务
```
对列表类型排序
redis> LPUSH mylist 4 2 6 1 3 7
(integer) 6
redis> SORT mylist
1) "1"
2) "2"
3) "3"
4) "4"
5) "6"
6) "7"

在对有序集合类型排序时会忽略元素的分数，只针对元素自身
的值进行排序
redis> ZADD myzset 50 2  40 3 20 1 60 5
(integer) 4
redis> SORT myzset
1) "1"
2) "2"
3) "3"
4) "5"

```
除了可以排列数字外，SORT命令还可以通过ALPHA参数实现按照字典顺序排列非数字元素，如果没有ALPHA参数的话，SORT命令会尝试将所有元素转换成双精度浮点数来比较，如果无法转换则会提示错误
```
redis> LPUSH mylistalpha a c e d B C A
(integer) 7
redis> SORT mylistalpha
(error) ERR One or more scores can't converted into double
reids> SORT mylistalpha ALPHA
1) "A"
2) "B"
3) "C"
4) "a"
5) "c"
6) "d"
7) "e"

```
SORT命令通过DESC参数可以实现将元素按照从大到小的顺序排列，还支持LIMIT参数来指定返回指定的范围的结果，用法和SQL语句一样，LIMIT offset count，表示跳过前offset个元素并获取之后的count个元素
```
redis> SORT tag:ruby:posts DESC LIMIT 1 2
1) "12"
2) "6"
```

##BY参数
很多情况下列表（或集合、有序集合）中存储的元素值代表的是对象的ID，单纯对这些ID自身排序有时意义并不大，更多时候我们希望根据ID对应的对象的某个属性进行排序，要想实现这一目的，需要使用SORT命令的另一个强大参数——BY

BY参数的语法为“BY 参考键”，其中参考键可以是字符串类型键或者是散列类型键的某个字段（表示为键名->字段名），如果提供了BY参数，SORT命令将不再根据元素自身的值进行排序，而是对每个元素使用元素的值替换参考键中的第一个“*”并获取其值，然后根据该值对元素排序

如下列子中SORT命令会读取post:2、post:6、post:12、post:26几个散列
键中的time字段的值并以此决定tag:ruby:posts键中各个文章ID的顺序
```
redis> SORT tag:ruby:posts BY post:*->time DESC
1) "12"
2) "26"
3) "6"
4) "2"

```
除了散列类型之外，参考键还可以是字符串类型
```
redis> LPUSH sortbylist 2 1 3
(integer) 3
redis> SET itemscore:1 50
OK
redis> SET itemscore:2 100
OK
redis> SET itemscore:3 -10
OK
redis> SORT sortbylist BY itemscore:* DESC
1) "2"
2) "1"
3) "3"

```
当参考键不包含“*”时（即常量键名，与元素值无关），SORT命令将不会执行排序操作，因为Redis认为这种情况没有意义（因为所有要比较的值都一样）

如果几个元素的参考键值相同，则SORT命令会再比较元素本身的值来决定元素的顺序
```
redis> LPUSH sortbylist 4
(integer) 4
redis> SET itemscore:4 50
OK
redis> SORT sortbylist BY itemscore:* DESC
1) "2"
2) "4"
3) "1"
4) "3"
```
上例中元素“4”的参考键itemscore:4的值和元素“1”的参考键itemscore:1的值都是50，所以SORT命令会再比较“4”和“1”元素本身的大小来决定两者的顺序。当某个元素的参考键不存在时，会默认参考键的值为0

##GET参数
GET参数不影响排序，它的作用是使SORT命令的返回结果不再是元素自身的值，而是GET参数中指定的键值，GET参数的规则和BY参数一样，GET参数也支持字符串类型和散列类型的键，并使用“*”作为占位符
```
redis> SORT tag:ruby:posts BY post:*->time DESC GET post:*->title
1) "Windows 8 app designs"
2) "RethinkDB"
3) "Uses for cURL"
4) "The Nature of Ruby"

```
在一个SORT命令中可以有多个GET参数（而BY参数只能有一个）
```
redis> SORT tag:ruby:posts BY post:*->time DESC GET post:*->title GET post:*->time
1) "Windows 8 app designs"
2) "1352620100"
3) "RethinkDB"
4) "1352620000"
5) "Uses for cURL"
6) "1352619600"
7) "The Nature of Ruby"
8) "1352619200"

```
有N个GET参数，每个元素返回的结果就有N行，如果还要返回文章的ID该怎么办，答案是使用GET #
```
redis> SORT tag:ruby:posts BY post:*->time DESC port:*->title GET post:*->time GET #
1) "Windows 8 app designs"
2) "1352620100"
3) "12"
4) "RethinkDB"
5) "1352620000"
6) "26"
7) "Uses for cURL"
8) "1352619600"
9) "6"
10) "The Nature of Ruby"
11) "1352619200"
12) "2"

```
##STORE参数
默认情况下SORT会直接返回排序结果，如果希望保存排序结果，可以使用STORE参数，如下例将结果保存到sort.result键中
```
redis> SORT tag:ruby:posts BY post:*->time DESC GET post:*->title STORE sort.result
(integer) 4
redis> LRANGE sort.rsult 0 -1
1) "Windows 8 app designs"
2) "RethinkDB"
3) "Uses for cURL"
4) "The Nature of Ruby"

```
##性能优化
SORT是Redis中最强大复杂的命令之一，如果使用不好很容易成为性能瓶颈。SORT命令的时间复杂度是O(n+mlogm)，其中n表示要排序的列表（集合或有序集合）中的元素个数，m表示要返回的元素个数。当n较大的时候SORT命令的性能相对较低，并且Redis在排序前会建立一个长度为n的容器来存储待排序的元素，在开发中需要注意以下几点：
> (1) 尽可能减少带排序键中元素的数量（使n尽可能小）

> (2) 使用LIMIT参数值获取需要的数据(使m尽可能小）

> (3) 如果要排序的数据数量较大，尽可能使用STORE参数将结果缓存