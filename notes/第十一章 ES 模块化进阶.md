# JS 学习 —— 第十一章 ES 模块进阶

## 一、import 的预处理

看下面的代码：

```
//index.js
sayHello();
import { sayHello } from "./math.js";
```

```
//math.js
export function sayHello() {
    console.log('Hello!');
}
```

在 index 中，sayHello 在 import 前就执行了，却仍正常执行、没有报错。原因是：

import 是 **静态导入声明**，JS 在执行当前模块的代码前会先检查模块间的依赖关系、建立导入导出间的链接，使 import 语句最先被解析。因此，import 的解析不依赖其书写位置。这也使得 import 静态语句不能被写在 if 块和函数内部（这样无法提前分析依赖关系）。不过仍然建议把 import 写在最顶上，使语义更清晰。

再看下面的情况：

```
import { a } from "./a.js";
import { b } from "./b.js";
```

则会先执行 a\.js 再执行 b\.js。因此，import 语句的顺序还是有作用的。

## 二、模块的执行

模块的加载可以被分为三个阶段：加载、链接、求值。

- 加载：找到依赖模块、读取内容。
- 链接：分析 import 和 export，建立导入导出的绑定关系，并检查导入的有效性。
- 求值：根据依赖关系，依次执行模块代码。

### （一）模块中哪些代码被执行

注意：import 执行的不是导出模块中 export 的一部分内容，还包括整个导出模块的基础代码。例如：

```
//math.js
let E = 1;
console.log('[LOG] math.js loaded successfully!');
export function e(x) {
    console.log('getE');
    return E;
}
E = 2.74;
```

```
//index.js
import * as math from "./math.js";
console.log(math.e());
```

运行后的结果是：

```
[LOG] math.js loaded successfully!
getE
2.74
```

**在 import 时，math\.js 模块的顶层代码就会被完整执行一次**；实际调用 math\.js 中的函数时，相关代码还会被再次执行。

不能将 import 简单理解为 “从某模块抽取一段代码执行”；没有模块的基础代码，export 是没有基础的。这有点像调用函数的过程：并不是只执行函数中 return 的那一行，而是执行完函数后用 return 返回执行结果。

### （二）多文件引用一模块的执行顺序

例如：

```
math.js <- [user.js admin.js] <- index.js
```

最后的执行顺序是：

```js
math.js             // 最早执行
user.js / admin.js  // 分别执行（顺序由 import 语句的声明顺序决定）
index.js            // 最后执行
```

显然，执行顺序是从最基础开始、到最顶端结束、顺着依赖链执行的。

## 三、模块的缓存和实时绑定

```
// count.js
console.log('count.js被执行了！');
export let count = 0;
export function countAdd() {
    count++;
}
```

```
// index.js
import * as count1 from "./count.js";
import * as count2 from "./count.js";
```

结果：

```js
count.js被执行了！      // 控制台总输出
```

#### 1、模块的缓存

count\.js 被引用了两次，但只执行一次。原因是 JS 会对模块进行 **缓存**，第一次运行结束后已求值的**模块实例**（不是求值结果）会被 JS 暂存下来，第二次引用时直接复用第一次的缓存。这样可以极大减小资源开销。

跨文件多次引用的结果也是一样的，count\.js 只运行一次。

```
import * as count from "./count.js";      // index.js
import * as count from "./count.js";      // main.js

```

```js
count.js被执行了！      // 控制台总输出
```

#### 2、实时绑定

在 index\.js 中追加如下代码：

```
count1.countAdd();
console.log(count2.count);        // 结果是 “1”
```

count1、count2 均来自同一个模块，引用相同的模块缓存，因此 count 变量是共享的。这同时说明：JS 中对模块的导入是 “实时绑定”，而不是简单地把原模块复制一份。

## 四、特殊情况——循环依赖

假设一个特殊的情况：string\.js 需要 math\.js 的数学运算功能，math\.js 需要 string\.js 的字符串功能（例如，字符串转代数式）。这时，两个模块就会互相引用对方——这就是循环依赖。

循环依赖不是好的工程实现（关系复杂），因此我们只把它作为 “学习模型” 用于理解 JS 的机制。如果出现了上面的情况，应该把 math\.js 和 string\.js 中互相依赖的功能拆为一个 share\.js ，然后两者均引用它，而不是循环引用。

### 1、暂时性死区——导致循环引用

三段代码：

```
// index.js
import { a } from "./a.js";
console.log("index:", a);
```

```
// a.js
import { b } from "./b.js";
export const a = 10;
console.log("B:", b);
```

```
// b.js
import { a } from "./a.js";
export const b = 20;
console.log("A:", a);
```

JS 会根据依赖关系，按 b\.js \-\-\> a\.js \-\-\> index\.js 顺序运行。最先执行的是 b\.js，而剩下两个 js 均未执行。这时 b\.js 中引用了 a\.js 中的 a，但 a\.js 尚未初始化、处在 **暂时性死区**（TDZ），导致 b\.js 无法得到 a，于是 ReferenceError 报错，程序停止。

### 2、解决方法：函数的提前初始化

只要使 b\.js 引用 a\.js 的代码不在 b 中执行，而是依托函数和闭包、由 a\.js 初始化时执行，即可避开这个问题。

（JS 中函数是一等公民。函数在模块主体正式求值前就会初始化，因此不会有暂时性死区的问题。）

例如：

```
// a.js
import { b, sayA } from "./b.js";
export const a = 10;
console.log("B:", b);
sayA();
```

```
// b.js
import { a } from "./a.js";
export const b = 20;
export function sayA() {
    console.log("A:", a);
}
```

这样就不会报错了。声明 sayA 并不会实际调用 a，调用 sayA\(\) 时才会，因此不会报 Reference Error。

## 五、模块间的数据保护

有时模块需要传出原始数据的副本，而不是原始数据本身，从而防止意外发生的对原始数据的修改。这里有两种方式：冻结原始数据和拷贝原始数据。

接下来的内容均以下面的数据为例。

```
const products = [
    {
        name: "Surface 4 Pro",
        price: 7399,
    },
    {
        name: "iPad Pro 2",
        price: 4399,
    },
]
```

### （一）拷贝原始数据

#### 1、普通浅层拷贝

可配合 map 新建数组和 \.\.\. 展开语法。例如：

```
return products.map(item => ({ ...item }));
```

对象展开 \{\.\.\.\} 的花括号可能被误解析为箭头函数的函数体标志，因此加上 \( \) 用于说明 \{\.\.\.item\} 是一个 **表达式 **而不是一个函数。

#### 2、structuredClone\(\) 深层拷贝

这是现代 JS 规定的方法。例如：

```
return structuredClone(products);
```

可以进行深拷贝。

不过这个方法也有缺点，它 **不能拷贝具有函数属性的对象（会抛出 DataCloneError）**，而且会静默丢弃原型链（prototype）。 

structureClone\(\) 只关心对象自身的、可枚举的属性，对挂在用户自定义原型上的任何东西（方法等）都会视而不见。

### （二）冻结原始数据

使用 `Object.freeze()` 函数，可使对应的数据变成 “只读”，严格模式下修改会报 TypeError。其作用机制为：将对象的属性的属性描述 writable 和 configurable 设置为 false，且阻止向对象中增删属性。

例如：

```
Object.freeze(products[0]);
products[0].name = "Surface Go";      // TypeError
```

注意：`Object.freeze()` 是不可逆的，且同样是浅层的，对深层结构不生效。

## 六、在模块项目中抛出错误

静态：加载阶段直接成为未捕获错误（index\.js 未求值，无法由其捕获）；普通阶段可沿着引用链由 index\.js 捕获并且处理。