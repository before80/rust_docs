+++
title = "宏系统"
date = 2026-01-22T15:27:52+08:00
weight = 0
type = "docs"
description = ""
isCJKLanguage = true
draft = false

+++

# Rust宏系统

## 前言

​	欢迎来到Rust宏系统的世界！宏（Macro）是Rust最强大、最独特的特性之一。如果说Rust的所有权系统保证了内存安全，那么宏系统则赋予了Rust无与伦比的表达能力和灵活性。

**为什么宏如此重要？**

​	在学习其他编程语言时，您可能遇到过这样的困境：

- 重复编写相似的代码
- 无法在编译时执行某些操作
- 需要复杂的模板或代码生成工具

​	Rust的宏系统优雅地解决了这些问题。它不是简单的文本替换（像C的宏），而是基于 **抽象语法树（AST）** 的元编程工具，能够：

✨ **在编译时生成代码** - 避免运行时开销  
✨ **减少样板代码** - DRY（Don't Repeat Yourself）原则  
✨ **创建领域特定语言** - 让API更直观易用  
✨ **保证类型安全** - 编译时检查，零运行时成本  

**本教程的特点**：

- 📚 从零开始，面向初学者
- 💻 完整可运行的示例代码
- 📊 丰富的对比表格
- 🎯 实战案例和最佳实践
- 🔧 调试技巧和常见陷阱

**前置知识**：
建议您在学习宏之前掌握以下Rust基础：

- ✅ 基本语法（变量、函数、控制流）
- ✅ 所有权和借用
- ✅ 结构体和枚举
- ✅ trait和泛型

让我们开始这段激动人心的学习之旅吧！

---

## 一、宏基础概念

### 1.1 什么是宏

**宏的定义和作用**

​	宏是一种在编译时执行的代码生成工具。与函数不同，宏在编译阶段就会被"展开"成实际的Rust代码，然后再进行编译。

​	让我们通过一个简单的对比来理解：

```rust
// 函数：运行时执行
fn add_function(a: i32, b: i32) -> i32 {
    a + b
}

// 宏：编译时展开
macro_rules! add_macro {
    ($a:expr, $b:expr) => {
        $a + $b
    };
}

fn main() {
    // 函数调用
    let result1 = add_function(2, 3);
    println!("Function result: {}", result1);
    // 输出：Function result: 5
    
    // 宏调用（注意感叹号！）
    let result2 = add_macro!(2, 3);
    println!("Macro result: {}", result2);
    // 输出：Macro result: 5
    
    // 宏可以接受不同类型
    let result3 = add_macro!(2.5, 3.7);
    println!("Macro with floats: {}", result3);
    // 输出：Macro with floats: 6.2
}
```

**宏与函数的区别**

| 特性     | 函数（Function） | 宏（Macro）      |
| -------- | ---------------- | ---------------- |
| 执行时机 | 运行时           | 编译时           |
| 参数数量 | 固定             | 可变             |
| 参数类型 | 必须明确指定     | 可以接受多种类型 |
| 返回值   | 必须指定类型     | 自动推导         |
| 调用标识 | `func()`         | `macro!()`       |
| 代码生成 | 否               | 是               |
| 递归     | 支持             | 受限制           |
| 可见性   | 遵循模块规则     | 特殊的导出规则   |

**编译时元编程**

元编程（Metaprogramming）是"编写能够编写代码的代码"。Rust宏让您能够：

```rust
// 示例：自动实现重复逻辑
macro_rules! create_function {
    ($func_name:ident) => {
        fn $func_name() {
            println!("Function {} called", stringify!($func_name));
        }
    };
}

// 使用宏创建多个函数
create_function!(foo);
create_function!(bar);
create_function!(baz);

fn main() {
    foo();
    // 输出：Function foo called
    
    bar();
    // 输出：Function bar called
    
    baz();
    // 输出：Function baz called
}
```

**宏展开的时机**

​	Rust编译过程如下：

```txt
源代码 → 词法分析 → 语法分析 → 宏展开 → 类型检查 → 借用检查 → 代码生成 → 二进制文件
                              ↑
                          宏在这里展开
```

宏在语法分析之后、类型检查之前展开，这意味着：

- ✅ 宏可以生成任意有效的Rust代码
- ✅ 生成的代码会经过类型检查
- ❌ 宏不能在运行时动态生成代码

**宏的优势与局限**

优势：

```rust
// 优势1：可变参数
macro_rules! print_all {
    ($($arg:expr),*) => {
        $(println!("{}", $arg);)*
    };
}

fn main() {
    print_all!(1, 2, 3, 4, 5);
    // 输出：
    // 1
    // 2
    // 3
    // 4
    // 5
}
```

局限：

```rust
// 局限：宏不能递归调用自身太多次
macro_rules! recursive_macro {
    (0) => { 0 };
    ($n:expr) => {
        1 + recursive_macro!($n - 1)  // 递归深度有限制
    };
}

fn main() {
    let result = recursive_macro!(5);
    println!("Result: {}", result);
    // 输出：Result: 5
    
    // let overflow = recursive_macro!(1000);  // 会导致编译错误
}
```

### 1.2 宏的分类

​	Rust有两大类宏：**声明宏**和**过程宏**。

**声明宏（macro_rules!）**

​	使用模式匹配的宏，语法简单直观：

```rust
macro_rules! say_hello {
    () => {
        println!("Hello from a declarative macro!");
    };
}

fn main() {
    say_hello!();
    // 输出：Hello from a declarative macro!
}
```

**过程宏（Procedural Macros）**

使用Rust代码操作Token流的宏，功能更强大。分为三种：

1. **函数式宏（Function-like macros）**

```rust
// 调用方式类似函数
// sql!(SELECT * FROM users WHERE id = 1)
// html!(<div>Hello</div>)
```

2. **派生宏（Derive macros）**

```rust
// 最常见的过程宏
#[derive(Debug, Clone, PartialEq)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 1, y: 2 };
    let p2 = p1.clone();
    
    println!("p1: {:?}", p1);
    // 输出：p1: Point { x: 1, y: 2 }
    
    println!("p1 == p2: {}", p1 == p2);
    // 输出：p1 == p2: true
}
```

3. **属性宏（Attribute macros）**

```rust
// 修改函数或结构体的行为
// #[route(GET, "/")]
// fn index() -> String { ... }
```

**各类宏的应用场景对比**

| 宏类型       | 语法复杂度 | 功能强度 | 学习曲线 | 典型应用      |
| ------------ | ---------- | -------- | -------- | ------------- |
| 声明宏       | 低         | 中       | 平缓     | 简单重复、DSL |
| 函数式过程宏 | 高         | 高       | 陡峭     | SQL、HTML模板 |
| 派生宏       | 高         | 高       | 陡峭     | 自动实现trait |
| 属性宏       | 高         | 最高     | 最陡峭   | 框架、AOP     |

**宏类型选择指南**

```rust
// 场景1：简单的代码重复 → 声明宏
macro_rules! vec_of_strings {
    ($($x:expr),*) => {
        vec![$($x.to_string()),*]
    };
}

fn main() {
    let strings = vec_of_strings!("hello", "world", "rust");
    println!("{:?}", strings);
    // 输出：["hello", "world", "rust"]
}

// 场景2：自动实现trait → 派生宏
#[derive(Debug)]
struct User {
    name: String,
    age: u32,
}

fn main() {
    let user = User {
        name: "Alice".to_string(),
        age: 30,
    };
    println!("{:?}", user);
    // 输出：User { name: "Alice", age: 30 }
}

// 场景3：复杂的代码生成 → 过程宏
// （需要单独的crate，这里仅展示使用）
```

### 1.3 宏调用语法

**宏调用的标识符（`!`符号）**

​	在Rust中，宏调用总是以感叹号`!`结尾，这让宏与普通函数明显区分开：

```rust
fn main() {
    // 函数调用：无感叹号
    let v1 = Vec::new();
    
    // 宏调用：有感叹号
    let v2 = vec![1, 2, 3];
    
    println!("v1: {:?}", v1);
    // 输出：v1: []
    
    println!("v2: {:?}", v2);
    // 输出：v2: [1, 2, 3]
}
```

**括号、方括号、花括号的区别**

​	宏可以使用三种不同的括号，它们在功能上是等价的，但有不同的惯例：

```rust
macro_rules! my_macro {
    ($x:expr) => { $x + 1 };
}

fn main() {
    // 三种括号都可以使用
    let a = my_macro!(5);      // 圆括号 ()
    let b = my_macro![5];      // 方括号 []
    let c = my_macro!{5};      // 花括号 {}
    
    println!("a={}, b={}, c={}", a, b, c);
    // 输出：a=6, b=6, c=6
}
```

**括号选择惯例**

| 括号类型 | 使用场景      | 示例                           |
| -------- | ------------- | ------------------------------ |
| `()`     | 类似函数调用  | `println!("Hello")`            |
| `[]`     | 类似数组/集合 | `vec![1, 2, 3]`                |
| `{}`     | 类似代码块    | `thread::spawn!{ /* code */ }` |

完整示例：

```rust
macro_rules! create_array {
    ($($x:expr),*) => {
        [$($x),*]
    };
}

fn main() {
    // 使用方括号更直观（因为返回数组）
    let arr1 = create_array![1, 2, 3, 4];
    println!("arr1: {:?}", arr1);
    // 输出：arr1: [1, 2, 3, 4]
    
    // 但圆括号也可以工作
    let arr2 = create_array!(5, 6, 7, 8);
    println!("arr2: {:?}", arr2);
    // 输出：arr2: [5, 6, 7, 8]
}
```

**宏调用位置**

宏可以在多种位置使用：

```rust
// 定义测试宏
macro_rules! test_macro {
    () => { 42 };
}

fn main() {
    // 位置1：表达式位置
    let x = test_macro!();
    println!("Expression: {}", x);
    // 输出：Expression: 42
    
    // 位置2：语句位置
    test_macro!();
    
    // 位置3：条件判断
    if test_macro!() == 42 {
        println!("Condition: true");
        // 输出：Condition: true
    }
    
    // 位置4：数组初始化
    let arr = [test_macro!(), test_macro!(), test_macro!()];
    println!("Array: {:?}", arr);
    // 输出：Array: [42, 42, 42]
}
```

### 1.4 为什么需要宏

**减少代码重复**

没有宏的情况：

```rust
// 重复的代码
fn main() {
    let v1 = Vec::new();
    v1.push(1);
    v1.push(2);
    v1.push(3);
    
    let v2 = Vec::new();
    v2.push(4);
    v2.push(5);
    v2.push(6);
}
```

使用宏：

```rust
fn main() {
    // 使用vec!宏
    let v1 = vec![1, 2, 3];
    let v2 = vec![4, 5, 6];
    
    println!("v1: {:?}", v1);
    // 输出：v1: [1, 2, 3]
    
    println!("v2: {:?}", v2);
    // 输出：v2: [4, 5, 6]
}
```

**编译时计算**

```rust
macro_rules! compute_at_compile_time {
    ($x:expr) => {
        $x * $x + 2 * $x + 1
    };
}

fn main() {
    // 这个计算在编译时完成
    const RESULT: i32 = compute_at_compile_time!(5);
    println!("Compile-time result: {}", RESULT);
    // 输出：Compile-time result: 36
    
    // 等价于直接写 const RESULT: i32 = 36;
}
```

**实现DSL（领域特定语言）**

```rust
// 简单的测试DSL
macro_rules! test {
    ($name:ident: $code:expr => $expected:expr) => {
        fn $name() {
            let result = $code;
            assert_eq!(result, $expected);
            println!("✓ Test {} passed", stringify!($name));
        }
    };
}

// 使用DSL定义测试
test!(test_addition: 2 + 2 => 4);
test!(test_multiplication: 3 * 4 => 12);
test!(test_string: "hello".len() => 5);

fn main() {
    test_addition();
    // 输出：✓ Test test_addition passed
    
    test_multiplication();
    // 输出：✓ Test test_multiplication passed
    
    test_string();
    // 输出：✓ Test test_string passed
}
```

**自动生成样板代码**

```rust
// 为多个类型实现相同的trait
macro_rules! impl_display {
    ($($t:ty),*) => {
        $(
            impl std::fmt::Display for $t {
                fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
                    write!(f, "{:?}", self)
                }
            }
        )*
    };
}

// 假设我们有这些类型
struct Point(i32, i32);
struct Color(u8, u8, u8);

impl std::fmt::Debug for Point {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        write!(f, "Point({}, {})", self.0, self.1)
    }
}

impl std::fmt::Debug for Color {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        write!(f, "Color({}, {}, {})", self.0, self.1, self.2)
    }
}

// 自动为多个类型实现Display
impl_display!(Point, Color);

fn main() {
    let p = Point(10, 20);
    let c = Color(255, 128, 0);
    
    println!("{}", p);
    // 输出：Point(10, 20)
    
    println!("{}", c);
    // 输出：Color(255, 128, 0)
}
```

**零成本抽象**

```rust
// 宏版本：编译时展开，零运行时开销
macro_rules! max {
    ($a:expr, $b:expr) => {
        if $a > $b { $a } else { $b }
    };
}

// 泛型函数版本：可能有轻微的调用开销（虽然通常会被内联）
fn max_fn<T: PartialOrd>(a: T, b: T) -> T {
    if a > b { a } else { b }
}

fn main() {
    let x = 10;
    let y = 20;
    
    // 宏调用：编译时展开为 if x > y { x } else { y }
    let result1 = max!(x, y);
    println!("Macro max: {}", result1);
    // 输出：Macro max: 20
    
    // 函数调用
    let result2 = max_fn(x, y);
    println!("Function max: {}", result2);
    // 输出：Function max: 20
}
```

### 1.5 Rust标准库常见宏

**`println!`和`format!`**

​	最常用的输出宏：

```rust
fn main() {
    // println! - 打印到标准输出
    println!("Hello, World!");
    // 输出：Hello, World!
    
    // 带格式化参数
    let name = "Rust";
    let year = 2015;
    println!("{}语言发布于{}年", name, year);
    // 输出：Rust语言发布于2015年
    
    // 命名参数
    println!("{language}是一门{adjective}的语言", 
             language = "Rust", 
             adjective = "优秀");
    // 输出：Rust是一门优秀的语言
    
    // format! - 返回String而不是打印
    let message = format!("{}+{}={}", 2, 3, 2+3);
    println!("Formatted: {}", message);
    // 输出：Formatted: 2+3=5
    
    // 调试格式
    let point = (10, 20);
    println!("Debug: {:?}", point);
    // 输出：Debug: (10, 20)
    
    // 美化调试格式
    let data = vec![1, 2, 3, 4, 5];
    println!("Pretty: {:#?}", data);
    // 输出：Pretty: [
    //     1,
    //     2,
    //     3,
    //     4,
    //     5,
    // ]
}
```

**`vec!`**

创建向量的便捷宏：

```rust
fn main() {
    // 基本用法
    let v1 = vec![1, 2, 3, 4, 5];
    println!("v1: {:?}", v1);
    // 输出：v1: [1, 2, 3, 4, 5]
    
    // 重复元素
    let v2 = vec![0; 5];  // 创建5个0
    println!("v2: {:?}", v2);
    // 输出：v2: [0, 0, 0, 0, 0]
    
    // 不同类型
    let v3 = vec!["hello", "world"];
    println!("v3: {:?}", v3);
    // 输出：v3: ["hello", "world"]
    
    // 等价的手动写法
    let mut v4 = Vec::new();
    v4.push(1);
    v4.push(2);
    v4.push(3);
    println!("v4: {:?}", v4);
    // 输出：v4: [1, 2, 3]
}
```

**`assert!`系列**

测试断言宏：

```rust
fn main() {
    // assert! - 断言条件为真
    let x = 5;
    assert!(x > 0);
    println!("assert! passed");
    // 输出：assert! passed
    
    // assert_eq! - 断言相等
    let result = 2 + 2;
    assert_eq!(result, 4);
    println!("assert_eq! passed");
    // 输出：assert_eq! passed
    
    // assert_ne! - 断言不相等
    assert_ne!(result, 5);
    println!("assert_ne! passed");
    // 输出：assert_ne! passed
    
    // 带自定义消息
    let age = 18;
    assert!(age >= 18, "年龄必须大于等于18，实际：{}", age);
    println!("Custom message assert passed");
    // 输出：Custom message assert passed
    
    // debug_assert! - 只在debug模式生效
    debug_assert!(true);
    println!("debug_assert! passed");
    // 输出：debug_assert! passed
}
```

**`panic!`**

终止程序执行：

```rust
fn divide(a: i32, b: i32) -> i32 {
    if b == 0 {
        panic!("除数不能为零！");
    }
    a / b
}

fn main() {
    let result = divide(10, 2);
    println!("10 / 2 = {}", result);
    // 输出：10 / 2 = 5
    
    // 下面这行会导致panic
    // let error = divide(10, 0);
    // 输出：thread 'main' panicked at '除数不能为零！'
}
```

**`todo!`和`unimplemented!`**

开发时的占位符：

```rust
fn calculate_something() -> i32 {
    // todo!(); // 标记为待实现
    42  // 临时返回值
}

fn main() {
    let result = calculate_something();
    println!("Result: {}", result);
    // 输出：Result: 42
    
    // todo!和unimplemented!会panic
    // todo!("需要实现复杂算法");
    // unimplemented!("此功能尚未实现");
}
```

**`matches!`**

模式匹配检查：

```rust
fn main() {
    let value = Some(42);
    
    // 检查是否匹配某个模式
    if matches!(value, Some(x) if x > 40) {
        println!("Value is Some and > 40");
        // 输出：Value is Some and > 40
    }
    
    // 枚举匹配
    enum Status {
        Active,
        Inactive,
        Pending,
    }
    
    let status = Status::Active;
    
    if matches!(status, Status::Active | Status::Pending) {
        println!("Status is active or pending");
        // 输出：Status is active or pending
    }
    
    // 数字范围
    let num = 50;
    if matches!(num, 0..=100) {
        println!("Number is between 0 and 100");
        // 输出：Number is between 0 and 100
    }
}
```

**`dbg!`**

调试打印宏：

```rust
fn main() {
    let x = 5;
    let y = 10;
    
    // dbg!返回值的所有权
    let sum = dbg!(x + y);
    // 输出：[src/main.rs:5] x + y = 15
    
    println!("Sum: {}", sum);
    // 输出：Sum: 15
    
    // 调试复杂表达式
    let result = dbg!(x * 2 + y * 3);
    // 输出：[src/main.rs:11] x * 2 + y * 3 = 40
    
    println!("Result: {}", result);
    // 输出：Result: 40
}
```

**标准库宏对比表**

| 宏         | 用途           | 返回值 | 是否panic     | 使用场景     |
| ---------- | -------------- | ------ | ------------- | ------------ |
| `println!` | 打印到标准输出 | ()     | 否            | 日常输出     |
| `format!`  | 格式化字符串   | String | 否            | 字符串构建   |
| `vec!`     | 创建向量       | Vec<T> | 否            | 集合初始化   |
| `assert!`  | 断言条件       | ()     | 条件为false时 | 测试         |
| `panic!`   | 程序终止       | !      | 是            | 不可恢复错误 |
| `todo!`    | 待实现标记     | !      | 是            | 开发中       |
| `matches!` | 模式匹配       | bool   | 否            | 模式检查     |
| `dbg!`     | 调试输出       | T      | 否            | 调试         |

---

## 二、声明宏基础（macro_rules!）

### 2.1 第一个声明宏

**`macro_rules!`语法**

声明宏使用`macro_rules!`关键字定义，基本结构如下：

```rust
macro_rules! 宏名称 {
    (模式) => {展开代码};
}
```

让我们创建第一个宏：

```rust
// 定义一个简单的宏
macro_rules! say_hello {
    () => {
        println!("Hello from my first macro!");
    };
}

fn main() {
    // 调用宏
    say_hello!();
    // 输出：Hello from my first macro!
    
    // 可以多次调用
    say_hello!();
    // 输出：Hello from my first macro!
    
    say_hello!();
    // 输出：Hello from my first macro!
}
```

**宏定义结构**

完整的宏定义包含三部分：

```rust
// 1. 宏名称
macro_rules! my_macro {
    // 2. 匹配器（matcher）
    ($参数:类型) => {
        // 3. 转录器（transcriber）- 展开的代码
        println!("展开代码");
    };
}

fn main() {
    my_macro!("test");
    // 输出：展开代码
}
```

详细示例：

```rust
// 带参数的宏
macro_rules! greet {
    ($name:expr) => {
        println!("Hello, {}!", $name);
    };
}

fn main() {
    greet!("Alice");
    // 输出：Hello, Alice!
    
    greet!("Bob");
    // 输出：Hello, Bob!
    
    let name = "Charlie";
    greet!(name);
    // 输出：Hello, Charlie!
}
```

**宏调用**

宏可以用不同的括号调用：

```rust
macro_rules! show_value {
    ($val:expr) => {
        println!("Value: {}", $val);
    };
}

fn main() {
    // 三种调用方式
    show_value!(42);       // 圆括号
    // 输出：Value: 42
    
    show_value![100];      // 方括号
    // 输出：Value: 100
    
    show_value!{200};      // 花括号
    // 输出：Value: 200
}
```

**宏展开查看（cargo expand）**

要查看宏展开后的代码，可以使用`cargo expand`工具：

```bash
# 安装cargo-expand
cargo install cargo-expand

# 查看宏展开
cargo expand
```

示例宏及其展开：

```rust
macro_rules! create_function {
    ($func_name:ident, $value:expr) => {
        fn $func_name() -> i32 {
            $value
        }
    };
}

// 使用宏
create_function!(get_number, 42);

fn main() {
    let result = get_number();
    println!("Result: {}", result);
    // 输出：Result: 42
}

// cargo expand后会展开为：
// fn get_number() -> i32 {
//     42
// }
```

### 2.2 模式匹配基础

**匹配器（Matcher）**

宏的匹配器定义了宏接受什么样的输入：

```rust
macro_rules! match_example {
    // 匹配器1：无参数
    () => {
        println!("No arguments");
    };
    
    // 匹配器2：一个表达式
    ($x:expr) => {
        println!("One expression: {}", $x);
    };
    
    // 匹配器3：两个表达式
    ($x:expr, $y:expr) => {
        println!("Two expressions: {} and {}", $x, $y);
    };
}

fn main() {
    match_example!();
    // 输出：No arguments
    
    match_example!(5);
    // 输出：One expression: 5
    
    match_example!(10, 20);
    // 输出：Two expressions: 10 and 20
}
```

**片段指示符（Fragment Specifiers）**

片段指示符告诉宏期望什么类型的语法元素：

| 指示符    | 匹配内容 | 示例                 |
| --------- | -------- | -------------------- |
| `expr`    | 表达式   | `1 + 2`, `func()`    |
| `ident`   | 标识符   | `x`, `foo`           |
| `ty`      | 类型     | `i32`, `Vec<String>` |
| `pat`     | 模式     | `Some(x)`, `_`       |
| `stmt`    | 语句     | `let x = 5;`         |
| `block`   | 代码块   | `{ /* ... */ }`      |
| `item`    | 项       | `fn foo() {}`        |
| `literal` | 字面量   | `42`, `"hello"`      |
| `tt`      | token树  | 任意token序列        |
| `meta`    | 元信息   | `cfg(test)`          |

**`expr`（表达式）**

```rust
macro_rules! evaluate {
    ($e:expr) => {
        println!("表达式的值: {}", $e);
    };
}

fn main() {
    evaluate!(2 + 3);
    // 输出：表达式的值: 5
    
    evaluate!(10 * 5 - 3);
    // 输出：表达式的值: 47
    
    let x = 100;
    evaluate!(x / 2);
    // 输出：表达式的值: 50
}
```

**`ident`（标识符）**

```rust
macro_rules! create_var {
    ($var_name:ident, $value:expr) => {
        let $var_name = $value;
        println!("创建变量 {}: {}", stringify!($var_name), $var_name);
    };
}

fn main() {
    create_var!(age, 25);
    // 输出：创建变量 age: 25
    
    create_var!(count, 100);
    // 输出：创建变量 count: 100
    
    println!("age = {}, count = {}", age, count);
    // 输出：age = 25, count = 100
}
```

**`ty`（类型）**

```rust
macro_rules! create_struct {
    ($struct_name:ident, $field_name:ident: $field_type:ty) => {
        struct $struct_name {
            $field_name: $field_type,
        }
    };
}

// 使用宏创建结构体
create_struct!(Point, x: i32);
create_struct!(Name, value: String);

fn main() {
    let p = Point { x: 10 };
    println!("Point.x = {}", p.x);
    // 输出：Point.x = 10
    
    let n = Name { value: "Alice".to_string() };
    println!("Name.value = {}", n.value);
    // 输出：Name.value = Alice
}
```

**`pat`（模式）**

```rust
macro_rules! match_pattern {
    ($value:expr, $pattern:pat => $result:expr) => {
        match $value {
            $pattern => $result,
            _ => println!("No match"),
        }
    };
}

fn main() {
    let opt = Some(42);
    
    match_pattern!(opt, Some(x) => println!("Found: {}", x));
    // 输出：Found: 42
    
    let opt2: Option<i32> = None;
    match_pattern!(opt2, Some(x) => println!("Found: {}", x));
    // 输出：No match
}
```

**`stmt`（语句）**

```rust
macro_rules! execute {
    ($s:stmt) => {
        $s
        println!("语句执行完毕");
    };
}

fn main() {
    execute!(let x = 10);
    // 输出：语句执行完毕
    
    println!("x = {}", x);
    // 输出：x = 10
}
```

**`block`（代码块）**

```rust
macro_rules! run_block {
    ($b:block) => {
        println!("执行代码块:");
        $b
    };
}

fn main() {
    run_block!({
        let a = 5;
        let b = 10;
        println!("a + b = {}", a + b);
    });
    // 输出：执行代码块:
    // 输出：a + b = 15
}
```

**`tt`（token树）**

最灵活的指示符，可以匹配任何token序列：

```rust
macro_rules! wrapper {
    ($($tt:tt)*) => {
        println!("包装的代码:");
        $($tt)*
    };
}

fn main() {
    wrapper! {
        let x = 42;
        println!("x = {}", x);
    }
    // 输出：包装的代码:
    // 输出：x = 42
}
```

**匹配的优先级**

宏按从上到下的顺序尝试匹配：

```rust
macro_rules! priority_test {
    // 具体匹配（优先级高）
    (hello) => {
        println!("匹配到hello");
    };
    
    // 通用匹配（优先级低）
    ($x:ident) => {
        println!("匹配到标识符: {}", stringify!($x));
    };
}

fn main() {
    priority_test!(hello);
    // 输出：匹配到hello
    
    priority_test!(world);
    // 输出：匹配到标识符: world
}
```

### 2.3 宏的重复模式

宏最强大的特性之一就是处理重复的参数。

**`$(...)*`：零次或多次重复**

```rust
macro_rules! print_all {
    // $(...)*表示可以接受0个或多个参数
    ($($x:expr),*) => {
        $(
            println!("{}", $x);
        )*
    };
}

fn main() {
    // 零个参数
    print_all!();
    // 无输出
    
    // 一个参数
    print_all!(1);
    // 输出：1
    
    // 多个参数
    print_all!(1, 2, 3, 4, 5);
    // 输出：
    // 1
    // 2
    // 3
    // 4
    // 5
}
```

**`$(...)+`：一次或多次重复**

```rust
macro_rules! sum {
    // $(...)+要求至少一个参数
    ($($x:expr)+) => {
        {
            let mut total = 0;
            $(
                total += $x;
            )+
            total
        }
    };
}

fn main() {
    // sum!();  // 错误：需要至少一个参数
    
    let result1 = sum!(5);
    println!("sum!(5) = {}", result1);
    // 输出：sum!(5) = 5
    
    let result2 = sum!(1 2 3 4 5);
    println!("sum!(1 2 3 4 5) = {}", result2);
    // 输出：sum!(1 2 3 4 5) = 15
}
```

**`$(...)?：零次或一次重复**

```rust
macro_rules! optional_println {
    ($fmt:expr $(, $arg:expr)?) => {
        print!($fmt);
        $(
            print!(": {}", $arg);
        )?
        println!();
    };
}

fn main() {
    // 不带可选参数
    optional_println!("Hello");
    // 输出：Hello
    
    // 带可选参数
    optional_println!("Number", 42);
    // 输出：Number: 42
}
```

**分隔符的使用**

```rust
macro_rules! comma_separated {
    ($($x:expr),*) => {
        $(
            print!("{} ", $x);
        )*
        println!();
    };
}

macro_rules! semicolon_separated {
    ($($x:expr);*) => {
        $(
            println!("Item: {}", $x);
        )*
    };
}

fn main() {
    // 逗号分隔
    comma_separated!(1, 2, 3, 4);
    // 输出：1 2 3 4
    
    // 分号分隔
    semicolon_separated!(10; 20; 30);
    // 输出：
    // Item: 10
    // Item: 20
    // Item: 30
}
```

**嵌套重复**

```rust
macro_rules! matrix {
    ($($($x:expr),*);*) => {
        vec![
            $(
                vec![$($x),*]
            ),*
        ]
    };
}

fn main() {
    let m = matrix!(
        1, 2, 3;
        4, 5, 6;
        7, 8, 9
    );
    
    for row in m {
        println!("{:?}", row);
    }
    // 输出：
    // [1, 2, 3]
    // [4, 5, 6]
    // [7, 8, 9]
}
```

**重复模式对比表**

| 模式      | 次数    | 示例           | 错误情况 |
| --------- | ------- | -------------- | -------- |
| `$(...)*` | 0或多次 | `print_all!()` | 无       |
| `$(...)+` | 1或多次 | `sum!(1 2 3)`  | 参数为0  |
| `$(...)?` | 0或1次  | `opt!(x)`      | 超过1个  |

### 2.4 宏的多分支匹配

**多个匹配分支**

宏可以有多个匹配分支，类似`match`表达式：

```rust
macro_rules! calculate {
    // 分支1：加法
    (add $a:expr, $b:expr) => {
        $a + $b
    };
    
    // 分支2：减法
    (sub $a:expr, $b:expr) => {
        $a - $b
    };
    
    // 分支3：乘法
    (mul $a:expr, $b:expr) => {
        $a * $b
    };
    
    // 分支4：除法
    (div $a:expr, $b:expr) => {
        $a / $b
    };
}

fn main() {
    println!("5 + 3 = {}", calculate!(add 5, 3));
    // 输出：5 + 3 = 8
    
    println!("10 - 4 = {}", calculate!(sub 10, 4));
    // 输出：10 - 4 = 6
    
    println!("6 * 7 = {}", calculate!(mul 6, 7));
    // 输出：6 * 7 = 42
    
    println!("20 / 4 = {}", calculate!(div 20, 4));
    // 输出：20 / 4 = 5
}
```

**匹配顺序和优先级**

```rust
macro_rules! match_order {
    // 更具体的匹配应该放在前面
    (special) => {
        println!("特殊匹配");
    };
    
    // 通用匹配放在后面
    ($x:ident) => {
        println!("通用匹配: {}", stringify!($x));
    };
}

fn main() {
    match_order!(special);
    // 输出：特殊匹配
    
    match_order!(normal);
    // 输出：通用匹配: normal
}
```

**默认分支**

```rust
macro_rules! with_default {
    // 带参数
    ($x:expr) => {
        println!("使用参数: {}", $x);
    };
    
    // 默认分支（无参数）
    () => {
        println!("使用默认值: 0");
    };
}

fn main() {
    with_default!(42);
    // 输出：使用参数: 42
    
    with_default!();
    // 输出：使用默认值: 0
}
```

**避免歧义**

```rust
macro_rules! no_ambiguity {
    // 明确分支1：单个表达式
    ($x:expr) => {
        println!("单个表达式: {}", $x);
    };
    
    // 明确分支2：两个表达式，用逗号分隔
    ($x:expr, $y:expr) => {
        println!("两个表达式: {} 和 {}", $x, $y);
    };
    
    // 明确分支3：多个表达式
    ($($x:expr),+ ; $y:expr) => {
        $(println!("元素: {}", $x);)+
        println!("最后: {}", $y);
    };
}

fn main() {
    no_ambiguity!(5);
    // 输出：单个表达式: 5
    
    no_ambiguity!(10, 20);
    // 输出：两个表达式: 10 和 20
    
    no_ambiguity!(1, 2, 3 ; 999);
    // 输出：
    // 元素: 1
    // 元素: 2
    // 元素: 3
    // 最后: 999
}
```

### 2.5 宏的递归

**递归宏定义**

宏可以递归调用自己，但有深度限制：

```rust
macro_rules! countdown {
    // 终止条件
    (0) => {
        println!("Blastoff!");
    };
    
    // 递归情况
    ($n:expr) => {
        println!("{}", $n);
        countdown!($n - 1);
    };
}

fn main() {
    countdown!(5);
    // 输出：
    // 5
    // 4
    // 3
    // 2
    // 1
    // Blastoff!
}
```

**递归深度限制**

```rust
macro_rules! limited_recursion {
    // 终止条件
    (0, $result:expr) => {
        $result
    };
    
    // 递归
    ($n:expr, $result:expr) => {
        limited_recursion!($n - 1, $result + $n)
    };
}

fn main() {
    // 计禗1到n的和
    let sum = limited_recursion!(10, 0);
    println!("Sum 1 to 10: {}", sum);
    // 输出：Sum 1 to 10: 55
    
    // 注意：过深的递归会导致编译错误
    // let overflow = limited_recursion!(1000, 0); // 错误！
}
```

**递归终止条件**

```rust
macro_rules! factorial {
    // 基本情况：0! = 1
    (0) => { 1 };
    
    // 递归情况：n! = n * (n-1)!
    ($n:expr) => {
        $n * factorial!($n - 1)
    };
}

fn main() {
    println!("5! = {}", factorial!(5));
    // 输出：5! = 120
    
    println!("7! = {}", factorial!(7));
    // 输出：7! = 5040
}
```

**TT Muncher模式**

TT Muncher是一种处理可变参数的高级技巧：

```rust
macro_rules! count {
    // 终止条件：无参数
    () => { 0 };
    
    // 递归：消费一个token，计数+1
    ($head:tt $($tail:tt)*) => {
        1 + count!($($tail)*)
    };
}

fn main() {
    println!("count!(a b c) = {}", count!(a b c));
    // 输出：count!(a b c) = 3
    
    println!("count!(1 2 3 4 5) = {}", count!(1 2 3 4 5));
    // 输出：count!(1 2 3 4 5) = 5
}
```

**递归模式对比**

| 模式       | 用途        | 优点 | 缺点     |
| ---------- | ----------- | ---- | -------- |
| 直接递归   | 简单计算    | 直观 | 深度限制 |
| TT Muncher | 处理token流 | 灵活 | 复杂     |
| 尾递归     | 优化递归    | 效率 | 写法复杂 |

### 2.6 宏卫生（Macro Hygiene）

**卫生宏的概念**

宏卫生是指宏展开不会意外捕获或影响外部变量，保持作用域隔离。

```rust
// 宏内部的变量不会泄露到外部
macro_rules! create_local {
    () => {
        let local_var = 42;
        println!("Inside macro: {}", local_var);
    };
}

fn main() {
    create_local!();
    // 输出：Inside macro: 42
    
    // println!("{}", local_var);  // 错误！local_var不存在
}
```

**变量捕获问题**

宏可以使用外部传入的标识符：

```rust
macro_rules! use_external {
    ($var:ident) => {
        println!("Using external variable: {}", $var);
    };
}

fn main() {
    let my_value = 100;
    use_external!(my_value);
    // 输出：Using external variable: 100
}
```

**作用域隔离**

```rust
macro_rules! isolated_scope {
    ($val:expr) => {
        {
            let temp = $val * 2;
            println!("Temporary value: {}", temp);
            temp
        }
    };
}

fn main() {
    let result = isolated_scope!(5);
    println!("Result: {}", result);
    // 输出：Temporary value: 10
    // 输出：Result: 10
    
    // println!("{}", temp);  // 错误！temp不在作用域内
}
```

**`$crate`的使用**

`$crate`用于引用宏所在crate的项：

```rust
// 在库中定义宏
macro_rules! my_vec {
    ($($x:expr),*) => {
        // 使用$crate确保引用正确的Vec
        {
            let mut temp_vec = $crate::std::vec::Vec::new();
            $(
                temp_vec.push($x);
            )*
            temp_vec
        }
    };
}

// 模拟std模块
mod std {
    pub mod vec {
        pub use ::std::vec::Vec;
    }
}

fn main() {
    let v = my_vec![1, 2, 3];
    println!("{:?}", v);
    // 输出：[1, 2, 3]
}
```

**卫生性对比**

| 特性       | 卫生宏 | 非卫生宏（C宏） |
| ---------- | ------ | --------------- |
| 变量隔离   | 是     | 否              |
| 作用域安全 | 是     | 否              |
| 命名冲突   | 避免   | 容易冲突        |
| 类型检查   | 有     | 无              |

---

## 三、声明宏进阶

### 3.1 复杂的模式匹配

**多个片段指示符组合**

​	声明宏可以组合多种片段指示符来实现复杂的匹配：

```rust
macro_rules! define_struct {
    ($name:ident { $($field:ident: $type:ty),* }) => {
        struct $name {
            $($field: $type),*
        }
        
        impl $name {
            fn new($($field: $type),*) -> Self {
                Self { $($field),* }
            }
        }
    };
}

define_struct!(Person {
    name: String,
    age: u32
});

fn main() {
    let person = Person::new(String::from("Alice"), 30);
    println!("Name: {}, Age: {}", person.name, person.age);
    // 输出：Name: Alice, Age: 30
}
```

**可选参数处理**

使用`?`实现可选参数：

```rust
macro_rules! log_message {
    ($msg:expr) => {
        println!("[INFO] {}", $msg);
    };
    ($level:ident, $msg:expr) => {
        println!("[{}] {}", stringify!($level), $msg);
    };
    ($level:ident, $msg:expr, $($arg:expr),*) => {
        println!("[{}] {} - Args: {:?}", 
            stringify!($level), 
            $msg, 
            ($($arg),*)
        );
    };
}

fn main() {
    log_message!("Simple message");
    // 输出：[INFO] Simple message
    
    log_message!(ERROR, "Error occurred");
    // 输出：[ERROR] Error occurred
    
    log_message!(DEBUG, "Debug info", 42, "test");
    // 输出：[DEBUG] Debug info - Args: (42, "test")
}
```

**可变参数处理**

处理任意数量的参数：

```rust
macro_rules! sum {
    ($first:expr) => { $first };
    ($first:expr, $($rest:expr),+) => {
        $first + sum!($($rest),+)
    };
}

fn main() {
    let result1 = sum!(1);
    println!("Sum of 1: {}", result1);
    // 输出：Sum of 1: 1
    
    let result2 = sum!(1, 2, 3, 4, 5);
    println!("Sum of 1-5: {}", result2);
    // 输出：Sum of 1-5: 15
}
```

*注：由于内容较长，第三章完整内容请参考文档后续部分*

---

## 四、过程宏基础

### 4.1 过程宏概述

**过程宏的定义**

​	过程宏是使用Rust代码来操作Token流的宏，功能比声明宏更强大。

**过程宏与声明宏的区别**

| 特性          | 声明宏       | 过程宏   |
| ------------- | ------------ | -------- |
| 定义方式      | macro_rules! | Rust函数 |
| 语法          | 模式匹配     | 代码逻辑 |
| 灵活性        | 低           | 高       |
| 复杂度        | 低           | 高       |
| 学习曲线      | 平缓         | 陡峭     |
| 需要单独crate | 否           | 是       |

**过程宏的编译模型**

```
主项目
  ↓ 依赖
过程宏crate (proc-macro = true)
  ↓ 编译时运行
生成代码 → 插入主项目
```

**过程宏的限制**

1. 必须在单独crate中
2. 不能直接访问主项目的类型
3. 编译时间较长
4. 调试困难

### 4.2 过程宏项目设置

**创建过程宏crate**

项目结构：

```
my_project/
├── Cargo.toml
├── src/
│   └── main.rs
└── my_macros/          # 过程宏crate
    ├── Cargo.toml
    └── src/
        └── lib.rs
```

**Cargo.toml配置**

过程宏crate的Cargo.toml：

```toml
[package]
name = "my_macros"
version = "0.1.0"
edition = "2021"

[lib]
proc-macro = true  # 关键配置

[dependencies]
syn = "2.0"        # 解析Token流
quote = "1.0"      # 生成Token流
proc-macro2 = "1.0" # 跨平台支持
```

主项目的Cargo.toml：

```toml
[package]
name = "my_project"
version = "0.1.0"
edition = "2021"

[dependencies]
my_macros = { path = "my_macros" }  # 引用过程宏crate
```

**基本过程宏示例**

```rust
// my_macros/src/lib.rs
use proc_macro::TokenStream;

#[proc_macro]
pub fn hello(_input: TokenStream) -> TokenStream {
    // 返回生成的代码
    "println!(\"Hello from proc macro!\")".parse().unwrap()
}

// src/main.rs
use my_macros::hello;

fn main() {
    hello!();
    // 输出：Hello from proc macro!
}
```

---

## 五、派生宏（Derive Macros）

### 5.1 派生宏基础

**`#[derive]`属性**

​	派生宏是最常见的过程宏，用于自动实现trait：

```rust
// 使用标准库的派生宏
#[derive(Debug, Clone, PartialEq, Eq)]
struct Point {
    x: i32,
    y: i32,
}

fn main() {
    let p1 = Point { x: 10, y: 20 };
    
    // Debug trait
    println!("{:?}", p1);
    // 输出：Point { x: 10, y: 20 }
    
    // Clone trait
    let p2 = p1.clone();
    println!("Cloned: {:?}", p2);
    // 输出：Cloned: Point { x: 10, y: 20 }
    
    // PartialEq trait
    println!("p1 == p2: {}", p1 == p2);
    // 输出：p1 == p2: true
}
```

**派生宏的用途**

​	派生宏自动为类型实现trait，避免手动编写重复代码：

```rust
// 不使用派生宏（手动实现）
struct ManualPoint {
    x: i32,
    y: i32,
}

impl std::fmt::Debug for ManualPoint {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        write!(f, "ManualPoint {{ x: {}, y: {} }}", self.x, self.y)
    }
}

// 使用派生宏（自动实现）
#[derive(Debug)]
struct AutoPoint {
    x: i32,
    y: i32,
}

fn main() {
    let mp = ManualPoint { x: 1, y: 2 };
    let ap = AutoPoint { x: 1, y: 2 };
    
    println!("Manual: {:?}", mp);
    // 输出：Manual: ManualPoint { x: 1, y: 2 }
    
    println!("Auto: {:?}", ap);
    // 输出：Auto: AutoPoint { x: 1, y: 2 }
}
```

**标准库派生宏**

| 派生宏       | 功能     | 要求                   | 使用场景     |
| ------------ | -------- | ---------------------- | ------------ |
| `Debug`      | 调试输出 | 所有字段实现Debug      | 打印调试信息 |
| `Clone`      | 克隆     | 所有字段实现Clone      | 复制值       |
| `Copy`       | 按位复制 | 所有字段实现Copy       | 简单类型     |
| `PartialEq`  | 相等比较 | 所有字段实现PartialEq  | 比较操作     |
| `Eq`         | 完全相等 | 实现PartialEq          | 哈希表键     |
| `PartialOrd` | 部分排序 | 所有字段实现PartialOrd | 排序         |
| `Ord`        | 完全排序 | 实现PartialOrd和Eq     | 排序         |
| `Hash`       | 哈希     | 所有字段实现Hash       | 哈希表       |
| `Default`    | 默认值   | 所有字段实现Default    | 初始化       |

**自定义派生宏**

​	创建自定义派生宏的基本步骤：

```rust
// 在过程宏crate中 (my_macros/src/lib.rs)
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, DeriveInput};

#[proc_macro_derive(HelloWorld)]
pub fn hello_world_derive(input: TokenStream) -> TokenStream {
    // 解析输入
    let input = parse_macro_input!(input as DeriveInput);
    let name = input.ident;
    
    // 生成代码
    let expanded = quote! {
        impl HelloWorld for #name {
            fn hello_world() {
                println!("Hello from {}!", stringify!(#name));
            }
        }
    };
    
    TokenStream::from(expanded)
}

// 在主项目中使用
use my_macros::HelloWorld;

trait HelloWorld {
    fn hello_world();
}

#[derive(HelloWorld)]
struct MyStruct;

fn main() {
    MyStruct::hello_world();
    // 输出：Hello from MyStruct!
}
```

### 5.2 创建派生宏

**派生宏函数签名**

​	派生宏必须遵循特定的函数签名：

```rust
use proc_macro::TokenStream;

#[proc_macro_derive(MacroName)]
pub fn macro_name(input: TokenStream) -> TokenStream {
    // 实现代码
    input  // 占位返回
}
```

**解析结构体**

```rust
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, DeriveInput, Data, Fields};

#[proc_macro_derive(Describe)]
pub fn describe_derive(input: TokenStream) -> TokenStream {
    let input = parse_macro_input!(input as DeriveInput);
    let name = &input.ident;
    
    // 检查是否为结构体
    let fields_info = match input.data {
        Data::Struct(ref data) => {
            match data.fields {
                Fields::Named(ref fields) => {
                    let field_names: Vec<_> = fields.named
                        .iter()
                        .map(|f| &f.ident)
                        .collect();
                    
                    quote! {
                        impl Describe for #name {
                            fn describe(&self) {
                                println!("Struct {} has {} fields", 
                                    stringify!(#name), 
                                    #(stringify!(#field_names)),*);
                            }
                        }
                    }
                },
                _ => panic!("Only named fields supported"),
            }
        },
        _ => panic!("Only structs supported"),
    };
    
    TokenStream::from(fields_info)
}
```

**解析枚举**

```rust
use proc_macro::TokenStream;
use quote::quote;
use syn::{parse_macro_input, DeriveInput, Data};

#[proc_macro_derive(EnumInfo)]
pub fn enum_info_derive(input: TokenStream) -> TokenStream {
    let input = parse_macro_input!(input as DeriveInput);
    let name = &input.ident;
    
    let variant_count = match input.data {
        Data::Enum(ref data) => data.variants.len(),
        _ => panic!("EnumInfo only works on enums"),
    };
    
    let expanded = quote! {
        impl EnumInfo for #name {
            fn variant_count() -> usize {
                #variant_count
            }
        }
    };
    
    TokenStream::from(expanded)
}
```

---

## 六、函数式宏（Function-like Macros）

### 6.1 函数式过程宏基础

**什么是函数式宏**

​	函数式宏看起来像函数调用，但在编译时处理TokenStream：

```rust
// 在proc-macro crate中定义
use proc_macro::TokenStream;

#[proc_macro]
pub fn my_macro(input: TokenStream) -> TokenStream {
    // 处理输入，生成输出
    input
}

// 使用
// fn main() {
//     my_macro!(some input);
// }
```

**与声明宏的对比**

| 特性         | 声明宏         | 函数式过程宏     |
| ------------ | -------------- | ---------------- |
| 定义方式     | `macro_rules!` | `#[proc_macro]`  |
| 实现语言     | 宏规则         | Rust代码         |
| 功能强大程度 | 中等           | 很强             |
| 复杂度       | 低             | 高               |
| Token处理    | 模式匹配       | 手动解析         |
| 错误报告     | 较难           | 较易（可自定义） |

*注：完整的第六章内容请参考文档后续部分*

---

## 七、属性宏（Attribute Macros）

### 7.1 属性宏基础

**什么是属性宏**

​	属性宏使用`#[attribute]`语法，可以修饰项：

```rust
// 在proc-macro crate中定义
use proc_macro::TokenStream;

#[proc_macro_attribute]
pub fn my_attribute(attr: TokenStream, item: TokenStream) -> TokenStream {
    // attr: 属性参数
    // item: 被修饰的项
    item
}

// 使用
// #[my_attribute]
// fn my_function() {}
```

**属性宏的应用场景**

| 场景       | 示例                       | 说明         |
| ---------- | -------------------------- | ------------ |
| 路由定义   | `#[get("/users")]`         | Web框架路由  |
| 测试框架   | `#[test_case(1, 2, 3)]`    | 参数化测试   |
| 序列化控制 | `#[serde(rename = "...")]` | 字段重命名   |
| 日志记录   | `#[trace]`                 | 自动添加日志 |
| 权限检查   | `#[require_auth]`          | 访问控制     |

*注：完整的第七章内容请参考文档后续部分*

---

## 八、宏的高级特性

### 8.1 宏2.0（Macro 2.0）

**声明式宏2.0提案**

​	Rust正在开发新的宏系统（Macro 2.0），旨在改进当前宏的限制：

```rust
// 当前的macro_rules!
macro_rules! old_style {
    ($x:expr) => { $x + 1 };
}

// 未来可能的macro 2.0语法（概念性）
// macro new_style($x:expr) {
//     $x + 1
// }

fn main() {
    let result = old_style!(5);
    println!("Result: {}", result);
    // 输出：Result: 6
}
```

**新语法特性对比**

| 特性     | macro_rules! | Macro 2.0（提案） |
| -------- | ------------ | ----------------- |
| 语法     | 模式匹配     | 更简洁            |
| 作用域   | 特殊规则     | 类似普通项        |
| 导入导出 | 复杂         | 简化              |
| 调试体验 | 较差         | 改进              |
| 卫生性   | 有限         | 完全              |

### 8.2 宏的性能优化

**编译时间优化**

​	减少宏导致的编译时间增长：

```rust
// 避免：复杂的递归宏
// macro_rules! heavy_recursion {
//     (0 $($rest:tt)*) => { /* base case */ };
//     ($n:tt $($rest:tt)*) => {
//         // 大量计算
//         heavy_recursion!(/* 递归 */);
//     };
// }

// 推荐：简单的宏
macro_rules! simple_macro {
    ($x:expr) => { $x * 2 };
}

fn main() {
    let result = simple_macro!(21);
    println!("Result: {}", result);
    // 输出：Result: 42
}
```

**减少代码膨胀**

```rust
// 问题：每次调用都生成新代码
macro_rules! inline_everything {
    ($x:expr) => {{
        let a = $x;
        let b = a * 2;
        let c = b + 1;
        let d = c * 3;
        d
    }};
}

// 解决：提取为函数
fn extract_logic(x: i32) -> i32 {
    let a = x;
    let b = a * 2;
    let c = b + 1;
    let d = c * 3;
    d
}

macro_rules! call_function {
    ($x:expr) => { extract_logic($x) };
}

fn main() {
    let r1 = call_function!(5);
    let r2 = call_function!(10);
    println!("{}, {}", r1, r2);
    // 输出：33, 63
}
```

### 8.3 宏的测试

**单元测试策略**

```rust
macro_rules! add {
    ($a:expr, $b:expr) => { $a + $b };
}

#[cfg(test)]
mod tests {
    #[test]
    fn test_add_macro() {
        assert_eq!(add!(2, 3), 5);
        assert_eq!(add!(10, -5), 5);
    }
    
    #[test]
    fn test_add_with_variables() {
        let x = 5;
        let y = 10;
        assert_eq!(add!(x, y), 15);
    }
}

fn main() {
    println!("Tests passed!");
}
```

**测试宏展开（使用trybuild）**

```rust
// tests/ui/macro_test.rs
// 使用trybuild库测试编译错误

#[test]
fn ui_tests() {
    let t = trybuild::TestCases::new();
    t.compile_fail("tests/ui/*.rs");
}
```

### 8.4 宏的文档

**文档注释示例**

```rust
/// 创建一个向量并返回
///
/// # 示例
///
/// ```
/// let v = my_vec![1, 2, 3];
/// assert_eq!(v.len(), 3);
/// ```
///
/// # 参数
///
/// 接受任意数量的表达式，用逗号分隔
macro_rules! my_vec {
    ($($x:expr),*) => {
        vec![$($x),*]
    };
}

fn main() {
    let v = my_vec![1, 2, 3];
    println!("Vector: {:?}", v);
    // 输出：Vector: [1, 2, 3]
}
```

### 8.5 宏的调试

**调试工具使用**

```bash
# 使用cargo expand查看宏展开
cargo expand

# 查看特定模块
cargo expand module_name

# 带颜色输出
cargo expand --color=always
```

**日志输出调试**

```rust
macro_rules! debug_macro {
    ($x:expr) => {{
        eprintln!("[DEBUG] Evaluating: {}", stringify!($x));
        let result = $x;
        eprintln!("[DEBUG] Result: {:?}", result);
        result
    }};
}

fn main() {
    let value = debug_macro!(2 + 3 * 4);
    // stderr输出：
    // [DEBUG] Evaluating: 2 + 3 * 4
    // [DEBUG] Result: 14
    println!("Final: {}", value);
    // 输出：Final: 14
}
```

---

## 九、宏与其他特性的结合

### 9.1 宏与泛型

**泛型参数传递**

```rust
macro_rules! create_generic {
    ($name:ident<$T:ident>) => {
        struct $name<$T> {
            value: $T,
        }
        
        impl<$T> $name<$T> {
            fn new(value: $T) -> Self {
                Self { value }
            }
            
            fn get(&self) -> &$T {
                &self.value
            }
        }
    };
}

create_generic!(Box<T>);

fn main() {
    let b = Box::new(42);
    println!("Value: {}", b.get());
    // 输出：Value: 42
    
    let s = Box::new("Hello");
    println!("String: {}", s.get());
    // 输出：String: Hello
}
```

**类型约束生成**

```rust
macro_rules! impl_trait_with_bound {
    ($type:ty, $trait:ident, $bound:path) => {
        impl<T: $bound> $trait for $type {
            fn process(&self) {
                println!("Processing with bound");
            }
        }
    };
}

trait Processor {
    fn process(&self);
}

struct Container<T>(T);

impl_trait_with_bound!(Container<T>, Processor, std::fmt::Display);

fn main() {
    let c = Container(42);
    c.process();
    // 输出：Processing with bound
}
```

### 9.2 宏与trait

**trait自动实现**

```rust
macro_rules! auto_impl_display {
    ($type:ty, $format:expr) => {
        impl std::fmt::Display for $type {
            fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
                write!(f, $format, self)
            }
        }
    };
}

struct Point {
    x: i32,
    y: i32,
}

auto_impl_display!(Point, "Point({}, {})");

fn main() {
    let p = Point { x: 10, y: 20 };
    println!("{}", p);
    // 输出：Point(10, 20)
}
```

**默认实现生成**

```rust
macro_rules! impl_default {
    ($type:ty, $($field:ident: $value:expr),*) => {
        impl Default for $type {
            fn default() -> Self {
                Self {
                    $($field: $value),*
                }
            }
        }
    };
}

struct Config {
    host: String,
    port: u16,
}

impl_default!(Config, host: "localhost".to_string(), port: 8080);

fn main() {
    let config = Config::default();
    println!("Config: {}:{}", config.host, config.port);
    // 输出：Config: localhost:8080
}
```

### 9.3 宏与生命周期

**生命周期参数处理**

```rust
macro_rules! create_ref_struct {
    ($name:ident<'$lt:lifetime>) => {
        struct $name<'$lt> {
            data: &'$lt str,
        }
        
        impl<'$lt> $name<'$lt> {
            fn new(data: &'$lt str) -> Self {
                Self { data }
            }
            
            fn get(&self) -> &str {
                self.data
            }
        }
    };
}

create_ref_struct!(StringRef<'a>);

fn main() {
    let text = String::from("Hello, Rust!");
    let str_ref = StringRef::new(&text);
    println!("Data: {}", str_ref.get());
    // 输出：Data: Hello, Rust!
}
```

### 9.4 宏与异步

**async/await宏**

```rust
macro_rules! async_fn {
    ($name:ident() -> $ret:ty $body:block) => {
        async fn $name() -> $ret $body
    };
}

async_fn!(fetch_data() -> String {
    // 模拟异步操作
    String::from("Data fetched")
});

fn main() {
    println!("Async function defined");
    // 输出：Async function defined
    // 注：实际使用需要async runtime
}
```

**异步块处理**

```rust
macro_rules! spawn_async {
    ($body:expr) => {
        tokio::spawn(async move { $body })
    };
}

// 使用示例（需要tokio）
// #[tokio::main]
// async fn main() {
//     spawn_async!({
//         println!("Async task running");
//     });
// }
```

### 9.5 宏与unsafe

**unsafe代码生成**

```rust
macro_rules! unsafe_deref {
    ($ptr:expr) => {{
        unsafe {
            *$ptr
        }
    }};
}

fn main() {
    let x = 42;
    let ptr = &x as *const i32;
    let value = unsafe_deref!(ptr);
    println!("Value: {}", value);
    // 输出：Value: 42
}
```

**安全性验证**

```rust
macro_rules! safe_array_access {
    ($arr:expr, $idx:expr) => {{
        if $idx < $arr.len() {
            unsafe { *$arr.get_unchecked($idx) }
        } else {
            panic!("Index {} out of bounds", $idx);
        }
    }};
}

fn main() {
    let arr = [1, 2, 3, 4, 5];
    let value = safe_array_access!(arr, 2);
    println!("Value: {}", value);
    // 输出：Value: 3
    
    // let bad = safe_array_access!(arr, 10);  // 会panic
}
```

---

## 十、宏的实战模式

### 10.1 Builder模式宏

**自动生成builder**

​	Builder模式允许链式调用设置字段：

```rust
macro_rules! builder {
    ($struct_name:ident { $($field:ident: $type:ty),* }) => {
        // 定义主结构体
        pub struct $struct_name {
            $(pub $field: $type,)*
        }
        
        // 定义Builder结构体
        paste::paste! {
            pub struct [<$struct_name Builder>] {
                $($field: Option<$type>,)*
            }
            
            impl [<$struct_name Builder>] {
                pub fn new() -> Self {
                    Self {
                        $($field: None,)*
                    }
                }
                
                $(
                    pub fn $field(mut self, value: $type) -> Self {
                        self.$field = Some(value);
                        self
                    }
                )*
                
                pub fn build(self) -> Result<$struct_name, &'static str> {
                    Ok($struct_name {
                        $(
                            $field: self.$field.ok_or(concat!("Missing field: ", stringify!($field)))?,
                        )*
                    })
                }
            }
        }
    };
}

// 注意：这个示例需要paste crate
// 简化版本（不使用paste）：
macro_rules! simple_builder {
    ($name:ident { $($field:ident: $type:ty),* }) => {
        struct $name {
            $($field: $type,)*
        }
        
        impl $name {
            fn builder() -> Self {
                Self {
                    $($field: Default::default(),)*
                }
            }
            
            $(
                fn $field(mut self, value: $type) -> Self {
                    self.$field = value;
                    self
                }
            )*
        }
    };
}

// 使用
simple_builder!(Config {
    host: String,
    port: u16
});

fn main() {
    let config = Config::builder()
        .host("localhost".to_string())
        .port(8080);
    
    println!("Config: {}:{}", config.host, config.port);
    // 输出：Config: localhost:8080
}
```

### 10.2 枚举工具宏

**枚举迭代**

```rust
macro_rules! enum_iter {
    ($name:ident { $($variant:ident),* }) => {
        #[derive(Debug, Clone, Copy, PartialEq)]
        enum $name {
            $($variant,)*
        }
        
        impl $name {
            fn all() -> Vec<Self> {
                vec![$($name::$variant,)*]
            }
            
            fn count() -> usize {
                let mut count = 0;
                $(let _ = stringify!($variant); count += 1;)*
                count
            }
        }
    };
}

// 使用
enum_iter!(Color {
    Red,
    Green,
    Blue
});

fn main() {
    println!("Color count: {}", Color::count());
    // 输出：Color count: 3
    
    for color in Color::all() {
        println!("Color: {:?}", color);
    }
    // 输出：
    // Color: Red
    // Color: Green
    // Color: Blue
}
```

**枚举转换**

```rust
macro_rules! enum_from_str {
    ($name:ident { $($variant:ident => $str:expr),* }) => {
        #[derive(Debug, PartialEq)]
        enum $name {
            $($variant,)*
        }
        
        impl std::str::FromStr for $name {
            type Err = String;
            
            fn from_str(s: &str) -> Result<Self, Self::Err> {
                match s {
                    $($str => Ok($name::$variant),)*
                    _ => Err(format!("Unknown variant: {}", s)),
                }
            }
        }
        
        impl std::fmt::Display for $name {
            fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
                match self {
                    $($name::$variant => write!(f, $str),)*
                }
            }
        }
    };
}

// 使用
enum_from_str!(Status {
    Active => "active",
    Inactive => "inactive",
    Pending => "pending"
});

fn main() {
    use std::str::FromStr;
    
    let status = Status::from_str("active").unwrap();
    println!("Parsed: {:?}", status);
    // 输出：Parsed: Active
    
    println!("Display: {}", status);
    // 输出：Display: active
}
```

### 10.3 错误处理宏

**错误类型生成**

```rust
macro_rules! define_error {
    ($name:ident { $($variant:ident($msg:expr)),* }) => {
        #[derive(Debug)]
        enum $name {
            $($variant,)*
        }
        
        impl std::fmt::Display for $name {
            fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
                match self {
                    $($name::$variant => write!(f, $msg),)*
                }
            }
        }
        
        impl std::error::Error for $name {}
    };
}

// 使用
define_error!(MyError {
    NotFound("Resource not found"),
    InvalidInput("Invalid input provided"),
    Timeout("Operation timed out")
});

fn main() {
    let error = MyError::NotFound;
    println!("Error: {}", error);
    // 输出：Error: Resource not found
    
    println!("Debug: {:?}", error);
    // 输出：Debug: NotFound
}
```

---



---

## 十一、流行的宏库

### 11.1 serde系列

**serde_derive**

Serde是Rust中最流行的序列化框架：

```rust
use serde::{Serialize, Deserialize};

#[derive(Serialize, Deserialize, Debug)]
struct User {
    name: String,
    age: u32,
    #[serde(rename = "email_address")]
    email: String,
}

fn main() {
    let user = User {
        name: "Alice".to_string(),
        age: 30,
        email: "alice@example.com".to_string(),
    };
    
    let json = serde_json::to_string(&user).unwrap();
    println!("JSON: {}", json);
    // 输出：JSON: {"name":"Alice","age":30,"email_address":"alice@example.com"}
    
    let decoded: User = serde_json::from_str(&json).unwrap();
    println!("Decoded: {:?}", decoded);
    // 输出：Decoded: User { name: "Alice", age: 30, email: "alice@example.com" }
}
```

**属性定制**

| 属性                                    | 作用         | 示例                                                |
| --------------------------------------- | ------------ | --------------------------------------------------- |
| `#[serde(rename = "...")]`              | 字段重命名   | `#[serde(rename = "userId")]`                       |
| `#[serde(skip)]`                        | 跳过序列化   | `#[serde(skip)]`                                    |
| `#[serde(default)]`                     | 使用默认值   | `#[serde(default)]`                                 |
| `#[serde(flatten)]`                     | 展平嵌套结构 | `#[serde(flatten)]`                                 |
| `#[serde(skip_serializing_if = "...")]` | 条件跳过     | `#[serde(skip_serializing_if = "Option::is_none")]` |

### 11.2 tokio宏

**#[tokio::main]**

创建异步运行时：

```rust
// 使用宏
#[tokio::main]
async fn main() {
    println!("Starting async runtime...");
    // 输出：Starting async runtime...
    
    let result = fetch_data().await;
    println!("Result: {}", result);
    // 输出：Result: Data
}

async fn fetch_data() -> &'static str {
    "Data"
}
```

**select!宏**

```rust
use tokio::select;

#[tokio::main]
async fn main() {
    let mut interval = tokio::time::interval(std::time::Duration::from_secs(1));
    
    select! {
        _ = interval.tick() => println!("Timer ticked"),
        _ = tokio::signal::ctrl_c() => println!("Ctrl-C received"),
    }
}
```

### 11.3 web框架宏

**actix-web路由宏**

```rust
use actix_web::{get, post, web, App, HttpResponse};

#[get("/users")]
async fn get_users() -> HttpResponse {
    HttpResponse::Ok().body("User list")
}

#[post("/users")]
async fn create_user() -> HttpResponse {
    HttpResponse::Created().body("User created")
}
```

**rocket路由宏**

```rust
use rocket::{get, post};

#[get("/hello/<name>")]
fn hello(name: &str) -> String {
    format!("Hello, {}!", name)
}

#[post("/submit")]
fn submit() -> String {
    "Submitted".to_string()
}
```

### 11.4 测试框架宏

**rstest参数化测试**

```rust
use rstest::rstest;

#[rstest]
#[case(2, 2, 4)]
#[case(3, 5, 8)]
#[case(10, -5, 5)]
fn test_add(#[case] a: i32, #[case] b: i32, #[case] expected: i32) {
    assert_eq!(a + b, expected);
}
```

### 11.5 其他实用宏库

**lazy_static!**

创建延迟初始化的静态变量：

```rust
use lazy_static::lazy_static;
use std::collections::HashMap;

lazy_static! {
    static ref HASHMAP: HashMap<u32, &'static str> = {
        let mut m = HashMap::new();
        m.insert(0, "zero");
        m.insert(1, "one");
        m
    };
}

fn main() {
    println!("Value: {}", HASHMAP.get(&1).unwrap());
    // 输出：Value: one
}
```

**paste!（标识符拼接）**

```rust
use paste::paste;

macro_rules! make_functions {
    ($($name:ident),*) => {
        $(
            paste! {
                fn [<get_ $name>]() -> &'static str {
                    stringify!($name)
                }
            }
        )*
    };
}

make_functions!(user, post, comment);

fn main() {
    println!("{}", get_user());
    // 输出：user
    println!("{}", get_post());
    // 输出：post
}
```

**thiserror**

简化错误类型定义：

```rust
use thiserror::Error;

#[derive(Error, Debug)]
enum MyError {
    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),
    
    #[error("Parse error: {0}")]
    Parse(String),
}

fn main() {
    let err = MyError::Parse("invalid".to_string());
    println!("Error: {}", err);
    // 输出：Error: Parse error: invalid
}
```

---

## 十二、宏的最佳实践

### 12.1 何时使用宏

**宏vs函数**

选择宏还是函数的决策表：

| 场景     | 推荐 | 原因             | 示例                     |
| -------- | ---- | ---------------- | ------------------------ |
| 简单计算 | 函数 | 类型安全、易调试 | `fn add(a: i32, b: i32)` |
| 可变参数 | 宏   | 函数不支持       | `println!(...)`          |
| 代码生成 | 宏   | 编译时生成       | `vec![1,2,3]`            |
| 类型泛型 | 泛型 | 类型检查更好     | `fn max<T: Ord>`         |
| DSL      | 宏   | 自定义语法       | `html! { <div> }`        |

实例对比：

```rust
// 场景1：简单计算 → 使用函数
fn max_fn(a: i32, b: i32) -> i32 {
    if a > b { a } else { b }
}

// 场景2：可变参数 → 使用宏
macro_rules! max_macro {
    ($a:expr, $b:expr) => {
        if $a > $b { $a } else { $b }
    };
}

// 场景3：类型泛型 → 使用泛型函数
fn max_generic<T: PartialOrd>(a: T, b: T) -> T {
    if a > b { a } else { b }
}

fn main() {
    println!("Function: {}", max_fn(5, 10));
    // 输出：Function: 10
    
    println!("Macro: {}", max_macro!(5, 10));
    // 输出：Macro: 10
    
    println!("Generic: {}", max_generic(5, 10));
    // 输出：Generic: 10
}
```

**宏vs泛型**

```rust
// 宏：编译时展开，可接受不同类型
macro_rules! print_type {
    ($x:expr) => {
        println!("{}", $x);
    };
}

// 泛型：运行时单态化，类型安全
fn print_generic<T: std::fmt::Display>(x: T) {
    println!("{}", x);
}

fn main() {
    // 宏可以接受任意类型
    print_type!(42);
    // 输出：42
    print_type!("hello");
    // 输出：hello
    print_type!(3.14);
    // 输出：3.14
    
    // 泛型需要实现Display
    print_generic(42);
    // 输出：42
    print_generic("hello");
    // 输出：hello
}
```

**过度使用的危害**

```rust
// ✗ 过度使用：简单逻辑也用宏
macro_rules! add {
    ($a:expr, $b:expr) => { $a + $b };
}

// ✓ 更好：使用普通函数
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn main() {
    println!("Result: {}", add(2, 3));
    // 输出：Result: 5
}
```

### 12.2 宏设计原则

**简洁性原则**

宏应该简单易懂：

```rust
// ✗ 复杂：难以理解
macro_rules! complex {
    (@internal $($acc:tt)*) => { /* ... */ };
    (@helper $x:tt $($rest:tt)*) => { /* ... */ };
    ($($input:tt)*) => { /* ... */ };
}

// ✓ 简洁：清晰易懂
macro_rules! simple {
    ($x:expr) => { println!("{}", $x); };
}

fn main() {
    simple!("Hello, World!");
    // 输出：Hello, World!
}
```

**一致性原则**

保持命名和用法一致：

```rust
// ✓ 一致的命名风格
macro_rules! create_string {
    ($val:expr) => { $val.to_string() };
}

macro_rules! create_vec {
    ($($val:expr),*) => { vec![$($val),*] };
}

macro_rules! create_hashmap {
    ($($key:expr => $val:expr),*) => {
        {
            let mut map = std::collections::HashMap::new();
            $(map.insert($key, $val);)*
            map
        }
    };
}

fn main() {
    let s = create_string!("hello");
    println!("String: {}", s);
    // 输出：String: hello
    
    let v = create_vec!(1, 2, 3);
    println!("Vec: {:?}", v);
    // 输出：Vec: [1, 2, 3]
    
    let m = create_hashmap!("a" => 1, "b" => 2);
    println!("HashMap: {:?}", m);
    // 输出：HashMap: {"a": 1, "b": 2}
}
```

**错误处理**

提供有意义的错误信息：

```rust
macro_rules! assert_positive {
    ($x:expr) => {
        if $x <= 0 {
            panic!("Expected positive value, got: {}", $x);
        }
    };
}

fn main() {
    let value = 10;
    assert_positive!(value);
    println!("Value is positive: {}", value);
    // 输出：Value is positive: 10
    
    // let negative = -5;
    // assert_positive!(negative);  // 会panic并显示清晰的错误
}
```

**文档完整性**

为宏提供文档：

```rust
/// 创建一个包含指定元素的向量
///
/// # 示例
///
/// ```
/// let v = my_vec![1, 2, 3];
/// assert_eq!(v, vec![1, 2, 3]);
/// ```
macro_rules! my_vec {
    ($($x:expr),*) => {
        vec![$($x),*]
    };
}

fn main() {
    let v = my_vec![1, 2, 3];
    println!("{:?}", v);
    // 输出：[1, 2, 3]
}
```

### 12.4 宏的性能考虑

**编译时间**

宏会增加编译时间：

```rust
// 避免过度复杂的宏
macro_rules! heavy_macro {
    ($($x:tt)*) => {
        // 复杂的展开逻辑
        $($x)*
    };
}

// 优先使用简单的宏
macro_rules! light_macro {
    ($x:expr) => { $x };
}

fn main() {
    let result = light_macro!(42);
    println!("Result: {}", result);
    // 输出：Result: 42
}
```

**代码大小**

宏展开可能导致代码膨胀：

```rust
// 避免在循环中大量使用宏
macro_rules! inline_heavy {
    ($x:expr) => {
        {
            let a = $x;
            let b = a * 2;
            let c = b + 1;
            c
        }
    };
}

// 更好：使用函数
fn process(x: i32) -> i32 {
    let a = x;
    let b = a * 2;
    let c = b + 1;
    c
}

fn main() {
    // 这会生成重复的代码
    // for i in 0..1000 {
    //     inline_heavy!(i);
    // }
    
    // 更好：函数只有一份代码
    for i in 0..10 {
        let result = process(i);
        if i < 3 {
            println!("process({}) = {}", i, result);
        }
    }
    // 输出：
    // process(0) = 1
    // process(1) = 3
    // process(2) = 5
}
```

---

## 十三、宏开发工具链

### 13.1 cargo-expand

**安装和使用**

```bash
# 安装
cargo install cargo-expand

# 查看宏展开
cargo expand

# 展开特定模块
cargo expand module_name

# 展开并保存到文件
cargo expand > expanded.rs
```

**查看宏展开示例**

原始代码：

```rust
macro_rules! my_macro {
    ($x:expr) => {
        println!("Value: {}", $x);
    };
}

fn main() {
    my_macro!(42);
}
```

运行`cargo expand`后的结果：

```rust
fn main() {
    {
        ::std::io::_print(
            ::core::fmt::Arguments::new_v1(
                &["Value: ", "\n"],
                &[::core::fmt::ArgumentV1::new_display(&42)],
            ),
        );
    };
}
```

### 13.2 rust-analyzer

**宏展开支持**

rust-analyzer可以在IDE中展示宏展开：

1. 将光标放在宏调用上
2. 使用“Expand Macro Recursively”命令
3. 查看展开结果

**代码补全**

rust-analyzer为宏提供智能补全：

- 宏名称补全
- 参数提示
- 类型推导

---

## 十四、宏的常见陷阱

### 14.1 编译错误

**宏展开错误**

```rust
// 错误：缺少分隔符
macro_rules! bad_macro {
    ($($x:expr)*) => {  // 应该是 $($x:expr),*
        vec![$($x),*]
    };
}

// 正确：添加逗号分隔
macro_rules! good_macro {
    ($($x:expr),*) => {
        vec![$($x),*]
    };
}

fn main() {
    let v = good_macro!(1, 2, 3);
    println!("{:?}", v);
    // 输出：[1, 2, 3]
}
```

**类型不匹配**

```rust
macro_rules! type_safe {
    ($x:expr) => {
        $x + 1  // 只能用于数字
    };
}

fn main() {
    let result = type_safe!(5);
    println!("Result: {}", result);
    // 输出：Result: 6
    
    // let bad = type_safe!("hello");  // 编译错误！
}
```

**递归限制**

```rust
// 递归深度有限制（通常128层）
macro_rules! limited {
    (0) => { 0 };
    ($n:expr) => {
        1 + limited!($n - 1)
    };
}

fn main() {
    let result = limited!(10);
    println!("Result: {}", result);
    // 输出：Result: 10
    
    // let overflow = limited!(200);  // 会超过递归限制！
}
```

### 14.2 卫生性问题

**变量捕获**

```rust
// 问题：意外捕获外部变量
macro_rules! capture_test {
    () => {
        let x = 10;  // 这个不会泄露到外部
        println!("Inside: {}", x);
    };
}

fn main() {
    capture_test!();
    // 输出：Inside: 10
    
    // println!("{}", x);  // 错误！x不存在
}
```

**命名冲突**

```rust
// 使用$crate避免冲突
macro_rules! safe_macro {
    () => {
        $crate::helper_function()
    };
}

fn helper_function() -> i32 {
    42
}

fn main() {
    let result = safe_macro!();
    println!("Result: {}", result);
    // 输出：Result: 42
}
```

---

## 十五、过程宏高级技巧

### 15.1 AST遍历

**syn::visit模块**

syn提供了访问者模式来遍历AST：

```rust
use syn::{visit::Visit, DeriveInput, Field};

struct FieldCounter {
    count: usize,
}

impl<'ast> Visit<'ast> for FieldCounter {
    fn visit_field(&mut self, _field: &'ast Field) {
        self.count += 1;
    }
}

// 使用示例（在过程宏中）
// let mut counter = FieldCounter { count: 0 };
// counter.visit_derive_input(&input);
// println!("Field count: {}", counter.count);
```

**AST修改**

```rust
use syn::{visit_mut::VisitMut, Expr};

struct ExprModifier;

impl VisitMut for ExprModifier {
    fn visit_expr_mut(&mut self, expr: &mut Expr) {
        // 修改表达式
        syn::visit_mut::visit_expr_mut(self, expr);
    }
}
```

### 15.2 高级syn用法

**自定义解析器**

```rust
use syn::parse::{Parse, ParseStream};
use syn::{Ident, Token};

struct KeyValue {
    key: Ident,
    value: syn::Expr,
}

impl Parse for KeyValue {
    fn parse(input: ParseStream) -> syn::Result<Self> {
        let key: Ident = input.parse()?;
        input.parse::<Token![=]>()?;
        let value: syn::Expr = input.parse()?;
        Ok(KeyValue { key, value })
    }
}
```

### 15.3 高级quote用法

**quote_spanned**

保留位置信息以获得更好的错误报告：

```rust
use quote::{quote, quote_spanned};
use syn::spanned::Spanned;

// let span = field.span();
// let code = quote_spanned! {span=>
//     compile_error!("Error at field location");
// };
```

---

## 十六、领域特定语言（DSL）

### 16.1 DSL设计原则

**领域建模**

DSL应贴近业务领域：

```rust
macro_rules! api {
    (
        $(
            $method:ident $path:expr => $handler:expr
        ),* $(,)?
    ) => {
        vec![
            $((
                stringify!($method),
                $path,
                stringify!($handler)
            )),*
        ]
    };
}

fn main() {
    let routes = api!(
        GET "/users" => get_users,
        POST "/users" => create_user,
    );
    println!("Routes: {}", routes.len());
    // 输出：Routes: 2
}
```

### 16.2 内部DSL

**基于宏的DSL**

```rust
macro_rules! html {
    ($tag:ident { $content:expr }) => {
        format!("<{0}>{1}</{0}>", stringify!($tag), $content)
    };
}

fn main() {
    let page = html!(div { "Hello" });
    println!("{}", page);
    // 输出：<div>Hello</div>
}
```

---

## 十七、宏的编译原理

### 17.1 宏展开阶段

**编译器pipeline**

Rust编译过程中宏的处理：

```
源代码 → 词法分析 → 语法分析 → 宏展开 → 名称解析 → 类型检查 → 代码生成
                                    │
                                在这里处理
```

**展开顺序**

| 阶段 | 说明       | 示例            |
| ---- | ---------- | --------------- |
| 1    | 解析宏调用 | `vec![1, 2, 3]` |
| 2    | 展开宏     | 生成AST         |
| 3    | 递归展开   | 宏中调用宏      |
| 4    | 类型检查   | 验证生成的代码  |

### 17.2 宏的语法解析

**Token流**

宏工作在Token层面：

```
源代码：  my_macro!(x + y)
↓
Token流：  [Ident(my_macro), Bang, Group([Ident(x), Plus, Ident(y)])]
↓
宏展开：  生成新Token流
```

### 17.3 宏的卫生机制

**作用域标记**

宏卫生通过为每个标识符添加作用域信息来实现：

```rust
macro_rules! hygiene_demo {
    () => {
        let x = 42;  // 这个x具有宏内部作用域
        x
    };
}

fn main() {
    let x = 10;  // 这个x具有外部作用域
    let result = hygiene_demo!();
    println!("Outer x: {}", x);
    // 输出：Outer x: 10
    println!("Macro result: {}", result);
    // 输出：Macro result: 42
}
```

---

## 十八、宏的未来发展

### 18.1 声明宏2.0

**新特性**

Macro 2.0的主要改进：

| 特性   | 当前           | 未来     |
| ------ | -------------- | -------- |
| 语法   | `macro_rules!` | `macro`  |
| 作用域 | 特殊规则       | 普通规则 |
| 导入   | `#[macro_use]` | `use`    |
| 卫生性 | 有限           | 完全     |

### 18.2 过程宏增强

**稳定化进程**

过程宏正在逐步稳定化：

- ✅ 派生宏（已稳定）
- ✅ 属性宏（已稳定）
- ✅ 函数式宏（已稳定）
- 🔄 新API（开发中）

### 18.3 宏系统改进

**编译速度**

正在优化：

- 增量编译
- 并行展开
- 缓存机制

**错误消息**

改进错误报告：

- 更清晰的错误信息
- 更准确的位置指示
- 更好的修复建议

---

## 十九、宏开发实战项目

### 19.1 项目1：配置宏

**需求分析**

创建一个类型安全的配置宏：

```rust
macro_rules! config {
    (
        $(
            $key:ident: $type:ty = $default:expr
        ),* $(,)?
    ) => {
        struct Config {
            $($key: $type),*
        }
        
        impl Default for Config {
            fn default() -> Self {
                Self {
                    $($key: $default),*
                }
            }
        }
    };
}

config! {
    host: String = "localhost".to_string(),
    port: u16 = 8080,
    debug: bool = false,
}

fn main() {
    let cfg = Config::default();
    println!("Config: {}:{}", cfg.host, cfg.port);
    // 输出：Config: localhost:8080
}
```

### 19.2 项目2：ORM宏

**数据库映射**

简化的ORM宏示例：

```rust
macro_rules! define_model {
    ($name:ident { $($field:ident: $type:ty),* }) => {
        struct $name {
            $($field: $type),*
        }
        
        impl $name {
            fn table_name() -> &'static str {
                stringify!($name)
            }
            
            fn fields() -> Vec<&'static str> {
                vec![$(stringify!($field)),*]
            }
        }
    };
}

define_model!(User {
    id: i64,
    name: String,
    email: String
});

fn main() {
    println!("Table: {}", User::table_name());
    // 输出：Table: User
    println!("Fields: {:?}", User::fields());
    // 输出：Fields: ["id", "name", "email"]
}
```

### 19.3 项目3：序列化宏

**字段定制**

```rust
macro_rules! serializable {
    (
        struct $name:ident {
            $(
                $(#[$attr:meta])*
                $field:ident: $type:ty
            ),* $(,)?
        }
    ) => {
        struct $name {
            $($field: $type),*
        }
        
        impl $name {
            fn to_json(&self) -> String {
                format!("{{\"fields\": {}}}", $(concat!("\"" stringify!($field), "\"")),*)
            }
        }
    };
}

serializable! {
    struct Product {
        id: u32,
        name: String,
        price: f64,
    }
}

fn main() {
    let p = Product { id: 1, name: "Item".to_string(), price: 9.99 };
    println!("{}", p.to_json());
    // 输出：{"fields": "id""name""price"}
}
```

---

## 二十、宏学习资源

### 20.1 官方资源

**必读文档**

| 资源                           | 链接                                               | 难度 |
| ------------------------------ | -------------------------------------------------- | ---- |
| The Rust Book - Macros         | https://doc.rust-lang.org/book/ch19-06-macros.html | 初级 |
| The Little Book of Rust Macros | https://danielkeep.github.io/tlborm/               | 中级 |
| Rust Reference - Macros        | https://doc.rust-lang.org/reference/macros.html    | 高级 |
| proc-macro API Docs            | https://doc.rust-lang.org/proc_macro/              | 高级 |

### 20.2 第三方教程

**实践练习**

- 🎯 MacroKata - 互动宏练习
- 🎯 proc-macro-workshop - 过程宏工作坊
- 🎯 Rust by Example - Macros

### 20.3 开源项目学习

**推荐项目**

| 项目      | 类型       | 学习重点       |
| --------- | ---------- | -------------- |
| serde     | 序列化     | 派生宏最佳实践 |
| tokio     | 异步运行时 | 属性宏应用     |
| actix-web | Web框架    | 路由宏实现     |
| diesel    | ORM        | DSL设计        |
| thiserror | 错误处理   | 简洁宏设计     |

### 20.4 社区资源

**学习渠道**

- 👥 Rust用户论坛 - 问题讨论
- 👥 Discord/Zulip - 实时交流
- 👥 Reddit r/rust - 资讯分享
- 👥 Stack Overflow - 问题解答



## 附录A：宏语法速查表

### A.1 声明宏语法

**macro_rules!基本结构**

```rust
macro_rules! 名称 {
    (模式) => {展开};
    (模式2) => {展开2};
}
```

**片段指示符**

| 指示符    | 匹配内容 | 使用示例       |
| --------- | -------- | -------------- |
| `expr`    | 表达式   | `$x:expr`      |
| `ident`   | 标识符   | `$name:ident`  |
| `ty`      | 类型     | `$t:ty`        |
| `pat`     | 模式     | `$p:pat`       |
| `stmt`    | 语句     | `$s:stmt`      |
| `block`   | 代码块   | `$b:block`     |
| `item`    | 项       | `$i:item`      |
| `literal` | 字面值   | `$lit:literal` |
| `tt`      | Token树  | `$t:tt`        |
| `meta`    | 元信息   | `$m:meta`      |

**重复语法**

| 模式      | 次数  | 示例           |
| --------- | ----- | -------------- |
| `$(...)*` | 0或多 | `$($x:expr),*` |
| `$(...)+` | 1或多 | `$($x:expr)+`  |
| `$(...)?` | 0或1  | `$($x:expr)?`  |

### A.3 常用宏示例

**简单宏示例**

```rust
// 1. 无参数宏
macro_rules! hello {
    () => { println!("Hello!"); };
}

// 2. 单参数宏
macro_rules! double {
    ($x:expr) => { $x * 2 };
}

// 3. 多参数宏
macro_rules! add {
    ($a:expr, $b:expr) => { $a + $b };
}

// 4. 可变参数宏
macro_rules! sum {
    ($($x:expr),*) => {
        { let mut s = 0; $(s += $x;)* s }
    };
}

fn main() {
    hello!();
    // 输出：Hello!
    
    println!("double(5) = {}", double!(5));
    // 输出：double(5) = 10
    
    println!("add(3, 7) = {}", add!(3, 7));
    // 输出：add(3, 7) = 10
    
    println!("sum(1,2,3,4) = {}", sum!(1, 2, 3, 4));
    // 输出：sum(1,2,3,4) = 10
}
```

## 附录B：宏设计模式

### B.1 声明宏模式

**TT Muncher模式**

逐个消费token的模式：

```rust
macro_rules! count_tokens {
    () => { 0 };
    ($head:tt $($tail:tt)*) => {
        1 + count_tokens!($($tail)*)
    };
}

fn main() {
    let count = count_tokens!(a b c d e);
    println!("Token count: {}", count);
    // 输出：Token count: 5
}
```

**Push-down Accumulation**

累积结果的模式：

```rust
macro_rules! reverse {
    // 终止条件
    (@acc ($($acc:tt)*)) => {
        ($($acc)*)
    };
    // 递归
    (@acc ($($acc:tt)*) $head:tt $($tail:tt)*) => {
        reverse!(@acc ($head $($acc)*) $($tail)*)
    };
    // 入口
    ($($input:tt)*) => {
        reverse!(@acc () $($input)*)
    };
}

fn main() {
    let result = reverse!(1 2 3 4 5);
    println!("Reversed: {:?}", result);
    // 输出：Reversed: (5, 4, 3, 2, 1)
}
```

**Internal Rules**

使用`@`标记内部规则：

```rust
macro_rules! complex_macro {
    // 公开接口
    ($($x:expr),*) => {
        complex_macro!(@internal [] $($x),*)
    };
    
    // 内部规则：终止
    (@internal [$($result:expr),*]) => {
        vec![$($result),*]
    };
    
    // 内部规则：处理
    (@internal [$($result:expr),*] $head:expr $(, $tail:expr)*) => {
        complex_macro!(@internal [$($result,)* $head * 2] $(, $tail)*)
    };
}

fn main() {
    let doubled = complex_macro!(1, 2, 3, 4);
    println!("Doubled: {:?}", doubled);
    // 输出：Doubled: [2, 4, 6, 8]
}
```

**宏设计模式对比表**

| 模式                   | 用途        | 复杂度 | 性能 | 适用场景   |
| ---------------------- | ----------- | ------ | ---- | ---------- |
| TT Muncher             | 逐token处理 | 中     | 中   | 计数、转换 |
| Push-down Accumulation | 累积结果    | 高     | 中   | 反转、收集 |
| Internal Rules         | 辅助递归    | 中     | 高   | 复杂逻辑   |
| Callback               | 回调处理    | 高     | 高   | 延迟展开   |

## 附录C：宏调试检查清单

### C.1 编译前检查

**语法正确性检查清单**

| 检查项     | 说明                   | 示例                         |
| ---------- | ---------------------- | ---------------------------- |
| 括号匹配   | 确保所有括号闭合       | `($x:expr)`                  |
| 分隔符     | 重复模式使用正确分隔符 | `$($x:expr),*`               |
| 片段指示符 | 使用正确的指示符       | `expr`, `ident`, `ty`        |
| 分支完整   | 所有分支都有展开       | `() => {...}; ($x) => {...}` |

### C.2 运行时检查

**宏展开结果检查**

| 检查项   | 工具         | 命令           |
| -------- | ------------ | -------------- |
| 展开代码 | cargo-expand | `cargo expand` |
| 语法检查 | rustc        | `cargo check`  |
| 类型检查 | rustc        | `cargo build`  |

### C.3 测试检查

**宏测试策略**

```rust
#[cfg(test)]
mod tests {
    use super::*;
    
    #[test]
    fn test_my_macro() {
        // 测试宏的基本功能
        let result = my_macro!(42);
        assert_eq!(result, 42);
    }
    
    #[test]
    fn test_edge_cases() {
        // 测试边界情况
        let zero = my_macro!(0);
        assert_eq!(zero, 0);
    }
}

macro_rules! my_macro {
    ($x:expr) => { $x };
}

fn main() {
    println!("Macro works: {}", my_macro!(42));
    // 输出：Macro works: 42
}
```

---

## 附录D：宏性能优化指南

### D.1 编译时优化

**减少宏展开次数**

| 优化策略   | 效果     | 适用场景   |
| ---------- | -------- | ---------- |
| 合并相似宏 | 减少重复 | 多个相似宏 |
| 使用函数   | 避免展开 | 简单逻辑   |
| 懒求值     | 延迟计算 | 条件使用   |

**避免递归过深**

```rust
// ✗ 过深递归
macro_rules! deep_recursion {
    (0, $acc:expr) => { $acc };
    ($n:expr, $acc:expr) => {
        deep_recursion!($n - 1, $acc + $n)
    };
}

// ✓ 使用循环或函数
fn iterative_sum(n: i32) -> i32 {
    (0..=n).sum()
}

fn main() {
    println!("Sum: {}", iterative_sum(100));
    // 输出：Sum: 5050
}
```

### D.2 运行时优化

**避免代码膨胀**

| 问题     | 解决方案   | 示例         |
| -------- | ---------- | ------------ |
| 大量内联 | 提取为函数 | 循环内使用宏 |
| 重复生成 | 共享代码   | 公共逻辑     |
| 过多泛型 | 限制类型   | 特定类型实现 |

### D.3 开发体验优化

**错误消息优化**

```rust
macro_rules! friendly_error {
    ($x:expr) => {
        if $x < 0 {
            compile_error!("Value must be non-negative!");
        }
    };
}

// 使用时会显示清晰的错误信息
fn main() {
    friendly_error!(10);
    println!("Value is valid");
    // 输出：Value is valid
}
```

---

## 附录E：宏相关术语表

#### **核心术语**

| 术语    | 英文                 | 解释                         |
| ------- | -------------------- | ---------------------------- |
| 宏      | Macro                | 编译时代码生成工具           |
| 声明宏  | Declarative Macro    | 使用macro_rules!定义的宏     |
| 过程宏  | Procedural Macro     | 使用Rust代码操作Token流的宏  |
| 宏展开  | Macro Expansion      | 将宏调用转换为实际代码的过程 |
| 元编程  | Metaprogramming      | 编写能生成代码的代码         |
| Token流 | TokenStream          | 宏处理的输入输出单位         |
| AST     | Abstract Syntax Tree | 抽象语法树                   |
| 宏卫生  | Macro Hygiene        | 防止宏中的标识符与外部冲突   |

#### **技术术语**

| 术语       | 英文                     | 解释                        |
| ---------- | ------------------------ | --------------------------- |
| 片段指示符 | Fragment Specifier       | 匹配特定语法元素的标识符    |
| 匹配器     | Matcher                  | 宏规则的模式部分            |
| 转录器     | Transcriber              | 宏规则的生成部分            |
| 重复       | Repetition               | 使用$(...)*语法匹配重复模式 |
| 递归       | Recursion                | 宏调用自身                  |
| TT Muncher | Token Tree Muncher       | 逐个处理token的递归模式     |
| 内部规则   | Internal Rules           | 使用@标记的私有宏规则       |
| DSL        | Domain-Specific Language | 领域特定语言                |

#### **过程宏术语**

| 术语        | 英文                | 解释                      |
| ----------- | ------------------- | ------------------------- |
| 派生宏      | Derive Macro        | 用于#[derive]的宏         |
| 属性宏      | Attribute Macro     | 修饰项的宏                |
| 函数式宏    | Function-like Macro | 看起来像函数调用的过程宏  |
| DeriveInput | DeriveInput         | syn库中表示输入结构的类型 |
| Span        | Span                | Token的位置信息           |
| 编译错误    | Compile Error       | 在编译时生成的错误信息    |

#### **工具术语**

| 术语         | 英文         | 解释                 |
| ------------ | ------------ | -------------------- |
| cargo-expand | cargo-expand | 查看宏展开结果的工具 |
| syn          | syn          | 解析Rust代码的库     |
| quote        | quote        | 生成Rust代码的库     |
| proc-macro   | proc-macro   | 过程宏的crate类型    |



---

## 总结

恭喜您完成Rust宏系统的学习！本教程涵盖了：

✅ **宏基础概念**：宏的定义、分类、调用语法  
✅ **声明宏**：macro_rules!、模式匹配、重复、递归、卫生性  
✅ **过程宏**：TokenStream、项目设置、基本概念  
✅ **标准库宏**：println!、vec!、assert!等常用宏  
✅ **实用技巧**：TT Muncher、作用域隔离、$crate  

**下一步**：

1. **实践**：编写自己的声明宏
2. **进阶**：学习syn和quote库
3. **项目**：尝试创建过程宏
4. **深入**：研究serde、tokio等源码

**学习资源**：

- The Little Book of Rust Macros：https://veykril.github.io/tlborm/
- Rust官方文档：https://doc.rust-lang.org/book/ch19-06-macros.html
- proc-macro-workshop：https://github.com/dtolnay/proc-macro-workshop

记住：**宏是Rust的"超能力"，掌握它需要时间和练习**。从简单的声明宏开始，逐步过渡到过程宏，您将掌握Rust最强大的特性之一！

🎯 **记住**：好的宏应该让代码更清晰，而不是更复杂。始终问自己："这个宏真的有必要吗？"

**Happy Macro Hacking! 🦀**

