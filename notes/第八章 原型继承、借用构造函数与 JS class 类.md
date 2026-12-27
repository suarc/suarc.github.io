# JS 学习 —— 第八章 面向对象编程进阶

## 一、原型对象的 constructor 属性

### （一）constructor 属性

当普通函数作为构造函数时，其一般会获得 prototype 这一原型属性。prototype 本身是一个原型对象，它一般有一个 constructor 属性，默认指向**这个构造函数**。例如：

```
function Teacher(name) {
    this.name = name;
}
const teacher1 = new Teacher("Alice");
console.log(teacher1.constructor);        // Teacher
```

teacher1 对象不具有 constructor 属性，因此到 `Teacher.prototype` 中寻找，然后从 `Teacher.prototype.constructor` 得到了 Teacher 函数。

例如：

```
function Student(name) {
    this.name = name;
}
const student = new Student("Alice");
// 通过 student.constructor 找到 Student
const student2 = new student.constructor("Bob");
console.log(student2.name); // Bob
```

注意：constructor 并不是 JavaScript 专门为构造函数设计的特殊语法，也不是一种内部机制，而只是一个默认存在的普通属性。它是**可以被任意更改**的，只是**默认指向它的构造函数**。（如果 constructor 不存在，会在原型链上继续寻找 constructor，并且往往得到 `Object.prototype.constructor`，值是 Object。）

constructor 的存在为原型对象提供了一个 “构造它的构造函数” 的语义属性，可以用它为新对象分类（如 Student，Teacher 等），但由于它可被修改，因此不能绝对地将它用于判断对象的真实类型或创建来源。

### （二）constructor 的属性描述

使用 `Object.getOwnPropertyDescriptor(Object.prototype,"constructor")` 可得到如下内容：

```
{
    value: Object,
    writable: true,
    enumerable: false,
    configurable: true
}
```

这说明 constructor 是一个可写、不可被枚举、可被配置的属性。

## 二、原型继承机制

### （一）原型链的更改

先看下面的代码：

```
function Animal(name)      // 动物构造函数
{
    this.name = name;
}
Animal.prototype.eat = function() { console.log(`${this.name} 正在吃东西`); };

function Dog(name)          // 狗的构造函数
{
    this.name = name;
}
Dog.prototype.bark = function() { console.log(`${this.name} 正在汪汪叫`); };

const a = new Dog('Bob');
```

我们这里新建了 Animal、Dog 这两个原型函数。显然狗属于动物，因此我们自然地想到 Dog 可以继承 Animal 的方法，从而使对象 a 同时具有 Dog 的自身方法 `bark()` 和 Animal 的公共方法 `eat()`。但是，这里是行不通的，因为 a 的原型链是这样的：

```
a => Dog.prototype => Object.prototype => null
```

这里的原型链是默认的。如果我们想要实现上述功能，就需要在 `Dog.prototype` 后面加上 `Animal.prototype`，使原型链变成这样：

```
a => Dog.prototype => Animal.prototype => Object.prototype => null
```

这就涉及到了原型链的更改。

### （二）实现原型继承

如何更改原型链？或者说，应当如何指定某个对象的原型对象？答案是使用 `Object.create()` 方法。

`Object.create()` 方法会创建一个新对象，并且将其原型指向一个现有对象。例如：

```
const obj1 = Object.create(obj2);             //  创建了对象 a，其内容是 {}，并且其 [[prototype]] 指向对象 b
```

这就是 **原型继承**。

回到我们上面的示例，我们再加一行：

```
Dog.prototype = Object.create(Animal.prototype);      // 新建一个 [[prototype]] => Animal.prototype 的空对象，并且将其赋给 Dog.prototype
```

这样，就使 `Dog.prototype` 的原型对象指向了 `Animal.prototype`。不过要注意的是，由于 `Object.create()` 是新建没有自身属性的新对象，因此 `Dog.prototype` 的原有内容（如 constructor）会被清空。

完整代码如下：

```
function Animal(name) { this.name = name; }
function Dog(name) { this.name = name; }

Animal.prototype.eat = function() { console.log(`${this.name} 正在吃东西`); };
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.bark = function() { console.log(`${this.name} 正在汪汪叫`); };

const a = new Dog('Bob');
a.bark();         // Bob 正在汪汪叫
a.eat();          // Bob 正在吃东西
```

这里有一个细节，定义 bark 方法必须放在 `Object.create()` 语句的后面，否则会被新建的空对象清空。

注意：不可直接 `Dog.prototype = Animal.prototype`，否则两者会指向 “同一个对象”，使 Dog 的局部方法错误地升级为 Animal 的方法。我们需要的是 `Dog.prototype` 的 `[[prototype]]` 指向 `Animal.prototype`，而不是把 `Dog.prototype` 变成 `Animal.prototype`。

此外，可以通过 `Object.setPrototypeOf(obj, XXX.prototype)` 来指定已有对象的原型。

## 三、借用构造函数

### （一）如何借用

上面，我们通过原型链实现了对象方法的继承。然而，在多级构造结构中，除了对象方法的继承外，我们往往还需要同类属性的复用。例如：

```
function Human(name, age) { }
function Teacher(name, age, rank) {
    this.name = name;
    this.age = age;
    this.rank = rank;
}
function Student(name, age, score) {
    this.name = name;
    this.age = age;
    this.score = score;
}
Teacher.prototype = Object.create(Human.prototype);
Student.prototype = Object.create(Human.prototype);
Human.prototype.introduce = function() { console.log(`我是${this.name}`); };
const Alice = new Teacher("Alice", 30, "primarily");
const Bob = new Student("Bob", 15, "100");
```

这里实现了 Teacher、Student 两个原型对象，并且借助原型链 \+ 上级构造函数 Human，使它们具有了共同的方法 `introduce()` 。然而我们观察到，Teacher 和 Student 作为 Human 的下级构造函数，他们都具有 name、age 等共同属性。如果我们要创建很多的下级构造函数，例如 Worker、Manager、Doctor ······ 就要把这些属性重复写很多遍，造成不必要的麻烦。

这个问题显然不能借用原型链共有属性来解决，因为原型链会使所有人共有一份相同的属性。

为了解决这个问题，我们需要采用一种设计：由上级构造函数规定一些公共属性，再使下级构造函数**复用**上级构造函数的这些公共属性、再自己额外加一些新的属性，从而组成新的对象。这种方法就是 **借用构造函数**。

下面是一个例子：

```
function Human(name, age, income) {
    this.name = name;
    this.age = age;
    this.income = income;
}
function Teacher(name, age, income, rank) {
    Human.call(this, name, age, income);
    this.rank = rank;
}
function Student(name, age, income, score) {
    Human.call(this, name, age, income);
    this.score = score;
}
function Doctor(name, age, income, department) {
    Human.call(this, name, age, income);
    this.department = department;
}
const Bob = new Student("Bob", 15, "100");
const Tylor = new Teacher("Tylor", 30, "primarily");
const Mac = new Doctor("Mac", 40, "Internal Medicine");
```

关键在这一行：

```
Human.call(this, name, age, income);
```

这里发生了这样一件事：将当前的下级构造函数的 this（即待创建的新对象）通过 `call()` 方法指定给上级构造函数作为上级构造函数的 this，再借用上级构造函数，为下级构造函数的 this 批量添加 name、age、income 三种属性。这就是 **借用构造函数**。

### （二）“借用构造函数” 和原型链的区别

借用构造函数，是借用上级构造函数，将上级构造函数所定义的 “公共属性” 创建给了下级构造函数，它们是独立的；而原型链是使下级构造函数没有某属性时，**沿用 **上级构造函数的 prototype** **的属性，它们是**共享**的。

或者说，上级构造函数有两种方法，可以将自己当作 “模板” 提供给下级构造函数使用：

- 提供 `上级构造函数.prototype` 作为 `下级构造函数.prototype` 的原型对象，使下级构造函数创建的新对象们能共享同一份方法和属性。
- 上级构造函数自己定义一些公共的构造内容（如 name、age），下级构造函数先借用上级构造函数将 “公共部分” 构造出来后，再自己在其基础上继续构造，创建各有不同的对象。

注意：借用构造函数本身不会影响原型链。

## 四、JS 中的类（class）

使用原型链、构造函数机制，已经可以比较方便地批量新建对象，但是语法上仍然比较繁琐、不够直观。

为了解决这个问题，JS 的 ES6 版本提供了语法糖——类（class），它以较简洁、直观的方法组合了构造函数和原型机制，构造对象更方便。

### （一）基本语法

#### 1、主要概念和结构

下面是一个简单的示例：

```
class Product {
    constructor(name, price) {          // 构造函数的参数
        this.name = name;
        this.price = price;            // 初始化属性
    }
    getPrice() {
        console.log(this.price)        // 原型方法
    }
}
```

这里有几个比较主要的概念：

- class 关键字：用于声明一个类，其后跟着 **类名**（这里是 `Product`），后续可以用 new \+ 类名（ `new Product` ）构造新对象。
- 内部的 constructor 函数：这个类的构造函数，和普通构造函数完全一样，可以设置参数、进行 this 的属性指定、借用其他构造函数。
- 内部的其他函数：这个类的 **原型方法**，挂在构造函数的原型上。这里不需要 `function` 关键字。

#### 2、与普通构造函数的关系

JS 的 class 实际上就是通过构造函数来发挥作用的。JavaScript 的 class 并没有抛弃原型继承，而是在原型机制之上提供了更清晰的语法。

以上面的代码为例。如果 `const apple = new Product('apple',50)`，原型链是这样的：

```
apple --> Product.prototype(含有getPrice()方法) --> Function.prototype --> Object.prototype
```

和下面的代码 **完全一致**：

```
function Product(name, price) {
    this.name = name;
    this.price = price;
}
Product.prototype.getPrice = function() {
    console.log(this.price);
};
```

当然，class 并不等同于普通构造函数，它们在调用方法和一些实现结构上有细微差别（例如，class 必须通过 new 调用）。

### （二）class 的继承

上下级构造函数间存在继承机制、借用构造函数，class 也实现了类似的继承机制，方法是 `extends` 和 `super` 关键字。

假设已有一个父 class：

```
class Human {
    constructor(name, age, income) {
        [this.name, this.age, this.income] = [name, age, income];
    }
    isRetired() {
        return (this.age >= 60);            // 结果是 false/true
    }
}

```

我们再定义一个 Teacher 类，直接借用 Human 类的构造函数：

```
class Teacher extends Human {
    constructor(name, age, income, rank) {
        super(name, age, income);
        this.rank = rank;
    }
}
```

关键字 `extends`（注意是 **第三人称单数**）表示此类是父类的下级子类，具备父类的原型链。

关键字 `super` 就是 **借用构造函数**，表示借用父类的构造函数来构造本类的对象。注意：必须先用 `super()`，再继续用 this。

例如：

```
const a = new Teacher('Alice', 56, '4200$', 'Senior Teacher');
console.log(a.isRetired());        // 借用了 Human 的原型方法，输出 false
console.log(a.income);             // 4200$
```