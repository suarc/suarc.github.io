# JS学习——第十五章 DOM 进阶

## 一、动态创建、插入与删除 DOM 元素

我们之前学习的主要是获取和修改已有 DOM 元素。此外，浏览器 API 还提供了一些方法，允许我们动态地增删 DOM 元素。

### （一）创建元素 createElement\(\)

可以使用 `document.createElement('标签名')` 创建元素，同时为元素添加所需属性。例如：

```
const a = document.createElement('a');            // 创建了一个 <a>
a.href = "https://example.com";
a.textContent = "Hello JavaScript DOM";
```

这就相当于创建了下面的 HTML 元素：

```
<a href="https://example.com">Hello JavaScript DOM</a>
```

但是创建元素后，JS 并不会把元素自动添加到网页中，即该 DOM 元素是游离的，并不属于当前文档的 DOM 树。JS 允许一个 DOM 元素暂时处于文档的 DOM 树之外，从而允许我们先将一切都准备好、再把它放进去。

可以用 `el.isConnected` 判断元素是否属于 DOM 树：

```
console.log(a.isConnected);        // false
```

接下来我们可以使用插入元素的方法，将新元素插入到某个父节点中。**如果父节点已经连接到文档，新元素就会出现在页面中了**。

### （二）向下级插入元素 append\(\)、prepend\(\)

#### 1、插入元素

可以使用 `parent.append(child)` 或 `parent.prepend(child)` 函数将 child 元素插入到 parent 元素内。区别在于前者将 child 元素插入到父元素的末尾，后者则插入到父元素的最开头位置；两者语法非常接近，下面全部以 append 为例介绍。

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
parent.append(title, text, button);
```

结果是：

```
<div id="content">
    <h1></h1>
    <p></p>
    <button></button>
</div>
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

当需要批量操作元素时，手写长串的 document 方法会非常麻烦，因此这里用了数组解构\+数组方法的技巧来批量操作，比较简便。

结果是：

```
<div id="first">
    <div id="second"></div>
</div>
```

#### 3、插入文本节点

append 函数除了接受 DOM 元素外，还支持传入字符串，这时它创建的是文本节点（类似 textContent），传入内容不会被解析为 HTML，因此在显示时会被转义。

```
parent.append('<div>Hello!</div>');        // HTML 显示出来的结果是 <div id="content">&lt;div&gt;Hello!&lt;/div&gt;</div>

```

#### 4、appendChild\(\)

JS 还提供 `.appendChild()` 方法，和 append 类似，但它不支持插入字符串，也不支持同时插入多个节点。append 的返回值是 undefined，则 appendChild 返回成功插入的节点。显然，这两个方法的返回值很少需要使用。

### （三）向平级插入元素 before\(\)、after\(\)

append、prepend 均为向已有父元素的下级插入子元素；而 `.before()`、`.after()` 允许向已有元素的本级前后插入元素。它们的用法和 append 一致，只是插入位置不同。

例如：

```
<div id="content"></div>
```

```
const content = document.getElementById('content');
const title = document.createElement('h1');
title.textContent = "Hello World";
content.before(title);
```

结果是：

```
<h1>Hello World!</h1>
<div id="content"></div>
```

显然，被作为相对参照物的元素不能没有父节点，否则先后没有意义。如果参照元素没有父节点，before、after 不会报错，但也不会产生任何效果。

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

注意：remove 只是将元素从 DOM 树中移出去，并不是将该 DOM 对象直接从 JS 中删除。例如，执行完上面的代码后，仍然可以执行：

```
console.log(test.textContent);        // Hello
```

#### 2、替换元素 replaceWith\(\)

如果想用一个新元素替换一个原有元素，可以使用 `old.replaceWith(new)` 方法。

```
const newEl = document.createElement('div');
newEl.id = "learn";
test.replaceWith(newEl);
```

结果 `<div id="test">Hello</div>` 被替换为 `<div id="learn"></div>` 。

替换元素同样不会在 JS 中删掉原有元素，只要原有元素的引用还在，就仍然可以在 JS 中使用它。

replaceWith\(\) 语法同样支持传入字符串，此时它会把原有的 HTML 元素替换为一个转义过的文本节点。

### （五）DocumentFragment

DocumentFragment 是 JS 中一种特殊的 DOM 节点，可以理解为一个并不在 DOM 树中的临时 DOM 对象。我们可以先将需要生成的 DOM 子结构添加到 DocumentFragment 中，然后再一次性把 DocumentFragment 中的内容移动到 DOM 树内。（注意，是 Fragment，不是 Frame！）

在使用前，要先创建该节点：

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
const b = document.createElement('p');
fragment.append(a, b);

content.append(fragment);
```

结果是：

```
<div id="content">
    <h1></h1>
    <p></p>
</div>
```

注意：DocumentFragment 被 append 到一个具体元素上后，它会把自己的子节点全部 append 上去，而它自己是不会被放进去的；append 后 DocumentFragment 自身会被清空。

也可以使用普通游离元素的 append 实现类似 DocumentFragment 的效果，不过两者各有各的优势，应当择优选择。

DocumentFragment 主要支持以下方法：`getElementById()`、`querySelector()`、`querySelectorAll()`、`prepend()`、`append()`。

### （六）综合使用

下面是一个显示 5s 后自动关闭的通知弹窗的例子。（暂时忽略 CSS）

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

    // 也可用更加简洁的 setTimeout(()=>div.remove(),5000);
}

showWindow('Hello', 'Welcome to JavaScript DOM learning.', 'OK');
```