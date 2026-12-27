# JS 学习 —— 第十章 ES 模块化

模块是一个具有相对独立功能、能够与其他部分建立联系的程序单元。在 JS 中，一个模块往往就是一个 \.js 文件。当一个项目变得较大时，将其拆为多个具有各自职能的模块（而不是只写一个很大的 js 文件），将会有利于代码的开发和维护。

## 一、模块基础

使用模块前，先要初始化目录（将模块声明为 ES 模块）：

```
npm init -y          # 生成 package.json
# 在 package.json 里加上："type": "module"

```

**（一）export 语法 —— 导出**

**export 关键字 **用于声明此模块中哪些内容 **可被其他模块引用**（导出），语法如下：

```js
export 声明语句                  // 必须要声明语句，不能写 export arr 等
```

例如：

```
export let arr = [1, 2, 3, 4];
export function add(a, b) {
    return a + b;
};
```

这样其他模块就可以调用 add 和 arr。

export **不支持箭头函数**。此外，也可以先声明、再导出（需要使用带花括号的标识符来指明导出内容），例如：

```
const a = function () {...}
export { a };
```

### （二）import 语法 —— 导入

import 决定了此模块 **从哪个模块中导入哪些内容**。其基本语法如下：

```
import { <导入内容> } from "./文件名.js";
```

例如：

```
import { PI } from "./math.js";
console.log(PI);                     // 3.141592654
```

注意：导入的内容都是 **只读** 的（不管是 let 还是 const），导入模块无法重新绑定，只有导出模块才能修改。例如：

```
//math.js
export let count = 0;
export function countAdd() { count++; };
```

```
//index.js
import { countAdd, count } from "./math.js";
countAdd();
console.log(count);     // 1
count = 10;             // TypeError
```

### （三）运行

用 NodeJS 运行 JS 会比较方便。例如：

```bash
> node index.js
// 接下来是控制台输出内容
```

## 二、模块作用域

### （一）基础概念

我们之前已经学习过函数作用域、块级作用域、全局作用域和词法作用域，现在由于有了模块，需要引入模块作用域。

例如：

```
// math.js
const a = 1234;
export function add(a, b) {
    return a + b;
}
```

```
// index.js
import { add } from "./math.js";
console.log(a);          // ReferenceError: a is not defined
```

a 是 math\.js 中定义的，没有被 export，所以无法被 index\.js 使用。

在 JS 中，每个模块内定义的标识符（未 export），都只能在本模块**内部**的对应作用域（全局、块级、函数、词法等）使用，不同模块的作用域相互隔离；要想调用另一模块的标识符，需要借用 import/export。这就是 **模块作用域**。

模块作用域隔离了不同模块间的标识符命名，能有效防止标识符混乱、变量冲突、变量覆盖等情况（即 **全局命名污染**）发生，并且使标识符可以复用。例如，index\.js 和 math\.js 中可以同时使用 count 命名一个计数变量，而不必担心 “这个名称已经被用过了”。

这里体现了模块设计的一个思想：模块可以隐藏内部实现，只向外部暴露经过设计的接口。

### （二）模块作用域与闭包

看下面的代码：

```
// math.js
const a = 1234;
export function add(x) {
    return a + x;
}
```

```
// index.js
import { add } from "./math.js";
console.log(add(6));          // 1240
```

math\.js 的 a 并未被 import/export，但仍可被 index\.js 调用的 add 函数取到，因为函数具有**闭包**特性。

内层函数保留有 **访问外层词法环境** 的能力——以前是外层函数，现在是 math\.js 模块作用域。语句不会因为被 export 了就离开其原有环境。export 只决定它能否被其他模块调用，不会影响它原本所属的作用域、它的相关运算。

## 三、命名导出和默认导出

JS 中模块有两种导出语法，分别是命名导出和默认导出。

#### 1、命名导出

我们前面学习的就是命名导出。其基本语法如下：

```
export function name() {...};
export function num() {...};      // main.js
```

```
import { name, num } from "./main.js";
```

命名导出要求使用 **包含名字的花括号** 指定需要导入的内容。名字要和 export 对应，如果要修改名字，可以使用 as 改名（导出名 as 导入名）。例如：

```
import { name as studentName } from "./main.js";
```

这里将 name 在此模块的名字改成了 studentName。

#### 2、默认导出

命名导出可导出多种内容，但如果一个模块主要提供一种功能，**默认导出** 更简便、在语义上更直观。

一个模块只能有一个默认导出，其语法如下：

```
export default function getAddress(name) {...};    // main.js
```

```
import GetAddr from "./main.js"; 
```

默认导出不需要花括号，名字也可以自己取（只有一个默认 export，不用区分）。

#### 3、同时使用

一个模块只能有一个默认导出，但可以（同时）有多个命名导出。两者综合使用时，import 语法如下：

```
import <默认导出>, { <命名导出> } from "./文件名.js"；
```

例如：

```
// math.js
export const PI = 3.1415926;
export default function multiply(a, b) {
    return a * b;
}
```

```
import multiply, { PI } from "./math.js";
```

命名导出强调明确的接口名称，默认导出强调模块的默认提供内容，两者各有各的适用情况，也可共同使用。

## 四、批量导入 重新导出

### （一）批量导入 —— import \*

命名导入时，如果标识符比较多，需要反复输入，会比较麻烦。例如：

```
import { add, subtract, multiply, sqrt, pow, PI } from "./math.js";
```

import \* 语法允许我们将导出模块的 **所有** 导出内容统一放到一个对象中。语法如下：

```
import * as newObj from "./文件名.js";
```

例如：

```
import * as math from "./math.js";
console.log(math.add(2, 4));      // 6
```

import \* as math 创建的对象 math，是 **模块命名空间对象**（Module Namespace Object，属于对象），专门存放导入的所有内容。

模块命名空间对象的两个特点是：

1、它 **只读**，其属性只能调用、不能重新赋予内容，这一点和普通 import 一致。

```js
import * as math from "./math.js";
math['sqrt'] = function test() {...}      // TypeError
```

2、默认导出在 MNO 中的属性名是 default 而不是 export 时的标识符。默认导出只能有一个，不需要原有标识符来区分。

```
// hello.js
export default function sayHello() {
    console.log('Hello,World!');
}
// index.js
import * as hello from "./hello.js";
hello.default();         // Hello,World!
hello.sayHello();        // TypeError
```

3、命名空间对象并不是简单地把相关函数、变量等复制一份，而是提供对模块导出内容的访问（涉及闭包等机制）。

### （二）重新导出 —— export \* from

export \* from 支持将其他模块导出的接口重新导出一次，从而由一个模块统一导出其他多个模块的导出内容，创建一个统一接口。

#### 1、基本语法

```
export * from "./文件名.js";
```

这样，其他文件导出的内容，就会同时成为本文件导出的内容。

假设我们有 math\.js、string\.js、log\.js 提供三个功能，则可以这样写一个 utils\.js：

```js
// utils.js
export * from "./math.js";
export * from "./string.js";
export * from "./log.js";
```

其他模块就只需要：

```js
import { add, strCheck, logWrite } from "./utils.js";
```

如果不想导出全部，可以把 \* 替换为花括号 \+ 导出内容的标识符，也支持 as 改名。例如：

```js
// utils.js
export { add as plus, PI } from "./math.js";
```

#### 3、注意事项

export \* from 语句做的是 “重新导出”，会将别的文件导出的接口作为自己导出的接口，但不会把它导入给自己用。自己要用，还是要用一次 import。例如：

```js
// utils.js
export * from "./math.js";
export * from "./string.js";
export * from "./log.js";

import { strCheck } from "./string.js";
```

此外，export \* from **不会 **导出 **默认导出**。如果想导出默认导出，需要在 utils\.js 中改名：

```js
export { default as multiply } from "./math.js";
```

然后使用改后的名字来调用。

重新导出可将多个模块的接口交给一个模块管理，这样会比较好管理。假设 string\.js 要被重命名为 stringMethod\.js，我们只需要在 utils\.js 中修改即可，不需要修改每一个使用了 string\.js 的文件。

## 五、总结

| 我们要从外部获取什么？—— import |  |
| --- | --- |
| 导入命名导出 | import \{ add \} from "\./math\.js" |
| 导入并重命名 | import \{ add as sum \} from "\./math\.js" |
| 导入默认导出 | import add from "\./math\.js" |
| 同时导入两种导出 | import add, \{ PI \} from "\./math\.js" |
| 批量导入 | import \* as math from "\./math\.js" |

| 我们要转发什么？—— re\-export |  |
| --- | --- |
| 重新导出所有命名导出 | export \* from "\./math\.js" |
| 选择性重新导出 | export \{ add \} from "\./math\.js" |
| 重新导出并重命名 | export \{ add as sum \} from "\./math\.js" |
| 重新导出默认导出 | export \{ default as add \} from "\./math\.js" |