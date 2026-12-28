# CSS学习——视觉与排版

HTML 文档在本质上还是文档，需要承载一定的文本。这一节我们研究 CSS 如何控制 HTML 文本的显示。

英文和中文存在一些差异，因此一些属性对中文是用处不大的，但考虑到英文也往往会参与中文网页的装饰性排版，这些属性对中文网站仍然有必要存在。font\-family、font\-size、font\-weight 三个基本属性这里不再介绍。

## 一、行与间距

line\-height、letter\-spacing、word\-spacing 三个参数，分别控制了行高、字符间距与词间距。

### （一）line\-height

#### 1、固定写法

直接用 px（像素）、em 等作为单位，硬规定行高。

#### 2、比例写法

写无单位小数或百分数，会以 font\-size 为基准进行乘法缩放。

```
p {
    font-size: 16px;
    line-height: 1.5;        /* 或150% */
}
```

这里的 line\-height 等价于 24px。

3、继承关系

line\-height 可继承。如果使用分数写法，会使用文本元素自身（而 **不是父元素**）的 font\-size 进行乘法缩放。

```
.parent {
  font-size:16px;
  line-height:1.5;
}

.child {
  font-size:24px;
}
```

这里 child 继承到了 line\-height ，其 line\-height = 24px \* 1\.5 = 36。

### （二）letter\-spacing 和 word\-spacing

分别控制字符间距和词间距（词间以空格分开）。在中文环境下，letter\-spacing 控制汉字间距；而 word\-spacing 一般无作用（中文中很少有以空格分隔的词语结构）。

取值方面：取负值可减小间距，正值可增大间距；只支持固定单位数值（px、em等）。

```
p {
  letter-spacing:3px;
  word-spacing:6px;
}
```

假设文本是 YOU CAN，则结果（模拟）是:

```
Y   O   U      C   A   N
```

## 二、文本排版与样式

text\-indent、text\-decoration、text\-align 三个属性分别控制段首缩进、文本装饰、文本对齐。

### 1、text\-align

规定文本对齐方式。left、right、center 均为常规参数，值得一提的是 text\-align:justify，两端对齐，可有效减少文本的锯齿问题。

### 2、text\-indent

规定文本的段首缩进，值为固定单位数值（px、em等），代表缩进宽度。

### 3、text\-decoration

规定了文本的装饰，包含下划线、上划线、删除线等主要样式。

- underline：下划线。
- overline：上划线。
- line\-through：删除线。
- none：无装饰。

<a\> 元素往往会带有默认的超链接下划线。想要取消这种样式，就可以使用 text\-decoration:none 这一技巧。

## 三、换行与空白

white\-space、overflow\-wrap、word\-break 决定了是否允许换行、单词太长无法换行时的行为、文本的截断位置。

### （一）white\-space

此属性决定了两个行为：是否 **保留连续空白**，以及是否允许正常换行。

#### 1、normal 下的状态

HTML 默认会将文本节点中连续的空白合成为一个，文本换行理解为一个空白。例如：

```
<p>Hello         World!


I love C   S   S.
</p>
```

结果是：“Hello World\! I love C S S\.”。如果文本超过容器，则自动换行。

#### 2、其他属性下的状态



- nowrap 在基础属性上禁止了自动换行。
- pre 则原样展示所有内容（连续空格、换行），换行由原始内容决定，不自动换行。
- pre\-wrap 在 pre 基础上允许换行。
- pre\-line 在基础属性上只保留了换行。
- break\-spaces 在基础属性上保留连续空白，并且将自动换行强制要求在空格处。



#### 3、pre 的注意事项

```
    <p style="white-space:pre">
          HELLO WORLD
    </p>
```

结果是：

```

          HELLO WORLD
  
```

HTML 缩进会成为内容的一部分。

### （二）overflow\-wrap（以前的 word\-wrap）

单词太长、无法正常换行时怎么办。

例如：一个 URL 是 https://example\.com/verylonglonglonglonglongurl。它超出了容器的最大长度，一整行都塞不下，因此必须考虑在 “单词” 间进行中断，等等。

三个属性：



- normal 正常换行。
- break\-word 允许打断单词。例如 “Hel<换行\>lo”。
- anywhere 效果和 break\-word 一致，但其产生的换行机会可以参与 min\-content 的尺寸计算。

注意：如果更高级的 white\-space 规定了不能换行，且原内容中没有换行，则 overflow\-wrap 是没有机会起作用的。

### （三）word\-break

允许在什么位置断开文本。



- normal	使用默认断词规则
- break\-all	允许在任意字符之间断开
- keep\-all	对中文、日文、韩文等使用更严格的断行规则

它和 overflow\-wrap 的区别是什么？