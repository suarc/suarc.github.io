# JS学习——第十四章 DOM 与浏览器 JS

## 一、类数组对象及其行为

### （一）类数组对象

浏览器 JS 会涉及很多类数组对象，因此需要提前介绍。

类数组对象是 JS 中的一类数据结构（不是一种单独的数据类型），它具有某些数组的特性，但并不是数组。

例如，类数组对象往往可以通过下标访问内容，也可以求 length：

```
<div class="button">确定</div>
<div class="button">取消</div>
```

```
const a = document.getElementsByClassName('button');      // 类数组对象
console.log(a[1]);            // 输出 <div class="button">取消</div>
console.log(a.length);        // 输出 2
```

但类数组对象不是数组，原型链上没有 `Array.prototype`，因此无法使用数组的方法：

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

如果想要对类数组使用数组方法，可以使用 `Array.from()` 转化，也可以直接为其设置原型链为 `Array.prototype`（但仅供教学了解，不建议这么用，可能出问题）。

```
Object.setPrototype(a, Array.prototypeOf);
console.log(a.map(item => "1"));    // ["1","1"]
```

类数组为 JS 提供了多样的数据结构和对象方法，能够方便我们做一些操作。

### （二）迭代和枚举

JS 中有两种遍历：迭代（Iteration）和枚举（Enumeration）。

- 迭代：**按照一个对象定义的规则，依次取得一系列值。**通常通过迭代协议（`Symbol.iterator`）实现，我们也可以自行设计迭代器来决定迭代规则。
- 枚举：将对象中符合条件的可枚举属性取出来，通常获取的是 **属性名**，也可以通过 `Object.values` 等方法获取属性值。

迭代和枚举很像，但不完全相同。**所有 JS 对象都可使用枚举方法**（对象中 `enumerable` 标志为 false 的属性不会被枚举出来，但不影响对象本身可使用枚举方法），但不是所有类数组对象都能迭代。数组可以迭代，而一些对象是不可迭代的。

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

当然，也有部分特殊的类数组对象支持迭代。从更高级的 JS 知识来解释，对象想要支持迭代，需要专门定义迭代器；数组等自带迭代器，而普通对象默认没有，需要手动设置。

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

JS 可以通过浏览器 API 获取 DOM 对象（它们指向 DOM 中的各个元素），然后对这些对象进行修改。浏览器会根据 JS 的改动修改 DOM，从而动态改变当前页面。DOM 对象一般具有 textContent（元素内的文本节点）、style（内联 CSS 样式）、classList（class 属性）等属性。

### （二）获取 DOM 对象

JS 提供了几种主要方法，用于获取 DOM 对象。

#### 1、getElement\(s\) 系列方法

DOM 中的 document 对象可以直接在浏览器 JS 中使用，其包含三个方法：`getElementById`、`getElementsByClassName`、`getElementsByTagName`，分别可以使用 id、class 名、HTML 标签名来获取 DOM 元素。例如：

```
<div id="a"></div>
```

```
const a = document.getElementsByTagName('div')[0];
const b = document.getElementById('a');
```

TagName、ClassName 获取的都是类数组，按 DOM 中自上而下的顺序排序；Id 直接返回一个 DOM 元素，找不到则返回 null。

#### 2、借用 CSS 选择器

可以使用 document 的 `querySelector`、`querySelectorAll` 加 CSS 选择器来选择元素。前者选中第一个出现的元素，后者选中所有元素，并且构成一个 NodeList。

例如：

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

DOM、NodeList 变动后，原来引用的元素仍然能正常引用，不会因为它的位置变了就失效；JS 绑定的是元素，不是元素的位置，只是绑定时需要临时通过位置来找到这个元素。即便元素被删除，原有引用仍然能正常使用，只是它指向的元素已经是一个脱离了 DOM 的元素，暂时已经没有了意义（后面还能加回去）。

如果要对 DOM 元素进行遍历，又要对 DOM 元素进行删改，可能会因为删改影响动态 HTMLCollection 的 length 而导致意外情况。例如：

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

无论是 getElement\(s\) 还是借用 CSS 选择器，浏览器都并不保证能找到对象，因此最好先判断元素是否存在，再使用它们。

```
const a = document.getElementById('topicA');
if (a !== null) {
    // 业务代码
}
```

此外，还可以使用 `document.body` 来直接选中 `<body>`。

### （三）从已有 DOM 元素获取新元素

如果已经有一个 DOM 元素，可以使用一系列方法，根据该元素与其他元素的空间位置来获取其他元素。

#### 1、根据方位获取

主要包括几个方法：

- `.children`  返回 **直接子元素 **的 NodeList。
- `.childNodes`  返回所有 **子节点 **的 NodeList。
- `.parentNode` 返回父节点，可能是 document、元素等
- `.firstChild` 或 `.lastChild` 返回第一个/最后一个子节点。

例如：

```
<div id="test">
    <span>Hello</span>
    <span>World</span>
</div>
```

```js
test.children[1].textContent = "JavaScript";

```

第二个 span 的内容会变为 JavaScript。

#### 2、使用方法获取

使用方法实际上就是 getElements 和借用 CSS 选择器系列的方法，只是其前缀对象不再是 document，而是其他 DOM 元素；此时，这些选择方法就只会作用于该 DOM 对象的下级。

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

之前讲的两种获取元素的方法（getElement\(s\) 等等），实际上就是在 document 这一根级 DOM 对象出发寻找其下级元素。

## 三、获取和修改 DOM 对象的文本内容

得到 DOM 对象后，就可以通过改变它们来改变页面了。这一节先修改最基本的文本内容。

DOM 对象有 textContent 和 innerHTML 两个属性，分别对应着其中的文本节点和 HTML 内容。（为了描述方便，下面全部省略 `const test = document.getElementById('test')`。）

### （一）textContent

#### 1、读取文本节点

test\.textContent 可读取 DOM 对象内的文本节点，并且返回纯文本。如果该元素有后代文本节点，会选中所有后代文本节点。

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

如果修改 `test.textContent`，HTML 会将该 DOM 元素的 HTML 标签内的所有内容替换为该文本。例如：

```
<div id="test">
    Hello
    <span>World</span>
</div>
```

```
test.textContent = "JavaScript";                  // 结果是 <div id="test">JavaScript</div>
```

如果传入 HTML 标签，会发生转义：

```
test.textContent = "<span>Hello!</span>";         // 保存的确实是 <span>Hello!</span>，但浏览器显示时会将其转义为 &lt;span&gt;Hello!&lt;/span&gt;
```

### **（二）****innerHTML**

textContent 会将其内容解析为文本，HTML 标签会被转义。如果想让内容被解析为 HTML 标签，可以使用 `test.innerHTML`。

innerHTML 会原样读取 DOM 元素的 HTML 标签内的所有内容：

```
<div id="test"><span>Hello</span></div>
```

```
console.log(test.innerHTML);                        // "<span>Hello</span>"
```

同样也可以直接设置内容，原有内容也会被全部覆盖：

```
test.innerHTML = '<div>JavaScript</div>';           // <div id="test"><div>JavaScript</div></div>
```

使用 innerHTML 需要小心 XSS 攻击。

### （三）innerText

innerText 和 textContent 类似，但会考虑 CSS 样式造成的影响。例如，一个 `display:none` 的 p 元素，其文本内容不会被 innerText 获取，但可被 textContent 获取。

## 四、获取和修改 DOM 对象的 HTML 属性

例如，有一个 DOM 元素：

```
<img id="test" src="./img/1.png" height="100" />
```

这个元素有 id、src 和 height 三个 HTML 属性，它们可以被 JS 获取和修改。DOM 对象提供了 getAttribute、setAttribute 两个方法，用于读取和修改 HTML 属性。

### （一）Attribute 系列方法

Attribute 系列方法可以获得和管理 DOM 元素的属性，主要有四个方法：

- `.getAttribute('属性')` 返回属性内容 **字符串**（需要数字时可使用 `Number()` 转换）；不存在则返回 null。
- `.setAttribute('属性','内容')` 设置属性内容。
- `.removeAttribute('属性')` 移除属性。
- `.hasAttribute('属性')` 检查属性是否存在，返回布尔值。

例如：

```
console.log(test.getAttribute('id'));                        // test
test.setAttribute('id', 'picture');
test.removeAttribute('id');
console.log(test.hasAttribute('id'));         // false
```

显然，移除原有属性的 id="test" 并不会使 test 失去对该 DOM 元素的引用。

### （二）直接从 DOM 访问 HTML 属性

对于标准 HTML 属性，浏览器会直接将其映射到 DOM 元素的属性上。例如 `test.href`、`test.id`、`test.className` 等。

```
<button id="test" class="btn active" data-type="continue" disabled></button>
```

以上面的 HTML 代码为例，有几种值得先介绍一下的属性：

#### 1、dataset 属性

HTML\-5 支持自定义属性，标准自定义属性由 `data-` 开头。JS 会将所有 data\- 属性取 “\-” 后面的文字，全部放入 dataset 对象之中。例如：

```
console.log(test.dataset.type);        // 输出 continue
test.dataset.type = "next";            // data-type="next"
```

返回的属性内容都是字符串。若要作为数字使用，可使用 `Number()`。 

如果属性出现了连字符，需要使用驼峰命名法，例如 data\-user\-id 应该写 `.dataset.userId`。（不能写 `.dataset['user-id']`，HTML 为了避免歧义禁用了方括号 \+ “\-” 的用法）

#### 2、className 属性

可以直接使用 `test.className` 取得 class 属性的内容（返回一个字符串）。

```
console.log(test.className);        // "btn active"
```

#### 3、disabled 布尔属性

HTML disabled 属性规定组件是否被禁用。只要存在 disabled 属性，组件就会被禁用；可通过移除/添加 disabled 属性来解禁/禁用。设置 disabled 属性的内容是无效的。

```
test.setAttribute('disabled','false');        // disabled="false", disabled 仍然存在，按钮仍然被禁用
test.removeAttribute('disabled');             // 按钮被启用
```

也可以使用 DOM 元素属性 `test.disabled`：

```
test.disabled = false;            // 不是 "false"，因为 Boolean("false") == true
```

### （三）DOM 属性和 HTML 属性的区别

DOM 属性和 HTML 属性相似，但实际上两者并不一致。例如：

```
<input id="test" value="Alice" />
```

这里的 value 是输入框中的预填内容。如果用户不作操作，`test.value` 等于 `test.getAttribute('value')`。但是如果用户把输入框中内容改为 “Bob”，则情况会变为：

- `test.value` 返回 Bob，因为它反应的是 DOM 元素的实时实际状态。
- `test.getAttribute('value')`  返回 Alice，因为它读取的是 HTML 标签中 value 属性的内容，而不是 DOM 元素的实际内容。

再比如 href 属性：

```
<a id="test" href="/product.html"></a>
```

```
console.log(test.getAttribute('href'));        // 输出 /product.html
console.log(test.href);            // 输出 https://www.example.com/product.html
```

`test.href` 会输出浏览器实际解析出的地址，而 `.getAttribute` 会直接取出 HTML 元素标签中描述的地址。

所以，想获取元素属性时，需要先确定应当使用 DOM 属性还是 HTML 元素属性。Attribute 系列操作的是 HTML 字面属性，而 DOM 属性更偏向实际属性。

## 五、获取和修改 DOM 元素的样式

JS 提供了两种方式，可修改 DOM 元素的样式：修改元素的 HTML class 属性，或直接修改元素的 HTML 内联样式。

### （一）classList 属性

test\.classList 属性会返回一个类数组对象（DOMTokenList），包括该 DOM 元素的所有 class 属性。例如：

```
<div id="test" class="btn active"></div>
```

```
console.log(test.classList);           // ["btn","active"] （这里借用数组字面量表示类数组）
```

可以使用 classList 提供的方法切换元素的 class，从而更改元素的 CSS 样式：

- `.add('类名')` 添加 class。
- `.remove('类名')` 删除 class。
- `.contains('类名')`  判断某 class 是否存在。
- `.toggle('类名',bool)`  切换 class （如果该 class 原本存在，则删除它；否则添加它）。第二个参数决定是否强制操作。如果操作完后具有该 class，则返回 true，否则返回 false。
- `.replace('旧类名','新类名')` 将旧 class 替换为新 class。

classList 系列方法传入的类名要求独立、非空且不包含空白字符，例如不能写 `.add('btn active')`。只有传入的类名错误、DOM 对象不存在时，classList 的这些方法才会抛出错误。

例如：

```
test.classList.replace('active','hidden');
console.log(test.classList.contains('hidden'));            // true
```

此外，DOMTokenList 还有 `.forEach`、`for ... of`、展开语法，用法和数组一致。

### （二）style 属性

#### 1、基本方法

`div.style` 返回一个动态 CSS StyleDeclaration 对象（不是类数组，就是一个对象），可用于管理 DOM 对象的内联样式。例如：

```
<div id="test" style="color:red"></div>
```

内联样式中的 CSS 属性名会被添加到 style 对象中：

```
console.log(test.style.color);             // red
test.style.backgroundColor = 'blue';       // style="color:red;background-color:blue"
```

使用连字符 “\-” 的 CSS 属性会被转为驼峰命名，例如 align\-items 变成 alignItems。当然，也可以用方括号语法，例如 `.style['align-items']` 、`.style['--text-color'] = "red"`。

如果想要设置重要程度，可以使用 CSS StyleDeclaration 提供的专有方法 `.style.setProperty()`，例如 `.style.setProperty('color','red','important')`。

#### 3、注意事项

style 修改的是 **内联属性**，涉及 CSS 属性多时会造成管理混乱，且违反 “JS 负责动作、CSS 负责样式” 的语义分工原则，使项目难以维护。因此 JS 应该只修改必要的属性（例如，为隐藏元素设置 `display:block` 使之显示），需要大量切换 CSS 属性时应使用 CSS \+ JS 切换 class 的方法实现。

此外，style 是内联样式，不是全局样式。例如：

```
#btn {
    position:fixed;
    top:100px;
}
```

```
<div id="btn"></div>
```

```
console.log(btn.style.top);        // 得到 ""，因为内联中不存在 top CSS样式
```

style 只能读内联样式，读不到浏览器最终计算出来的完整 CSS 样式，因此返回的是空字符串。如果想要读到最终计算样式，需要 	`getComputedStyle()`。例如：

```
const temp = getComputedStyle(btn);
console.log(temp.top);             // 100px

```

如果想要的不是 CSS 样式表，而是元素在屏幕上的真实坐标等（例如，CSS 规定的可能是 `max-width`，而我们需要实际宽度），需要后面的 `getBoundingClientRect()`。

## 六、获取和修改 DOM 元素的方位和几何属性

offsetHeight

getBoundingClientRect\(\)

获得 DOMRect 对象

const rect = element\.getBoundingClientRect\(\);

console\.log\(rect\.width\);

console\.log\(rect\.height\);

console\.log\(rect\.top\);

console\.log\(rect\.left\);