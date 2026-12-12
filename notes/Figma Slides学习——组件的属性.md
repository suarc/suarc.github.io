# Figma Slides学习——组件属性与属性暴露

## 1、普通性质（Layer Properties）

元素自身的外观、排版、布局等基本性质，例如 Fill、Stroke、Opacity、Corner Radius、字体、尺寸、间距等。

## 2、组件属性（Component Properties）

在主组件或 Component Set 上定义的一系列可配置接口，用于控制组件内部哪些内容可以修改。

\- Variant Property：切换预设变体，如 Style、Size、State。

\- Text Property：修改指定文字图层的内容。

\- Boolean Property：控制指定图层的可见性。

\- Instance Swap Property：替换指定的嵌套组件实例。

\- Slot Property：提供灵活的内容插入区域。

属性可以通过组件的属性面板创建，也可以从内部图层的属性绑定入口创建。属性定义最终归属于所在的主组件或 Component Set。

组件通过自身的属性管理内部元素，并不属于属性暴露。

## 3、组件嵌套与属性暴露（Nested Instances）

当一个组件内部包含其他组件实例时，可以将内部组件的属性暴露到父组件上，使父组件的实例能够直接修改子组件的属性。

这不会重新创建子组件的属性，而是将其现有属性呈现在父组件的控制面板中。

## 4、主组件与实例

\- 主组件（Main Component）：定义组件结构、属性及其默认值。

\- 实例（Instance）：继承主组件的结构和属性定义，可以修改允许配置的属性值，也可以产生局部覆盖。

\- 创建属性定义和暴露嵌套属性需要在主组件或 Component Set 上进行；实例主要负责使用这些属性。