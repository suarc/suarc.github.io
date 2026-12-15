# JS学习——第十二章 单元测试

当项目变大时，手动测试往往非常麻烦，这时就可以编写测试脚本，使用机器进行固定的 **单元测试**（Unit Test），分别测试各个模块单元的功能。

## 一、测试函数、断言函数

单元测试需要导入 NodeJS 自带的 test 测试函数和 assert 断言函数，下面的示例代码均省略此导入。

```
import { test } from 'node:test';
import assert from 'node:assert/strict';
```

### （一）test 函数

```
test('测试名',<测试函数>);
```

例如：

```
test('第一项测试',()=>{
  // 测试代码
})
```

若测试代码抛出错误，则测试失败；否则测试成功。

### （二）assert 断言

#### 1、判断内容相等

assert（“断言”、“陈述”）可声明断言 “测试结果必为某种情况”；若测试结果不符合断言，则抛出 AssertionError 错误。基本语法：

- a 与 b 严格相等（===） —— assert\.strictEqual\(a,b\);
- a 与 b 不严格等（\!==） —— assert\.notStrictEqual\(a,b\);
- a 与 b 结构上深层相等 —— assert\.deepStrictEqual\(a,b\);

```
const a = { name:"Alice",age:"20" };
const b = { name:"Alice",age:"20" };
assert.strictEqual(a,b);       // AssertionError；a、b 是不同对象，不严格相等
assert.notStrictEqual(a,b);    // 通过，a !== b
assert.deepStrictEqual(a,b);   // 通过；a、b 虽然是不同对象，但其结构和内容相同
```

#### 2、判断报错相等

此外，还可以用 assert\.throws 来判断程序是否在错误情况下正确地抛出了错误。语法如下：

```
assert.throws(<待测函数>,<预期错误对象>);
```

例如：

```
function add(a,b)
{
  if(typeof a !== 'number' || typeof b !== 'number')
    throw new TypeError('A,B Must Be A Number!');
  return a+b;
}

assert.throws(
  ()=>{ add('1',[2]) },
  {
    name:"TypeError",
    message:"A,B Must Be A Number!",
  }
)            // 通过
```

throws 第一个参数要求是函数名，因此需要使用 \(\)=\> \{ add\('1',\[2\]\) \} 的方式来变相调用 add 函数，而不能直接写 add\('1',\[2\]\)。

也可以使用 assert\.throws\(fn\)、assert\.throws\(fn,TypeError\) 来检测是否抛出错误、是否抛出特定错误（这里示例为 TypeError）。

此函数还有一个 “反函数”，用于判定对应代码不会抛出错误：

```
assert.doesNotThrow();
```

## 二、编写和运行单元测试（AAA原则）

#### 1、编写单元测试

编写测试一般遵循 AAA 原则：Arrange（准备测试数据）、Act（执行待检代码）、Assert（检查结果）。

```
// utils.js
export function add(a,b)
{
  return a - b    // 错误的加法函数
}
```

```
import { add } from "./utils.js";

test('测试价格加法函数',()=>{
  const a = 12,b = 8;                // Arrange
  const test1 = add(a,b);             // Act
  assert.strictEqual(test1,20);       // Assert
});
```

运行测试后报错，说明 add 函数设计错误。

若有多组测试共用相同数据，Arrange 也可以放在外面共享（注意保持 **只读**），但建议 Act、Assert 放在一起以使语义清晰。

#### 2、运行测试

除了直接运行测试 JS 代码外，NodeJS 允许批量执行测试，方法是在项目目录下执行：

```
node --test
```

NodeJS 会匹配符合下面规则的 JS 文件并执行；会按 test 函数中定义的测试名称显示测试结果（无名称则显示文件名）。

| 文件名 | 示例 |
| :---: | :---: |
| \*\.test\.js | product\.test\.js |
| \*\-test\.js | product\-test\.js |
| \*\_test\.js | product\_test\.js |
| test\-\*\.js | test\-product\.js |
| test\.js | test\.js |
| test/ 目录中的 JS 文件 | test/product\.js |

例如：

```js
PS E:\JavaScript Learning> node --test
✔ test\inventoryServiceTester.js (101.8645ms)
✔ getAllProducts 返回新数组 (0.9319ms)
✔ getAllProducts 返回新商品对象 (0.1788ms)
✔ findProductById 查找 ID 2 (0.1975ms)
✔ findProductById 查找 ID 999 (0.8774ms)
✔ searchProducts 搜索 Pro (0.1462ms)
✔ 修改 findProductById 返回的商品价格，原始商品价格不受影响 (0.103ms)
ℹ tests 7
ℹ suites 0
ℹ pass 7
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 182.8987
```