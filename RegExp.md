# 正则表达式

## javascript中的正则表达式

#### javascript正则表达式的定义
- JavaScript中的正则表达式定义在一个RegExp对象中，通过实例化一个RegExp构造函数来创建一个正则表达式对象
```
var pattern=new RegExp('s$');//该表达式可以匹配所以以字符‘s’结尾的字符串
```
- 通常我们在使用的过程中，也可以使用一对'/'包裹的表达式来定义一个正则表达式对象
```
var pattern=/s$/; //该表达式同样匹配所有已字符‘s’结尾的字符串
```
- 需要注意的是，在ECMAScript3规范中规定，同一个正则表达式所返回的都是同一个对象，但是在ECMAScript5中同一个正则表达式每次运算返回的都是新的对象。
```
function getRe(){
    var re=/[a-z]/;
    re.foo='bar';
    return re;
}
var reg=getRe();
var re2=getRe();
console.log(reg==re2);//在ECMAScript3的版本中返回的是ture，但是在ECMAScript5中返回的是false；
reg.foo='baz';
console.log(re2.foo);//在ECMAScript3版本中返回‘baz’，但是在ECMAScript5中返回的死bar；
```
#### javascript string对象使用正则匹配的方法
- **search()方法**
括号参数为一个正则表达式(如果参数不是正则表达式，则会自动通过RegExp构造函数转换成正则表达式)，返回匹配第一个匹配子串的起始位置(字符串首尾从0开始)，如果未匹配到相应字符则返回-1，search方法忽略正则表达式中的g参数，所以不支持全局检索。
```
var str='123javascript正则表达式的方法';
console.log(str.search(/java/));//返回结果为3；
```
- **replace()方法**
括号中的第一参数为匹配正则表达式，第二个参数为将要替换的字符串，返回替换后的新的字符串。
```
var str='javascript正则表达式的方法'
console.log(str.replace(/javascript/,'js'));//返回结果为'js正则表达式的方法'
```
- **match()方法**
括号中的唯一参数是正则需要匹配的正则表达式，(如果参数不会正则表达式，则会自动通过RegExp构造函数转换成正则表达式)，返回一个由匹配结果组成的数组。如果参数中的正则表达式设置的g参数，则返回的数组包含所有匹配的结果。
```
var str='1 plus 2 equals 3';
console.log(str.match(/\d+/g));//返回结果是["1", "2", "3"];
```
如果参数中的正则表达式没有设置g参数，则返回的数组中，第一个元素为第一次匹配到的元素的完整结果，后面依次为正则表达式用圆括号括起来的子表达式，以及所匹配的一个元素所在位置的索引和全文文本。
```
var url=/(\w+):\/\/([\w.]+)\/(\S*)/;
var str='this is my blog website http://lilunze.github.io/index.html';
var result=str.match(url);
console.log(result);
返回的结果为：
["http://lilunze.github.io/index.html", //第一个完整匹配的结果
"http", //第一个圆括号内表达式匹配的结果
"lilunze.github.io", //第二个圆括号内表达式匹配的结果
"index.html", //第三个圆括号表达式匹配的结果
index: 24, //第一个完整匹配结果所在文本的索引
input: "this is my blog website http://lilunze.github.io/index.html"]//全文的文本内容
```
- **split()方法**
传入一个分隔符，将调用该方法的字符串按照指定的分割符分割，并返回一个包含了所有分割后的字符串所组成的数组
```
var str='123,456,789,4343434';
console.log(str.split(','));//返回的结果为["123", "456", "789", "4343434"]；
```













