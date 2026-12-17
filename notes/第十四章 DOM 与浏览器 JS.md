# JS学习——第十四章 DOM 与浏览器 JS

## 一、类数组对象及其行为

浏览器 JS 会涉及很多类数组对象，因此需要提前介绍。

### （一）类数组对象

类数组对象是 JS 中的一类数据结构，具有某些数组的特性（例如，可用下标访问、可求 length），但并不是数组：

```
<div class="button">确定</div>
<div class="button">取消</div>
```

```
const a = document.getElementsByClassName('button');      // 类数组对象
console.log(a[1]);            // 输出 <div class="button">取消</div>
console.log(a.length);        // 输出 2
```

类数组对象不是数组，原型链上没有 `Array.prototype`，因此无法使用数组的方法：

```
console.log(a.map(...));      // TypeError
```

有的类数组对象还有自己的方法，例如  `button.classList` 具有 add 和 remove 方法。

下面是一个简单的类数组对象：

```
const a = {
    0: "Apple",
    1: "Banana",
    length: 2
};

```

如果想要对类数组使用数组方法，可以使用 `Array.from()` 转化：

```
Object.setPrototype(a, Array.prototypeOf);
console.log(a.map(item => "1"));    // ["1","1"]
```

类数组为 JS 提供了多样的数据结构和对象方法，能够方便我们做一些操作。

### （二）迭代和枚举

JS 中有两种遍历：迭代（Iteration）和枚举（Enumeration）。

- 迭代：**按照一个对象定义的规则，依次取得一系列值。**通常通过迭代协议（`Symbol.iterator`）实现，也可自行设计迭代器来决定迭代规则。
- 枚举：将对象中符合条件的可枚举属性取出来，通常获取的是 **属性名**，也可通过 `Object.values` 等方法获取属性值。

迭代和枚举不完全相同。**所有 JS 对象都可使用枚举方法**（对象中 `enumerable` 标志为 false 的属性不会被枚举），但不是所有类数组对象都能迭代。数组可以迭代，但一些对象不可迭代。

几种常见的枚举和迭代方法：

- 枚举：`{...a}`（对象字面量展开）、`for ... in`、`Object.keys/values/entries()`。
- 迭代：`[...a]`（数组字面量展开）、`for ... of`、`forEach` 等数组方法。

例如：

```
const a = {
    0: "Apple",
    1: "Banana",
    length: 2
};

[...a];          // TypeError
Array.from(a).forEach(item => console.log(item));      // "Apple","Banana" 迭代
for (const item in a) { console.log(item); }            // "0","1","length" 枚举
```

当然，也有部分特殊的类数组对象支持迭代。\(对象想要支持迭代，需要专门定义迭代器；数组等自带迭代器，而普通对象默认没有，需要手动设置。\)

## 二、DOM 及 DOM 对象获取

### （一）DOM

浏览器为 JS 提供了很多 API，例如 document（管理 DOM）、window（管理浏览器窗口）、localStorage（管理本地存储数据）；其中DOM（Document Object Model，**文档对象模型**）是一种将 HTML 网页文档表示为对象树的模型。浏览器提供了一套 DOM API，让 JavaScript 等程序可以访问和修改文档。

我们往往将 DOM 称作 DOM 树：

```js
Document
   └── html
       ├── head
       |    └── title
       |         └── "My Website"
       └── body
            └── h1
                 └── "Hello World"

```

DOM 中有多种节点对象，比较重要的是三种：Document 整个文档、Element 元素节点、Text 文本节点。

JS 可以通过浏览器 API 获取 DOM 对象（指向页面中的各个元素），然后对这些对象进行修改，浏览器会根据改动修改 DOM，从而动态改变当前页面。

### （二）获取 DOM 对象

JS 提供了几种方法用于获取 DOM 对象。

#### 1、getElement\(s\) 系列方法

DOM 中的 document 对象可以直接在浏览器中使用，其包含三个方法：`getElementById`、`getElementsByClassName`、`getElementsByTagName`，分别可以使用 id、class 名、HTML 标签名来获取 DOM 元素：

```
<div id="a"></div>
```

```
const a = document.getElementsByTagName('div')[0];
const b = document.getElementById('a');
```

TagName、ClassName 获取的都是类数组，按 DOM 中自上而下的顺序排序；Id 直接返回一个 DOM 元素，找不到则返回 null。

#### 2、借用 CSS 选择器

可以使用 document 的 `querySelector`、`querySelectorAll` 加 CSS 选择器来选择元素。前者选中第一个出现的元素，后者选中所有元素，并且构成一个 NodeList：

```
<div data-type="true" class="hello"></div>
<div data-type="false" class="hello"></div>
```

```
document.querySelector("[data-type='true']");
document.querySelectorAll(".hello");
```

#### 3、两种方法的区别

CSS 选择器方法取到的是 NodeList，而 getElements 取到的是 HTMLCollection。

- NodeList 是 DOM 节点列表，包括元素、文本节点等，有动态也有静态的，这里是静态的；静态 NodeList 取得后不会自动更新，不会同步后面 DOM 的新变更。
- HTMLCollection 是 HTML 文档集合，包括元素节点。它是实时动态的，会随着 DOM 的动态更新而更新。
- NodeList 和 HTMLCollection 都是类数组对象，但它们都实现了迭代协议，是可迭代的（可使用如 for \.\.\. of、数组展开语法），但不能使用数组语法（如 forEach）。

JS 绑定的是元素，不是元素的位置（只是绑定时需要临时通过位置来找到这个元素），因此 DOM、NodeList 变动后，原来引用的元素仍然能正常引用，不会因位置改变而失效。

如果要遍历 DOM 元素，又要对 DOM 元素进行删改，可能会因为删改影响动态 HTMLCollection 的 length 而导致意外情况。例如：

```js
// 借用数组字面量表示法，假设 a 是 ["div1","div2"] 这样一个动态 HTMLCollection 类数组
for (let i = 0; i < a.length; i++) {
    a[i].remove();
}
console.log(a);        // ["div2"]
```

当 div1 被移除后，`a.length` 变为 1，for 循环条件不符合、退出循环，导致 div2 被漏删。这时可以先把动态 HTMLCollection 转化为静态数组（使用 `Array.from` 方法），再做更改。

```
Array.from(a).forEach(item => item.remove());
```

#### 4、注意事项

无论是 getElement\(s\) 还是借用 CSS 选择器，浏览器都并不保证能找到对象，因此最好先判断元素是否存在（是否为 null）。

```
const a = document.getElementById('topicA');
if (a !== null) {
    // 业务代码
}
```

### （三）从已有 DOM 元素获取新元素

如果已经有一个 DOM 元素，可以使用一系列方法，根据该元素和其他元素的位置关系来获取其他元素。

#### 1、根据方位获取

主要包括几个方法：

- `.children`  返回 **直接子元素 **的 NodeList。
- `.childNodes`  返回所有 **子节点 **的 NodeList。
- `.parentNode` 返回父节点，可能是 document、元素等
- `.firstChild` 或 `.lastChild` 返回第一个/最后一个子节点。

此外，还可以使用 `document.body` 来直接选中 `<body>`。

```
<div id="test">
    <span>Hello</span>
    <span>World</span>
</div>
```

```js
test.children[1].textContent = "JavaScript";            // 第二个 span 的内容会变为 JavaScript

```

**2、使用方法获取**

使用方法实际上就是 getElements 和借用 CSS 选择器系列的方法，只是其前缀对象改成其他 DOM 元素；此时，这些选择方法就只会作用于该 DOM 对象的下级。

```
test.getElementsByTagName('span');        // 获得 test 下的两个 span 元素，并构成 HTMLCollection
```

注意，`.getElementById` 只在 document 上有（id 是全 HTML 文档唯一的，没必要放到子 DOM 对象上查找）。

此外，还有一个 `.closest()` 方法，同样借用 CSS 选择器，会从自己开始，**向上** 选中离该元素最近的符合选择器条件的元素。

```
<div class="A" id="C"></div>
<div class="A" id="D">
    <div id="test"></div>
</div>
```

```
test.closest(".A");            // 选中 id 为 D 的元素
```

## 三、DOM 对象的文本内容

DOM 对象有 textContent 和 innerHTML 两个属性，分别对应着其中的文本节点和 HTML 内容。（为了描述方便，下面全部省略 `const test = document.getElementById('test')`）

### （一）textContent

#### 1、读取文本节点

test\.textContent 可读取 DOM 对象内的文本节点，并返回纯文本。如果该元素有后代文本节点，会选中所有后代文本节点。

```
<div id="test">
    Hello
    <span>World</span>
</div>
```

```
console.log(test.textContent);        // 输出 "\n    Hello\n    World\n"
```

textContent 会忽略 HTML 标签，同时原样保留原有的换行、空格等。

#### 2、修改文本节点

如果修改 `test.textContent`，HTML 会将该 DOM 元素的 HTML 标签内的所有内容替换为该文本。如果传入 HTML 标签，会发生转义。例如：

```
<div id="test">
    Hello
    <span>World</span>
</div>
```

```
test.textContent = "JavaScript";                  // 结果是 <div id="test">JavaScript</div>
test.textContent = "<span>Hello!</span>";         // 保存的确实是 <span>Hello!</span>，但浏览器显示时会将其转义为 &lt;span&gt;Hello!&lt;/span&gt;
```

### **（二）****innerHTML**

textContent 会将其内容转义为文本。如果想让内容被解析为 HTML 标签，可以使用 `test.innerHTML`，它会原样读写 DOM 元素的 HTML 标签内的所有内容：

```
<div id="test"><span>Hello</span></div>
```

```
console.log(test.innerHTML);                        // "<span>Hello</span>"
test.innerHTML = '<div>JavaScript</div>';           // <div id="test"><div>JavaScript</div></div>
```

使用 innerHTML 需要小心 XSS 攻击。

### （三）innerText

innerText 和 textContent 类似，但会考虑 CSS 样式造成的影响。例如，`display:none` 的 p 元素的文本不会被 innerText 获取，但可被 textContent 获取。

## 四、DOM 对象的 HTML 属性

例如，有一个 DOM 元素：

```
<img id="test" src="./img/1.png" height="100" />
```

这个元素有 id、src 和 height 三个 HTML 属性，它们可以被 JS 获取和修改。DOM 对象提供了 getAttribute、setAttribute 等用于读写 HTML 属性。

### （一）Attribute 系列方法

Attribute 系列主要有四个方法：

- `.getAttribute('属性')` 返回属性内容 **字符串**（需要数字时可使用 `Number()` 转换）；不存在则返回 null。
- `.setAttribute('属性','内容')` 设置属性内容。
- `.removeAttribute('属性')` 移除属性。
- `.hasAttribute('属性')` 检查属性是否存在，返回布尔值。

```
console.log(test.getAttribute('id'));                        // test
test.setAttribute('id', 'picture');
test.removeAttribute('id');
console.log(test.hasAttribute('id'));         // false
```

### （二）直接从 DOM 访问 HTML 属性

对于标准 HTML 属性，浏览器会直接将其映射到 DOM 元素的属性上。例如 `test.href`、`test.id`、`test.className` 等。

```
<button id="test" class="btn active" data-type="continue" disabled></button>
```

以上面的 HTML 代码为例：

#### 1、dataset 属性

HTML\-5 支持自定义属性，标准自定义属性由 `data-` 开头。JS 会将所有 data\- 属性取 “\-” 后面的文字，全部放入 dataset 对象之中：

```
console.log(test.dataset.type);        // 输出 continue
test.dataset.type = "next";            // data-type="next"
```

返回的属性内容都是字符串，可使用 `Number()` 转数字。

如果属性出现了连字符，需要使用驼峰命名法，例如 data\-user\-id 应该写 `.dataset.userId`。（为避免歧义，不能写 `.dataset['user-id']`）

#### 2、className 属性

可以用 `test.className` 取得 class 属性的内容。

```
console.log(test.className);        // "btn active"
```

#### 3、disabled 布尔属性

HTML disabled 属性规定组件是否被禁用。只要存在 disabled 属性，组件就会被禁用；可通过移除/添加 disabled 属性来解禁/禁用。

```
test.setAttribute('disabled', 'false');        // disabled="false", disabled 仍然存在，按钮仍然被禁用
test.removeAttribute('disabled');              // 按钮被启用
```

也可以使用 DOM 元素属性 `test.disabled`：

```
test.disabled = false;            // 不是 "false"，因为 Boolean("false") == true
```

### （三）DOM 属性和 HTML 属性的区别

DOM 属性和 HTML 属性相似但并不一致。例如：

```
<input id="test" value="Alice" />
```

这里的 value 是输入框中的预填内容。当用户把输入框中的内容改为 “Bob”：

- `test.value` 返回 Bob，因为它反应的是 DOM 元素的实时实际状态。
- `test.getAttribute('value')`  返回 Alice，因为它读取的是 HTML 标签中 value 属性的内容。

再比如 href 属性：

```
<a id="test" href="/product.html"></a>
```

```
console.log(test.getAttribute('href'));        // 输出 /product.html
console.log(test.href);            // 输出 https://www.example.com/product.html
```

`test.href` 会输出浏览器实际解析出的地址，而 `.getAttribute` 会直接取出 HTML 元素标签中描述的地址。

## 五、DOM 元素的样式

JS 提供了两种方式，可修改 DOM 元素的样式：修改元素的 HTML class 属性，或修改元素的 HTML 内联样式。

### （一）classList 属性

test\.classList 属性会返回一个类数组对象（DOMTokenList），包括该 DOM 元素的所有 class 属性：

```
<div id="test" class="btn active"></div>
```

```
console.log(test.classList);           // ["btn","active"] （这里借用数组字面量表示类数组）
```

可以使用 classList 方法切换元素的 class，从而更改元素的 CSS 样式：

- `.add('类名')` 添加 class。
- `.remove('类名')` 删除 class。
- `.contains('类名')`  判断某 class 是否存在。
- `.toggle('类名', bool)`  切换 class （如果该 class 原本存在，则删除它；否则添加它）。第二个参数决定是否强制操作。
- `.replace('旧类名','新类名')` 将旧 class 替换为新 class。

classList 系列方法传入的类名要求独立、非空且不包含空白字符（不能写 `.add('btn active')`）。只有传入的类名错误、DOM 对象不存在时，classList 的方法才会抛出错误。

```
test.classList.replace('active', 'hidden');
console.log(test.classList.contains('hidden'));            // true
```

此外，DOMTokenList 还有 `.forEach`、`for ... of`、展开语法，用法和数组一致。

### （二）style 属性

#### 1、基本方法

`div.style` 返回一个动态 CSS StyleDeclaration 对象（不是类数组，就是一个对象），可用于管理 DOM 对象的内联样式。例如：

```
<div id="test" style="color:red"></div>
```

```
console.log(test.style.color);             // red
test.style.backgroundColor = 'blue';       // style="color:red;background-color:blue"
```

使用连字符 “\-” 的 CSS 属性会被转为驼峰命名，例如 align\-items 变成 alignItems。也可以用方括号语法，如 `.style['--text-color'] = "red"`。此外，还有 CSS StyleDeclaration 的专有方法 `.style.setProperty()`，可设置重要程度，例如 `.style.setProperty('color','red','important')`。

#### 2、注意事项

style 修改的是 **内联属性**。JS 应该只修改必要的属性（例如，为隐藏元素设置 `display:block` 使之显示），需要大量切换样式时使用 CSS \+ JS 切换 class 实现。

此外，style 只能读内联样式，读不到最终计算出的完整 CSS 样式。如果想要读到最终计算样式，需要 `getComputedStyle()`：

```
#btn {
    position: fixed;
    top: 100px;
}
```

```
<div id="btn"></div>
```

```
console.log(btn.style.top);        // 得到 ""，因为内联中不存在 top CSS样式
const temp = getComputedStyle(btn);
console.log(temp.top);             // 100px
```

## 六、DOM 元素的几何属性

### （一）实际矩形几何 getBoundingClientRect\(\)

#### 1、视口坐标系

**视口（Viewport）**是一个浏览器概念，指浏览器中显示文档的 **屏幕区域**。视口坐标系以视口左上角为原点，向下为 y 轴正方向、向右为 x 轴正方向。

![1](assets/39376a143bd79873a2c9e815f5a93f23a4a6eb62d740168419c76df2809e1ec0.png){width=400px}

视口坐标系只看元素在屏幕上的绝对位置。如果一个元素原先居于浏览器视口左上角的（20px,50px）处，页面向上滚动 200px，它的坐标就会变成（20px，\-150px）。

#### 2、基础用法

JS 方法 `element.getBoundingClientRect()`  会返回一个 `DOMRect` 对象，包括以下属性：

- 几何属性：`width` 、`height` 分别是宽、高。
- 方位属性：`left` 、`right` 、`top` 、`bottom` ，分别是该元素在视口坐标系中左、右、上、下侧的坐标。left、top 还具有别名 x、y。

上面这些属性的值都是数字（像素），可以是小数，**没有加 px 单位**，使用时可能需要自己加 px 改为字符串。

DOMRect 返回的几何属性是元素的 **边框矩形**（border\-box，即 boder 本身及 border 内部的 content 和 padding），不包括 margin，而且是 **经过 transform 计算 **后的实际矩形（如果经过了旋转等，则是最小的能包围旋转后的图形的矩形）。例如：

```
.rect {
    position: fixed;
    box-sizing: content-box;
    height: 100px; /* content 区域占高度 100px */
    padding: 15px;
    border: 2px solid black; /* 边框占 2px */
    transform: scale(200%);
}
```

```
console.log(rect.getBoundingClientRect().height);            // 268，为 (100 + 15 * 2 + 2 * 2) * 2
```

DOMRect 得到的坐标是视口坐标系中的坐标，和 CSS 中的 `position:fixed` 所采用的坐标一致。

```
.rect {
    position: fixed;
    top: 50px;
    left: 100px;
}
```

```
['left', 'top'].forEach(item => {
    console.log(rect.getBoundingClientRect()[item]);        // 100 50
});
```

### （二）布局几何 offset

通过 `element.offsetXXX` 系列方法，我们可以获得元素实际参与浏览器布局计算的几何。offset 系列的取值也不带单位 px，一般返回整数。

#### 1、offsetWidth 和 offsetHeight

`element.offsetWidth` 和 `element.offsetHeight` 可以获得元素的宽高，计算方法也是边框矩形（border\-box）。不过，offset 给出的是 **布局尺寸**，是元素参与 HTML 文档布局计算时所用的尺寸，而不是元素的视觉尺寸，**不包括 transform 变换的结果**。例如：

```
.rect {
    position: fixed;
    box-sizing: border-box;
    width: 200px;
    transform: scale(200%);
}
```

```
console.log(rect.getBoundingClientRect().width, rect.offsetWidth);        // 400px 200px
```

#### 2、offsetLeft 和 offsetTop

`element.offsetLeft` 和 `element.offsetTop` 描述的是元素相对于其定位元素的 **相对偏移量**，它的坐标系是一个以其定位元素为原点的相对坐标系（XY轴方向和视口坐标系一致）。

可以通过 `child.offsetParent` 取得定位元素（返回一个 DOM 对象）。offsetParent 的获取规则是：先排除 fixed 等特别情况，再向上寻找离该元素最近的 position 不是 static 的父元素。如果找不到，一般返回 body；如果元素自己或上级元素 `display:none`，或元素是 `position:fixed`，则通常返回 null。

```
<div id="parent" style="position:relative;">
    <div id="test" style="position:relative; left:10px; top:20px;"></div>
</div>
```

```
console.log(test.offsetLeft, test.offsetTop);        // 10,20
console.log(test.offsetParent.id);                   // parent
```

offsetLeft 和 offsetTop 不会将元素的 margin 计入坐标。此外，如果元素的 position 为 fixed，则 offsetTop/Left 通常以视口原点作为定位原点。

### （三）可视几何、滚动几何 client/scroll

#### 1、width 和 height

通过 `element.clientWidth` 和 `element.clientHeight` 可以获取元素当前 **可见** 的宽度、高度；而 `element.scrollWidth` 和 `element.scrollHeight` 则获取元素完整可滚动内容区域的宽度和高度，包括当前没有显示出来的溢出内容。两者都只包括 content、padding。如果对应方向存在滚动条，也不包括滚动条的空间。

如果一个容器是滚动容器，则它的 client 宽高仅限于它显示的内容的那一小部分的宽高；而它的 scroll 宽高则是它的内容的完整宽高。例如：

```
.box {
    max-height: 100px;
    overflow-y: scroll;
}
.content {
    height: 900px;
    width: 20px;
}
```

```
console.log(box.scrollHeight, box.clientHeight);        // 900 100
```

这可以用来判断屏幕上的内容是否溢出。例如：

```
console.log(document.body.scrollHeight > document.body.clientHeight);        // 若出现滚动条，则输出 true，否则 false
```

#### 2、scrollTop 和 scrollLeft

`element.scrollTop`、`element.scrollLeft` 可以知道滚动容器的内容距离初始位置已经滚动了多少。如果修改 scrollTop 的内容，滚动容器的滚动位置会立即发生改变。

此外，还可以使用 `scrollTo()` 方法来滚动容器，传入值是一个对象：

```
box.scrollTo({
    top: 100,
    left: 50,
    behavior: 'smooth'            // 实现平滑滚动
});
```

```
window.scrollTo({
    top: 500,
    behavior: 'smooth'            // 实现平滑滚动
});
```

注意：scroll 系列是 **作用于滚动父容器 **上的，而不是作用于被滚动的内容的。滚动父容器的 padding 会被计入 scroll。

### （四）坐标转化

如果想得到以文档左上角为基准的坐标，可以用以下公式换算：

```
const rect = element.getBoundingClientRect();

const documentTop = rect.top + window.scrollY;
const documentLeft = rect.left + window.scrollX;
```

window\.scrollY 和 scrollX 都类似于元素的 scrollTop 和 scrollLeft。

### （五）修改元素的几何属性

上面介绍的几何属性都只能读取，不能修改（scrollTop、scrollLeft 除外），如果要修改，应该使用 JS 来操作元素的 CSS 样式。