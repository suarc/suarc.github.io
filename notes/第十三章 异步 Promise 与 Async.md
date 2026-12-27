# JS 学习 —— 第十三章 异步 Promise 与 Async

## 一、同步和异步

JS 中，任务的执行方式有**同步**（Synchronous）和**异步**（Asynchronous）两种：

- 同步执行：前面的任务执行结束，才继续执行后面的任务；
- 异步执行：发起某项任务后，不必等待其完成，而可以继续执行下面的任务，**完成后再回来处理该任务的结果**。

某些情况下同步执行并不合适。例如，同步执行 httpRequest 会卡住整个页面。

注意：异步不等于多线程执行。异步实现的是 **并发**，不是 **并行**；并发只是调度任务，异步允许程序在等待某个操作完成时继续执行其他任务，实现并发。只有在等待异步操作执行完成的时间中执行的另一个任务结束时，异步任务才能继续执行。（JavaScript 主线程上的代码通常仍然是单线程执行的，但宿主环境可以并行处理某些异步操作。）

## 二、setTimeout 函数

setTimeout 函数是一个基本异步函数，规定延迟一段时间再执行某函数，这段时间内先执行接下来的代码。

基本语法如下：

```
setTimeout(<被调函数>,<时间>);      // 时间的单位是 ms
```

例如：

```
setTimeout(() => {
    console.log("A");
}, 1000);
```

意思是执行到此语句后，延迟 1s 再在控制台打印 A。

> [!NOTE]
> setTimeout 不是 JavaScript 基本语法，而是 NodeJS 和浏览器 API 提供的通用功能。

注意：由于异步执行是并发而非并行，setTimeout 并不保证被调函数的执行时间是规定的时间，setTimeout 中规定的时间只是一个 “最早运行时间”。例如：

```
setTimeout(() => {
    console.log("A");
}, 0);

console.log("B");

for (let i = 1; i <= 1000000; i++) {
    // 大量运算
}

console.log("C");
```

即使 setTimeout 规定的时间为 0，其也不能打断后面的 for 循环。这段代码最后执行的结果是：

```
B
C
A
```

定时器把 A 作为异步任务，然后先执行完 B、C ；之后才轮到 A。A 是以 setTimeout 异步方式声明的，因此会被往后排；定时器只规定了 JS 在多久后尝试执行它。

> [!NOTE]
> 这里 setTimeout、B、for 循环、C 属于同一个任务——模块主干代码自上而下的同步执行。

## 三、Promise 对象及基本运用

Promise 是 JavaScript 内置的对象，用于表示一个异步操作 **最终 **完成或失败的结果，它内部具有 Pending、Fulfilled、Rejected 三种状态。Promise 有些类似状态机，其状态改变时可以执行对应代码。异步函数可以绑定一个 Promise，然后通过改变 Promise 的状态来引发特定代码。

### （一）构建 Promise

首先要使用 new 方法构造 Promise 对象：

```
const a = new Promise((resolve, reject) => {
    setTimeout(() => {
        if (condition) resolve(result);
        else reject(result);
    }, 1000);      // 异步函数
});
```

Promise 构造函数接收一个执行器函数（executor），创建 Promise 时立即同步执行该函数。执行器通常负责启动异步操作，并在操作完成时调用 resolve 或 reject 通知 Promise 结果。 resolve 或 reject 是通过闭包得到的。

Promise 构造函数提供了 resolve、reject 两个函数，用于改变 Promise 状态为 fulfilled 或 rejected。异步函数通过闭包得到它们，并在适当的时候用它们通知 Promise 操作结果、引发相关的、需要异步结果才能执行的代码。resolve、reject 函数可接受一个 result 参数，作为此 Promise 的操作结果。

Promise 的状态确定后就无法改变。如果 Promise 此前已被设为 fulfilled，后续再 resolve\(\)、reject\(\) 是没用的。

若在被调函数内抛出一个异常，JS 会将此错误视为 **触发 reject\(Error\)**，即 Promise 以 rejected 状态和错误对象 Error 结果结束。

### （二）then/catch/finally 方法

当 promise 的状态分别为 fulfilled 和 rejected 时，会分别执行 `p.then` 和 `p.catch` 中的代码。只要 promise 的状态确定为 fulfilled 或 rejected，就会执行 `p.finally`。

```
p.then(<被调函数>);
p.catch(<被调函数>);
p.finally(<被调函数>);
```

`p.then` 和 `p.catch` 都会向被调函数中传入 Promise 的结果；`p.finally` 不传入，因为没有必要。（这里有些类似 try \{\.\.\.\} catch \{\.\.\.\} finally \{\.\.\.\} 但并不完全相同。）

实际上 `p.catch(fn)` 是 `p.then(undefined, fn)` 的简写。`p.then` 的完整写法是 `p.then`\(<fulfilled 回调函数\>, <rejected 回调函数\>\)，只是后者经常缺省、用单独的 `p.catch` 来实现，这样语义更清晰。

### （三）链式调用和错误传播

#### 1、基本规则

then、catch、finally 可以将上一个 Promise 的状态和结果处理为一个新的 Promise 对象，从而实现连续的 Promise 调用，即 **链式调用**。

- 若 then 正常执行，则 then 返回一个新的 Fulfilled Promise，其结果为 then 中的返回值（缺省则为 undefined）。
- 若 then 中返回另一个 Promise，则 then 跟随它的状态和结果（等它不再 Pending 时取它的结果和状态）。
- 若 then 中抛出了异常，则 then 返回一个 Rejected Promise，其内容为异常内容（常为 Error 对象）。
- 如果上一个 Promise 是 Rejected Promise，then 不执行，直接将 Rejected Promise 传下去。

catch 和 then 的行为类似：

- 如果上一个 Promise 是 Rejected Promise，则 catch 执行，且返回规则和 then 一样。
- 如果上一个 Promise 是 Fulfilled Promise，则 catch 不执行，直接将 Fulfilled Promise 传下去。

如果 Rejected Promise 传到最后都没有被 catch 变为 Fulfilled Promise，宿主环境会 **报告未处理的 Promise rejection**。具体处理行为由浏览器或 Node\.js 的运行环境决定。

finally 的规则要特殊一些：

- 如果 finally 中抛出了异常，则规则和 then 是一样的；
- 如果 finally 回调函数中返回了 Promise，则它会先等待 Promise 被解决，若解出 Rejected 则返回 Rejected Promise；
- 否则 finally 会把它的上一个 Promise 传下去，无视 finally 中 return 的值。

#### 2、示例分析

```
const p = new Promise(resolve => resolve(100));

p.then(result => {
    result = result * 2;
    console.log(result);
    return result;                    // [A]
}).then(result => {
    throw new Error('Error!');        // [B]
}).then(result => {
    console.log('C');                 // [C]
}).finally(() => {
    console.log('A');
}).catch(error => {
    console.log(error.message);
    return 100;
}).then(result => {
    console.log(result);              // [D]
})
```

最终的输出是 200 A Error\! 100。\[B\] 处抛出错误，导致后续 \[C\] 的 then 被跳过，产生 Rejected Promise 并传到 catch 处理；这导致 \[A\] 处的 result 随着 Promise 未能传下，\[D\] 处的 result 是 catch 处理完成后正常传下的。

#### 3、错误传播

链式调用会将抛出的错误放入 Promise 中、沿着链传播，我们可以在合适的地方放置 catch 捕获和处理，方便统一处理。

注意，如果将 then 展开写：

```
p.then(fnA, fnB);
```

则 fnA 中抛出的异常不会被 fnB 接到，因为它们是并列的。

链式调用使成功状态、错误信息等被放入 Promise 中、沿着链传播（而不是嵌套函数中那样一层层传播），避免了直接嵌套异步函数的回调地狱和管理混乱，语义更加清晰。

### （四）常量方法

如果想直接创建一个状态为 rejected/fulfilled 并且明确以某值为结果的 Promise，可以使用 `Promise.resolve()`、`Promise.reject()`。

```
Promise.resolve(500);                     // Fulfilled Promise, 结果 500
Promise.reject(new Error('Error!'))       // Rejected Promise, 结果 Error 且其 message 为 'Error!'
```

以 `Promise.resolve()` 为例，它可以等价为 new Promise\(resolve=\>resolve\(\)\)。

## 四、Promise 进阶

假设我们有三个并行操作（互不依赖），需要它们均执行结束后再执行某代码。then 链式调用需要等上一个 Promise 得到结果后再执行下一步操作，如果使用 then，需要依次、先后发起请求，会导致延迟叠加。对于这种情况，Promise 提供了一些组合方法，允许我们先分别发起这些操作，再使用 `Promise.all` 等方法统一协调它们的结果。

### （一）Promise\.all

使用 `Promise.all` 方法，可以允许我们同时协调三个异步操作，等它们全部执行结束后再返回 Fulfilled Promise，执行 then。

例如：

```
const p1 = getUser();        // Promise p1, 结果 A
const p2 = getProduct();     // Promise p2, 结果 B
const p3 = getWallet();      // Promise p3, 结果 C

Promise.all([p1, p2, p3])
    .then(result => console.log(result));      // ['A','B','C']
```

`Promise.all` 可接受一个数组，其中包括需要并行执行的几个 Promise；等这些 Promise 都 Fulfilled 时，`Promise.all` 会变为 Fulfilled，从而触发 then 的执行。

传给 then 的 result 是一个数组，其中包括各个 Promise 的结果（按 `Promise.all()` 的顺序出现）。

数组也有类似对象的解构语法：

```
const arr = [1, 2, 3];
const [a, b, c] = arr;
console.log(b);        // 2
```

因此可以简写：

```
Promise.all([p1,p2,p3])
  .then(([r1,r2,r3])=>{...});
```

括号表示 \[r1,r2,r3\] 是回调函数的参数列表。箭头函数中，若传入的参数在形参位置即被解构，则不能省略参数列表的括号。

注意：只要有一个输入 Promise 被拒绝，`Promise.all` 返回的 Promise 就会被拒绝，其拒绝原因是首先被处理到的拒绝原因。

传入空数组会使 `Promise.all` 直接以空数组完成；数组内填入普通值，`Promise.all` 会将其视为以该值完成的 Fulfilled Promise。

> [!NOTE]
> `Promise.all` 只负责判断，不负责管理。`Promise.all` 变 Rejected 并不会导致剩下的 Promise 被停止；`Promise.all` 也不负责启动传入给它的 Promise，启动是另外进行的。

### （二）Promise\.allSettled

在 `Promise.all` 中，只要出现一个 Rejected Promise，`Promise.all` 就会变为 Rejected。如果我们只是希望统一处理各个异步操作，不希望一个异步操作的失败连累其他所有异步操作，则可以使用 `Promise.allSettled`。

`Promise.allSettled` 基本语法和 all 相同，但不会因为 Rejected Promise 而使自己变为 Rejected。正常使用情况下，`Promise.allSettled` 会**等所有 Promise 都确定后再变为 fulfilled**，并且输出一个对象数组，描述各个 Promise 的情况：

```js
const p1 = Promise.resolve(100);
const p2 = Promise.reject(100);

Promise.allSettled([p1, p2]).then(result => console.log(result));
```

输出是：

```js
[
    { status: 'fulfilled', value: 100 },
    { status: 'rejected', reason: 100 }
]
```

随后就可以根据对象的内容，分别对不同异步操作进行处理。对象数组中对象排列顺序仍然和 Promise 传入顺序一致。

`Promise.allSettled`、`Promise.all` 都可以收到传回的 Rejected Promise，使之沿 allSettled、all 的调用链被处理。

### （三）Promise\.race\(\) 和 Promise\.any\(\)

假设我们需要从多个不同渠道执行同一操作（例如，从三个服务器获取同一张图片，谁先到就用谁的），就不必等待所有 Promise 均得出结果，只要一个 Promise 得出结果就可继续。这时，就需要使用 `Promise.race()`、`Promise.any()` 方法，其参数、回调函数传入值等规则和 `Promise.all` 一样。

#### 1、Promise\.race —— 取先得出结果的

`Promise.race` 规定：哪个 Promise 先得出结果（从 Pending 变为 Rejected 或 Fulfilled），就采用哪个 Promise 的状态和结果继续（“竞速”）。

例如，下面的代码实现了 httpRequest 超时处理：

```
const a = fetch(url);
const b = new Promise((resolve, reject) => {
    setTimeout(() => {
        reject(new Error('Timeout!'));
    }, 1000);
});

Promise.race([a, b]).then(result => { /*业务代码*/ }).catch(error => { /*超时处理*/ });
```

如果计时器先于 fetch 得出结果，则直接抛出错误，走超时处理的相关操作。

> [!NOTE]
> `Promise.race([])` 的状态永远是 Pending。

#### 2、Promise\.any —— 取先成功的

`Promise.race` 取先得出结果的，而 `Promise.any` 取先成功的。例如，从三个服务器获取同一张图片，第一个服务器立即返回 Rejected Promise，我们仍然希望能用后面的 Promise 中先到的那个。

例如：

```
const a = fetch('http://example.com/1/1.jpg');
const b = fetch('http://example.com/2/1.jpg');
Promise.any([a, b]).then( /*执行展示图片的代码*/);
```

哪个 fetch 成功，就取该 fetch 的 Promise 状态和结果。

如果全部失败，则 `Promise.any` 会返回一个 Rejected Promise，且其结果（错误对象）为 AggregateError。AggregateError 是一种特殊的错误对象，其包含 errors 属性，以数组原因展示各个 Promise 的失败原因，顺序与 `Promise.any` 传入数组顺序一致。例如：

```
const a = Promise.reject('Reason A');
const b = Promise.reject('Reason B');

Promise.any([a, b]).catch(error => {
    console.log(error.errors);      // ['Reason A','Reason B']
});
```

`Promise.any`\(\[\]\) 的状态是 Rejected，并且会抛 AggregateError。

## 五、宏任务和微任务

并发任务中，任务的顺序并不只看先后，还要看类型。

例如：

```
const p = new Promise((resolve, reject) => {
    setTimeout(() => {
        console.log('A');
    }, 0);
    reject(100);
});
p.catch((value) => { console.log('B'); });
```

结果是 B、A。这是因为 then、catch、finally 的回调函数是微任务，setTimeout\(\) 注册的回调函数则是宏任务，排队时微任务更优先。

JS 的任务排队机制可以理解为：宏任务中的同步代码 \-\> 完成微任务 \-\> 从头循环。每执行完一个宏任务，事件循环会检查并持续执行微任务队列，直到微任务队列清空，然后才进入后续任务。微任务执行期间如果又产生了新的微任务，也需要继续处理，而不是直接跳到下一个宏任务。整个 \.js 文件中的初始同步代码可以认为是第一个宏任务。

再看下面的代码：

```
const a = Promise.reject(new Error('Rejected'));

Promise.all([a]).then().catch(error => {
    console.log(error.message);
});

Promise.any([a]).catch(() => {
    console.log('Any');
});
```

输出结果是：

```
Any
Rejected
```

为什么 all 出现在上面，最终先输出的还是 any？因为 all 套了两层（then \+ catch），而 any 只有一层（catch）。其微任务是这样调度的：

```
[第一轮] 敲定 all([a])       ->  敲定 any([a])
[第二轮] 敲定 all([a]).then  ->  敲定 any([a]).catch 并且输出 'Any'
[第三轮] 敲定 all([a]).then().catch 并且输出 'Rejected'
```

虽然微任务是在一起清的，但微任务之间仍然有顺序——代码先后顺序和层级顺序。

## 六、Async 与 Await

Promise 解决了异步函数的回调地狱，但在异步函数较多时仍然可能比较复杂。为此，JS 在 Promise 的基础上设计了 Async 和 Await 语法。

### （一）async 关键字

async 加在 function 之前，用于声明异步函数：

```
async function getUser() {...}      // 普通函数声明
const obj = {
    async getData() {}              // 对象的函数方法声明
};
const test = async () => {};        // 表达式中箭头函数声明
```

异步函数的所有返回值都会被处理为 Promise，其内部代码可通过 return 来返回一个 Fulfilled Promise，通过 throw 异常值来返回一个 Rejected Promise。

```
async function test() {
    return 100;                         // Fulfilled Promise，结果为 100
}

async function test2() {
    throw new Error('Error!');          // Rejected Promise，结果为 Error 对象
}
```

没有 return 时，async 函数返回 undefined 为结果的 Fulfilled Promise；return 一个 Promise 时，返回的 Promise 会跟随该 Promise 的状态和结果。

async 近似于 new Promise\(\(resolve,reject\)=\>\{函数\}\)，但并不等同。可以这样理解：手动构建 Promise 需要我们自行调用 resolve、reject 管理 Promise 状态，而 async 可以帮我们自动管理 Promise 状态，我们只需要自然地使用 return 和 throw，从而简化语法。

调用函数时，async 函数的函数体会立即开始执行，并在遇到 await 时暂停当前函数。

### （二）await 关键字

await 用于等待一个值（通常是 Promise）的处理结果。若等待的 Promise 成功，则取得其成功结果；若等待的 Promise 失败，则**将其拒绝原因作为异常抛出**。之后恢复执行当前 async 函数。（显然，await 要写在异步环境中。）

基本语法如下：

```js
<等待结果> = await <待等待的值>;
```

某种意义上来说，await 有些类似于 `promise.then()`，只是回调函数内的代码被直接放到了后面。

例如：

```
async function test() {
    console.log('A');
    const result = await new Promise(resolve => setTimeout(() => { resolve('B') }, 1000));
    console.log(result);
}
```

结果应该是 A B。

注意：await 后并不是只能接 Promise。如果接的不是 Promise，await 会将其包装为 Promise（普通值 \-\> 结果为该值的 Fulfilled Promise）再处理。

还需要注意区别：await new Error\('A'\) 会得到 Fulfilled 但结果为 Error 对象的 Promise，因为它相当于 `Promise.resolve`\(new Error\('A'\)\)；而 await `Promise.reject()` 则会抛出异常。

await 不会阻塞 JS 主线程的执行，而只是在并发工作中调度任务。例如：

```
async function main() {
    console.log('A');
    const result = await new Promise(resolve => {
        setTimeout(() => {
            resolve(100);
        }, 1000);
    });
    console.log(result);
    console.log('B');
}
console.log('C');
main();
console.log('D');
```

结果应该是 C A D 100 B。await 不会阻塞 JS 主线程，而是暂停当前 async 函数。等待的值敲定后，async 函数后续部分会通过微任务机制恢复执行。恢复后，后续代码仍然按照普通同步代码的方式执行，直到再次遇到 await 等控制流程节点。

### （三）综合运用

下面是一个使用 Promise 写的异步代码片段：

```
const p = new Promise(resolve => resolve(100));

p.then(result => {
    return result * 2;
}).then(result => {
    console.log(result);
});
```

下面是 async / await 的简化写法：

```
async function test() {
    const p = new Promise(resolve => resolve(100));
    let result = await p;
    result = result * 2;
    console.log(result);
}

test();
```

显然 async/await 更加直观。不过 async/await 并没有取代 Promise，而是建立在 Promise 之上的语法。两者可以混合使用。

### （四）Await 的其他运用

某些情况下，我们可能会因为微任务的调度顺序而达不到想要的异步结果。例如：

```js
const data = getData();
const name = getName();
Promise.allSettled([data,name]).then(result => /* 省略相关业务代码、错误处理代码 */);
await id = getId(name.value);
```

这里 getId 会报错，因为 getName 这一异步操作要下一轮才求值，但本轮的 getId 就用了它。

为了解决这个问题，我们可以在 `Promise.allSettled` 前加上 await，这样就能保证 name 取到值后才轮到 getId 被调用。

## 七、Async/Await 中错误的处理

Async/Await 是建立在 Promise 上的语法糖，它允许我们用 return、throw 关键字和普通函数错误处理机制 try\-catch 等来自然地编写异步函数。

这就要涉及到 Rejected Promise、Promise 结果、`promise.catch()` 和 JS 异常、普通值、try\-catch 错误处理机制之间的关系和转化。

### （一）Async/Await 对 Promise 的转化

注意：这里的转化指的是根据原值产生一个新值，不是改写原值。

对于 Async：

- Async 会将正常的 return 值（或无 return 时的 undefined）转化为以该值为结果的 Fulfilled Promise。
- 如果 return 的是一个 Promise，则 Async 返回的 Promise 会跟随该 Promise 的状态和结果。
- 若 Async 异步函数中抛出异常，则 Async 会将其转化为以该值为失败原因的 Rejected Promise。

对于 Await：

- Await 会将其接到的 Fulfilled Promise 转化为普通值，其内容是 Promise 的结果。（如果接到普通值，就把它变成 Promise，再重新变回普通值。）
- 若 Await 接到了 Rejected Promise，则它会抛出异常。

它们的规则和 `promise.then` 的规则是类似的，其实就是保留信息量的前提下把普通值封装为 Promise，或者把 Promise 拆为普通值。Rejected 和异常相互转换，Promise 的值和异常原因/普通值相互转换，万变不离其宗。

### （二）使用 try\-catch 处理错误

`promise.catch()` 和 try\.\.\.catch 很像，但前者处理的是 Promise 链式调用中传播的 Rejected Promise，而后者处理的是异常。借助 Async/Await 对 Promise 的转化，我们可以同时利用这两个方法来处理错误。

#### 1、Await 错误处理

先看一个出错场景：

```
async function test() {
    const result = await Promise.reject(100);
    return result;
}
test();
```

这里 await 接到 Rejected Promise 后将其转化为了异常。于是，我们就可以使用 try\-catch 处理错误了：

```
async function test() {
    try {
        const result = await Promise.reject(100);
    }
    catch (error) {
        console.log(error);        // 100
    }
}          // 最终得到 undefined，因为 catch 解决了异常，同时并无新的 return
```

这里使用 await，是因为 Rejected Promise 本身不是异常，不能被 try\.\.\.catch 捕获；await 将 Rejected Promise 转化为了异常，使之能使用 try\.\.\.catch 处理。

> [!NOTE]
> try/catch 不需要知道错误来自同步代码还是异步操作，只要异常在 try 的执行流程中被抛出，就可以捕获；且一旦抛出错误，程序直接跳到 catch，try 的剩下部分不会执行。

#### 2、Async 错误处理

还是上面的出错场景：

```
async function test() {
    const result = await Promise.reject(100);
    return result;
}
test();
```

如果不在函数内侧使用 try\-catch，则 await 转化得到的异常会被 async 转化为 Rejected Promise。（如果它一直没有被处理，宿主环境会将其报告为未处理的 Promise rejection。）这时，我们就可以使用 `promise.catch()` 来处理了。

```
test().catch(error => {
    console.log(error);        // 100
});
```

所以说 Async/Await 和 Promise 不是对立关系，它们是一起作用的。

#### 3、特殊情况

假如程序中有一个单独的异步函数：

```
async function test() {
    recordLog();
}
```

这个函数用于记录日志，因此不参与当前业务异步函数的 await 和 return。假如它出错变成了 Rejected Promise，由于它不会被 return，async 和它没有关系、处理不了它，test\(\) 的结果会是 fulfilled Promise；它出错时是 Promise 而不是异常，在函数内用 try\-catch 也不行。这时的解决方法是直接改成 recordLog\(\)\.catch\(error =\> \{\.\.\.\}\) 即可，不用想太多。

### （三）总结

| 操作 | 结果 |
| --- | --- |
| `return 100`（async 内） | Fulfilled，结果 100 |
| `throw 100`（async 内） | Rejected，reason 为 100 |
| `await Promise.resolve(100)` | 取得普通值 100 |
| `await Promise.reject(100)` | 抛出数字 100 |
| `Promise.reject(100).catch(...)` | 接收数字 100 |
| `try { throw 100 } catch(e)` | 捕获数字 100 |

## 八、综合使用异步函数编程

我们已经有了 async 用于定义异步函数，有了 await 用于等待异步函数求出结果，有了 `Promise.all` 等方法可以组合多个 Promise。这样，我们就可以组合使用它们，完成复杂的异步任务：

```
export async function loadProductPage(id) {
    try {
        showLoading();

        const productTask = async function() {
            let product;
            try {
                product = await getProduct(id);
            }
            catch (error) {
                showProductError(error);
                return;
            }
            renderProduct(product);

            const [seller, recommendations] = await Promise.allSettled([getSeller(product.sellerId), getRecommendations(product.id)]);

            if (seller.status === 'fulfilled') renderSeller(seller.value);
            else showSellerUnavailable(seller.reason);

            if (recommendations.status === 'fulfilled') renderRecommendations(recommendations.value);
            else showRecommendationsUnavailable(recommendations.reason);
        };

        const commentsTask = async function() {
            let comments;
            try {
                comments = await getComments(id);
            }
            catch (error) {
                showCommentsUnavailable(error);
                return;
            }
            renderComments(comments);
        };

        await Promise.allSettled([productTask(), commentsTask()]);
    }
    catch (error) {
        console.log('出现一般错误！', error);
    }
    finally {
        hideLoading();
    }
}
```

上面的代码实现了如下顺序的异步操作：

```js
        获取商品信息            获取评论
        /        \
    商家信息    商品推荐
```

注意，在处理错误时，我们并未采用下面的写法：

```js
try {
    const product = await getProduct(id);
    renderProduct(product);
}
catch (error) {
    showProductError(error);
}
```

而是把 renderProduct\(\) 移到了外边，再通过 return 使错误时 renderProduct\(\) 不执行。

这是因为，如果把 renderProduct\(\) 放到里面，如果它意外报错，错误会被误判为 ProductError，干扰排查。JS 建议我们将 try\-catch 放在真正需要处理错误的地方，尽量把无关函数移出去，不要随便写包裹一大段内容的 try\-catch，从而避免错误的误判。