# JS 学习 —— 第十六章 DOM 进阶（二）

## 一、定时器

#### 1、setTimeout

之前已经学过 `setTimeout()`函数，但我们还未注意过 `setTimeout()` 的返回值。实际上它会返回一个计时器的 ID， 我们可以用这个 ID 来取消计时器：

```
const timer = setTimeout(() => {
    console.log('Hello');
}, 3000);

clearTimeout(timer);
```

这里出现了新方法：`clearTimeout(timer)` ，可以根据计时器的 ID 取消计时器。

#### 2、setInterval

`setInterval()` 和 `setTimeout()` 一样，都是定时执行某任务，但后者只执行一次，前者则周期性执行：

```
setInterval(() => console.log('hello'), 1000);
```

对于上面的代码，每过 1000ms 的周期，控制台会输出一次 hello。

同样地，setInterval 也可以通过 clearInterval 清除计时器。

#### 3、定时异步

如果想要每次执行某异步操作结束一段时间后重新执行它，不能用 setInterval。setInterval 只会定时启动回调函数，不会等回调函数的 async 结束后才计时、启动下一个回调函数。这时应该使用递归 setTimeout：

```
async function getAnswer() {
    await fetch('www.example.com');
    setTimeout(getAnswer, 1000);
}
getAnswer();
```

由于 setTimeout 参与异步的并发任务调度，每个函数在被调用后都会先结束再执行下个函数（**异步**的递归），因此不必担心栈溢出。

## 二、防抖和节流设计

### （一）防抖设计（debounce）

有的事件是连续发生的，例如用户不断在文本框中输入，会在短时间内触发大量事件。如果只为该事件绑定一个监听器，监听器就会不断被触发，导致业务代码反复执行。如果我们只需要这段业务代码在该事件最终完成（例如，用户输入完毕）时执行，就需要防抖设计。

#### 1、实现方法

防抖设计很简单：不立即执行业务函数，而是为其设立定时器。如果用户在定时器期间内重新触发该事件，则不执行业务代码，定时器重置；用户在定时器内不再触发事件，才执行业务函数。例如：（假设已实现 `searchProduct(name)`）

```
const inputer = document.getElementById('input');
let timer = null;
inputer.addEventListener('input', () => {
    clearTimeout(timer);
    timer = setTimeout(() => searchProduct(inputer.value), 300);
});
```

用户一旦在 0\.3s 内继续输入，timer 就会被延期，不触发 search；用户输入结束时触发 search。

注意：防抖只能取消定时器等，不能取消已经发出去的异步操作。

#### 2、封装防抖函数

可以把防抖设计封装为一个函数 `debounce()`，从而实现防抖设计的复用：

```
function debounce(fn, delay) {
    let timer = null;
    return function(...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn(...args), delay);
    }
}
```

这种方法会丢掉函数的 this（非箭头函数的 this 不继承，只留在 setTimeout 内部那一层，不会被传入 fn），因此 return 内部最好改用 call/apply 方法把 this 指定进去：

```
function debounce(fn, delay) {
    let timer = null;
    return function(...args) {
        clearTimeout(timer);
        timer = setTimeout(() => fn.apply(this, args), delay);
    }
}
```

这里综合出现了闭包、this、Function\.apply/call\(\)、args 剩余参数数组等用法。上面的函数的返回值已经是一个函数，所以它是一个 **高阶函数**。

调用方法是：

```
const debounceSearchProduct = debounce(searchProduct, 300);
inputer.addEventListener('input', () => debounceSearchProduct(inputer.value));
```

注意，不能把 debounceSearchProduct 的创建写到监听器的内部，否则每次事件被触发都会创建一个新的 debounce 词法环境，导致多次事件无法共用一个 timer。

### （二）节流设计（throttle）

节流和防抖类似但不同。节流的目的是减小更新频率——当一个事件连续发生时，每隔一段时间（即更新间隔）执行一次业务代码（例如，用户花了 10s 滚动页面，则每 0\.5s 更新一次进度条），而不是事件只要发生就执行业务代码。

#### 1、实现方法

节流可以不使用计时器，只需要使用 `Date.now()` 方法（返回毫秒单位的 Unix 时间戳）记录上一次成功操作的时间，下次监听器被触发时比对时间、确认是否超过了更新间隔，超过了则执行业务代码、重新记录时间，未超过则什么也不做。例如（已实现 `updateProgress()`）：

```
const content = document.getElementById('content');
let start = -Infinity;
content.addEventListener('scroll', () => {
    if (Date.now() - start >= 100) {
        start = Date.now();
        updateProgress();
    }
});
```

#### 2、封装函数

节流同样可以封装为函数，注意事项、使用方法和防抖一致：

```
function throttle(fn, delay) {
    let start = -Infinity;
    return function(...args) {
        if (Date.now() - start >= delay) {
            start = Date.now();
            fn.apply(this, args);
        }
    };
}

const throttleUpdateProgress = throttle(updateProgress, 100);
content.addEventListener('scroll', throttleUpdateProgress);
```

## 三、浏览器渲染机制与性能

### （一）浏览器的渲染机制

一个简化的浏览器渲染机制如下：

```text
        HTML                 CSS
          ▼                   ▼
       DOM 树              CSSOM
          └─────────┬─────────┘
                    ▼
             样式计算（Style）
                    ▼
                  渲染树
                    ▼
              布局（Layout）
                    ▼
              绘制（Paint）
                    ▼
             合成（Composite）
                    ▼
                 屏幕画面
```

- 第一阶段：浏览器解析 HTML 和 CSS，分别构建 DOM 和 CSSOM（**CSS 对象模型**），再根据样式规则进行最终样式计算，产生渲染树。
- 第二阶段：布局。浏览器确定元素的宽度、高度、位置、元素间的排列关系、文本的换行位置等，对各元素进行排版。

如果在文档已经生成后调整这些东西，则浏览器需要重新计算布局，即 **重排**（Reflow）或 **重新布局**（Relayout）。

- 第三阶段：绘制。浏览器根据各元素的样式，绘制出各元素的 背景颜色、文本、边框、阴影、图片 等。

如果在文档已经生成后调整这些东西，则浏览器需要重新绘制，称为 **重绘**（Repaint）。

- 第四阶段：合成。浏览器根据页面结构、样式和渲染优化策略，将部分绘制内容组织为合成层，并将它们组合成最终画面。

不同类型的样式修改可能跳过部分渲染阶段，例如修改背景颜色通常不需要重新布局，而 transform 和 opacity 在适当条件下可以仅更新合成结果。

### （二）JS 与浏览器渲染的关系

浏览器的页面渲染更新是在微任务全部清空后进行的：

```
┌──── 执行一个任务
│         ↓
│   清空微任务队列
│         ↓
│   浏览器有机会更新渲染
│         ↓
└───── 返回循环
```

浏览器并不会在每个任务（或每个任务内部的一部分代码）结束后就立即更新页面，它需要等渲染前面的任务清空后才能获得渲染机会。

#### 1、修改 DOM 不代表立即更新屏幕

例如：

```
test.textContent = "A";
test.textContent = "B";
test.textContent = "C";
```

我们最后只能看到 test 的文本内容变成了 C。浏览器并不会在 DOM 更新后立即重新渲染页面，它需要等一批任务都执行完后再取最后的结果重新渲染。A、B、C 在同一个同步任务中完成，浏览器只有等 A、B、C 都执行完后才获得渲染机会，于是只渲染 C。

#### 2、耗时操作可能阻碍页面渲染

```
test.textContent = "正在加载";
for (let i = 1; i <= 100000; i++) {
    // 模拟大量同步计算，耗时 2s
}
test.textContent = "加载结束";
```

实际上用户根本看不到刚开始的 “正在加载”，因为耗时的同步计算没有给浏览器渲染机会，浏览器只有到 “加载结束” 这句结束后才会拿到渲染机会，因此 “正在加载” 根本不会显示。

再比如：

```
async function tester() {
    test.textContent = "A";
    await Promise.resolve(100);
    test.textContent = "B";
}
tester();
```

```
async function tester() {
    test.textContent = "A";
    await new Promise(resolve => setTimeout(resolve, 1000));
    test.textContent = "B";
}
tester();
```

第一个同样看不到 A，而第二个则可以看到 A。在执行第一个时，宏任务处理到 await 并且求解出 `Promise.resolve(100)` 为 Fulfilled Promise，将其后代码安排到微任务中执行；随后进入微任务清空轮次，根据 Fulfilled Promise，执行 test\.textContent = "B"；然后浏览器才有渲染机会，于是只渲染出 B。

在执行第二个时，同样先执行到 await，对 Promise 进行初始化、注册 setTimeout 并设定一个后面执行的宏任务，随后主线程空出来（没有需要执行的微任务了），于是浏览器得到渲染机会，渲染出 A；定时器结束后，浏览器再渲染出 B。

### （三）强制重排 布局抖动

#### 1、强制重排

浏览器通常会合并一些批次的布局改动，再将其渲染出来：

```
element.style.width = '200px';
element.style.height = '100px';
element.style.padding = '20px';
```

浏览器并不是每一条语句后都会重新计算一次布局，而会将三个语句合并，计算出元素几何属性的总改变后再只重新计算一次布局。这有利于浏览器的性能。

但是下面的情况就不一样了：

```
element.style.width = '200px';
console.log(element.offsetWidth);
element.style.width = '300px';
console.log(element.offsetWidth);
```

offsetWidth 必须提供 **当前** 的布局尺寸，为了向 JS 返回正确的结果，浏览器会不得不立即进行计算，从而导致每条 style 语句执行完后都会触发布局的重新计算。

我们将这种情况称为 **强制重排（强制同步布局）**。并不是所有的 offsetWidth 都会触发强制重排，也不只有它会触发重排；只有当布局信息因 DOM 或样式修改而失效时，读取 offsetWidth 等需要最新布局信息的属性，才会强制浏览器进行重排。

#### 2、布局抖动

看下面的代码，它依次修改了多张卡片的宽度：

```
const cards = document.querySelectorAll('.card');            // 该卡片为 box-sizing:border-box
cards.forEach(card => {
    const width = card.offsetWidth;
    card.style.width = `${width + 10}px`;
});
```

逻辑上是正确的。但是 offsetWidth 会触发浏览器强制重排，导致很多无意义的重复计算。可以采用下面的方法，使浏览器能够一次性处理全部重排：

```
const cards = document.querySelectorAll('.card');
const cardWidths = Array.from(cards).map(item => item.offsetWidth);
cards.forEach((card, index) => {
    card.style.width = `${cardWidths[index] + 10}px`;
});
```

这体现了高性能 DOM 操作的黄金法则——**读写分离**。

### （四）其他原则

很多时候，最好的 JS 性能优化方案就是 **根本不需要写这段 JS**。应当遵循 HTML 负责结构、CSS 负责样式、JS 负责动作的分离原则，能用 HTML、CSS 设计的，最好不用 JS 实现。

## 四、浏览器的 rAF 渲染 API

### 假设我们需要使一个元素（div）匀速移动，JS 代码是：

```
setInterval(() => {
    div.style.left = Number(div.style.left.slice(0, -3)) + 1 + 'px';
}, 16);
```

时间设置为 16ms 是因为 1000ms / 60Hz ≈ 16ms。

我们希望 div 随着显示器、浏览器的重渲染而逐渐右移。然而 setInterval 并不保证两次执行的间距为 16ms，因为异步是并发操作（之前已经讲过了）。因此，元素状态的变化可能并不会和浏览器重渲染页面同步，会出现偏差、运动不均匀。为了同步，需要使用 requestAnimationFrame。

`requestAnimationFrame()`（简称为 rAF）是一个类似 setTimeout 的根据条件执行回调 API 的函数，它会在浏览器下一次画面重渲染前执行其回调函数。例如：

```
requestAnimationFrame(() => test.textContent = "A");            // 浏览器刷新前把 textContent 改为 A
```

对应的浏览器工作流程如下：

```
┌──── 执行一个任务
│         ↓
│   清空微任务队列
│         ↓
│   执行 rAF 的回调代码
│         ↓
│   浏览器有机会更新渲染
│         ↓
└───── 返回循环
```

这样可以使 \+1px 都发生在浏览器刷新前。但是 rAF 每次只会执行一次，多次执行同样需要递归：

```
function move() {
    div.style.left = Number(div.style.left.slice(0, -3)) + 1 + 'px';
    requestAnimationFrame(move);
}
requestAnimationFrame(move);
```

但是浏览器刷新的间隔仍然是不均匀的，因此运动仍然是不均匀的。事实上，rAF 会向回调函数传入一个时间戳 `timestamp`（和我们之前的 `Date.now()` 一致），这样我们可以根据时间、预定速度计算出所需的移动距离，从而使运动均匀。

除了动画外，rAF 还可以实现基于渲染的节流机制。对于连续发生的大量事件，JS 可以只浏览器渲染前统一执行一次业务代码，而不是每改一次就执行一次、造成大量无效/反复计算：

```
function updateCanvasData() { ... }        // 省略大量复杂业务代码
let pending = false;
pen.addEventListener('mousedown', () => {
    if (pending == true) return;
    pending = true;
    requestAnimationFrame(() => {
        pending = false;
        updateCanvasData();
    });
});
```

利用相同机制，也可以实现统一渲染更新（各部分请求的渲染更新都交给一个节流 rAF 封装函数，由其在浏览器更新时实现渲染更新）。

rAF 是为高级渲染功能提供的。如果只是为了实现普通移动动画，CSS 显然是更好的选择。

## 五、Observer 观察器机制

假设我们需要在某个对象发生变化（这个变化可能不是事件）时执行一定的操作，最基础的方法是使用 setInterval 轮询（Polling）它的状态，发现状态改变时执行操作。这种方法比较原始、浪费性能。现代浏览器提供了 Observer 观察器机制，允许我们为某个对象设立一个观察器，当它观察到该对象发生改变时即通知 JS 执行对应的代码，从而避免了不必要的轮询。

各种 Observer 的语法大体一致，都是：

```
const observer = new XxxObserver(callback);            // 定义该观察器的回调函数
observer.observe(object);                              // 定义该观察器观察的对象
```

停止观察：

```
observer.disconnect();
```

注意，observer 的命名是首字母大写的驼峰命名法（因为构造函数习惯首字母大写）。

### （一）MutationObserver 观察 DOM 变化

#### 1、基础语法

Mutation 意为变化、变异，MutationObserver 可以观察元素的 DOM 结构的变化。例如：

```
const div = document.createElement('div');
const test = new MutationObserver(() => console.log('Hello, World!'));
test.observe(div, {<观察属性列表>});

```

MutationObserver 的 observe 方法需要第二个参数，它是含有一个或多个开关（属性内容为 `false/true` 的属性）的对象：

- childList			观察子节点的增加和删除
- attributes			观察属性变化
- characterData		观察文本等字符数据变化
- subtree			**将观察范围扩展至后代节点**

例如：

```
test.observe(div, { attributes: true });
test.setAttribute('data-type', 'content');                // 控制台输出 Hello, World!
```

```
test.observe(div, { childList: true });
test.append(document.createElement('div'));              // 控制台输出 Hello, World!
```

#### 2、执行时机

MutationObserver 的回调函数会被作为后续的微任务执行。若在本轮微任务清空前发生了多次改动，MutationObserver 会将它们 “合并” 为一次操作，只调用一次回调函数。

```
const observer = new MutationObserver(records => {
    console.log('B', records.length);
});

observer.observe(productsEl, {
    childList: true
});

console.log('A');

productsEl.append(document.createElement('div'));
productsEl.append(document.createElement('div'));

console.log('C');
```

最终输出 `A C B 2`。两次改动触发 MutationObserver 并导致了一次回调函数微任务；A、C 作为主同步任务先执行完成，然后开始清空微任务队列，输出 B 2。

这里观察到 MutationObserver 向回调函数传入了一个 records 数组。这个数组记录了每次改动的信息，其长度（length）即改动次数，还有 `records[i].type`（改动类型）、`records[i].attributeName` （被改动的属性名）等信息。

### （二）ResizeObserver 和 IntersectionObserver

ResizeObserver 是观察元素的大小改动的，而 IntersectionObserver 观察的则是元素是否进入视口（例如，隐藏的元素通过滚动被显示出来了）。它们的基本语法和 MutationObserver 基本一致，也有相关开关、也会传入事件的 records 并且附上相关信息等。但是，ResizeObserver 在浏览器渲染阶段执行，而 IntersectionObserver 则作为普通任务执行。

> [!IMPORTANT]
> 如果 Observer 内部的改动仍然能触发 Observer，就可能导致 Observer 进入触发死循环，无法停止，需要特别注意。

## 六、再探浏览器任务调度机制

在学习 JavaScript 异步回调时，我们已经了解了微任务——宏任务机制。现在接触了更多的浏览器细节，有必要对它们做一下提升了。

根据 HTML 标准，浏览器任务有两种：微任务（microTask）和 任务（task）。为了便于教学，我们往往把后者称为宏任务（macroTask）。

#### 1、设置微任务机制的原因

先假设所有任务都是通过普通的任务队列执行的。以 Promise  为例：

```
Promise.resolve(true).then(() => console.log('A')).then(() => console.log('B'));

```

浏览器按任务注册时间执行，分别得到 A、B。

现在假设 A 执行完后用户突然执行了某些操作（例如，点击了鼠标），导致任务队列增加了一个新任务。根据顺序，它会穿插到 A、B 的中间。如果这个任务会影响到 A 或 B，他就会打断原本的 A \-\> B 的任务流程，造成无法确定的后果，并且使事件模型变得显著复杂。

于是我们设计了微任务检查点机制，给一些特定的任务，即往往负责解决一些代码的后续问题的 **微任务** 以更高的优先度。当宏任务（普通任务）执行完成后，浏览器会先一次性清空所有微任务、给出最终结果，再进入下一轮宏任务。这样，用户的操作、浏览器渲染操作等其他任务（宏任务）就不会穿插在微任务之间、打断微任务的执行。

#### 2、微任务和宏任务的特点

| 任务类型 | 该种任务之间的关系 | 完成时间 | 主要价值 |
| :---: | :---: | :---: | :---: |
| 普通任务（宏任务） | 相对独立 | 由浏览器任务调度决定 | 灵活调度 |
| 微任务 | 往往具有紧密的后续关系 | 在微任务检查点完成 | 执行顺序一致、后续处理及时 |

- 清空微任务队列时，新产生的微任务也会在本次检查点继续被处理。例如，微任务 then 产生的后续 then 仍然在本轮微任务中排队完成。
- 宏任务参与排队，使浏览器能灵活安排不同任务（例如在多个宏任务间插入一些响应用户鼠标等的小任务）；微任务统一清空，则保证了任务执行顺序的一致性、及时性。
- 并不是所有异步任务都是微任务。例如，setTimeout 任务的回调函数具有相对独立特点（它是定时、独立发生的，先后关系不那么紧密），因此作为宏任务执行。
- 微任务——宏任务只是在浏览器运行时下的一种 JavaScript 任务调度机制，NodeJS 等还有其他任务调度模型。

