# JS学习——第十五章 DOM 进阶

## 一、动态创建、插入与删除 DOM 元素

我们之前学习的主要是获取和修改已有 DOM 元素。此外，浏览器 API 还提供了一些方法，允许我们动态地增删 DOM 元素。

### （一）创建元素 createElement\(\)

可以使用 `document.createElement('标签名')` 创建元素，同时为元素添加所需属性。例如：

```
const a = document.createElement('a');
a.textContent = "Hello JavaScript DOM";            // 结果是 <a>Hello JavaScript DOM</a>
console.log(a.isConnected);                        // false
```

创建元素后，JS 不会自动将它加到网页里，即该 DOM 元素是游离的（`el.isConnected == false`），不属于 DOM 文档树。如果要显示它，需要将它插入到已经存在于页面上的节点中。

### （二）向下级插入元素 append\(\)、prepend\(\)

#### 1、插入元素

`parent.append(child)` 或 `parent.prepend(child)` 可将 child 插入到 parent 内，前者插入到末尾，后者插入到开头。两者语法非常接近，下面以 append 为例。

例如，对于上面的元素 a：

```
<div id="content"></div>
```

```
const parent = document.getElementById('content');
parent.append(a);        // <div id="content"><a href="https://example.com">Hello JavaScript DOM</a></div>
```

还支持并列插入多个元素（用逗号分隔）：

```
const title = document.createElement('h1'), text = document.createElement('p'), button = document.createElement('button');
parent.append(title, text, button);        // <div id="content"><h1></h1><p></p><button></button></div>
```

#### 2、移动元素

如果传入的是已经存在的元素，append 方法可以将其移动过来：

```
<div id="first"></div>
<div id="second"></div>
```

```
const [first, second] = ['first', 'second'].map(item => document.getElementById(item));
first.append(second);
```

批量操作元素时，数组解构\+数组方法在批量操作方面比较简便。上面的结果是：

```
<div id="first">
    <div id="second"></div>
</div>
```

#### 3、插入文本节点

append 函数除了接受 DOM 元素外，还支持字符串，这时它创建文本节点，传入内容在显示时会被转义。

```
parent.append('<div>Hello!</div>');        // HTML 显示出来的结果是 <div id="content">&lt;div&gt;Hello!&lt;/div&gt;</div>

```

#### 4、appendChild\(\)

JS 还有 `.appendChild()` 方法，和 append 类似，但不支持插入字符串、不支持同时插入多个节点。append 的返回值是 undefined，而 appendChild 返回成功插入的节点。

### （三）向平级插入元素 before\(\)、after\(\)

`.before()`、`.after()` 允许向已有元素的本级前后插入元素，语法和 append 一致：

```
<div id="content"></div>
```

```
const title = document.createElement('h1');
title.textContent = "Hello World";
content.before(title);
```

结果是：

```
<h1>Hello World!</h1>
<div id="content"></div>
```

显然，被作为相对参照物的元素不能没有父节点，否则先后没有意义，不会报错，但也不会产生任何效果。

### （四）移除和替换元素 remove\(\)、replaceWith\(\)

#### 1、移除元素 remove\(\)

如果一个元素不再需要，可以使用 `el.remove()` 将其从 DOM 树中移除。

```
<div id="test">Hello</div>
```

```
const test = document.getElementById('test');
test.remove();
console.log(test.isConnected);        // false

```

remove\(\) 只是将元素移出 DOM 树，如果还保存了引用，该 DOM 元素仍然能在 JS 中被操作。

#### 2、替换元素 replaceWith\(\)

可以用 `old.replaceWith(new)` 替换掉一个元素。

```
const newEl = document.createElement('div');
newEl.id = "learn";
test.replaceWith(newEl);            // <div id="test">Hello</div> 被替换为 <div id="learn"></div>
```

被替换的元素也不会从 JS 中消失。replaceWith 也支持字符串，传入内容在显示时会被转义、不会被解析为 HTML。

### （五）DocumentFragment（不是 Frane！）

DocumentFragment 是一种特殊的 DOM 节点，一个不在 DOM 树中的临时 DOM 容器。可以先将需要的 DOM 元素加到它里面，再统一把 DocumentFragment 中的内容移到 DOM 树内。

先创建 DocumentFragment：

```
const fragment = document.createDocumentFragment();
```

使用方法很简单：

```
<div id="content"></div>
```

```
const content = document.getElementById('content');        // DOM 中要插入新元素的一个节点
const a = document.createElement('h1');
fragment.append(a);
content.append(fragment);
```

结果是：

```
<div id="content">
    <h1></h1>
</div>
```

注意：DocumentFragment 不会把自己 append 进去。操作完成后，DocumentFragment 会被清空。

DocumentFragment 本身支持 `getElementById()`、`querySelector()`、`querySelectorAll()`、`prepend()`、`append()`。

### （六）综合使用

下面是一个显示 5s 后自动关闭的通知弹窗的例子。

```
async function showWindow(titleBar, textArea, btnText) {
    const [div, title, text, btn] = ['div', 'h1', 'p', 'button'].map(item => document.createElement(item));

    title.textContent = titleBar;
    text.textContent = textArea;
    btn.textContent = btnText;

    div.append(title, text, btn);
    document.body.append(div);

    await new Promise(resolve => setTimeout(resolve, 5000));
    div.remove();
}

showWindow('Hello', 'Welcome to JavaScript DOM learning.', 'OK');
```

## 二、DOM 事件系统

### （一）事件和事件监听

事件是浏览器对某种行为或变化进行通知的机制。下面是常见事件：

| 事件 | 发生条件 | 事件 | 发生条件 |
| --- | --- | --- | --- |
| click | 用户点击元素（左键触发） | keydown | 键盘按键按下 |
| dblclick | 用户双击元素（左键触发） | keyup | 键盘按键释放 |
| mouseenter | 鼠标进入元素 | input | 输入框内容发生变化 |
| mouseleave | 鼠标离开元素 | change | 表单控件的值发生提交式变化 |
| mousedown | 鼠标按键按下（左/中/右键均触发） | submit | 表单提交 |
| mouseup | 鼠标按键释放（左/中/右键均触发） | focus | 元素获得焦点 |
| —— | —— | blur | 元素失去焦点 |

事件不是 JS 主动轮询的，而是由浏览器通知给 JS 的，因此需要提前注册好 **事件监听器** 并提供回调函数。

### （二）事件监听器 EventListener

#### 1、传统办法（不注册监听器）

DOM 对象本身具有事件属性（ `element.eventType` ），可以接受一个事件发生时调用的回调函数：

```
button.onclick = () => console.log('A');
```

一个事件属性只能存放一个函数，重复设置会导致覆盖。

#### 2、注册监听器 addEventListener\(\)

使用 `.addEventListener()`可以给 DOM 元素增加事件监听器，基本语法是 `element.addEventListener(eventType, callback)` 。

```
content.addEventListener('click', () => { console.log('Hello JS'); });        // 点击 content 输出 Hello JS
```

一个 DOM 元素可以注册多个监听器。监听器的事件可以相同，但回调函数必须不同，回调函数相同时只注册一次。

#### 3、移除监听器 removeEventListener\(\)

可以通过 `element.removeEventListener(eventType, callback)` 移除事件监听器，需要在对应 DOM 对象上传入事件和对应的回调函数：

```
function sayHello() {
    console.log('Hello!');
}
content.addEventListener('click', sayHello);
content.removeEventListener('click', sayHello);         // 点击 content 后不再输出 Hello
```

注意：remove 的函数必须和 add 时的 **完全一致**，而不是字面一致。下面的代码是无效的，两个箭头函数并不相同：

```
content.addEventListener('click', () => console.log('Hello'));
content.removeEventListener('click', () => console.log('Hello'));        // 无效！
```

### （三）事件对象

有时候只知道事件发生不够，还需要知道事件的具体细节（例如，键盘上按下了哪个键）。JS 为我们提供了 **事件对象**，允许我们得知这些信息。

#### 1、基本方法

当事件发生时，JS 会将事件对象作为参数传入事件监听器的回调函数。

```
btn.addEventListener('click', event => {
    console.log(typeof event);            // object
})
```

#### 2、常用属性

- `.type` 事件类型（如 click）。
- `.target` 事件最初发生的元素（返回 DOM 对象）。
- `.currentTarget` 当前正在执行监听器的元素（返回 DOM 对象）。

target 和 currentTarget 并不总是相同。例如：

```
<div id="parent">
    <div id="child"></div>
</div>
```

```
parent.addEventListener('click', (e) => {
    console.log(e.target.id, e.currentTarget.id)        // child, parent
});

```

当子元素被点击时，父元素也会响应事件，因此 currentTarget 得到 parent；而第一个触发点击事件的元素是 child，因此 target 得到 child。

- `.button` 按下鼠标时对应的键，0、1、2 分别为左、中、右键。
- `.key` 按下键盘时对应按键的字符串，例如 `' '`、`'A'`、`'a'`。

此外还有两个和表单有联系的属性：

- `.value` Text Input（文本框）中填写的值。
- `.checked` Check（复选框）是否被选中。

## 三、DOM 事件传播机制

看下面的代码：

```
<div id="parent">
    <div id="child">
        <button id="btn">点击我</button>
    </div>
</div>
```

```
const [parent, child, btn] = ['parent', 'child', 'btn'].map(item => document.getElementById(item));

parent.addEventListener('click', () => console.log('parent'));
child.addEventListener('click', () => console.log('child'));
btn.addEventListener('click', () => console.log('btn'));
```

点击 button 时，不止会输出 btn，而是会输出 btn、child、parent。浏览器不仅会处理事件发生的目标元素，还会 **按一定的规则处理其上级元素**。这就是 **事件传播机制**。

### （一）事件传播机制

事件传播机制主要分为三个阶段：

- 捕获过程：浏览器从 DOM 根节点开始 **由外向内** 将事件通知给沿路元素，上面是 `DOM 根节点 ==> parent --> child --> [btn]` 。
- 目标阶段：浏览器到达了发生对应事件的 DOM 元素，上面是 btn。
- 冒泡过程：浏览器再从该元素出发，**由内向外** 将事件通知给沿路元素，上面是 `[btn] --> child --> parent ==> DOM 根节点` 。

```js
        DOM 根节点 ==> parent --> child --> [btn] --> child --> parent ==> DOM 根节点
        |            捕获阶段            | 目标阶段 |            冒泡阶段            |
```

#### 1、冒泡监听和捕获监听

`.addEventListener()` 还有第三个参数，规定它监听的是冒泡过程（false，默认）还是捕获过程（true）：

```
element.addEventListener('click', fn);             // 冒泡监听，默认
element.addEventListener('click', fn, true);       // 捕获监听
```

冒泡阶段只触发冒泡监听器，捕获阶段只触发捕获监听器。最上面的代码使用的是冒泡监听。

#### 2、目标监听

当事件到达目标时，会执行目标上的监听器。由于目标元素是事件的触发元素，它的所有监听器都会被触发（但 **捕获监听器优先执行**）：

```
input.addEventListener('focus', () => console.log('A'));
input.addEventListener('focus', () => console.log('B'), true);
// 最终输出 B A
```

#### 3、事件类型

不是所有的事件都会冒泡，例如 `focus、blur、mouseenter、mouseleave`。它们的特异性较高，直接作用于触发元素，一般不必冒泡，在冒泡阶段不触发冒泡监听器。（注意：非冒泡事件只是规定了事件达到目标元素后不继续进入冒泡阶段，目标元素上的冒泡监听器仍会被触发。）（focusin、focusout 冒泡。）

可通过 event\.bubbles 判断事件是否冒泡；

```
input.addEventListener('focus', (event) => console.log(event.bubbles));        // false
```

此外，event 对象还具有 `event.eventPhase`，可以知道事件的阶段（1 是捕获，2 是目标，3 是冒泡）：

```
btn.addEventListener('click', (event) => console.log(event.eventPhase), true);        // 输出 1，因为该捕获处理器是目标阶段执行的
```

### （二）停止事件传播

#### 1、stopPropagation\(\) 和 stopImmediatePropagation\(\)

如果我们不想让事件继续传播，可以使用 `event.stopPropagation()` 终止：

```
<div id="parent">
    <button id="btn">点击我</button>
</div>
```

```
const [parent, btn] = ['parent', 'btn'].map(item => document.getElementById(item));
parent.addEventListener('click', (event) => {
    console.log('parent');
    event.stopPropagation();
}, true);
btn.addEventListener('click', () => console.log('btn'), true);
```

此时点击 button，只会输出 parent，因为事件捕获阶段 parent 终止了事件继续传给 btn。

`event.stopPropagation()` 只会终止事件向上下级元素的传播，若本元素仍有其他监听器，它们仍会被触发：

```
btn.addEventListener('click', e => e.stopPropagation());
btn.addEventListener('click', () => console.log('A'));        // 点 btn 时仍然会输出 A
```

这时可以用 `event.stopImmediatePropagation()` ，它会立即终止事件，不再触发后续任何监听器。

#### 2、preventDefault

有时事件触发时，浏览器有一套自己的默认行为（在 JS 处理完事件后才发生），例如 <a\> 的链接跳转：

```
<a href="https://www.example.com">example</a>
```

假设链接失效了、要暂时禁用跳转，不能使用 `event.stopPropagation()`（因为这不是 JS 的事件），而应该使用 `event.preventDefault()` ，它允许我们阻止浏览器的默认事件：

```
a.addEventListener('click', e => e.preventDefault());
```

## 四、DOM 事件委托机制

下面是一个商品展示卡片页：

```
<div id="parent" class="productDispPage">
    <div class="card" id="p1">
        <h2>KeyBoard</h2>
        <p>50$</p>
    </div>
    <div class="card" id="p2">
        <h2>Surface Pro 4</h2>
        <p>4000$</p>
    </div>
</div>
```

要实现点击商品打开详情页（已写好 `productOpen(id)`），普通方法如下：

```
const parent = document.getElementById('parent');
Array.from(parent.children).forEach(item => item.addEventListener('click', () => {
    const id = item.id;
    productOpen(id);
}));
```

我们需要遍历各个 DOM 对象，依次为它们添加监听器；如果中途还有新增 DOM 对象，还需要专门为它们添加监听器，比较麻烦。

一种解决方法是把监听器绑定写在 addCard\(\) 和 removeCard\(\) 这两个负责加、删卡片的函数中。这样可以自动为新元素增加监听器，但仍然有一个问题：每一个元素都具有自己的监听器，如果元素很多，过多的监听器会影响浏览器的性能。

事实上，我们可以只在父元素上加一个监听器，然后让子元素的事件冒泡到父元素上、由父元素代为处理，这就是 **事件委托**。

### （一）实现事件委托

上面的代码通过事件委托是这样实现的：

```
const parent = document.getElementById('parent');
parent.addEventListener('click', (e) => {
    const card = e.target.closest('.card');
    if (card && parent.contains(card)) productOpen(card.id);            // 加入 card && 是为了保证成功获取了 card
});
```

点击事件从 card 冒泡到 parent 上，parent 再通过 `event.target` 确定事件最初是在哪个元素上发生的，从而确定被点击的卡片，执行对应动作。

- 若点中了 card 内的 p，则 event\.target 会是 p 而不是 card，因此需要 `event.target.closest('.card')` 来向上选中 card（会从自己开始查找）。
- 为了保证是 card 而不是 parent 的其他空白区域被点中，需要使用 “card &&”。
- 为了防止意外选中外面的 card，用 `parent.contains()` 确定选中的是 parent 内的元素。

### （二）区分事件

下面是一个商品卡片页：

```
<div id="parent">
    <div class="card" id="p1">
        <h2 class="title">Surface 4 Pro, 4000$</h2>
        <div class="options">
            <!--省略其他按钮-->
            <button class="removeButton"></button>
        </div>
    </div>
</div>
```

如果需要点删除按钮时删除 card（已实现 `productRemove(id)` ），点其他区域时则打开详情页，则传统方法需要：

```
Array.from(parent.children).forEach(item => {
    // 给删除按钮绑定监听器
    item.querySelector('.removeButton').addEventListener('click', (e) => {
        productRemove(item.id);
        e.stopPropagation();
    });
    // 给卡片绑定监听器
    item.addEventListener('click', () => productOpen(item.id));
});
```

这里借助了事件冒泡和 stopPropagation\(\) 来实现删除按钮的点击不会导致页面详情页被打开，比较巧妙。用事件委托则是这样实现的：

```
parent.addEventListener('click', (event) => {
    // 检测是否点到了卡片
    const card = event.target.closest('.card');
    if (!card || !parent.contains(card)) return;
    // 检测是否点到了删除按钮
    const removeButton = event.target.closest('.removeButton');
    if (removeButton && parent.contains(removeButton)) productRemove(card.id);
    else productOpen(card.id);
});
```

如果按钮很多，可以使用函数映射表的方法来优化：

```
<div class="options" id="parent">
    <button data-type="remove">Remove</button>
    <button data-type="share">Share</button>
</div>
```

```
function cardremove(id) {...}
function cardshare(id) {...}
const actions = {
    remove: cardremove,
    share: cardshare
}
parent.addEventListener('click',(e)=>{
    const btn = e.target.closest('button');
    if (btn && parent.contains(btn)) actions[btn.dataset.type]?.(card.id);        // 这里其实没必要 closest 和检测 contains，其他情况下可能需要
});
```

直接从 data\-type 中取得函数名，然后调用对应函数，这样可以避免大量的 if\.\.\.else 语句。

### （三）事件委托的优缺点

事件委托方法具有以下优点：

- 可以大量减少监听器的使用，提升页面性能；
- 语义更清晰，不用在元素增删时管理监听器的增删，只要将元素放进去，它就会自然地具有对应行为；
- 代码全部集中在一处，管理起来也更加方便。

逐个添加监听器的方法也有它的优点，例如它的特异性更高，可以为每个不同元素添加不同行为，等等。并没有哪一个是绝对最好的，应当在合适时选择合适的工具。

值得一提的是，现代浏览器已经能很好地处理大量监听器带来的性能问题，因此性能优势已经不是事件委托机制的主要优势。实际开发中，事件委托的优势更多体现在动态元素管理和代码组织上，不应单纯为了性能而使用事件委托。

还有一点：事件委托依赖事件传播，通常使用冒泡机制，因此不适合直接处理不冒泡的事件。例如，focus 是不能使用事件委托的。