## P.arr(str [,fn])

### 功能：
按指定规则生成一个一维数组

### 参数：
str
***
用于生成规则的表达示，参数类型为String，必选项


fn
***
用于处理最终数组的每一个项，对数组的每个值分别进行处理，类型为Function或String，可选项。
当fn是String时，提供两个标记符，<$index, $1>，$index是数组当前项在数组中的索引，$1是当前项的值
当fn是Function时，会有两个参数，[$index, $1]，$index是数组当前项在数组中的索引，$1是当前项的值

[查看Demo](/cuidingfeng/jsplus#生成1到10按05递增的数组)