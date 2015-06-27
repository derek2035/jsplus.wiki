## P.inArr(arr, fn [, reVal])

### 功能：按条件查找数组

***

### 参数：
**`{arr}`**

循环处理的数组，参数类型为`Array`，必选项

*** 

**`{fn}`**

用于测试最终数组的每一个项，对数组的每个值分别进行测试，类型为`Function`或`String`，必选项。
  
当fn是`String`时，提供三个标记符，`<$index, $1, $size>`，$index是数组当前项在数组中的索引，$1是当前项的值，$size是数组的长度  

当fn是`Function`时，会有三个参数，`[$index, $1, $size]`，$index是数组当前项在数组中的索引，$1是当前项的值，$size是数组的长度

***

**`{reVal}`**

是否返回匹配的数组值，默认为false，返回是否匹配。参数类型为`Array`，可选项


***

### 示例

代码：`var arr1 = P.arr("1:8");

var b = P.inArr(arr1,'$1==2');`

结果：`b = true`

[查看更多Demo](/cuidingfeng/jsplus#inarr和forarr感受一下)