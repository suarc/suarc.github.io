# JS学习——第九章 边界和错误处理

## 一、边界处理

边界处理问题是编程语言中的一种重要问题，它问我们的是：当输入为边界情况（如空数组、空对象、空字符串等）时，程序应当如何响应？

例如：

```
function calc(a,b)
{
  console.log(a/b);
}
```

这是一个简单的除法计算函数。在大部分情况下它都可以正常工作，但一旦输入 b = 0，就会出现 c / 0 型问题，得到 Infinity；如果出现 a、b 均为 0，则 0 / 0 得到的结果是 NaN。这里的 b = 0 就是一种边界情况。

如果我们对 b = 0 的取值做特殊规定，提醒用户 b 输错了，例如：

```
function calc(a,b)
{
  if(b!=0) console.log(a/b);
  else console.log('ERROR!');
}
```

这就是一种简单的边界处理。

## 二、空内容及其布尔

边界问题的一大部分是在 **空内容** 上发生的，因此我们先介绍空内容。

#### 1、空内容

JS 中有五种常见的空内容：

```
const a = [];          // 空数组
const b = "";          // 空字符串
const c = {};          // 空对象
const d = null;        // 空值
let e;                 // undefined
```

注意，\[\]、\{\} 是空数组/对象，但它们仍然是数组/对象。

#### 2、truthy 和 falsy

现在设想一个函数：

```
function test(a)
{
  if(a) console.log('TRUE');
  else console.log('FALSE');
}
```

传入 undefined、NaN、null 时，正如我们的预期，得到的是 FALSE。然而当我们传入 \[\]、\{\} 时，得到的却是 TRUE。为什么？

这是因为 JS 中除了普通布尔（true/false，0/1）外，还有**广义上的布尔**（truthy、falsy）。当非布尔内容被传入判断语句时，JS 会根据其 truthy、falsy，决定判断语句是否成立。

下面几种内容在 JS 中被判为 falsy：

```
false
0
-0
0n
""
null
undefined
NaN
```

除了这几个内容外，剩下的内容都会被判为 truthy，因此 \[\]、\{\} 得到的是 TRUE。

## 三、数组对空内容的处理

#### 1、如何判断数组为空？

空数组 \[\] 仍然是数组，在 if 中会被判为 truthy，因此不能用 if\(arr\) 的方式判断是否为非空数组，我们需要改用 length 方式。例如：

```
if(arr.length == 0) console.log('empty');
if(Object.keys(obj).length == 0) console.log('empty');
```

#### 2、数组方法对空数组的处理

map\(\)、filter\(\)、some\(\) 都从 “存在性” 问题出发，因此处理方法符合直觉，不用直接记。

every\(\) 方法对空数组的结果是 true，因为 every 看起来是 “全称问题”，但它是以 “是否存在不符合条件的元素” 的存在性方法来决定结果的。

reduce\(\) 方法中，不事先声明 sum 累积变量的初始值，默认会以第一个元素的值作为初始值，并且从第二个元素开始 reduce。此时若数组为空，因为找不到第一个元素，会报 TypeError。

## 四、对象的可选链和空值合并

### （一）可选链 “ ?\. ” 操作符

#### 1、引入

设想现在有一段业务代码：

```
function getAddress(obj)
{
  return obj.location.city + ' ' + obj.location.street;
}
const student1 = {
  name:"Bob",
  score:90,
  location: {
    city:'New York',
    street:'1234 Rd'
  }
}
const student2 = {
  name:"Alice",
  score:90
}
console.log(getAddress(student1));        // New York 1234 Rd
console.log(getAddress(student2));        // TypeError
```

设想这里 Alice 的住址信息并未被采集，所以不具备 location 属性。当我们试图获取 Alice 的地址时，JS 报错 TypeError，导致程序无法继续执行。原因在于：obj\.location 的结果是 undefined。JS 会尝试去取 undefined\.city，这就得到了 TypeError。 

我们当然可以用使 student2 包含 location 属性（且其内容全部初始化为 undefined）的方法解决，但实际的业务代码中，我们并不总是有修改 obj 格式、事先用 undefined 填充好所有缺省属性的条件（例如，没有那么多的存储空间）。因此，这里我们要引入**可选链**操作符 “ ?\. ”。

#### 2、可选链操作符

可选链操作符 ?\. 的语法如下：

```js
const address = obj.location?.city;
```

它的意思是：如果 ?\. 左侧的 obj\.location 不是 null 或 undefined，则将对象链继续向右延申，获得 obj\.location\.city；否则不延申出去，直接报 undefined。

可选链操作符支持多次使用，例如：

```js
const address = obj?.location?.city;
```

这样，如果 obj 不存在，也不会报 TypeError，而是直接得到 undefined。

此外，可选链也可以访问方法，例如：

```
obj.getAddress?.();
```

这行代码的意思是：如果 obj\.getAddress 方法存在（非 undefined），则调用它；如果得到的是 undefined，否则不调用。

需要注意的是，下面的方法不会导致函数调用，不会报错。虽然 getAddress 属性存在，但其内容为 undefined，仍然会被可选链操作符放弃。

```
const obj = {
  getAddress:undefined
}
obj.getAddress?.();
```

如果 getAddress 并非函数，仍然会报 TypeError。?\. 不会帮我们判断 getAddress 是不是一个函数。

### （二）空值合并运算符

下面是两个学生对象：

```
const student1 = {
  location: {
    city:'New York',
  }
}
const student2 = {
  name:'Bob'
}
```

#### 1、空值合并

假设我们想要实现这样一个函数：如果某对象链上的某属性存在，则返回其内容；否则返回默认预设内容。用普通方法，需要这样实现：

```
function getAddress(student)
{
  if(student.location?.city !== undefined)
  {
    return student.location.city;
  }
  else
  {
    return 'Not New York';
  }
}
```

当某属性为 undefined 时通过 if 取默认值。这样显然非常麻烦，更方便的方法是 JS 提供的 **空值合并**运算符（ ?? ）。

空值合并运算符的语法为：

```
const test = obj.property ?? "Normal data";
```

其语义为：当 “ ?? ” 左侧的内容为 **null 或 undefined** 时，采用右侧的内容。

#### 2、综合使用

我们经常将空值合并运算符和可选链操作符合并使用。例如，要实现上面的函数，只需要下面的代码即可：

```
function getAddress(student)
{
  return student.location?.city ?? 'Not New York';
}
```

## 五、被动处理错误

在编程中，我们往往希望程序不发生错误，然而这样的情况往往是不可能实现的。因此，我们便退而求其次，想使程序发生错误时能够对错误进行主动处理（例如，报错时主动决定哪些代码不执行，并且执行相关的保底操作代码），这就是 **错误处理**。

### （一）运行时错误及其种类

语法错误（Syntax Error）和逻辑错误（Logic Error）都不是我们本节关注的主要对象，这里暂时不讨论。我们这里主要讨论 **运行时错误**（Runtime Error）—— 语法判断上正确，但在运行时导致程序无法实际执行下去的错误。

运行时错误有以下几个分类：

#### 1、TypeError —— 类型错误

顾名思义，TypeError 就是对错误的类型运用某种操作时出现的错误。例如：

```
const username = 'Alice';
username();        // TypeError
```

```
const obj = {};
obj.forEach(fun);      //TypeError
```

这里把字符串当作函数调用、把数组的 forEach 方法运用到了对象上，因此报 TypeError。

#### 2、ReferenceError —— 引用错误

当试图引用不存在（或存在但还没有被定义）的变量时，会得到 ReferenceError。

例如：

```
console.log(a);
let a = 10;
```

虽然变量 a 存在，但 a 被声明前即被调用，于是得到 ReferenceError。

这里的 a 已经进入当前词法环境，但尚未初始化，因此处于**暂时性死区**（TDZ）状态。

#### 3、RangeError —— 范围错误

在执行一些具有范围的操作时，如果范围错误，则可能触发 RangeError（范围错误）。

```
const num = 3.1415926;
console.log(num.toFixed(101));
```

#### 4、SyntaxError —— 语法解析错误

例如：

```
JSON.parse("{name: 'Alice'}");
```

结果是 SyntaxError。由于 JS 允许在运行时才动态解析一些代码，因此运行程序时也可能出现 SyntaxError。

#### 5、错误的代价

当错误发生时，错误会沿着 “函数调用栈” 向上传播，直到达到能够捕获并且处理它的地方；如果错误最终并未被捕获，则剩下的 JS 代码将会停止执行。

那么，如何捕获错误呢？这就要引入 try / catch 机制了。

### （二）try catch 捕获错误

#### 1、语法

先看基本语法：

```js
try {
    // 尝试执行的代码
} catch (error) {
    // 出现异常后执行的代码
}
```

这段代码是什么意思呢？意思是，先 try 某段代码，如果出错（catch 到 error），则终断后续 try 代码的执行，跳到 catch 部分，并继续执行完剩下的代码；否则忽略 catch 部分。

例如：

```
console.log('Round 1');
try {
  const user = 'Alice';
  console.log(user.name.length);      // TypeError
  console.log('Round 2');
}
catch (error)
{
  console.log('You are wrong!');
}
console.log('Round 3');
```

最后得到的结果是：

```
Round 1
You are wrong!
Round 3
```

console\.log\(user\.name\.length\) 抛出 Error 后即跳到了 catch 部分。

这样，我们就能从被动地防御错误的出现，改为主动地决定错误出现时采取什么操作。

#### 2、error 结构

这里可以注意到 catch 有一个 error 参数，它实际上会在错误出现时收到一个 Error 对象，其中包括 name、message、stack 三大属性。例如：

```js
try {
  const user = 'Alice';
  console.log(user.name.length);
}
catch (error)
{
  console.log(error.name,'\n',error.message,'\n',error.stack);
}

```

得到的结果是：

```js
TypeError 
 Cannot read properties of undefined (reading 'length') 
 TypeError: Cannot read properties of undefined (reading 'length')
    at test (blob:http://example.com/7c49984f-d31d-4daa-a7d5-a9e855b8e777:5:25)
    at eval (eval at <anonymous> (blob:http://example.com/3528a5ad-d462-447d-b809-066184010101:165:23), <anonymous>:1:1)
    at eval (<anonymous>)
    at blob:http://127.0.0.1:53631/3528a5ad-d462-447d-b809-066184010101:165:23
```

### （三）try catch 的 finally 关键字

除了 try、catch 两个关键字外，还有 finally 关键字，其规定了 “错误无论发生与否都必定执行的代码”。

```js
try
{
  // 正常执行的代码
}
catch(error)
{
  // 错误时执行的代码
}
finally
{
  // 必须执行的代码
}
```

这里有一个很重要的问题，既然 try catch 无论是错误与否，都会继续执行下面的代码，那为什么不直接把代码放到 try catch 代码块外面，而是要专门定义一个 finally 块呢？

这种想法在普通情况下确实是正确的。然而，当 try 或 catch 中出现 return 语句时，情况就变了。例如：（\.\.\.代表业务代码）

```
function test()
{
  try { ... }
  catch(error) { ... return -1; }
  console.log('You did the test.');
}
```

我们希望无论如何，在测试完成时均输出 'You did the test' 的收尾日志信息。但如果 catch 到了 error，return 语句处就会结束函数调用，导致最后的日志语句不被执行。

> 当然可以把日志语句一模一样地复制两份到 try 和 catch 中，或者将其定义为函数并在 try 和 catch 的最后调用，但这显然不是什么好方法，很容易导致代码的臃肿；将日志语句放在最前面当然可以保证它被执行，但有时我们要求 try catch 执行结束后再输出日志（以引用 try catch 中得到的数据），这种情况就不满足我们的要求了。

而 finally 有完全不同的行为：无论有无 return，finally 代码块 **都会保证执行**。并且，从语义上来说，finally 的语义更清楚，有利于创建更可读的代码。

有时我们可能需要尝试一个操作，无论其失败与否，操作完成后都要对操作的残留进行清理，这就是 finally 关键字的一个重要用途。例如：

```
const fileMethod = {
  open:function (filename) {...}, // 省略若干代码
  close:function (filename) {...} // 省略若干代码
}
function getAddress(filename)
{
  const content = fileMethod.open(filename);
  try {
    return content.location.city;
  }
  catch (error)
  {
    return 'No Address Data';
  }
  finally
  {
    fileMethod.close(filename);
  }
}
```

无论文件中是否存储的是一个合法的对象，最后都会执行 finally 代码块的 fileMethod\.close\(\) 结束文件读取，这就是 “清理资源” 阶段。

如果 finally 中出现了错误或 return，则 finally 的错误或 return 会覆盖之前的错误或 return。

## 六、主动创造错误 —— throw

上面提到的错误，大部分都是运行时错误，JS 可自动检测出错误，然后由我们的兜底代码进行处理。但是实际的代码往往并不只有运行时错误，还有逻辑错误——代码符合 JS 标准，但并不是我们想要的业务代码。这样的代码，按照我们上面的知识，就不能使用 try catch 方法处理。

例如：

```
function totalPrice(obj)
{
  const { num,price } = obj;
  return num * price;
}
const apple = {
  price:-100,
  num:5,
}
console.log(totalPrice(apple));
```

得到的结果是 \-500。代码没有问题，但作为商品计算函数，价格为负数显然是错误的。

面对这样的情况，我们可以用 throw 语句 **显式抛出自定义错误**，然后再复用之前的 try catch 语句来处理错误。

throw 语句的语法比较宽松，下面的写法等都是允许的：

```
throw "错误！";
throw -100;
throw null;
```

但建议参照 Runtime Error 的标准 Error 对象来定义，因为这样可以配合 catch\(error\) 使用：

```
throw new Error('商品不能为负数');
```

error\.stack 会被自动生成（指向 throw 语句的位置）。

此外，JS 还有四个常见的 Error 类方法：TypeError\(\)、ReferenceError\(\)、SyntaxError\(\)、RangeError\(\)，可以生成对应的 Error。这四类 Error 方法的原型链（以 TypeError 为例）如下：

```js
error      // const error = new TypeError('You are wrong!');
  ↓
TypeError.prototype
  ↓
Error.prototype
  ↓
Object.prototype
  ↓
null
```

注意：throw 实际上可以抛出任意值，例如我们可以通过 throw 100 来抛出一个异常。但 throw new Error\('原因'\) 在工程上是更推荐的写法，因为标准、语义清晰。

## 七、健壮函数

什么是健壮函数？健壮函数就是不仅考虑了正常情况，而且还对错误情况进行了防备性设计的函数。

下面是设计健壮函数的方法。

### （一）规定输入契约

所谓输入契约，就是函数的传入值的标准。例如，一个商品价格计算函数，我们不希望商品的数量是负数；一个除法函数，我们不希望除数为 0。这些 JS 不会帮我们自动处理，我们需要自己设计相关 if 语句，并且决定不符合输入契约时采取的行动。

### （二）类型检查

使用类型检查方法，可以避免错误的输入值。

#### 1、typeof 方法

使用此方法，可以分辨输入内容的类型。例如：

```
console.log(typeof true);          // boolean
console.log(typeof 100);           // number
console.log(['Hello','World']);    // object
```

不过要注意：

```
console.log(typeof null);                 // object
console.log(typeof NaN);                  // number
console.log(typeof Infinity);             // number
```

第一个是历史遗留问题（当初留下的 bug，现在为了兼容老软件而保留下来）。第二个、第三个则告诉我们，只用 typeof 判断数字是否合法还不够。

注意：在广义对象中，typeof 将数组归为对象，而将函数仍然归为函数；typeof 输出的结果是**小写字母**表示的。

#### 2、Number\.isFinite\(\) 等数字方法

此函数可判断一个数字是否为有限数字。例如：

```
Number.isFinite(-100);         // true
Number.isFinite(Infinity);     // false
Number.isFinite(NaN);          // false
Number.isFinite([1,2,3,4]);    // false
```

在检测数字时，这一方法很可靠。

此外，还有下面的可缩小范围的类似作用函数：

```
Number.isInteger();            // 是否是整数
Number.isSafeInteger();        // 是否是安全整数
```

#### 3、Array\.isArray\(\)

```
Array.isArray(-100);          // false
Array.isArray([]);            // true
Array.isArray([1,2,3,4]);     // true
```

可检测传入值是不是数组。

### （三）综合运用

下面是一段新手代码：

```
function add(a, b) {
    try {
        return a + b;
    } catch (error) {
        return 0;
    }
}
```

这里 try catch 并不能捕获字符串 \+ 数字的错误。正确写法如下：

```
function add(a,b)
{
  try {
    if(Number.isFinite(a) && Number.isFinite(b)) return a+b;
    else throw new TypeError('a or b is not a number!');
  }
  catch(error)
  {
    console.log(error.message);
  }
}
```

更建议的写法是把 try catch 写在外面，这样有利于不同函数间的职责划分，语义更清楚。