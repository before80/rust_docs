+++
title = "keywords"
linkTitle = "keywords"
date = 2026-01-21T15:56:11+08:00
type = "docs"
description = ""
isCJKLanguage = true
draft = false
[menu.main]
	weight = 20
+++

# Rust 关键字和特定标识符

## 一、关键字概述

### 1.1 什么是关键字

#### 1.1.1 关键字的定义

关键字（Keywords）是编程语言保留的特殊标识符，它们具有预定义的语法含义，不能被用作变量名、函数名或其他标识符。Rust 的关键字是构成语言语法的基础元素，每个关键字都有特定的用途和规则。

```rust
fn main() {
    // 正确：使用普通标识符
    let my_variable = 10;
    let user_name = "Alice";
    
    println!("变量值: {}", my_variable);  // 变量值: 10
    println!("用户名: {}", user_name);    // 用户名: Alice
    
    // 错误：不能使用关键字作为标识符
    // let fn = 5;        // 编译错误：expected identifier, found keyword `fn`
    // let let = 10;      // 编译错误：expected identifier, found keyword `let`
    // let struct = "hi"; // 编译错误：expected identifier, found keyword `struct`
}
```

#### 1.1.2 关键字与标识符的区别

关键字是语言的保留字，而标识符是程序员自定义的名称。理解它们的区别对于避免命名冲突非常重要。

| 特性     | 关键字                | 标识符                          |
| -------- | --------------------- | ------------------------------- |
| 定义     | 语言预定义的保留字    | 程序员自定义的名称              |
| 可否修改 | 不可修改含义          | 可自由定义                      |
| 数量     | 固定有限              | 无限                            |
| 作用     | 定义语法结构          | 命名变量、函数等                |
| 示例     | `let`, `fn`, `struct` | `my_var`, `calculate`, `Person` |

```rust
fn main() {
    // 标识符：可以自由命名
    let my_number = 42;
    let another_number = 100;
    let _unused = 0;  // 以下划线开头表示未使用
    
    println!("我的数字: {}", my_number);  // 我的数字: 42
    
    // 关键字：有固定含义
    // let 是关键字，用于变量绑定
    // fn 是关键字，用于定义函数
    
    // 合法的标识符规则：
    // 1. 以字母或下划线开头
    // 2. 可以包含字母、数字、下划线
    // 3. 区分大小写
    let valid_name = 1;
    let ValidName = 2;     // 不同于 valid_name
    let _private = 3;
    let x1 = 4;
    
    println!("区分大小写: {} vs {}", valid_name, ValidName);
    // 区分大小写: 1 vs 2
}
```

#### 1.1.3 Rust关键字的特点

Rust 的关键字系统具有以下特点：

1. **版本演进**：不同 Rust 版本可能引入新关键字
2. **类型分类**：包括严格关键字、保留关键字和弱关键字
3. **原始标识符**：可通过 `r#` 前缀使用关键字作为标识符
4. **明确语义**：每个关键字都有清晰的用途

```rust
fn main() {
    // 特点1：Rust 关键字数量适中
    // 比 C++ 少，但比 Go 多
    
    // 特点2：关键字可读性强
    let is_active = true;   // let 表示"让"，直观
    
    if is_active {          // if 条件判断
        println!("活跃状态");  // 活跃状态
    }
    
    // 特点3：一致性
    // mut 总是表示可变
    let mut count = 0;
    count += 1;
    
    // const 总是表示常量
    const MAX_SIZE: usize = 100;
    
    println!("计数: {}, 最大: {}", count, MAX_SIZE);
    // 计数: 1, 最大: 100
}
```

### 1.2 关键字的分类

#### 1.2.1 严格关键字（Strict Keywords）

严格关键字在任何上下文中都不能用作标识符，它们是 Rust 语法的核心组成部分。

```rust
fn main() {
    // Rust 2021 版的严格关键字列表：
    // as, async, await, break, const, continue, crate, dyn, else, enum,
    // extern, false, fn, for, if, impl, in, let, loop, match, mod, move,
    // mut, pub, ref, return, self, Self, static, struct, super, trait,
    // true, type, union, unsafe, use, where, while
    
    // 示例：这些都是严格关键字，不能作为标识符
    let number = 42;        // let 是关键字
    
    fn calculate() {        // fn 是关键字
        let mut sum = 0;    // mut 是关键字
        
        for i in 1..10 {    // for 和 in 是关键字
            sum += i;
        }
        
        if sum > 0 {        // if 是关键字
            println!("和: {}", sum);  // 和: 45
        }
    }
    
    calculate();
    
    // 错误示例（取消注释会报错）：
    // let let = 5;        // 错误：let 是关键字
    // let fn = "test";    // 错误：fn 是关键字
    // let struct = 10;    // 错误：struct 是关键字
}
```

#### 1.2.2 保留关键字（Reserved Keywords）

保留关键字目前没有功能，但为未来版本保留，不能用作标识符。

| 保留关键字 | 可能的未来用途       | 当前状态 |
| ---------- | -------------------- | -------- |
| `abstract` | 抽象类型/方法        | 保留     |
| `become`   | 尾调用优化           | 保留     |
| `box`      | 堆分配（曾短暂使用） | 保留     |
| `do`       | 循环或闭包语法       | 保留     |
| `final`    | 不可继承             | 保留     |
| `macro`    | 宏定义新语法         | 保留     |
| `override` | 覆盖方法             | 保留     |
| `priv`     | 私有可见性           | 保留     |
| `try`      | 异常处理（有try!宏） | 保留     |
| `typeof`   | 类型查询             | 保留     |
| `unsized`  | 动态大小类型         | 保留     |
| `virtual`  | 虚方法               | 保留     |
| `yield`    | 生成器               | 保留     |

```rust
fn main() {
    // 保留关键字示例（这些都会报错）
    
    // let abstract = 5;     // 错误：abstract 是保留关键字
    // let final = "test";   // 错误：final 是保留关键字
    // let yield = 100;      // 错误：yield 是保留关键字
    
    // 如果真的需要使用这些名字，可以使用原始标识符
    let r#yield = 42;        // 使用 r# 前缀
    println!("yield值: {}", r#yield);  // yield值: 42
    
    // 实际项目中应避免使用保留关键字
    // 推荐使用语义清晰的替代名称
    let result_yield = 42;   // 更好的命名
    let yield_value = 42;    // 或这样
    
    println!("结果: {}", result_yield);  // 结果: 42
}
```

#### 1.2.3 弱关键字（Weak Keywords）

弱关键字只在特定上下文中具有关键字含义，在其他上下文中可以用作标识符。

```rust
// union 是弱关键字，仅在定义类型时是关键字
union MyUnion {
    i: i32,
    f: f32,
}

fn main() {
    // 在非类型定义上下文中，union 可以作为标识符
    let union = 10;  // 这是合法的！
    println!("union 变量: {}", union);  // union 变量: 10
    
    // dyn 是弱关键字，仅在 trait 对象时是关键字
    trait Drawable {
        fn draw(&self);
    }
    
    struct Circle;
    impl Drawable for Circle {
        fn draw(&self) {
            println!("画圆形");
        }
    }
    
    // 在 trait 对象中，dyn 是关键字
    let shape: Box<dyn Drawable> = Box::new(Circle);
    shape.draw();  // 画圆形
    
    // 但在其他地方，dyn 可以作为标识符（不推荐）
    let dyn_var = "dynamic";
    println!("dyn变量: {}", dyn_var);  // dyn变量: dynamic
}
```

### 1.3 原始标识符（Raw Identifiers）

#### 1.3.1 r# 前缀的作用

原始标识符允许你使用关键字作为标识符，通过在关键字前加 `r#` 前缀实现。

```rust
fn main() {
    // 使用原始标识符可以将关键字用作标识符
    let r#fn = "function";
    let r#let = "let keyword";
    let r#match = "match keyword";
    
    println!("fn: {}", r#fn);        // fn: function
    println!("let: {}", r#let);      // let: let keyword
    println!("match: {}", r#match);  // match: match keyword
    
    // 调用使用原始标识符的函数
    r#impl();
    
    // 也可以用于结构体字段
    struct Keywords {
        r#type: String,
        r#struct: i32,
    }
    
    let kw = Keywords {
        r#type: String::from("类型"),
        r#struct: 42,
    };
    
    println!("type字段: {}, struct字段: {}", kw.r#type, kw.r#struct);
    // type字段: 类型, struct字段: 42
}

// 函数名也可以使用原始标识符
fn r#impl() {
    println!("这是一个名为impl的函数");  // 这是一个名为impl的函数
}
```

#### 1.3.2 使用场景

原始标识符主要用于以下场景：

1. **跨版本兼容**：旧代码使用的标识符在新版本成为关键字
2. **FFI互操作**：与其他语言交互时需要使用关键字名称
3. **特定领域需求**：某些领域术语恰好是 Rust 关键字

```rust
fn main() {
    // 场景1：与 C 库互操作
    // 假设 C 库有一个名为 "match" 的函数
    // extern "C" {
    //     fn r#match(pattern: *const u8) -> i32;
    // }
    
    // 场景2：版本迁移
    // Rust 2015 中 "async" 不是关键字
    // Rust 2018 中 "async" 成为关键字
    // 使用 r#async 可以保持兼容
    let r#async = "异步";
    println!("async: {}", r#async);  // async: 异步
    
    // 场景3：特定领域
    // 在某些领域，"type" 是常用术语
    #[derive(Debug)]
    struct Message {
        r#type: String,
        content: String,
    }
    
    let msg = Message {
        r#type: String::from("info"),
        content: String::from("Hello"),
    };
    
    println!("消息: {:?}", msg);
    // 消息: Message { type: "info", content: "Hello" }
}
```

#### 1.3.3 与其他语言互操作时的应用

在 FFI（外部函数接口）场景中，原始标识符特别有用。

```rust
// 模拟与 C 库的互操作
#[repr(C)]
struct CStruct {
    r#type: i32,    // C 结构体可能有名为 "type" 的字段
    r#const: f32,   // 或 "const" 字段
}

fn main() {
    let c_data = CStruct {
        r#type: 1,
        r#const: 3.14,
    };
    
    println!("C结构体 - type: {}, const: {}", c_data.r#type, c_data.r#const);
    // C结构体 - type: 1, const: 3.14
    
    // 与 Python 等语言互操作时的例子
    // Python 有 "async", "await" 等关键字
    // 当在 Rust 中调用 Python API 时可能需要：
    call_python_r#async();
}

fn call_python_r#async() {
    println!("调用 Python 的 async 方法");
    // 调用 Python 的 async 方法
}
```

**最佳实践**：

- ⚠️ 尽量避免使用原始标识符
- ✅ 优先选择语义清晰的替代名称
- ✅ 仅在必要时（如 FFI）使用 `r#`

---

## 二、变量与数据相关关键字

### 2.1 let - 变量绑定

#### 2.1.1 基本变量声明

`let` 是 Rust 中最常用的关键字之一，用于创建变量绑定（variable binding）。

```rust
fn main() {
    // 基本的 let 语法
    let x = 5;
    let y = 10;
    let name = "Rust";
    
    println!("x = {}, y = {}, name = {}", x, y, name);
    // x = 5, y = 10, name = Rust
    
    // 类型推断
    let inferred = 42;        // 推断为 i32
    let explicit: i32 = 42;   // 显式类型注解
    
    println!("推断类型: {}, 显式类型: {}", inferred, explicit);
    // 推断类型: 42, 显式类型: 42
    
    // 多个变量同时绑定（解构）
    let (a, b, c) = (1, 2, 3);
    println!("a={}, b={}, c={}", a, b, c);  // a=1, b=2, c=3
    
    // 默认不可变
    let immutable = 100;
    // immutable = 200;  // 错误：不能修改不可变变量
    
    println!("不可变值: {}", immutable);  // 不可变值: 100
}
```

#### 2.1.2 模式匹配中的let

`let` 可以与模式匹配结合使用，进行解构赋值。

```rust
fn main() {
    // 元组解构
    let tuple = (1, "hello", 3.14);
    let (x, y, z) = tuple;
    println!("解构元组: x={}, y={}, z={}", x, y, z);
    // 解构元组: x=1, y=hello, z=3.14
    
    // 数组解构
    let array = [1, 2, 3, 4, 5];
    let [first, second, ..] = array;
    println!("数组前两个: {}, {}", first, second);
    // 数组前两个: 1, 2
    
    // 结构体解构
    struct Point {
        x: i32,
        y: i32,
    }
    
    let point = Point { x: 10, y: 20 };
    let Point { x, y } = point;
    println!("点坐标: ({}, {})", x, y);  // 点坐标: (10, 20)
    
    // 部分解构
    let Point { x: px, .. } = point;  // 只取 x
    println!("只取x: {}", px);  // 只取x: 10
    
    // 使用下划线忽略值
    let (a, _, c) = (1, 2, 3);
    println!("忽略第二个: a={}, c={}", a, c);
    // 忽略第二个: a=1, c=3
}
```

#### 2.1.3 let与不可变性

Rust 中 `let` 绑定的变量默认是不可变的，这是 Rust 安全性的重要特性。

```rust
fn main() {
    // 不可变绑定
    let x = 5;
    println!("初始值: {}", x);  // 初始值: 5
    
    // x = 10;  // 错误：cannot assign twice to immutable variable
    
    // 可以重新绑定（shadowing）
    let x = 10;  // 这是新的绑定，不是修改
    println!("重新绑定: {}", x);  // 重新绑定: 10
    
    // 不可变性的好处
    let config_value = 100;
    
    // 传递给多个函数，无需担心被修改
    function_a(config_value);
    function_b(config_value);
    
    // config_value 保证不变
    println!("配置值仍然是: {}", config_value);
    // 配置值仍然是: 100
}

fn function_a(value: i32) {
    println!("函数A看到的值: {}", value);  // 函数A看到的值: 100
    // value = 200;  // 错误：不能修改
}

fn function_b(value: i32) {
    println!("函数B看到的值: {}", value);  // 函数B看到的值: 100
}
```

#### 2.1.4 let else 语法（Rust 1.65+）

`let else` 是 Rust 1.65 引入的新特性，用于refutable模式匹配。

```rust
fn main() {
    // let else 语法
    let Some(x) = Some(42) else {
        panic!("值不存在");
    };
    println!("x = {}", x);  // x = 42
    
    // 处理 Option
    fn get_first_number(nums: &[i32]) -> i32 {
        let Some(&first) = nums.first() else {
            return 0;  // 数组为空时返回 0
        };
        first
    }
    
    let numbers = vec![1, 2, 3];
    let empty: Vec<i32> = vec![];
    
    println!("第一个数: {}", get_first_number(&numbers));  // 第一个数: 1
    println!("空数组: {}", get_first_number(&empty));      // 空数组: 0
    
    // 处理 Result
    fn parse_number(s: &str) -> i32 {
        let Ok(num) = s.parse::<i32>() else {
            println!("解析失败，返回默认值");  // 可能会打印
            return -1;
        };
        num
    }
    
    println!("解析 '42': {}", parse_number("42"));    // 解析 '42': 42
    println!("解析 'abc': {}", parse_number("abc"));  // 解析失败，返回默认值
                                                       // 解析 'abc': -1
}
```

### 2.2 mut - 可变性

#### 2.2.1 可变变量声明

`mut` 关键字用于声明可变变量，允许在绑定后修改其值。

```rust
fn main() {
    // 不可变 vs 可变
    let immutable = 10;
    let mut mutable = 20;
    
    println!("初始值 - 不可变: {}, 可变: {}", immutable, mutable);
    // 初始值 - 不可变: 10, 可变: 20
    
    // immutable = 15;  // 错误：不能修改不可变变量
    mutable = 25;       // 正确：可以修改可变变量
    
    println!("修改后 - 可变: {}", mutable);  // 修改后 - 可变: 25
    
    // 可变性的典型用例：累加器
    let mut sum = 0;
    for i in 1..=5 {
        sum += i;
    }
    println!("累加结果: {}", sum);  // 累加结果: 15
    
    // 可变字符串
    let mut text = String::from("Hello");
    text.push_str(", World!");
    println!("字符串: {}", text);  // 字符串: Hello, World!
}
```

#### 2.2.2 可变引用

`mut` 还用于声明可变引用，允许通过引用修改数据。

```rust
fn main() {
    let mut value = 10;
    
    // 不可变引用
    let ref1 = &value;
    let ref2 = &value;  // 可以有多个不可变引用
    println!("不可变引用: {}, {}", ref1, ref2);
    // 不可变引用: 10, 10
    
    // 可变引用
    let mut_ref = &mut value;
    *mut_ref += 5;  // 通过可变引用修改值
    println!("修改后: {}", value);  // 修改后: 15
    
    // 引用规则演示
    let mut x = 100;
    
    {
        let r = &mut x;
        *r += 10;
        println!("作用域内修改: {}", r);  // 作用域内修改: 110
    }  // r 在这里离开作用域
    
    // 现在可以再次借用
    let r2 = &mut x;
    *r2 += 20;
    println!("作用域外修改: {}", x);  // 作用域外修改: 130
    
    // 函数参数中的可变引用
    fn increment(n: &mut i32) {
        *n += 1;
    }
    
    let mut num = 0;
    increment(&mut num);
    increment(&mut num);
    println!("递增两次: {}", num);  // 递增两次: 2
}
```

#### 2.2.3 mut在模式匹配中的使用

`mut` 可以在模式匹配中创建可变绑定。

```rust
fn main() {
    // 元组中的可变绑定
    let (mut a, b) = (1, 2);
    a += 10;
    // b += 10;  // 错误：b 不是可变的
    println!("a={}, b={}", a, b);  // a=11, b=2
    
    // 结构体中的可变绑定
    struct Point {
        x: i32,
        y: i32,
    }
    
    let point = Point { x: 0, y: 0 };
    let Point { mut x, y } = point;
    
    x += 5;
    // y += 5;  // 错误：y 不是可变的
    println!("修改后: x={}, y={}", x, y);  // 修改后: x=5, y=0
    
    // match 中的可变绑定
    let value = Some(42);
    
    match value {
        Some(mut n) => {
            n += 10;
            println!("修改后的值: {}", n);  // 修改后的值: 52
        }
        None => {}
    }
    
    // 原值不受影响
    println!("原值: {:?}", value);  // 原值: Some(42)
}
```

#### 2.2.4 内部可变性的区别

`mut` 关键字提供的是外部可变性，与内部可变性（如 `Cell`、`RefCell`）不同。

| 特性     | mut 外部可变性 | RefCell 内部可变性 |
| -------- | -------------- | ------------------ |
| 检查时机 | 编译时         | 运行时             |
| 性能     | 零开销         | 有运行时检查开销   |
| 安全性   | 编译器保证     | 运行时panic        |
| 多线程   | 需要 &mut      | 不是线程安全的     |
| 使用场景 | 一般情况       | 需要内部可变性时   |

```rust
use std::cell::RefCell;

fn main() {
    // 外部可变性（mut）
    let mut x = 10;
    x = 20;  // 直接修改
    println!("外部可变: {}", x);  // 外部可变: 20
    
    // 内部可变性（RefCell）
    let y = RefCell::new(10);
    *y.borrow_mut() = 20;  // 通过 RefCell 修改
    println!("内部可变: {}", y.borrow());  // 内部可变: 20
    
    // 外部可变性的限制
    let mut v = vec![1, 2, 3];
    let r = &v;  // 不可变借用
    // v.push(4);  // 错误：已有不可变借用
    println!("向量: {:?}", r);  // 向量: [1, 2, 3]
    
    // 内部可变性可以在不可变引用下修改
    let cell_vec = RefCell::new(vec![1, 2, 3]);
    let r2 = &cell_vec;  // 不可变引用
    r2.borrow_mut().push(4);  // 但可以修改内部
    println!("RefCell向量: {:?}", cell_vec.borrow());
    // RefCell向量: [1, 2, 3, 4]
}
```

### 2.3 const - 常量

#### 2.3.1 常量声明语法

`const` 用于声明编译时常量，必须指定类型且在编译时可计算。

```rust
// 全局常量
const MAX_POINTS: u32 = 100_000;
const PI: f64 = 3.14159265359;
const APP_NAME: &str = "MyApp";

fn main() {
    // 使用常量
    println!("最大点数: {}", MAX_POINTS);  // 最大点数: 100000
    println!("圆周率: {}", PI);  // 圆周率: 3.14159265359
    println!("应用名称: {}", APP_NAME);  // 应用名称: MyApp
    
    // 常量可以在任何作用域声明
    const LOCAL_CONST: i32 = 42;
    println!("局部常量: {}", LOCAL_CONST);  // 局部常量: 42
    
    // 常量必须有类型注解
    // const NO_TYPE = 10;  // 错误：缺少类型注解
    const WITH_TYPE: i32 = 10;  // 正确
    
    // 常量值必须是编译时可计算的
    const COMPUTED: i32 = 10 * 20 + 5;
    println!("计算常量: {}", COMPUTED);  // 计算常量: 205
    
    // 以下会报错：
    // const RUNTIME: i32 = get_value();  // 错误：不是常量表达式
}

// fn get_value() -> i32 { 42 }
```

#### 2.3.2 常量的命名规范

Rust 常量遵循特定的命名约定。

```rust
// 推荐的命名方式：全部大写，单词间用下划线分隔
const MAX_SIZE: usize = 1024;
const DEFAULT_TIMEOUT_SECONDS: u64 = 30;
const IS_DEBUG_MODE: bool = false;

// 不推荐的命名方式（但语法上合法）
// const maxSize: usize = 1024;        // 驼峰命名不符合约定
// const default_timeout: u64 = 30;    // 小写不符合约定

fn main() {
    println!("最大尺寸: {}", MAX_SIZE);  // 最大尺寸: 1024
    println!("超时时间: {}秒", DEFAULT_TIMEOUT_SECONDS);
    // 超时时间: 30秒
    println!("调试模式: {}", IS_DEBUG_MODE);  // 调试模式: false
    
    // 常量可以根据其他常量定义
    const BUFFER_SIZE: usize = MAX_SIZE * 2;
    println!("缓冲区大小: {}", BUFFER_SIZE);  // 缓冲区大小: 2048
}
```

#### 2.3.3 常量表达式求值

常量必须在编译时可以求值，只能使用常量表达式。

```rust
// 合法的常量表达式
const A: i32 = 5;
const B: i32 = A * 2;                    // 基于其他常量
const C: i32 = (10 + 20) * 2;            // 算术运算
const D: bool = true && false;           // 逻辑运算
const E: usize = std::mem::size_of::<i32>();  // const fn
const F: &str = "hello";                 // 字符串字面量

// 不合法的常量表达式（会编译错误）
// const mut G: i32 = 10;               // 常量不能是mut
// const H: Vec<i32> = Vec::new();      // Vec::new() 不是 const fn
// const I: String = String::from("hi");  // String::from 不是 const fn

fn main() {
    println!("常量A: {}", A);  // 常量A: 5
    println!("常量B: {}", B);  // 常量B: 10
    println!("常量C: {}", C);  // 常量C: 60
    println!("常量D: {}", D);  // 常量D: false
    println!("常量E: {}", E);  // 常量E: 4
    println!("常量F: {}", F);  // 常量F: hello
    
    // 常量在编译时内联，没有内存地址
    // 每次使用都是一个新的副本
}
```

#### 2.3.4 const fn 常量函数

`const fn` 允许在编译时调用函数来计算常量。

```rust
// const fn 定义
const fn square(n: i32) -> i32 {
    n * n
}

const fn is_even(n: i32) -> bool {
    n % 2 == 0
}

// 在常量中使用 const fn
const SQUARE_OF_5: i32 = square(5);
const IS_10_EVEN: bool = is_even(10);

fn main() {
    println!("5的平方: {}", SQUARE_OF_5);  // 5的平方: 25
    println!("10是偶数: {}", IS_10_EVEN);  // 10是偶数: true
    
    // const fn 也可以在运行时调用
    let runtime_square = square(7);
    println!("运行时计算7的平方: {}", runtime_square);
    // 运行时计算7的平方: 49
    
    // const fn 的限制
    const fn limited_fn(x: i32) -> i32 {
        // 只能包含确定性操作
        // 不能: 分配堆内存、浮点运算（部分）、调用非const fn
        x + 1
    }
    
    const RESULT: i32 = limited_fn(10);
    println!("const fn结果: {}", RESULT);  // const fn结果: 11
}
```

#### 2.3.5 const泛型

const 泛型允许在泛型参数中使用常量值。

```rust
// 使用 const 泛型定义固定大小的数组
struct Buffer<const SIZE: usize> {
    data: [u8; SIZE],
}

impl<const SIZE: usize> Buffer<SIZE> {
    fn new() -> Self {
        Buffer {
            data: [0; SIZE],
        }
    }
    
    fn len(&self) -> usize {
        SIZE
    }
}

fn main() {
    // 创建不同大小的缓冲区
    let buffer_10 = Buffer::<10>::new();
    let buffer_100 = Buffer::<100>::new();
    
    println!("缓冲区10大小: {}", buffer_10.len());   // 缓冲区10大小: 10
    println!("缓冲区100大小: {}", buffer_100.len()); // 缓冲区100大小: 100
    
    // const 泛型函数
    fn print_array<const N: usize>(arr: &[i32; N]) {
        println!("数组长度: {}, 内容: {:?}", N, arr);
    }
    
    let arr1 = [1, 2, 3];
    let arr2 = [1, 2, 3, 4, 5];
    
    print_array(&arr1);  // 数组长度: 3, 内容: [1, 2, 3]
    print_array(&arr2);  // 数组长度: 5, 内容: [1, 2, 3, 4, 5]
}
```

### 2.4 static - 静态变量

#### 2.4.1 静态变量声明

`static` 用于声明在程序整个生命周期内存在的全局变量。

```rust
// 全局静态变量
static GLOBAL_COUNT: i32 = 0;
static PROGRAM_NAME: &str = "MyProgram";
static MAX_CONNECTIONS: usize = 100;

fn main() {
    println!("程序名: {}", PROGRAM_NAME);  // 程序名: MyProgram
    println!("最大连接数: {}", MAX_CONNECTIONS);
    // 最大连接数: 100
    
    // 静态变量有固定的内存地址
    let addr1 = &PROGRAM_NAME as *const &str;
    let addr2 = &PROGRAM_NAME as *const &str;
    println!("地址相同: {}", addr1 == addr2);  // 地址相同: true
    
    // 静态变量在整个程序运行期间都存在
    for i in 0..3 {
        print_static();
    }
}

fn print_static() {
    println!("访问静态变量: {}", PROGRAM_NAME);
    // 访问静态变量: MyProgram (打印3次)
}
```

#### 2.4.2 static与const的区别

`static` 和 `const` 都用于声明不可变的值，但有重要区别。

| 特性     | const              | static               |
| -------- | ------------------ | -------------------- |
| 内存位置 | 内联，无固定地址   | 固定内存地址         |
| 生命周期 | 编译时展开         | 'static              |
| 可变性   | 始终不可变         | 可以是 mut（unsafe） |
| 使用方式 | 每次使用都是新副本 | 总是同一个实例       |
| 类型要求 | 必须是简单类型     | 可以是复杂类型       |

```rust
const CONST_VALUE: i32 = 100;
static STATIC_VALUE: i32 = 100;

fn main() {
    // const 每次使用都可能是新副本
    let a = &CONST_VALUE;
    let b = &CONST_VALUE;
    println!("const地址相同: {}", std::ptr::eq(a, b));
    // const地址相同: false (可能不同)
    
    // static 总是同一个地址
    let c = &STATIC_VALUE;
    let d = &STATIC_VALUE;
    println!("static地址相同: {}", std::ptr::eq(c, d));
    // static地址相同: true
    
    // const 适用于简单的值
    const PI: f64 = 3.14159;
    
    // static 可用于复杂类型
    static COMPLEX: (i32, &str) = (42, "answer");
    println!("复杂静态: {:?}", COMPLEX);
    // 复杂静态: (42, "answer")
}
```

#### 2.4.3 static mut 可变静态变量

可变静态变量必须在 `unsafe` 块中访问。

```rust
// 可变静态变量
static mut COUNTER: i32 = 0;

fn main() {
    // 读取可变静态变量需要 unsafe
    unsafe {
        println!("计数器: {}", COUNTER);  // 计数器: 0
    }
    
    // 修改可变静态变量需要 unsafe
    unsafe {
        COUNTER += 1;
        COUNTER += 1;
        println!("修改后: {}", COUNTER);  // 修改后: 2
    }
    
    // 为什么需要 unsafe？
    // 1. 多线程访问可能导致数据竞争
    // 2. 编译器无法保证安全性
    
    // 更安全的替代方案：使用原子类型
    use std::sync::atomic::{AtomicI32, Ordering};
    
    static ATOMIC_COUNTER: AtomicI32 = AtomicI32::new(0);
    
    // 原子操作是安全的
    ATOMIC_COUNTER.fetch_add(1, Ordering::SeqCst);
    ATOMIC_COUNTER.fetch_add(1, Ordering::SeqCst);
    
    println!("原子计数器: {}", ATOMIC_COUNTER.load(Ordering::SeqCst));
    // 原子计数器: 2
}
```

#### 2.4.4 'static 生命周期

`'static` 是一个特殊的生命周期标注，表示数据在整个程序运行期间都有效。

```rust
// 字符串字面量有 'static 生命周期
static STATIC_STR: &'static str = "永久存在";

fn main() {
    // 字符串字面量自动有 'static 生命周期
    let str_literal: &'static str = "Hello";
    println!("字符串字面量: {}", str_literal);
    // 字符串字面量: Hello
    
    // 静态变量的引用也是 'static
    let static_ref: &'static str = STATIC_STR;
    println!("静态引用: {}", static_ref);
    // 静态引用: 永久存在
    
    // 'static 不意味着不可变
    use std::sync::Mutex;
    static MUTEX: Mutex<i32> = Mutex::new(0);
    
    *MUTEX.lock().unwrap() = 42;
    println!("Mutex值: {}", *MUTEX.lock().unwrap());
    // Mutex值: 42
    
    // 函数返回 'static 引用
    fn get_static_str() -> &'static str {
        "静态字符串"
    }
    
    let s = get_static_str();
    println!("函数返回: {}", s);  // 函数返回: 静态字符串
}
```

---

## 三、类型定义相关关键字

### 3.1 struct - 结构体

#### 3.1.1 命名字段结构体

最常见的结构体形式，每个字段都有名称和类型。

```rust
// 定义命名字段结构体
struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}

fn main() {
    // 创建结构体实例
    let user1 = User {
        username: String::from("alice"),
        email: String::from("alice@example.com"),
        age: 25,
        active: true,
    };
    
    println!("用户名: {}", user1.username);  // 用户名: alice
    println!("邮箱: {}", user1.email);      // 邮箱: alice@example.com
    println!("年龄: {}", user1.age);        // 年龄: 25
    
    // 可变结构体
    let mut user2 = User {
        username: String::from("bob"),
        email: String::from("bob@example.com"),
        age: 30,
        active: false,
    };
    
    user2.active = true;  // 修改字段
    println!("Bob活跃状态: {}", user2.active);  // Bob活跃状态: true
    
    // 字段初始化简写
    let username = String::from("charlie");
    let email = String::from("charlie@example.com");
    
    let user3 = User {
        username,  // 等同于 username: username
        email,     // 等同于 email: email
        age: 28,
        active: true,
    };
    
    println!("Charlie的邮箱: {}", user3.email);
    // Charlie的邮箱: charlie@example.com
}
```

#### 3.1.2 元组结构体

元组结构体没有字段名，通过位置访问。

```rust
// 定义元组结构体
struct Color(u8, u8, u8);
struct Point(f64, f64, f64);

fn main() {
    // 创建元组结构体
    let black = Color(0, 0, 0);
    let white = Color(255, 255, 255);
    let red = Color(255, 0, 0);
    
    // 通过索引访问
    println!("红色 RGB: ({}, {}, {})", red.0, red.1, red.2);
    // 红色 RGB: (255, 0, 0)
    
    // 解构元组结构体
    let Color(r, g, b) = red;
    println!("解构红色: R={}, G={}, B={}", r, g, b);
    // 解构红色: R=255, G=0, B=0
    
    // 3D点
    let origin = Point(0.0, 0.0, 0.0);
    let point = Point(1.0, 2.0, 3.0);
    
    println!("点坐标: ({}, {}, {})", point.0, point.1, point.2);
    // 点坐标: (1, 2, 3)
    
    // 元组结构体的类型检查
    // let wrong = Color(1.0, 2.0, 3.0);  // 错误：类型不匹配
    
    // 虽然结构相同，但类型不同
    // let color: Point = Color(0, 0, 0);  // 错误：类型不兼容
}
```

#### 3.1.3 单元结构体

单元结构体没有任何字段，用于实现 trait 或作为标记。

```rust
// 单元结构体
struct AlwaysEqual;
struct Marker;
struct EmptyType;

// 为单元结构体实现trait
impl std::fmt::Debug for AlwaysEqual {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        write!(f, "AlwaysEqual")
    }
}

fn main() {
    // 创建单元结构体实例
    let instance1 = AlwaysEqual;
    let instance2 = AlwaysEqual;
    
    println!("{:?}", instance1);  // AlwaysEqual
    
    // 单元结构体大小为0
    println!("大小: {} 字节", std::mem::size_of::<AlwaysEqual>());
    // 大小: 0 字节
    
    // 使用场景：标记类型
    struct ProcessingState<T> {
        _marker: std::marker::PhantomData<T>,
    }
    
    // 使用场景：实现trait
    trait Printable {
        fn print(&self);
    }
    
    impl Printable for Marker {
        fn print(&self) {
            println!("Marker类型");  // Marker类型
        }
    }
    
    let m = Marker;
    m.print();
}
```

#### 3.1.4 结构体更新语法

使用 `..` 语法基于现有实例创建新实例。

```rust
#[derive(Debug)]
struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}

fn main() {
    let user1 = User {
        username: String::from("alice"),
        email: String::from("alice@example.com"),
        age: 25,
        active: true,
    };
    
    // 使用结构体更新语法
    let user2 = User {
        email: String::from("alice.new@example.com"),
        ..user1  // 其他字段从 user1 复制
    };
    
    // 注意：user1 的 username 被移动了
    // println!("{}", user1.username);  // 错误：值已被移动
    
    println!("用户2: {:?}", user2);
    // 用户2: User { username: "alice", email: "alice.new@example.com", age: 25, active: true }
    
    // 如果只更新Copy类型的字段，原实例仍可用
    #[derive(Debug, Clone)]
    struct Point {
        x: i32,
        y: i32,
    }
    
    let p1 = Point { x: 1, y: 2 };
    let p2 = Point { x: 10, ..p1 };
    
    println!("p1: {:?}", p1);  // p1: Point { x: 1, y: 2 }
    println!("p2: {:?}", p2);  // p2: Point { x: 10, y: 2 }
}
```

### 3.2 enum - 枚举

#### 3.2.1 简单枚举

最基本的枚举形式，定义一组命名的变体。

```rust
// 简单枚举
enum Direction {
    North,
    South,
    East,
    West,
}

enum TrafficLight {
    Red,
    Yellow,
    Green,
}

fn main() {
    // 创建枚举实例
    let dir = Direction::North;
    let light = TrafficLight::Red;
    
    // 使用 match 处理枚举
    match dir {
        Direction::North => println!("向北行驶"),  // 向北行驶
        Direction::South => println!("向南行驶"),
        Direction::East => println!("向东行驶"),
        Direction::West => println!("向西行驶"),
    }
    
    match light {
        TrafficLight::Red => println!("停止"),     // 停止
        TrafficLight::Yellow => println!("准备"),
        TrafficLight::Green => println!("通行"),
    }
    
    // 枚举作为函数参数
    fn turn(direction: Direction) {
        match direction {
            Direction::North => println!("北转"),
            Direction::South => println!("南转"),
            Direction::East => println!("东转"),   // 东转
            Direction::West => println!("西转"),
        }
    }
    
    turn(Direction::East);
}
```

#### 3.2.2 带数据的枚举变体

枚举变体可以关联不同类型的数据。

```rust
// 带数据的枚举
enum Message {
    Quit,                       // 无数据
    Move { x: i32, y: i32 },    // 命名字段
    Write(String),              // 单个值
    ChangeColor(i32, i32, i32), // 元组
}

enum WebEvent {
    PageLoad,
    PageUnload,
    KeyPress(char),
    Paste(String),
    Click { x: i64, y: i64 },
}

fn main() {
    // 创建不同变体的实例
    let msg1 = Message::Quit;
    let msg2 = Message::Move { x: 10, y: 20 };
    let msg3 = Message::Write(String::from("Hello"));
    let msg4 = Message::ChangeColor(255, 0, 0);
    
    // 处理带数据的枚举
    fn process_message(msg: Message) {
        match msg {
            Message::Quit => {
                println!("退出消息");
            }
            Message::Move { x, y } => {
                println!("移动到 ({}, {})", x, y);  // 移动到 (10, 20)
            }
            Message::Write(text) => {
                println!("写入: {}", text);
            }
            Message::ChangeColor(r, g, b) => {
                println!("颜色 RGB({}, {}, {})", r, g, b);
            }
        }
    }
    
    process_message(msg2);
    
    // Web事件处理
    let events = vec![
        WebEvent::PageLoad,
        WebEvent::KeyPress('x'),
        WebEvent::Paste(String::from("粘贴文本")),
        WebEvent::Click { x: 100, y: 200 },
    ];
    
    for event in events {
        match event {
            WebEvent::PageLoad => println!("页面加载"),     // 页面加载
            WebEvent::PageUnload => println!("页面卸载"),
            WebEvent::KeyPress(c) => println!("按键: {}", c),  // 按键: x
            WebEvent::Paste(s) => println!("粘贴: {}", s),     // 粘贴: 粘贴文本
            WebEvent::Click { x, y } => println!("点击 ({}, {})", x, y),  // 点击 (100, 200)
        }
    }
}
```

#### 3.2.3 类C枚举

可以为枚举变体指定整数值，类似C语言。

```rust
// 类C枚举
#[repr(u8)]
enum HttpStatus {
    Ok = 200,
    NotFound = 404,
    InternalError = 500,
}

enum Priority {
    Low = 1,
    Medium = 2,
    High = 3,
}

fn main() {
    let status = HttpStatus::Ok;
    let priority = Priority::High;
    
    // 将枚举转换为整数
    println!("HTTP状态码: {}", HttpStatus::Ok as u8);          // HTTP状态码: 200
    println!("404状态码: {}", HttpStatus::NotFound as u8);    // 404状态码: 404
    println!("优先级值: {}", Priority::High as i32);          // 优先级值: 3
    
    // 枚举的判断
    match status as u8 {
        200 => println!("请求成功"),  // 请求成功
        404 => println!("未找到"),
        500 => println!("服务器错误"),
        _ => println!("其他状态"),
    }
    
    // 自动递增的值
    enum Color {
        Red = 1,    // 1
        Green,      // 2 (自动)
        Blue,       // 3 (自动)
    }
    
    println!("红色值: {}", Color::Red as i32);    // 红色值: 1
    println!("绿色值: {}", Color::Green as i32);  // 绿色值: 2
    println!("蓝色值: {}", Color::Blue as i32);   // 蓝色值: 3
}
```

#### 3.2.4 标准库中的重要枚举（Option, Result）

`Option` 和 `Result` 是 Rust 标准库中最重要的两个枚举。

```rust
fn main() {
    // Option<T> - 表示值可能存在或不存在
    let some_number: Option<i32> = Some(5);
    let no_number: Option<i32> = None;
    
    match some_number {
        Some(n) => println!("有值: {}", n),  // 有值: 5
        None => println!("无值"),
    }
    
    // Option 的常用方法
    println!("is_some: {}", some_number.is_some());  // is_some: true
    println!("is_none: {}", no_number.is_none());    // is_none: true
    println!("unwrap_or: {}", no_number.unwrap_or(0));  // unwrap_or: 0
    
    // Result<T, E> - 表示操作可能成功或失败
    fn divide(a: i32, b: i32) -> Result<i32, String> {
        if b == 0 {
            Err(String::from("除数不能为零"))
        } else {
            Ok(a / b)
        }
    }
    
    let success = divide(10, 2);
    let failure = divide(10, 0);
    
    match success {
        Ok(result) => println!("成功: {}", result),  // 成功: 5
        Err(e) => println!("失败: {}", e),
    }
    
    match failure {
        Ok(result) => println!("成功: {}", result),
        Err(e) => println!("失败: {}", e),  // 失败: 除数不能为零
    }
    
    // Result 的常用方法
    println!("is_ok: {}", success.is_ok());    // is_ok: true
    println!("is_err: {}", failure.is_err());  // is_err: true
    
    // 链式处理
    let result = divide(20, 4)
        .map(|x| x * 2)
        .unwrap_or(0);
    println!("链式结果: {}", result);  // 链式结果: 10
}
```

### 3.3 type - 类型别名

#### 3.3.1 简单类型别名

`type` 创建现有类型的别名，不创建新类型。

```rust
// 简单类型别名
type Kilometers = i32;
type Age = u32;
type Result<T> = std::result::Result<T, std::io::Error>;

fn main() {
    // 使用类型别名
    let distance: Kilometers = 100;
    let age: Age = 25;
    
    println!("距离: {}km", distance);  // 距离: 100km
    println!("年龄: {}岁", age);       // 年龄: 25岁
    
    // 类型别名与原类型完全兼容
    let km: Kilometers = 50;
    let num: i32 = 50;
    let sum = km + num;  // 可以直接运算
    println!("和: {}", sum);  // 和: 100
    
    // 简化复杂类型
    type Point = (f64, f64);
    type Matrix = Vec<Vec<f64>>;
    
    let point: Point = (1.0, 2.0);
    let matrix: Matrix = vec![
        vec![1.0, 2.0],
        vec![3.0, 4.0],
    ];
    
    println!("点: {:?}", point);    // 点: (1.0, 2.0)
    println!("矩阵: {:?}", matrix); // 矩阵: [[1.0, 2.0], [3.0, 4.0]]
}
```

#### 3.3.2 泛型类型别名

类型别名可以包含泛型参数。

```rust
use std::collections::HashMap;

// 泛型类型别名
type StringMap<V> = HashMap<String, V>;
type IntResult<T> = Result<T, i32>;
type BoxedFn<T> = Box<dyn Fn(T) -> T>;

fn main() {
    // 使用泛型别名
    let mut scores: StringMap<i32> = HashMap::new();
    scores.insert(String::from("Alice"), 100);
    scores.insert(String::from("Bob"), 85);
    
    println!("分数: {:?}", scores);
    // 分数: {"Alice": 100, "Bob": 85}
    
    // 简化 Result 类型
    fn calculate(x: i32) -> IntResult<i32> {
        if x > 0 {
            Ok(x * 2)
        } else {
            Err(-1)
        }
    }
    
    println!("计算结果: {:?}", calculate(5));   // 计算结果: Ok(10)
    println!("计算结果: {:?}", calculate(-1));  // 计算结果: Err(-1)
    
    // 闭包类型别名
    let double: BoxedFn<i32> = Box::new(|x| x * 2);
    println!("闭包结果: {}", double(5));  // 闭包结果: 10
}
```

#### 3.3.3 关联类型中的type

`type` 在 trait 定义中用于关联类型。

```rust
// 使用关联类型的 trait
trait Iterator {
    type Item;  // 关联类型
    
    fn next(&mut self) -> Option<Self::Item>;
}

// 实现带关联类型的 trait
struct Counter {
    count: u32,
}

impl Counter {
    fn new() -> Counter {
        Counter { count: 0 }
    }
}

impl Iterator for Counter {
    type Item = u32;  // 指定关联类型
    
    fn next(&mut self) -> Option<Self::Item> {
        self.count += 1;
        if self.count < 6 {
            Some(self.count)
        } else {
            None
        }
    }
}

fn main() {
    let mut counter = Counter::new();
    
    println!("第1次: {:?}", counter.next());  // 第1次: Some(1)
    println!("第2次: {:?}", counter.next());  // 第2次: Some(2)
    println!("第3次: {:?}", counter.next());  // 第3次: Some(3)
}
```

#### 3.3.4 与Newtype模式的区别

类型别名与Newtype模式虽然都涉及类型，但有本质区别。

| 特性       | type别名       | Newtype模式    |
| ---------- | -------------- | -------------- |
| 创建新类型 | 否             | 是             |
| 类型检查   | 与原类型相同   | 独立的类型     |
| 方法实现   | 使用原类型方法 | 可实现独立方法 |
| 转换       | 自动转换       | 需要显式转换   |
| 使用场景   | 简化代码       | 类型安全       |

```rust
// type 别名：不创建新类型
type UserId = i32;
type OrderId = i32;

// Newtype 模式：创建新类型
struct UserIdNew(i32);
struct OrderIdNew(i32);

fn main() {
    // type 别名可以混用
    let user: UserId = 1;
    let order: OrderId = 1;
    let sum = user + order;  // 可以相加！可能不是期望的行为
    println!("type别名混用: {}", sum);  // type别名混用: 2
    
    // Newtype 不能混用
    let user_new = UserIdNew(1);
    let order_new = OrderIdNew(1);
    // let sum_new = user_new.0 + order_new.0;  // 需要显式访问内部值
    
    // type 别名没有独立的方法
    // user.custom_method();  // 错误：i32 没有这个方法
    
    // Newtype 可以有独立方法
    impl UserIdNew {
        fn is_valid(&self) -> bool {
            self.0 > 0
        }
    }
    
    println!("用户ID有效: {}", user_new.is_valid());  // 用户ID有效: true
    
    // 类型别名的好处：代码简洁
    type Point3D = (f64, f64, f64);
    let origin: Point3D = (0.0, 0.0, 0.0);
    println!("原点: {:?}", origin);  // 原点: (0.0, 0.0, 0.0)
    
    // Newtype的好处：类型安全
    #[derive(Debug)]
    struct Meters(f64);
    #[derive(Debug)]
    struct Seconds(f64);
    
    let distance = Meters(100.0);
    let time = Seconds(10.0);
    // let speed = distance.0 / time.0;  // 必须显式访问，避免错误
    
    println!("距离: {:?}, 时间: {:?}", distance, time);
    // 距离: Meters(100.0), 时间: Seconds(10.0)
}
```

### 3.4 union - 联合体

#### 3.4.1 联合体的定义

`union` 是一种特殊的数据类型，所有字段共享同一块内存空间。

```rust
// 定义联合体
union MyUnion {
    i: i32,
    f: f32,
}

union Data {
    int_val: i32,
    float_val: f32,
    byte_val: u8,
}

fn main() {
    // 创建联合体实例
    let mut u = MyUnion { i: 42 };
    
    // 访问联合体需要 unsafe
    unsafe {
        println!("整数值: {}", u.i);  // 整数值: 42
        
        // 写入另一个字段
        u.f = 3.14;
        println!("浮点值: {}", u.f);  // 浮点值: 3.14
        
        // 之前的整数值已被覆盖
        println!("整数值(已损坏): {}", u.i);  // 整数值(已损坏): 1078523331
    }
    
    // union 的大小等于最大字段的大小
    println!("union大小: {}", std::mem::size_of::<MyUnion>());
    // union大小: 4
    
    println!("i32大小: {}", std::mem::size_of::<i32>());
    // i32大小: 4
    println!("f32大小: {}", std::mem::size_of::<f32>());
    // f32大小: 4
}
```

#### 3.4.2 与结构体的区别

联合体与结构体的主要区别在于内存布局。

| 特性     | struct              | union         |
| -------- | ------------------- | ------------- |
| 内存布局 | 字段依次排列        | 字段共享内存  |
| 大小     | 所有字段之和(+对齐) | 最大字段大小  |
| 同时有效 | 所有字段            | 仅一个字段    |
| 访问安全 | 安全                | 需要unsafe    |
| 使用场景 | 一般数据            | FFI、底层编程 |

```rust
// 结构体：字段独立存储
struct MyStruct {
    i: i32,
    f: f32,
}

// 联合体：字段共享内存
union MyUnion {
    i: i32,
    f: f32,
}

fn main() {
    // 结构体大小
    let s = MyStruct { i: 42, f: 3.14 };
    println!("struct大小: {} 字节", std::mem::size_of_val(&s));
    // struct大小: 8 字节 (4 + 4)
    
    // 联合体大小
    let u = MyUnion { i: 42 };
    println!("union大小: {} 字节", std::mem::size_of_val(&u));
    // union大小: 4 字节 (共享空间)
    
    // 结构体：所有字段都有效
    println!("struct - i: {}, f: {}", s.i, s.f);
    // struct - i: 42, f: 3.14
    
    // 联合体：只有最后写入的字段有效
    unsafe {
        let mut u2 = MyUnion { i: 100 };
        println!("union初始i: {}", u2.i);  // union初始i: 100
        
        u2.f = 2.5;  // 覆盖内存
        // 现在读取i是未定义行为
        println!("union的f: {}", u2.f);  // union的f: 2.5
    }
}
```

#### 3.4.3 unsafe访问要求

访问 union 字段总是需要 `unsafe` 块，因为编译器无法保证当前哪个字段有效。

```rust
union Value {
    int: i32,
    float: f32,
    bytes: [u8; 4],
}

fn main() {
    let mut v = Value { int: 0x12345678 };
    
    // 所有访问都需要 unsafe
    unsafe {
        println!("整数: 0x{:X}", v.int);  // 整数: 0x12345678
        
        // 查看字节表示
        println!("字节: {:?}", v.bytes);
        // 字节: [120, 86, 52, 18] (小端序)
        
        // 修改字节
        v.bytes[0] = 0xFF;
        println!("修改后整数: 0x{:X}", v.int);  // 修改后整数: 0x123456FF
    }
    
    // 为什么需要 unsafe？
    // 1. 类型混淆：可能以错误的类型读取数据
    // 2. 未初始化：可能读取未初始化的内存
    // 3. 数据竞争：多线程访问时可能冲突
}
```

#### 3.4.4 FFI中的使用场景

`union` 主要用于与 C 代码交互（FFI）和底层编程。

```rust
// C 风格的联合体
#[repr(C)]
union CUnion {
    integer: i32,
    floating: f32,
}

// 模拟 C 的 union 用法
#[repr(C)]
struct Packet {
    packet_type: u8,
    data: PacketData,
}

#[repr(C)]
union PacketData {
    int_data: i32,
    float_data: f32,
    bytes: [u8; 4],
}

fn main() {
    // FFI 场景：与 C 代码交互
    let c_union = CUnion { integer: 42 };
    
    unsafe {
        println!("C union 整数: {}", c_union.integer);
        // C union 整数: 42
    }
    
    // 网络数据包示例
    let mut packet = Packet {
        packet_type: 1,  // 1 表示整数类型
        data: PacketData { int_data: 100 },
    };
    
    unsafe {
        match packet.packet_type {
            1 => println!("整数数据: {}", packet.data.int_data),
            2 => println!("浮点数据: {}", packet.data.float_data),
            _ => println!("未知类型"),
        }
        // 整数数据: 100
    }
    
    // 手动实现安全包装
    enum SafeData {
        Int(i32),
        Float(f32),
    }
    
    let safe = SafeData::Int(42);
    match safe {
        SafeData::Int(i) => println!("安全整数: {}", i),  // 安全整数: 42
        SafeData::Float(f) => println!("安全浮点: {}", f),
    }
}
```

---

## 四、函数与闭包相关关键字

### 4.1 fn - 函数定义

#### 4.1.1 函数声明语法

`fn` 是定义函数的关键字，是 Rust 中最基础的代码组织单元。

```rust
// 基本函数语法
fn function_name(param: Type) -> ReturnType {
    // 函数体
}

// 无参数无返回值
fn say_hello() {
    println!("Hello!");  // Hello!
}

// 带参数
fn greet(name: &str) {
    println!("你好, {}!", name);  // 你好, Alice!
}

// 带返回值
fn add(a: i32, b: i32) -> i32 {
    a + b  // 隐式返回（最后一个表达式）
}

// 显式返回
fn subtract(a: i32, b: i32) -> i32 {
    return a - b;  // 显式return
}

fn main() {
    say_hello();
    greet("Alice");
    
    let sum = add(5, 3);
    println!("5 + 3 = {}", sum);  // 5 + 3 = 8
    
    let diff = subtract(10, 4);
    println!("10 - 4 = {}", diff);  // 10 - 4 = 6
    
    // 函数作为值
    let operation: fn(i32, i32) -> i32 = add;
    println!("operation(2, 3) = {}", operation(2, 3));
    // operation(2, 3) = 5
}
```

#### 4.1.2 参数和返回值

函数可以接受多个参数，参数必须指定类型。

```rust
// 多个参数
fn calculate(x: i32, y: i32, z: i32) -> i32 {
    x + y * z
}

// 引用参数
fn print_length(s: &str) {
    println!("字符串长度: {}", s.len());  // 字符串长度: 5
}

// 可变引用参数
fn increment(n: &mut i32) {
    *n += 1;
}

// 多个返回值（使用元组）
fn divide_with_remainder(dividend: i32, divisor: i32) -> (i32, i32) {
    (dividend / divisor, dividend % divisor)
}

// 返回 Result
fn safe_divide(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        Err(String::from("除数不能为零"))
    } else {
        Ok(a / b)
    }
}

fn main() {
    let result = calculate(2, 3, 4);
    println!("计算结果: {}", result);  // 计算结果: 14
    
    print_length("Hello");
    
    let mut num = 10;
    increment(&mut num);
    println!("递增后: {}", num);  // 递增后: 11
    
    let (quotient, remainder) = divide_with_remainder(17, 5);
    println!("17 / 5 = {} 余 {}", quotient, remainder);
    // 17 / 5 = 3 余 2
    
    match safe_divide(10, 2) {
        Ok(result) => println!("除法结果: {}", result),  // 除法结果: 5
        Err(e) => println!("错误: {}", e),
    }
}
```

#### 4.1.3 函数指针类型

函数可以作为值传递，函数指针类型用 `fn` 表示。

```rust
// 函数指针作为参数
fn apply_operation(x: i32, y: i32, op: fn(i32, i32) -> i32) -> i32 {
    op(x, y)
}

fn add(a: i32, b: i32) -> i32 { a + b }
fn multiply(a: i32, b: i32) -> i32 { a * b }

fn main() {
    // 传递函数指针
    let sum = apply_operation(5, 3, add);
    println!("加法: {}", sum);  // 加法: 8
    
    let product = apply_operation(5, 3, multiply);
    println!("乘法: {}", product);  // 乘法: 15
    
    // 函数指针数组
    let operations: [fn(i32, i32) -> i32; 2] = [add, multiply];
    
    for (i, op) in operations.iter().enumerate() {
        println!("操作{}: {}", i, op(4, 2));
    }
    // 操作0: 6
    // 操作1: 8
    
    // 存储函数指针
    let mut func: fn(i32, i32) -> i32 = add;
    println!("初始函数: {}", func(10, 5));  // 初始函数: 15
    
    func = multiply;
    println!("切换后: {}", func(10, 5));  // 切换后: 50
}
```

#### 4.1.4 const fn 常量函数

`const fn` 可以在编译时求值，用于定义常量。

```rust
// const fn 定义
const fn square(n: i32) -> i32 {
    n * n
}

const fn max(a: i32, b: i32) -> i32 {
    if a > b { a } else { b }
}

// 在编译时计算
const SQUARE_5: i32 = square(5);
const MAX_VALUE: i32 = max(100, 200);

fn main() {
    println!("5的平方(编译时): {}", SQUARE_5);  // 5的平方(编译时): 25
    println!("最大值(编译时): {}", MAX_VALUE);  // 最大值(编译时): 200
    
    // const fn 也可以在运行时调用
    let runtime_result = square(7);
    println!("7的平方(运行时): {}", runtime_result);
    // 7的平方(运行时): 49
    
    // const fn 的限制
    const fn limited() -> i32 {
        // 可以：基本运算、if/match、循环
        // 不可以：堆分配、浮点运算(部分)、调用非const fn
        let mut sum = 0;
        let mut i = 0;
        while i < 5 {
            sum += i;
            i += 1;
        }
        sum
    }
    
    const SUM: i32 = limited();
    println!("编译时求和: {}", SUM);  // 编译时求和: 10
}
```

#### 4.1.5 async fn 异步函数

`async fn` 定义异步函数，返回 `Future`。

```rust
use std::time::Duration;

// 异步函数定义
async fn fetch_data() -> String {
    // 模拟异步操作
    String::from("数据")
}

async fn process_data(data: String) -> String {
    format!("处理: {}", data)
}

// 带参数的异步函数
async fn download(url: &str) -> Result<String, String> {
    println!("下载: {}", url);  // 下载: https://example.com
    Ok(String::from("内容"))
}

#[tokio::main]  // 需要异步运行时
async fn main() {
    // 调用异步函数需要 .await
    let data = fetch_data().await;
    println!("获取: {}", data);  // 获取: 数据
    
    let result = process_data(data).await;
    println!("{}", result);  // 处理: 数据
    
    // 异步函数可以并发
    let fut1 = fetch_data();
    let fut2 = fetch_data();
    
    let (r1, r2) = tokio::join!(fut1, fut2);
    println!("并发结果: {}, {}", r1, r2);  // 并发结果: 数据, 数据
    
    // 处理 Result
    match download("https://example.com").await {
        Ok(content) => println!("下载成功: {}", content),
        // 下载成功: 内容
        Err(e) => println!("错误: {}", e),
    }
}
```

**注意**：上面的异步示例需要 tokio 运行时，在实际项目中需要在 Cargo.toml 添加依赖。实际初学者练习时可以暂时跳过异步部分。

#### 4.1.6 extern fn 外部函数

`extern fn` 用于 FFI（外部函数接口），与其他语言交互。

```rust
// 声明外部函数（C 标准库）
extern "C" {
    fn abs(input: i32) -> i32;
    fn sqrt(input: f64) -> f64;
}

// 定义可被C调用的Rust函数
#[no_mangle]
pub extern "C" fn rust_function(x: i32) -> i32 {
    x * 2
}

fn main() {
    // 调用外部C函数需要unsafe
    unsafe {
        let result = abs(-42);
        println!("绝对值: {}", result);  // 绝对值: 42
        
        let root = sqrt(16.0);
        println!("平方根: {}", root);  // 平方根: 4
    }
    
    // 调用Rust定义的C兼容函数
    let doubled = rust_function(21);
    println!("Rust函数: {}", doubled);  // Rust函数: 42
}
```

### 4.2 return - 返回值

#### 4.2.1 显式返回

`return` 关键字用于显式从函数返回值。

```rust
// 使用 return 显式返回
fn explicit_return(x: i32) -> i32 {
    return x * 2;
}

// 带条件的返回
fn check_number(n: i32) -> String {
    if n > 0 {
        return String::from("正数");
    } else if n < 0 {
        return String::from("负数");
    }
    String::from("零")
}

fn main() {
    let result = explicit_return(5);
    println!("显式返回: {}", result);  // 显式返回: 10
    
    println!("10: {}", check_number(10));   // 10: 正数
    println!("-5: {}", check_number(-5));   // -5: 负数
    println!("0: {}", check_number(0));     // 0: 零
}
```

#### 4.2.2 隐式返回（表达式）

Rust 函数的最后一个表达式（无分号）会自动返回。

```rust
// 隐式返回（推荐方式）
fn implicit_return(x: i32) -> i32 {
    x * 2  // 无分号，自动返回
}

// 表达式块的返回
fn complex_calculation(x: i32) -> i32 {
    let doubled = x * 2;
    let squared = doubled * doubled;
    squared  // 隐式返回
}

fn main() {
    let result = implicit_return(5);
    println!("隐式返回: {}", result);  // 隐式返回: 10
    
    let calc = complex_calculation(3);
    println!("复杂计算: {}", calc);  // 复杂计算: 36
    
    // if 表达式的返回
    fn max(a: i32, b: i32) -> i32 {
        if a > b {
            a  // 隐式返回
        } else {
            b  // 隐式返回
        }
    }
    
    println!("最大值: {}", max(10, 20));  // 最大值: 20
    
    // match 表达式的返回
    fn describe(n: i32) -> &'static str {
        match n {
            0 => "零",
            1 => "一",
            _ => "其他",
        }  // match 整体是表达式
    }
    
    println!("描述: {}", describe(1));  // 描述: 一
}
```

#### 4.2.3 提前返回

使用 `return` 可以在函数中间提前返回。

```rust
// 提前返回用于验证
fn validate_and_process(value: i32) -> Result<i32, String> {
    // 输入验证
    if value < 0 {
        return Err(String::from("值不能为负"));
    }
    
    if value > 100 {
        return Err(String::from("值不能超过100"));
    }
    
    // 通过验证，继续处理
    Ok(value * 2)
}

// 守卫条款模式
fn divide(a: i32, b: i32) -> Option<i32> {
    if b == 0 {
        return None;  // 提前返回
    }
    
    Some(a / b)
}

fn main() {
    match validate_and_process(50) {
        Ok(result) => println!("成功: {}", result),  // 成功: 100
        Err(e) => println!("错误: {}", e),
    }
    
    match validate_and_process(-10) {
        Ok(result) => println!("成功: {}", result),
        Err(e) => println!("错误: {}", e),  // 错误: 值不能为负
    }
    
    match divide(10, 2) {
        Some(result) => println!("除法: {}", result),  // 除法: 5
        None => println!("除数为零"),
    }
    
    // 提前返回简化嵌套
    fn process_data(data: Option<i32>) -> String {
        let value = match data {
            Some(v) => v,
            None => return String::from("无数据"),  // 提前返回
        };
        
        if value < 0 {
            return String::from("负数");  // 提前返回
        }
        
        format!("处理: {}", value)
    }
    
    println!("{}", process_data(Some(42)));  // 处理: 42
    println!("{}", process_data(None));      // 无数据
}
```

#### 4.2.4 在闭包中的return

闭包中的 `return` 会从包含闭包的函数返回，而非闭包本身。

```rust
fn main() {
    // 闭包的隐式返回
    let add = |x, y| x + y;
    println!("闭包加法: {}", add(3, 4));  // 闭包加法: 7
    
    // 闭包中使用 return 会从外层函数返回
    fn outer_function() -> i32 {
        let numbers = vec![1, 2, 3, 4, 5];
        
        numbers.iter().for_each(|&n| {
            if n == 3 {
                // return;  // 这会从 outer_function 返回，不是从闭包返回！
                // 实际应该用其他方式处理
            }
            println!("数字: {}", n);
        });
        
        42
    }
    
    let result = outer_function();
    // 数字: 1
    // 数字: 2
    // 数字: 3
    // 数字: 4
    // 数字: 5
    println!("结果: {}", result);  // 结果: 42
    
    // 如果想在闭包中"返回"，应该使用控制流
    let numbers = vec![1, 2, 3, 4, 5];
    let filtered: Vec<i32> = numbers
        .iter()
        .filter(|&&x| x % 2 == 0)  // 闭包返回 bool
        .copied()
        .collect();
    
    println!("过滤结果: {:?}", filtered);  // 过滤结果: [2, 4]
}
```

### 4.3 move - 移动语义

#### 4.3.1 闭包中的move

`move` 关键字强制闭包获取环境变量的所有权。

```rust
fn main() {
    // 不使用 move：闭包借用变量
    let x = vec![1, 2, 3];
    let print_vec = || {
        println!("向量: {:?}", x);  // 借用 x
    };
    
    print_vec();  // 向量: [1, 2, 3]
    println!("原向量仍可用: {:?}", x);  // 原向量仍可用: [1, 2, 3]
    
    // 使用 move：闭包获取所有权
    let y = vec![4, 5, 6];
    let consume_vec = move || {
        println!("移动的向量: {:?}", y);  // 获取 y 的所有权
    };
    
    consume_vec();  // 移动的向量: [4, 5, 6]
    // println!("{:?}", y);  // 错误：y 已被移动
    
    // Copy 类型的行为
    let num = 42;
    let use_num = move || {
        println!("数字: {}", num);  // num 是 Copy，所以是复制
    };
    
    use_num();  // 数字: 42
    println!("原数字仍可用: {}", num);  // 原数字仍可用: 42
}
```

#### 4.3.2 强制转移所有权

`move` 确保闭包拥有捕获变量的所有权，即使不需要。

```rust
fn main() {
    // 场景1：闭包需要比外层作用域活得更久
    fn create_closure() -> Box<dyn Fn()> {
        let text = String::from("Hello");
        
        // 必须使用 move，因为 text 在函数结束后销毁
        Box::new(move || {
            println!("文本: {}", text);
        })
    }
    
    let closure = create_closure();
    closure();  // 文本: Hello
    
    // 场景2：多个变量的移动
    let s1 = String::from("first");
    let s2 = String::from("second");
    let v = vec![1, 2, 3];
    
    let closure = move || {
        println!("s1: {}, s2: {}, v: {:?}", s1, s2, v);
        // 所有变量都被移动
    };
    
    closure();  // s1: first, s2: second, v: [1, 2, 3]
    // println!("{}", s1);  // 错误：s1 已移动
    
    // 场景3：部分移动
    let x = 10;
    let y = String::from("hello");
    
    let partial = move || {
        println!("x: {}, y: {}", x, y);
        // x 被复制（Copy类型）
        // y 被移动
    };
    
    partial();  // x: 10, y: hello
    println!("x still available: {}", x);  // x still available: 10
    // println!("{}", y);  // 错误：y 已移动
}
```

#### 4.3.3 线程中的move闭包

在多线程编程中，`move` 确保线程拥有数据的所有权。

```rust
use std::thread;

fn main() {
    // 线程必须拥有数据
    let data = vec![1, 2, 3, 4, 5];
    
    // 必须使用 move，否则编译错误
    let handle = thread::spawn(move || {
        println!("线程中的数据: {:?}", data);
        let sum: i32 = data.iter().sum();
        println!("和: {}", sum);
        sum
    });
    
    // data 已被移动到线程中
    // println!("{:?}", data);  // 错误
    
    let result = handle.join().unwrap();
    println!("线程返回: {}", result);
    // 线程中的数据: [1, 2, 3, 4, 5]
    // 和: 15
    // 线程返回: 15
    
    // 多个线程共享数据（使用 Arc）
    use std::sync::Arc;
    
    let shared_data = Arc::new(vec![10, 20, 30]);
    let mut handles = vec![];
    
    for i in 0..3 {
        let data_clone = Arc::clone(&shared_data);
        let handle = thread::spawn(move || {
            println!("线程{}: {:?}", i, data_clone);
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
    // 线程0: [10, 20, 30]
    // 线程1: [10, 20, 30]
    // 线程2: [10, 20, 30]
}
```

#### 4.3.4 async move块

在异步代码中，`move` 确保 Future 拥有数据。

```rust
// 注意：这个示例需要异步运行时（如 tokio）
// 在学习初期可以先理解概念

async fn async_example() {
    let data = vec![1, 2, 3];
    
    // async move 块
    let fut = async move {
        println!("异步块中的数据: {:?}", data);
        data.len()
    };
    
    let len = fut.await;
    println!("长度: {}", len);
    // 异步块中的数据: [1, 2, 3]
    // 长度: 3
}

fn main() {
    // 概念演示（不实际运行异步代码）
    println!("async move 用于确保异步块拥有数据所有权");
    println!("这在异步任务可能比当前作用域活得更久时很重要");
    // async move 用于确保异步块拥有数据所有权
    // 这在异步任务可能比当前作用域活得更久时很重要
    
    // 实际示例的对比
    let x = String::from("data");
    
    // 不使用 move：借用
    let closure1 = || {
        println!("借用: {}", x);
    };
    closure1();
    println!("x 仍可用: {}", x);
    // 借用: data
    // x 仍可用: data
    
    // 使用 move：所有权转移
    let y = String::from("data2");
    let closure2 = move || {
        println!("所有权: {}", y);
    };
    closure2();
    // println!("{}", y);  // 错误：y 已移动
    // 所有权: data2
}
```

---

由于内容非常多，我先补充到这里（已完成第四章）。现在文档包含：

✅ 第一章：关键字概述
✅ 第二章：变量与数据相关关键字  
✅ 第三章：类型定义相关关键字（完整）
✅ 第四章：函数与闭包相关关键字（完整）

还需要继续补充：

- 第五章：控制流关键字（if、match、loop等）
- 第六至十七章及附录

是否继续补充剩余内容？

## 五、控制流相关关键字

### 5.1 if - 条件分支

#### 5.1.1 基本if语法

`if` 用于根据条件执行不同的代码分支。

```rust
fn main() {
    let number = 5;
    
    // 基本 if
    if number > 0 {
        println!("数字是正数");  // 数字是正数
    }
    
    // if-else
    let x = -3;
    if x > 0 {
        println!("x是正数");
    } else {
        println!("x不是正数");  // x不是正数
    }
    
    // if-else if-else
    let score = 85;
    if score >= 90 {
        println!("优秀");
    } else if score >= 80 {
        println!("良好");  // 良好
    } else if score >= 60 {
        println!("及格");
    } else {
        println!("不及格");
    }
    
    // 注意：Rust 的 if 条件必须是 bool 类型
    // if 1 { }  // 错误！不能是数字
    if 1 > 0 {  // 正确，返回 bool
        println!("条件为真");  // 条件为真
    }
}
```

#### 5.1.2 if表达式

在 Rust 中，`if` 是表达式，可以返回值。

```rust
fn main() {
    // if 表达式赋值
    let condition = true;
    let number = if condition { 5 } else { 6 };
    println!("number: {}", number);  // number: 5
    
    // 三元运算符的替代
    let age = 20;
    let status = if age >= 18 { "成年" } else { "未成年" };
    println!("状态: {}", status);  // 状态: 成年
    
    // if 表达式的所有分支必须返回相同类型
    let value = if true {
        42  // i32
    } else {
        0   // i32
    };
    println!("值: {}", value);  // 值: 42
    
    // 错误示例：类型不匹配
    // let wrong = if true { 5 } else { "hello" };  // 编译错误
    
    // 复杂计算
    let x = 10;
    let result = if x < 5 {
        x * 2
    } else if x < 15 {
        x + 10  // 20
    } else {
        x - 5
    };
    println!("结果: {}", result);  // 结果: 20
}
```

#### 5.1.3 if let模式匹配

`if let` 是 `match` 的简化形式，用于单一模式匹配。

```rust
fn main() {
    // 处理 Option
    let some_value = Some(7);
    
    // 使用 if let
    if let Some(x) = some_value {
        println!("值是: {}", x);  // 值是: 7
    }
    
    // 等价的 match
    match some_value {
        Some(x) => println!("match 值是: {}", x),  // match 值是: 7
        None => {},
    }
    
    // if let 带 else
    let opt: Option<i32> = None;
    if let Some(value) = opt {
        println!("有值: {}", value);
    } else {
        println!("没有值");  // 没有值
    }
    
    // 处理 Result
    let result: Result<i32, &str> = Ok(100);
    if let Ok(num) = result {
        println!("成功: {}", num);  // 成功: 100
    }
    
    // 解构枚举
    enum Message {
        Move { x: i32, y: i32 },
        Write(String),
    }
    
    let msg = Message::Move { x: 10, y: 20 };
    if let Message::Move { x, y } = msg {
        println!("移动到: ({}, {})", x, y);  // 移动到: (10, 20)
    }
    
    // if let 链式调用
    let config_max = Some(3u8);
    if let Some(max) = config_max {
        println!("最大值: {}", max);  // 最大值: 3
    }
}
```

#### 5.1.4 嵌套if与逻辑运算

```rust
fn main() {
    // 嵌套 if
    let number = 15;
    if number > 0 {
        if number % 2 == 0 {
            println!("正偶数");
        } else {
            println!("正奇数");  // 正奇数
        }
    }
    
    // 使用逻辑运算符简化
    if number > 0 && number % 2 == 0 {
        println!("正偶数(简化)");
    } else if number > 0 {
        println!("正奇数(简化)");  // 正奇数(简化)
    }
    
    // 逻辑 OR
    let age = 25;
    let has_permission = true;
    if age >= 18 || has_permission {
        println!("允许访问");  // 允许访问
    }
    
    // 逻辑 NOT
    let is_valid = true;
    if !is_valid {
        println!("无效");
    } else {
        println!("有效");  // 有效
    }
    
    // 复杂条件
    let score = 85;
    let attendance = 0.9;
    if score >= 60 && attendance >= 0.8 {
        println!("通过课程");  // 通过课程
    }
}
```

### 5.2 match - 模式匹配

#### 5.2.1 基本match语法

`match` 是 Rust 强大的模式匹配表达式，必须覆盖所有可能情况。

```rust
fn main() {
    // 基本 match
    let number = 2;
    match number {
        1 => println!("一"),
        2 => println!("二"),  // 二
        3 => println!("三"),
        _ => println!("其他"),
    }
    
    // match 表达式返回值
    let digit = match number {
        1 => "one",
        2 => "two",  // 匹配这个
        3 => "three",
        _ => "other",
    };
    println!("数字: {}", digit);  // 数字: two
    
    // 多个模式
    let x = 5;
    match x {
        1 | 2 => println!("一或二"),
        3 | 4 | 5 => println!("三、四或五"),  // 三、四或五
        _ => println!("其他"),
    }
    
    // 范围匹配
    let age = 25;
    match age {
        0..=12 => println!("儿童"),
        13..=19 => println!("青少年"),
        20..=60 => println!("成年"),  // 成年
        _ => println!("老年"),
    }
}
```

#### 5.2.2 解构匹配

`match` 可以解构复杂数据结构。

```rust
fn main() {
    // 元组解构
    let pair = (0, -2);
    match pair {
        (0, y) => println!("x是0，y是{}", y),  // x是0，y是-2
        (x, 0) => println!("x是{}，y是0", x),
        _ => println!("默认情况"),
    }
    
    // 枚举解构
    enum Message {
        Quit,
        Move { x: i32, y: i32 },
        Write(String),
    }
    
    let msg = Message::Move { x: 10, y: 20 };
    match msg {
        Message::Quit => println!("退出"),
        Message::Move { x, y } => {
            println!("移动到: ({}, {})", x, y);  // 移动到: (10, 20)
        }
        Message::Write(text) => println!("文本: {}", text),
    }
    
    // 结构体解构
    struct Point {
        x: i32,
        y: i32,
    }
    
    let point = Point { x: 0, y: 7 };
    match point {
        Point { x: 0, y } => println!("在y轴上: {}", y),  // 在y轴上: 7
        Point { x, y: 0 } => println!("在x轴上: {}", x),
        Point { x, y } => println!("任意点: ({}, {})", x, y),
    }
}
```

#### 5.2.3 守卫条件

`match` 可以添加额外的 `if` 条件（守卫）。

```rust
fn main() {
    let number = 4;
    
    // match 守卫
    match number {
        n if n < 0 => println!("负数"),
        n if n == 0 => println!("零"),
        n if n % 2 == 0 => println!("正偶数"),  // 正偶数
        _ => println!("正奇数"),
    }
    
    // 复杂守卫
    let pair = (2, -2);
    match pair {
        (x, y) if x == y => println!("相等"),
        (x, y) if x + y == 0 => println!("互为相反数"),  // 互为相反数
        (x, y) if x > y => println!("x大于y"),
        _ => println!("其他"),
    }
    
    // Option 带守卫
    let some_num = Some(10);
    match some_num {
        Some(x) if x < 5 => println!("小于5: {}", x),
        Some(x) if x < 15 => println!("小于15: {}", x),  // 小于15: 10
        Some(x) => println!("其他: {}", x),
        None => println!("None"),
    }
}
```

#### 5.2.4 @绑定

使用 `@` 可以在模式匹配时绑定值。

```rust
fn main() {
    let age = 25;
    
    // @ 绑定
    match age {
        n @ 0..=12 => println!("儿童: {} 岁", n),
        n @ 13..=19 => println!("青少年: {} 岁", n),
        n @ 20..=60 => println!("成年: {} 岁", n),  // 成年: 25 岁
        n => println!("老年: {} 岁", n),
    }
    
    // 枚举中的 @ 绑定
    enum Message {
        Hello { id: i32 },
    }
    
    let msg = Message::Hello { id: 5 };
    match msg {
        Message::Hello { id: id_variable @ 3..=7 } => {
            println!("ID 在范围内: {}", id_variable);  // ID 在范围内: 5
        }
        Message::Hello { id } => {
            println!("ID: {}", id);
        }
    }
}
```

### 5.3 loop - 无限循环

#### 5.3.1 基本loop语法

`loop` 创建无限循环，必须显式使用 `break` 退出。

```rust
fn main() {
    let mut counter = 0;
    
    // 基本 loop
    loop {
        counter += 1;
        println!("计数: {}", counter);
        
        if counter == 3 {
            break;  // 退出循环
        }
    }
    // 计数: 1
    // 计数: 2
    // 计数: 3
    
    // loop 返回值
    let mut num = 0;
    let result = loop {
        num += 1;
        
        if num == 10 {
            break num * 2;  // 从 loop 返回值
        }
    };
    println!("结果: {}", result);  // 结果: 20
}
```

#### 5.3.2 循环标签

使用标签可以在嵌套循环中指定 `break`/`continue` 的目标。

```rust
fn main() {
    let mut count = 0;
    
    // 循环标签
    'outer: loop {
        println!("外层循环");
        
        'inner: loop {
            count += 1;
            println!("  内层: {}", count);
            
            if count == 2 {
                break 'inner;  // 退出内层
            }
            
            if count == 5 {
                break 'outer;  // 退出外层
            }
        }
        
        if count >= 5 {
            break;
        }
    }
    // 外层循环
    //   内层: 1
    //   内层: 2
    // 外层循环
    //   内层: 3
}
```

### 5.4 while - 条件循环

#### 5.4.1 基本while语法

`while` 在条件为真时重复执行。

```rust
fn main() {
    // 基本 while
    let mut number = 3;
    while number != 0 {
        println!("{}!", number);
        number -= 1;
    }
    println!("发射!");
    // 3!
    // 2!
    // 1!
    // 发射!
    
    // 复杂条件
    let mut count = 0;
    let mut sum = 0;
    while count < 5 && sum < 20 {
        sum += count;
        count += 1;
        println!("count: {}, sum: {}", count, sum);
    }
    // count: 1, sum: 0
    // count: 2, sum: 1
    // count: 3, sum: 3
    // count: 4, sum: 6
    // count: 5, sum: 10
}
```

#### 5.4.2 while let条件循环

`while let` 在模式匹配成功时循环。

```rust
fn main() {
    let mut stack = vec![1, 2, 3];
    
    // while let 解构
    while let Some(top) = stack.pop() {
        println!("弹出: {}", top);
    }
    // 弹出: 3
    // 弹出: 2
    // 弹出: 1
    
    println!("栈已空");
}
```

### 5.5 for - 迭代循环

#### 5.5.1 基本for语法

`for` 遍历迭代器中的元素。

```rust
fn main() {
    // 遍历数组
    let array = [10, 20, 30, 40, 50];
    for element in array {
        println!("值: {}", element);
    }
    // 值: 10
    // 值: 20
    // 值: 30
    // 值: 40
    // 值: 50
    
    // 范围遍历
    for number in 1..4 {
        println!("数字: {}", number);
    }
    // 数字: 1
    // 数字: 2
    // 数字: 3
    
    // 包含结束的范围
    for n in 1..=3 {
        println!("n: {}", n);
    }
    // n: 1
    // n: 2
    // n: 3
}
```

#### 5.5.2 迭代器方法

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    // 遍历引用
    for item in &v {
        println!("引用: {}", item);
    }
    println!("v 仍可用: {:?}", v);  // v 仍可用: [1, 2, 3, 4, 5]
    
    // 遍历可变引用
    let mut v2 = vec![1, 2, 3];
    for item in &mut v2 {
        *item *= 2;
    }
    println!("修改后: {:?}", v2);  // 修改后: [2, 4, 6]
    
    // 索引遍历
    let data = ["a", "b", "c"];
    for (index, value) in data.iter().enumerate() {
        println!("索引 {}: {}", index, value);
    }
    // 索引 0: a
    // 索引 1: b
    // 索引 2: c
}
```

### 5.6 break - 退出循环

#### 5.6.1 基本break用法

`break` 用于立即退出循环。

```rust
fn main() {
    // 基本 break
    let mut count = 0;
    loop {
        count += 1;
        if count == 5 {
            break;
        }
        println!("计数: {}", count);
    }
    // 计数: 1
    // 计数: 2
    // 计数: 3
    // 计数: 4
    
    // break 返回值
    let result = loop {
        count += 1;
        if count == 10 {
            break count;
        }
    };
    println!("最终: {}", result);  // 最终: 10
}
```

#### 5.6.2 带标签的break

```rust
fn main() {
    'outer: for i in 0..3 {
        for j in 0..3 {
            if i == 1 && j == 1 {
                break 'outer;  // 退出外层循环
            }
            println!("({}, {})", i, j);
        }
    }
    // (0, 0)
    // (0, 1)
    // (0, 2)
    // (1, 0)
}
```

### 5.7 continue - 跳过本次循环

#### 5.7.1 基本continue用法

`continue` 跳过当前迭代，继续下一次循环。

```rust
fn main() {
    // 跳过偶数
    for i in 1..=5 {
        if i % 2 == 0 {
            continue;  // 跳过偶数
        }
        println!("奇数: {}", i);
    }
    // 奇数: 1
    // 奇数: 3
    // 奇数: 5
    
    // 带标签的 continue
    'outer: for i in 0..3 {
        for j in 0..3 {
            if j == 1 {
                continue 'outer;  // 跳到外层下一次
            }
            println!("({}, {})", i, j);
        }
    }
    // (0, 0)
    // (1, 0)
    // (2, 0)
}
```

---

## 六、模块系统相关关键字

### 6.1 mod - 模块定义

#### 6.1.1 内联模块

`mod` 用于定义模块，组织代码结构。

```rust
// 内联模块定义
mod greetings {
    pub fn hello() {
        println!("你好!");  // 你好!
    }
    
    pub fn goodbye() {
        println!("再见!");  // 再见!
    }
    
    // 私有函数
    fn secret() {
        println!("秘密函数");
    }
}

fn main() {
    // 调用模块中的公开函数
    greetings::hello();
    greetings::goodbye();
    
    // greetings::secret();  // 错误：私有函数
}
```

#### 6.1.2 嵌套模块

```rust
mod outer {
    pub mod inner {
        pub fn function() {
            println!("内部函数");  // 内部函数
        }
        
        pub fn call_helper() {
            helper();
        }
        
        fn helper() {
            println!("辅助函数");  // 辅助函数
        }
    }
    
    pub fn outer_function() {
        println!("外部函数");  // 外部函数
        inner::function();
    }
}

fn main() {
    outer::inner::function();
    outer::outer_function();
    outer::inner::call_helper();
}
```

#### 6.1.3 文件模块

模块可以定义在单独的文件中。

```rust
// 主文件 main.rs
// 声明模块（会查找 my_module.rs 或 my_module/mod.rs）
// mod my_module;

fn main() {
    // 使用文件中定义的模块
    // my_module::public_function();
    println!("文件模块示例说明：");
    println!("1. 创建 my_module.rs 文件");
    println!("2. 在 main.rs 中用 mod my_module; 声明");
    println!("3. 使用 my_module::function() 调用");
}

// my_module.rs 文件内容示例：
// pub fn public_function() {
//     println!("公开函数");
// }
```

### 6.2 use - 引入路径

#### 6.2.1 基本use语法

`use` 将路径引入作用域，简化调用。

```rust
mod my_mod {
    pub fn function1() {
        println!("函数1");  // 函数1
    }
    
    pub fn function2() {
        println!("函数2");  // 函数2
    }
}

fn main() {
    // 不使用 use
    my_mod::function1();
    my_mod::function2();
    
    // 使用 use 简化
    use my_mod::function1;
    function1();  // 直接调用
    
    // 引入多个项
    use my_mod::{function1 as f1, function2 as f2};
    f1();
    f2();
}
```

#### 6.2.2 use的不同形式

```rust
mod collections {
    pub mod vector {
        pub fn new_vec() -> Vec<i32> {
            vec![1, 2, 3]
        }
    }
    
    pub mod hashmap {
        use std::collections::HashMap;
        pub fn new_map() -> HashMap<String, i32> {
            HashMap::new()
        }
    }
}

fn main() {
    // 完整路径
    let v1 = collections::vector::new_vec();
    println!("v1: {:?}", v1);  // v1: [1, 2, 3]
    
    // use 引入模块
    use collections::vector;
    let v2 = vector::new_vec();
    println!("v2: {:?}", v2);  // v2: [1, 2, 3]
    
    // use 引入函数
    use collections::vector::new_vec;
    let v3 = new_vec();
    println!("v3: {:?}", v3);  // v3: [1, 2, 3]
    
    // glob 导入（不推荐）
    // use collections::vector::*;
}
```

#### 6.2.3 use as重命名

```rust
mod math {
    pub fn add(a: i32, b: i32) -> i32 { a + b }
}

fn main() {
    // 重命名避免冲突
    use math::add as math_add;
    
    fn add(a: i32, b: i32) -> i32 {
        a + b + 1
    }
    
    println!("本地add: {}", add(1, 2));  // 本地add: 4
    println!("math_add: {}", math_add(1, 2));  // math_add: 3
}
```

### 6.3 pub - 公开可见性

#### 6.3.1 基本pub用法

`pub` 使项对外部可见。

```rust
mod my_module {
    // 公开函数
    pub fn public_function() {
        println!("公开");  // 公开
        private_function();
    }
    
    // 私有函数
    fn private_function() {
        println!("私有");  // 私有
    }
    
    // 公开结构体
    pub struct PublicStruct {
        pub public_field: i32,
        private_field: i32,
    }
    
    impl PublicStruct {
        pub fn new(value: i32) -> Self {
            PublicStruct {
                public_field: value,
                private_field: value * 2,
            }
        }
    }
}

fn main() {
    my_module::public_function();
    
    let s = my_module::PublicStruct::new(10);
    println!("公开字段: {}", s.public_field);  // 公开字段: 10
    // println!("{}", s.private_field);  // 错误：私有字段
}
```

#### 6.3.2 pub(crate)限制可见性

```rust
mod parent {
    pub(crate) fn crate_function() {
        println!("crate 内可见");  // crate 内可见
    }
    
    pub(super) fn super_function() {
        println!("父模块可见");
    }
    
    pub(in crate::parent) fn in_path_function() {
        println!("指定路径可见");
    }
}

fn main() {
    parent::crate_function();  // 在同一 crate 中可访问
    // parent::super_function();  // 错误：仅父模块可见
}
```

### 6.4 crate - Crate根

#### 6.4.1 crate关键字

`crate` 表示当前 crate 的根模块。

```rust
mod sub_module {
    pub fn function() {
        // 使用 crate 从根开始引用
        crate::root_function();
    }
}

fn root_function() {
    println!("根函数");  // 根函数
}

fn main() {
    sub_module::function();
    
    // crate::root_function() 等价于直接调用
    crate::root_function();
    root_function();
}
```

### 6.5 super - 父模块

#### 6.5.1 super关键字

`super` 引用父模块的项。

```rust
fn parent_function() {
    println!("父级函数");  // 父级函数
}

mod child {
    pub fn call_parent() {
        // 使用 super 访问父模块
        super::parent_function();
    }
    
    pub fn another() {
        println!("子模块函数");  // 子模块函数
    }
}

fn main() {
    child::call_parent();
    child::another();
}
```

### 6.6 self - 当前模块

#### 6.6.1 self关键字

`self` 引用当前模块。

```rust
mod my_mod {
    pub fn function() {
        println!("模块函数");  // 模块函数
    }
    
    pub fn caller() {
        // 使用 self 引用当前模块
        self::function();
        
        // 等价于直接调用
        function();
    }
}

fn main() {
    my_mod::caller();
    
    // use self 用法
    use my_mod::function;
    function();  // 模块函数
}
```

### 6.7 as - 重命名与类型转换

#### 6.7.1 导入重命名

```rust
mod module1 {
    pub fn process() {
        println!("模块1处理");  // 模块1处理
    }
}

mod module2 {
    pub fn process() {
        println!("模块2处理");  // 模块2处理
    }
}

fn main() {
    // 使用 as 避免命名冲突
    use module1::process as process1;
    use module2::process as process2;
    
    process1();
    process2();
}
```

#### 6.7.2 类型转换

```rust
fn main() {
    // 数值类型转换
    let a = 255u8;
    let b = a as i32;
    println!("u8 to i32: {}", b);  // u8 to i32: 255
    
    let c = 1000i32;
    let d = c as u8;  // 截断
    println!("i32 to u8: {}", d);  // i32 to u8: 232
    
    // 指针转换
    let x = 5;
    let ptr = &x as *const i32;
    println!("指针: {:?}", ptr);  // 指针: 0x...
}
```

---

已完成第五章和第六章！现在文档包含：
✅ 第一到四章
✅ 第五章：控制流关键字（完整）
✅ 第六章：模块系统关键字（完整）

还需继续补充第七至十七章及附录。是否继续？

## 七、Trait与泛型相关关键字

### 7.1 trait - 特征定义

#### 7.1.1 基本trait定义

`trait` 定义共享行为的接口，类似于其他语言的接口或抽象类。

```rust
// 定义 trait
trait Greet {
    fn greet(&self) -> String;
}

// 为类型实现 trait
struct Person {
    name: String,
}

impl Greet for Person {
    fn greet(&self) -> String {
        format!("你好，我是 {}", self.name)
    }
}

struct Dog {
    name: String,
}

impl Greet for Dog {
    fn greet(&self) -> String {
        format!("汪汪！我是 {}", self.name)
    }
}

fn main() {
    let person = Person {
        name: String::from("张三"),
    };
    let dog = Dog {
        name: String::from("小白"),
    };
    
    println!("{}", person.greet());  // 你好，我是 张三
    println!("{}", dog.greet());     // 汪汪！我是 小白
}
```

#### 7.1.2 默认实现

trait 可以提供方法的默认实现。

```rust
trait Summary {
    // 没有默认实现的方法
    fn summarize_author(&self) -> String;
    
    // 有默认实现的方法
    fn summarize(&self) -> String {
        format!("（阅读更多来自 {}...）", self.summarize_author())
    }
}

struct Article {
    title: String,
    author: String,
}

impl Summary for Article {
    fn summarize_author(&self) -> String {
        self.author.clone()
    }
    
    // 使用默认实现，不需要重写 summarize
}

struct Tweet {
    username: String,
    content: String,
}

impl Summary for Tweet {
    fn summarize_author(&self) -> String {
        format!("@{}", self.username)
    }
    
    // 重写默认实现
    fn summarize(&self) -> String {
        format!("{}: {}", self.username, self.content)
    }
}

fn main() {
    let article = Article {
        title: String::from("Rust教程"),
        author: String::from("李四"),
    };
    
    let tweet = Tweet {
        username: String::from("rust_user"),
        content: String::from("学习Rust"),
    };
    
    println!("{}", article.summarize());
    // （阅读更多来自 李四...）
    
    println!("{}", tweet.summarize());
    // rust_user: 学习Rust
}
```

#### 7.1.3 trait作为参数

trait 可以用于函数参数，实现多态。

```rust
trait Display {
    fn display(&self) -> String;
}

struct Circle {
    radius: f64,
}

impl Display for Circle {
    fn display(&self) -> String {
        format!("圆，半径: {}", self.radius)
    }
}

struct Rectangle {
    width: f64,
    height: f64,
}

impl Display for Rectangle {
    fn display(&self) -> String {
        format!("矩形，宽: {}，高: {}", self.width, self.height)
    }
}

// impl Trait 语法
fn print_display(item: &impl Display) {
    println!("{}", item.display());
}

// trait bound 语法（等价）
fn print_display_bound<T: Display>(item: &T) {
    println!("{}", item.display());
}

fn main() {
    let circle = Circle { radius: 5.0 };
    let rect = Rectangle { width: 10.0, height: 20.0 };
    
    print_display(&circle);  // 圆，半径: 5
    print_display(&rect);    // 矩形，宽: 10，高: 20
    
    print_display_bound(&circle);  // 圆，半径: 5
    print_display_bound(&rect);    // 矩形，宽: 10，高: 20
}
```

#### 7.1.4 trait继承

trait 可以继承其他 trait。

```rust
trait Animal {
    fn name(&self) -> String;
}

trait Mammal: Animal {
    fn give_birth(&self);
}

struct Cat {
    name: String,
}

impl Animal for Cat {
    fn name(&self) -> String {
        self.name.clone()
    }
}

impl Mammal for Cat {
    fn give_birth(&self) {
        println!("{} 生了小猫", self.name());
    }
}

fn main() {
    let cat = Cat {
        name: String::from("花花"),
    };
    
    println!("动物名: {}", cat.name());  // 动物名: 花花
    cat.give_birth();  // 花花 生了小猫
}
```

### 7.2 impl - 实现块

#### 7.2.1 为类型实现方法

`impl` 用于实现类型的方法或 trait。

```rust
struct Point {
    x: i32,
    y: i32,
}

// 实现方法
impl Point {
    // 关联函数（类似静态方法）
    fn new(x: i32, y: i32) -> Self {
        Point { x, y }
    }
    
    // 方法（需要 &self）
    fn distance_from_origin(&self) -> f64 {
        ((self.x.pow(2) + self.y.pow(2)) as f64).sqrt()
    }
    
    // 可变方法
    fn move_by(&mut self, dx: i32, dy: i32) {
        self.x += dx;
        self.y += dy;
    }
}

fn main() {
    let mut p = Point::new(3, 4);
    println!("点: ({}, {})", p.x, p.y);  // 点: (3, 4)
    
    let dist = p.distance_from_origin();
    println!("距离原点: {:.2}", dist);  // 距离原点: 5.00
    
    p.move_by(1, 1);
    println!("移动后: ({}, {})", p.x, p.y);  // 移动后: (4, 5)
}
```

#### 7.2.2 实现trait

```rust
trait Area {
    fn area(&self) -> f64;
}

struct Circle {
    radius: f64,
}

struct Square {
    side: f64,
}

// 为 Circle 实现 Area trait
impl Area for Circle {
    fn area(&self) -> f64 {
        std::f64::consts::PI * self.radius * self.radius
    }
}

// 为 Square 实现 Area trait
impl Area for Square {
    fn area(&self) -> f64 {
        self.side * self.side
    }
}

fn main() {
    let circle = Circle { radius: 5.0 };
    let square = Square { side: 4.0 };
    
    println!("圆面积: {:.2}", circle.area());  // 圆面积: 78.54
    println!("正方形面积: {}", square.area());  // 正方形面积: 16
}
```

#### 7.2.3 泛型impl

```rust
struct Container<T> {
    value: T,
}

// 为所有类型实现
impl<T> Container<T> {
    fn new(value: T) -> Self {
        Container { value }
    }
    
    fn get(&self) -> &T {
        &self.value
    }
}

// 只为特定类型实现
impl Container<i32> {
    fn double(&self) -> i32 {
        self.value * 2
    }
}

fn main() {
    let int_container = Container::new(42);
    let str_container = Container::new("hello");
    
    println!("整数: {}", int_container.get());  // 整数: 42
    println!("字符串: {}", str_container.get());  // 字符串: hello
    
    // 只有 i32 类型有 double 方法
    println!("翻倍: {}", int_container.double());  // 翻倍: 84
    // str_container.double();  // 错误！没有这个方法
}
```

### 7.3 where - 约束子句

#### 7.3.1 基本where子句

`where` 用于指定泛型约束，提高代码可读性。

```rust
use std::fmt::Display;

// 不使用 where：约束复杂时难读
fn print_pair<T: Display + Clone, U: Display + Clone>(t: &T, u: &U) {
    println!("t: {}, u: {}", t, u);
}

// 使用 where：更清晰
fn print_pair_where<T, U>(t: &T, u: &U)
where
    T: Display + Clone,
    U: Display + Clone,
{
    println!("t: {}, u: {}", t, u);
}

fn main() {
    let num = 42;
    let text = "hello";
    
    print_pair(&num, &text);  // t: 42, u: hello
    print_pair_where(&num, &text);  // t: 42, u: hello
}
```

#### 7.3.2 复杂约束

```rust
use std::fmt::Debug;

// 多个约束
fn complex_function<T, U>(t: T, u: U) -> i32
where
    T: Display + Clone + Debug,
    U: Clone + Debug,
{
    println!("t: {:?}, u: {:?}", t, u);
    42
}

// 关联类型约束
trait Iterator2 {
    type Item;
    fn next(&mut self) -> Option<Self::Item>;
}

fn process<I>(iter: I)
where
    I: Iterator2,
    I::Item: Debug,  // 关联类型约束
{
    println!("Processing iterator");
}

fn main() {
    let result = complex_function(42, "test");
    // t: 42, u: "test"
    println!("结果: {}", result);  // 结果: 42
}
```

### 7.4 dyn - trait对象

#### 7.4.1 动态分发

`dyn` 用于创建 trait 对象，实现运行时多态。

```rust
trait Shape {
    fn area(&self) -> f64;
}

struct Circle {
    radius: f64,
}

impl Shape for Circle {
    fn area(&self) -> f64 {
        3.14159 * self.radius * self.radius
    }
}

struct Rectangle {
    width: f64,
    height: f64,
}

impl Shape for Rectangle {
    fn area(&self) -> f64 {
        self.width * self.height
    }
}

fn main() {
    // 动态分发：使用 Box<dyn Trait>
    let shapes: Vec<Box<dyn Shape>> = vec![
        Box::new(Circle { radius: 5.0 }),
        Box::new(Rectangle { width: 3.0, height: 4.0 }),
    ];
    
    for (i, shape) in shapes.iter().enumerate() {
        println!("形状{} 面积: {:.2}", i + 1, shape.area());
    }
    // 形状1 面积: 78.54
    // 形状2 面积: 12.00
}
```

#### 7.4.2 trait对象安全

不是所有 trait 都可以作为 trait 对象。

```rust
// 对象安全的 trait
trait ObjectSafe {
    fn method(&self);
}

// 不对象安全的 trait（有泛型方法）
trait NotObjectSafe {
    fn generic_method<T>(&self, value: T);
}

struct MyType;

impl ObjectSafe for MyType {
    fn method(&self) {
        println!("对象安全方法");  // 对象安全方法
    }
}

fn main() {
    // 可以使用 dyn
    let obj: Box<dyn ObjectSafe> = Box::new(MyType);
    obj.method();
    
    // 不能使用 dyn
    // let obj2: Box<dyn NotObjectSafe> = Box::new(MyType);  // 错误！
    
    println!("对象安全规则：");
    println!("1. 方法不能返回 Self");
    println!("2. 方法不能有泛型参数");
}
```

---

## 八、所有权与生命周期相关关键字

### 8.1 ref - 模式中的引用

#### 8.1.1 模式匹配中的ref

`ref` 在模式匹配中创建引用而非移动值。

```rust
fn main() {
    let s = String::from("hello");
    
    // 不使用 ref：移动所有权
    // let value = s;  // s 被移动
    // println!("{}", s);  // 错误！
    
    // 使用 ref：创建引用
    let ref r = s;  // r 是 &String
    println!("原始值: {}", s);  // 原始值: hello
    println!("引用: {}", r);      // 引用: hello
    
    // match 中使用 ref
    let opt = Some(String::from("world"));
    match opt {
        Some(ref value) => {
            println!("引用值: {}", value);  // 引用值: world
        }
        None => println!("None"),
    }
    // opt 仍可用
    println!("opt: {:?}", opt);  // opt: Some("world")
}
```

#### 8.1.2 ref mut可变引用

```rust
fn main() {
    let mut num = 42;
    
    // ref mut 创建可变引用
    let ref mut r = num;
    *r += 1;
    println!("修改后: {}", num);  // 修改后: 43
    
    // 在 match 中使用
    let mut opt = Some(vec![1, 2, 3]);
    match opt {
        Some(ref mut vec) => {
            vec.push(4);
            println!("修改后: {:?}", vec);  // 修改后: [1, 2, 3, 4]
        }
        None => {}
    }
    println!("opt: {:?}", opt);  // opt: Some([1, 2, 3, 4])
}
```

#### 8.1.3 ref与&的区别

```rust
fn main() {
    let s = String::from("hello");
    
    // 使用 &：匹配引用
    let opt1 = Some(&s);
    match opt1 {
        Some(value) => println!("& 匹配: {}", value),  // & 匹配: hello
        None => {},
    }
    
    // 使用 ref：创建引用
    let opt2 = Some(s);
    match opt2 {
        Some(ref value) => println!("ref 创建: {}", value),  // ref 创建: hello
        None => {},
    }
    
    // 对比示例
    let x = 5;
    
    // & 用于获取引用
    let r1 = &x;
    
    // ref 用于模式匹配
    let ref r2 = x;
    
    println!("& 方式: {}", r1);    // & 方式: 5
    println!("ref 方式: {}", r2);  // ref 方式: 5
}
```

### 8.2 生命周期注解

#### 8.2.1 生命周期语法

生命周期注解使用单引号 `'` 开始，告诉编译器引用的有效范围。

```rust
// 不需要生命周期注解的情况
fn simple(s: &str) -> &str {
    s  // 返回的引用与输入相同
}

// 需要生命周期注解
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}

fn main() {
    let s1 = "short";
    let s2 = "longer string";
    
    let result = longest(s1, s2);
    println!("最长的: {}", result);  // 最长的: longer string
    
    // 生命周期约束
    let string1 = String::from("long string");
    {
        let string2 = String::from("xyz");
        let result = longest(string1.as_str(), string2.as_str());
        println!("内部结果: {}", result);  // 内部结果: long string
    }
    // string2 已销毁，result 也不再有效
}
```

#### 8.2.2 结构体中的生命周期

结构体包含引用时需要生命周期注解。

```rust
// 带生命周期的结构体
struct Book<'a> {
    title: &'a str,
    author: &'a str,
}

impl<'a> Book<'a> {
    fn new(title: &'a str, author: &'a str) -> Self {
        Book { title, author }
    }
    
    fn get_title(&self) -> &str {
        self.title
    }
}

fn main() {
    let title = String::from("Rust编程");
    let author = String::from("李明");
    
    let book = Book::new(&title, &author);
    println!("书名: {}", book.get_title());  // 书名: Rust编程
    println!("作者: {}", book.author);      // 作者: 李明
}
```

#### 8.2.3 多个生命周期参数

```rust
// 不同的生命周期
fn complex<'a, 'b>(x: &'a str, y: &'b str) -> &'a str {
    // 返回类型仅与 'a 相关
    x
}

// 生命周期约束
fn with_constraint<'a, 'b: 'a>(x: &'a str, y: &'b str) -> &'a str {
    // 'b 必须至少与 'a 一样长
    if x.len() > y.len() { x } else { y }
}

fn main() {
    let s1 = "first";
    let s2 = "second string";
    
    let result1 = complex(s1, s2);
    println!("complex: {}", result1);  // complex: first
    
    let result2 = with_constraint(s1, s2);
    println!("with_constraint: {}", result2);  // with_constraint: second string
}
```

#### 8.2.4 'static生命周期

`'static` 是特殊的生命周期，表示整个程序执行期间。

```rust
// 字符串字面量有 'static 生命周期
fn get_message() -> &'static str {
    "Hello, world!"  // 存储在二进制文件中
}

static GLOBAL: &str = "全局常量";

fn main() {
    let msg = get_message();
    println!("{}", msg);  // Hello, world!
    
    println!("{}", GLOBAL);  // 全局常量
    
    // 'static 并不意味着不可变
    let s: &'static str = "静态字符串";
    println!("{}", s);  // 静态字符串
    
    // 与 trait 对象结合
    fn print_it(input: impl std::fmt::Display + 'static) {
        println!("{}", input);
    }
    
    print_it(42);  // 42
    print_it("静态文本");  // 静态文本
}
```

---

## 九、不安全代码相关关键字

### 9.1 unsafe - 不安全块

#### 9.1.1 unsafe基础

`unsafe` 允许执行五种不安全操作：解引用原始指针、调用不安全函数、访问可变静态变量、实现不安全trait、访问union字段。

```rust
fn main() {
    let mut num = 5;
    
    // 创建原始指针
    let r1 = &num as *const i32;
    let r2 = &mut num as *mut i32;
    
    // 解引用原始指针需要 unsafe
    unsafe {
        println!("r1: {}", *r1);  // r1: 5
        
        *r2 = 10;
        println!("r2: {}", *r2);  // r2: 10
    }
    
    println!("num: {}", num);  // num: 10
}
```

#### 9.1.2 unsafe函数

```rust
// 定义 unsafe 函数
unsafe fn dangerous() {
    println!("不安全操作");  // 不安全操作
}

// 带指针操作的 unsafe 函数
unsafe fn write_ptr(ptr: *mut i32, value: i32) {
    *ptr = value;
}

fn main() {
    // 调用 unsafe 函数需要 unsafe 块
    unsafe {
        dangerous();
    }
    
    let mut x = 42;
    let ptr = &mut x as *mut i32;
    
    unsafe {
        write_ptr(ptr, 100);
    }
    
    println!("x: {}", x);  // x: 100
}
```

#### 9.1.3 访问可变静态变量

```rust
// 可变静态变量
static mut COUNTER: u32 = 0;

fn increment_counter() {
    unsafe {
        COUNTER += 1;
    }
}

fn main() {
    increment_counter();
    increment_counter();
    increment_counter();
    
    unsafe {
        println!("COUNTER: {}", COUNTER);  // COUNTER: 3
    }
    
    println!("警告：可变静态变量不是线程安全的！");
}
```

#### 9.1.4 unsafe trait

```rust
// unsafe trait
unsafe trait UnsafeTrait {
    fn unsafe_method(&self);
}

struct MyType;

// 实现 unsafe trait 也需要 unsafe
unsafe impl UnsafeTrait for MyType {
    fn unsafe_method(&self) {
        println!("unsafe trait 方法");  // unsafe trait 方法
    }
}

fn main() {
    let obj = MyType;
    obj.unsafe_method();
    
    println!("unsafe trait 用于标记实现者需要保证的不变量");
}
```

---

已完成第七、八、九章！现在文档包含：

✅ 第一至六章
✅ 第七章：Trait与泛型关键字（trait、impl、where、dyn）
✅ 第八章：所有权与生命周期关键字（ref、生命周期注解）
✅ 第九章：不安全代码关键字（unsafe）

还需继续补充第十至十七章及附录。是否继续？

## 十、异步编程相关关键字

### 10.1 async - 异步函数与块

#### 10.1.1 async fn异步函数

`async fn` 定义异步函数，返回实现 `Future` trait 的类型。

```rust
// 注意：以下示例需要异步运行时（如 tokio）
// 在学习阶段可以先理解概念

// 异步函数定义
async fn say_hello() {
    println!("你好！");  // 你好！
}

async fn get_number() -> i32 {
    42
}

async fn fetch_data(id: u32) -> String {
    // 模拟异步操作
    format!("数据{}", id)
}

fn main() {
    // 概念演示
    println!("async fn 定义异步函数");
    println!("async fn say_hello() -> impl Future<Output = ()>");
    println!("async fn get_number() -> impl Future<Output = i32>");
    println!("异步函数不会立即执行，需要 .await 或者执行器");
    
    // 实际运行需要异步运行时，例如：
    // #[tokio::main]
    // async fn main() {
    //     say_hello().await;
    //     let num = get_number().await;
    //     println!("Number: {}", num);
    // }
}
```

#### 10.1.2 async块

`async` 块创建匿名的 Future。

```rust
use std::future::Future;

fn main() {
    // async 块创建 Future
    let future = async {
        println!("异步块执行");
        42
    };
    
    println!("Future 类型说明：");
    println!("async {{ ... }} 返回 impl Future<Output = T>");
    
    // async 块与变量捕获
    let x = 10;
    let async_block = async {
        println!("x 的值: {}", x);  // 捕获外部变量
    };
    
    // async move 块
    let y = String::from("hello");
    let async_move_block = async move {
        println!("y: {}", y);  // 移动 y 的所有权
    };
    // println!("{}", y);  // 错误：y 已被移动
    
    println!("异步块概念演示完成");
}
```

#### 10.1.3 async trait方法

```rust
// 异步 trait（需要 async-trait 库或 Rust 1.75+）
trait DataFetcher {
    async fn fetch(&self) -> String;
}

struct MyFetcher;

impl DataFetcher for MyFetcher {
    async fn fetch(&self) -> String {
        String::from("数据")
    }
}

fn main() {
    println!("async trait 用法说明：");
    println!("1. Rust 1.75+ 原生支持 async fn in trait");
    println!("2. 更早版本需要 async-trait crate");
    println!("3. async trait 方法返回 Future");
}
```

### 10.2 await - 等待Future完成

#### 10.2.1 .await语法

`.await` 用于等待 Future 完成，只能在 async 上下文中使用。

```rust
// 概念演示
async fn fetch_user(id: u32) -> String {
    // 模拟网络请求
    format!("用户{}", id)
}

async fn process_user(id: u32) {
    // 使用 .await 等待结果
    let user = fetch_user(id).await;
    println!("处理: {}", user);  // 处理: 用户1
}

fn main() {
    println!(".await 用法说明：");
    println!("1. .await 只能在 async fn 或 async 块中使用");
    println!("2. .await 不会阻塞线程，会让出执行权");
    println!("3. .await 后获得 Future 的输出结果");
    
    // 实际使用示例（需要异步运行时）：
    // #[tokio::main]
    // async fn main() {
    //     process_user(1).await;
    // }
}
```

#### 10.2.2 顺序和并发

```rust
// 模拟异步函数
async fn task1() -> i32 {
    println!("任务1开始");
    // 模拟耗时操作
    println!("任务1完成");
    1
}

async fn task2() -> i32 {
    println!("任务2开始");
    println!("任务2完成");
    2
}

async fn sequential_example() {
    // 顺序执行
    let r1 = task1().await;
    let r2 = task2().await;
    println!("顺序结果: {} + {} = {}", r1, r2, r1 + r2);
}

async fn concurrent_example() {
    // 并发执行（需要 tokio::join! 或类似工具）
    // let (r1, r2) = tokio::join!(task1(), task2());
    println!("并发执行可以同时运行多个任务");
}

fn main() {
    println!("顺序 vs 并发：");
    println!("- 顺序：let x = f1().await; let y = f2().await;");
    println!("- 并发：let (x, y) = tokio::join!(f1(), f2());");
}
```

#### 10.2.3 错误处理

```rust
async fn may_fail() -> Result<i32, String> {
    // 模拟可能失败的操作
    Ok(42)
}

async fn handle_errors() {
    // 使用 ? 运算符
    match may_fail().await {
        Ok(value) => println!("成功: {}", value),  // 成功: 42
        Err(e) => println!("错误: {}", e),
    }
    
    // 或者使用 ?
    // let result = may_fail().await?;
}

fn main() {
    println!("async 函数中的错误处理：");
    println!("1. 可以返回 Result<T, E>");
    println!("2. 可以使用 ? 运算符");
    println!("3. .await 后再处理 Result");
}
```

---

## 十一、外部接口相关关键字

### 11.1 extern - 外部块和函数

#### 11.1.1 声明外部函数

`extern` 用于 FFI（外部函数接口），与 C 语言交互。

```rust
// 声明外部 C 函数
extern "C" {
    // C 标准库函数
    fn abs(input: i32) -> i32;
    fn sqrt(input: f64) -> f64;
    fn strlen(s: *const u8) -> usize;
}

fn main() {
    // 调用外部函数需要 unsafe
    unsafe {
        let result = abs(-42);
        println!("绝对值: {}", result);  // 绝对值: 42
        
        let root = sqrt(16.0);
        println!("平方根: {}", root);  // 平方根: 4
        
        let text = b"hello\0";
        let len = strlen(text.as_ptr());
        println!("字符串长度: {}", len);  // 字符串长度: 5
    }
}
```

#### 11.1.2 定义供C调用的函数

```rust
// 定义可以被 C 代码调用的函数
#[no_mangle]  // 禁止名称修饰
pub extern "C" fn add_numbers(a: i32, b: i32) -> i32 {
    a + b
}

#[no_mangle]
pub extern "C" fn multiply(a: i32, b: i32) -> i32 {
    a * b
}

fn main() {
    // 在 Rust 中调用
    let sum = add_numbers(5, 3);
    let product = multiply(4, 6);
    
    println!("和: {}", sum);       // 和: 8
    println!("积: {}", product);  // 积: 24
    
    println!("\n这些函数可以被 C 代码调用：");
    println!("extern int add_numbers(int a, int b);");
}
```

#### 11.1.3 extern crate

`extern crate` 曾用于引入外部 crate（Rust 2018+ 已不需要）。

```rust
// Rust 2015 风格（旧语法）
// extern crate serde;
// extern crate rand;

// Rust 2018+ 风格（新语法，推荐）
// 直接 use，不需要 extern crate
// use serde::{Serialize, Deserialize};

fn main() {
    println!("extern crate 历史：");
    println!("- Rust 2015: 必须使用 extern crate");
    println!("- Rust 2018+: 自动引入，不需要 extern crate");
    println!("- 例外：proc-macro crate 仍可能需要");
}
```

#### 11.1.4 ABI规范

```rust
// 不同ABI规范
extern "C" fn c_abi_function() {
    println!("C ABI");  // C ABI
}

extern "system" fn system_abi_function() {
    println!("System ABI");  // System ABI
}

// Rust ABI（默认）
extern "Rust" fn rust_abi_function() {
    println!("Rust ABI");  // Rust ABI
}

fn main() {
    c_abi_function();
    system_abi_function();
    rust_abi_function();
    
    println!("\n常用ABI：");
    println!("- C: 标准C ABI");
    println!("- system: Windows上Win32 API，其他系统为C");
    println!("- Rust: Rust默认ABI（不稳定）");
}
```

---

## 十二、特殊值与类型相关

### 12.1 true/false - 布尔字面量

#### 12.1.1 布尔类型

`true` 和 `false` 是布尔类型的字面值。

```rust
fn main() {
    // 布尔字面量
    let is_true = true;
    let is_false = false;
    
    println!("true: {}", is_true);    // true: true
    println!("false: {}", is_false);  // false: false
    
    // 逻辑运算
    println!("true && false: {}", true && false);  // true && false: false
    println!("true || false: {}", true || false);  // true || false: true
    println!("!true: {}", !true);                  // !true: false
    
    // 条件表达式
    if true {
        println!("这总是执行");  // 这总是执行
    }
    
    if false {
        println!("这永不执行");
    } else {
        println!("这总是执行");  // 这总是执行
    }
}
```

#### 12.1.2 布尔转换

```rust
fn main() {
    // 布尔转换
    let num = 5;
    let is_positive = num > 0;  // 比较返回bool
    println!("是正数: {}", is_positive);  // 是正数: true
    
    // as 转换
    let true_as_int = true as i32;
    let false_as_int = false as i32;
    println!("true as i32: {}", true_as_int);    // true as i32: 1
    println!("false as i32: {}", false_as_int);  // false as i32: 0
    
    // Option/Result 检查
    let opt: Option<i32> = Some(42);
    println!("is_some: {}", opt.is_some());  // is_some: true
    println!("is_none: {}", opt.is_none());  // is_none: false
    
    // 注意：Rust不允许整数自动转为bool
    // if 1 { }  // 错误！必须是bool
    if num != 0 {
        println!("正确的判断方式");  // 正确的判断方式
    }
}
```

### 12.2 Self/self

#### 12.2.1 self参数

`self` 是方法的第一个参数，表示当前实例。

```rust
struct Counter {
    count: i32,
}

impl Counter {
    // 不可变引用
    fn get(&self) -> i32 {
        self.count
    }
    
    // 可变引用
    fn increment(&mut self) {
        self.count += 1;
    }
    
    // 消耗self
    fn consume(self) -> i32 {
        println!("消耗Counter");  // 消耗Counter
        self.count
    }
}

fn main() {
    let mut counter = Counter { count: 0 };
    
    println!("初始: {}", counter.get());  // 初始: 0
    
    counter.increment();
    counter.increment();
    println!("增加后: {}", counter.get());  // 增加后: 2
    
    let final_count = counter.consume();
    println!("最终: {}", final_count);  // 最终: 2
    // counter.get();  // 错误！counter已被消耗
}
```

#### 12.2.2 Self类型

`Self` 是当前类型的别名。

```rust
struct Point {
    x: i32,
    y: i32,
}

impl Point {
    // Self 等价于 Point
    fn new(x: i32, y: i32) -> Self {
        Self { x, y }  // 等价于 Point { x, y }
    }
    
    fn clone_point(&self) -> Self {
        Self {
            x: self.x,
            y: self.y,
        }
    }
}

trait Buildable {
    fn build() -> Self;  // Self 指实现类型
}

impl Buildable for Point {
    fn build() -> Self {
        Point { x: 0, y: 0 }
    }
}

fn main() {
    let p1 = Point::new(3, 4);
    let p2 = p1.clone_point();
    
    println!("p1: ({}, {})", p1.x, p1.y);  // p1: (3, 4)
    println!("p2: ({}, {})", p2.x, p2.y);  // p2: (3, 4)
    
    let p3 = Point::build();
    println!("p3: ({}, {})", p3.x, p3.y);  // p3: (0, 0)
}
```

### 12.3 _下划线

#### 12.3.1 忽略值

`_` 用于忽略不需要的值。

```rust
fn main() {
    // 忽略变量
    let _ = 5;  // 不会产生未使用警告
    
    // 忽略函数返回值
    let _ = vec![1, 2, 3];
    
    // 模式匹配中忽略
    let (x, _, z) = (1, 2, 3);
    println!("x: {}, z: {}", x, z);  // x: 1, z: 3
    
    // match 中的默认分支
    let number = 5;
    match number {
        1 => println!("one"),
        2 => println!("two"),
        _ => println!("other"),  // other
    }
    
    // 结构体解构
    struct Point { x: i32, y: i32, z: i32 }
    let point = Point { x: 1, y: 2, z: 3 };
    let Point { x, .. } = point;  // 忽略其余字段
    println!("x: {}", x);  // x: 1
}
```

#### 12.3.2 _开头的标识符

```rust
fn main() {
    // 以_开头的变量不会产生未使用警告
    let _unused = 42;
    let _x = 5;
    
    println!("但仍然可以使用：{}", _x);  // 但仍然可以使用：5
    
    // 函数参数
    fn _helper(_param: i32) {
        println!("辅助函数");  // 辅助函数
    }
    
    _helper(10);
}
```

---

已完成第十、十一、十二章！现在文档包含：

✅ 第一至九章
✅ 第十章：异步编程关键字（async、await）
✅ 第十一章：外部接口关键字（extern）
✅ 第十二章：特殊值与类型（true/false、Self/self、_）

还需继续补充第十三至十七章及附录。是否继续？

## 十三、保留关键字

### 13.1 保留关键字概述

保留关键字是 Rust 预留供未来使用的关键字，目前没有功能但不能用作标识符。

```rust
fn main() {
    // 以下关键字是保留的，不能使用
    
    // let abstract = 5;  // 错误！abstract 是保留关键字
    // let become = 10;   // 错误！become 是保留关键字
    // let box = 20;      // 错误！box 是保留关键字
    
    println!("保留关键字列表：");
    println!("abstract, become, box, do, final");
    println!("macro, override, priv, typeof, unsized");
    println!("virtual, yield, try");
    
    println!("\n这些关键字为未来功能预留。");
}
```

### 13.2 部分保留关键字详解

#### 13.2.1 abstract

预留用于抽象类或特征（目前未实现）。

```rust
fn main() {
    println!("abstract - 抽象关键字（预留）");
    println!("可能用途：定义抽象类或trait");
    println!("目前使用 trait 实现类似功能");
    
    // 现在的替代方法：使用 trait
    trait Shape {
        fn area(&self) -> f64;  // 抽象方法
    }
    
    struct Circle { radius: f64 }
    impl Shape for Circle {
        fn area(&self) -> f64 {
            3.14159 * self.radius * self.radius
        }
    }
    
    let circle = Circle { radius: 5.0 };
    println!("\n圆面积: {:.2}", circle.area());  // 圆面积: 78.54
}
```

#### 13.2.2 box

预留用于堆分配（部分功能已通过 `Box<T>` 实现）。

```rust
fn main() {
    println!("box - 堆分配关键字（部分实现）");
    println!("目前使用 Box<T> 类型");
    
    // 使用 Box 进行堆分配
    let boxed_value = Box::new(42);
    println!("\n堆上的值: {}", boxed_value);  // 堆上的值: 42
    
    // 递归类型
    enum List {
        Cons(i32, Box<List>),
        Nil,
    }
    
    use List::{Cons, Nil};
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
    println!("链表创建成功");
}
```

#### 13.2.3 do

预留用于循环结构（目前未实现）。

```rust
fn main() {
    println!("do - 循环关键字（预留）");
    println!("可能用途：do-while 循环");
    println!("目前使用 loop 模拟");
    
    // 模拟 do-while
    let mut count = 0;
    loop {
        count += 1;
        println!("  执行: {}", count);
        
        if count >= 3 {
            break;
        }
    }
    // 执行: 1
    // 执行: 2
    // 执行: 3
}
```

#### 13.2.4 yield

预留用于生成器（目前未实现）。

```rust
fn main() {
    println!("yield - 生成器关键字（预留）");
    println!("可能用途：生成器函数");
    println!("目前使用迭代器 trait");
    
    // 现在的替代方法：迭代器
    struct Counter {
        count: i32,
        max: i32,
    }
    
    impl Iterator for Counter {
        type Item = i32;
        
        fn next(&mut self) -> Option<Self::Item> {
            if self.count < self.max {
                self.count += 1;
                Some(self.count)
            } else {
                None
            }
        }
    }
    
    let mut counter = Counter { count: 0, max: 3 };
    println!("\n迭代器输出：");
    while let Some(n) = counter.next() {
        println!("  {}", n);
    }
    // 1
    // 2
    // 3
}
```

---

## 十四、弱关键字

### 14.1 弱关键字概述

弱关键字在特定上下文中作为关键字，其他情况下可以作为标识符使用。

```rust
fn main() {
    println!("弱关键字列表：");
    println!("union - 联合体类型");
    println!("'static - 静态生命周期");
    println!("dyn - trait 对象");
    
    println!("\n弱关键字的特点：");
    println!("- 在特定位置是关键字");
    println!("- 其他位置可作标识符");
}
```

### 14.2 union关键字

在类型定义中是关键字，其他地方可以作标识符。

```rust
// union 作为关键字定义联合体
union MyUnion {
    i: i32,
    f: f32,
}

fn main() {
    // union 作为变量名（弱关键字特性）
    let union = 42;  // 可以作为普通标识符
    println!("union 变量: {}", union);  // union 变量: 42
    
    // 使用联合体
    let mut u = MyUnion { i: 10 };
    unsafe {
        println!("union 类型的i: {}", u.i);  // union 类型的i: 10
        
        u.f = 3.14;
        println!("union 类型的f: {}", u.f);  // union 类型的f: 3.14
    }
}
```

### 14.3 'static生命周期

在生命周期位置是关键字，其他位置可作标识符。

```rust
// 'static 作为生命周期关键字
static GLOBAL: &'static str = "全局常量";

fn get_str() -> &'static str {
    "static string"
}

fn main() {
    println!("'static 生命周期: {}", GLOBAL);
    // 'static 生命周期: 全局常量
    
    println!("函数返回: {}", get_str());
    // 函数返回: static string
    
    // 可以用 r#static 作为标识符
    let r#static = "identifier";
    println!("r#static: {}", r#static);  // r#static: identifier
}
```

### 14.4 dyn关键字

在 trait 对象位置是关键字。

```rust
trait Animal {
    fn speak(&self);
}

struct Dog;
impl Animal for Dog {
    fn speak(&self) {
        println!("汪汪");  // 汪汪
    }
}

struct Cat;
impl Animal for Cat {
    fn speak(&self) {
        println!("喵喵");  // 喵喵
    }
}

fn main() {
    // dyn 作为 trait 对象关键字
    let animals: Vec<Box<dyn Animal>> = vec![
        Box::new(Dog),
        Box::new(Cat),
    ];
    
    for animal in &animals {
        animal.speak();
    }
    
    // dyn 可以用 r#dyn 作为标识符
    let r#dyn = "dynamic";
    println!("r#dyn: {}", r#dyn);  // r#dyn: dynamic
}
```

---

## 十五、特定标识符

### 15.1 macro_rules!

#### 15.1.1 声明式宏

`macro_rules!` 用于定义声明式宏。

```rust
// 定义简单宏
macro_rules! say_hello {
    () => {
        println!("你好！");  // 你好！
    };
}

// 带参数的宏
macro_rules! create_func {
    ($func_name:ident) => {
        fn $func_name() {
            println!("Function {} called", stringify!($func_name));
        }
    };
}

// 可变参数宏
macro_rules! my_vec {
    ( $( $x:expr ),* ) => {
        {
            let mut temp_vec = Vec::new();
            $(
                temp_vec.push($x);
            )*
            temp_vec
        }
    };
}

create_func!(foo);
create_func!(bar);

fn main() {
    say_hello();
    
    foo();  // Function foo called
    bar();  // Function bar called
    
    let v = my_vec![1, 2, 3, 4];
    println!("Vector: {:?}", v);  // Vector: [1, 2, 3, 4]
}
```

#### 15.1.2 宏模式匹配

```rust
macro_rules! calculate {
    // 加法
    (add $a:expr, $b:expr) => {
        $a + $b
    };
    // 乘法
    (mul $a:expr, $b:expr) => {
        $a * $b
    };
    // 多个操作
    (eval $e:expr) => {
        $e
    };
}

fn main() {
    let sum = calculate!(add 10, 20);
    println!("10 + 20 = {}", sum);  // 10 + 20 = 30
    
    let product = calculate!(mul 5, 6);
    println!("5 * 6 = {}", product);  // 5 * 6 = 30
    
    let result = calculate!(eval 2 + 3 * 4);
    println!("2 + 3 * 4 = {}", result);  // 2 + 3 * 4 = 14
}
```

### 15.2 $crate

`$crate` 在宏中引用当前 crate。

```rust
macro_rules! use_crate_path {
    () => {
        // $crate 引用当前 crate 根
        println!("Using $crate for hygiene");
    };
}

fn main() {
    use_crate_path!();  // Using $crate for hygiene
    
    println!("$crate 用法说明：");
    println!("- 在宏中引用当前 crate");
    println!("- 避免名称冲突");
    println!("- 保证宏卫生");
}
```

### 15.3 cfg!和cfg属性

#### 15.3.1 cfg!宏

`cfg!` 在运行时检查配置。

```rust
fn main() {
    // cfg! 返回 bool
    if cfg!(target_os = "windows") {
        println!("当前系统：Windows");
    } else if cfg!(target_os = "linux") {
        println!("当前系统：Linux");
    } else if cfg!(target_os = "macos") {
        println!("当前系统：macOS");
    }
    
    // 检查特性
    if cfg!(feature = "my_feature") {
        println!("启用了 my_feature");
    } else {
        println!("未启用 my_feature");  // 未启用 my_feature
    }
    
    // 检查debug模式
    if cfg!(debug_assertions) {
        println!("当前为 Debug 模式");
    } else {
        println!("当前为 Release 模式");
    }
}
```

#### 15.3.2 cfg属性

```rust
// 条件编译
#[cfg(target_os = "windows")]
fn platform_specific() {
    println!("Windows 特定代码");
}

#[cfg(target_os = "linux")]
fn platform_specific() {
    println!("Linux 特定代码");
}

#[cfg(not(target_os = "windows"))]
fn other_platform() {
    println!("非Windows平台");
}

#[cfg(debug_assertions)]
fn debug_only() {
    println!("Debug 模式专用");
}

fn main() {
    platform_specific();
    
    #[cfg(not(target_os = "windows"))]
    other_platform();
    
    #[cfg(debug_assertions)]
    debug_only();
}
```

### 15.4 其他特殊标识符

#### 15.4.1 生命周期参数

```rust
// 'a, 'b 等生命周期标识符
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

fn main() {
    let s1 = "hello";
    let s2 = "world!";
    
    let result = longest(s1, s2);
    println!("最长: {}", result);  // 最长: world!
    
    println!("\n生命周期标识符：");
    println!("- 以单引号 ' 开始");
    println!("- 后跟小写字母");
    println!("- 如: 'a, 'b, 'static");
}
```

#### 15.4.2 循环标签

```rust
fn main() {
    // 循环标签以单引号开始
    'outer: for i in 0..3 {
        'inner: for j in 0..3 {
            if i == 1 && j == 1 {
                break 'outer;  // 退出外层
            }
            println!("({}, {})", i, j);
        }
    }
    // (0, 0)
    // (0, 1)
    // (0, 2)
    // (1, 0)
    
    println!("\n循环标签：");
    println!("- 以单引号 ' 开始");
    println!("- 后跟标识符名");
    println!("- 用于 break/continue 指定目标");
}
```

---

已完成第十三、十四、十五章！现在文档包含：

✅ 第一至十二章
✅ 第十三章：保留关键字（abstract、box、do、yield等）
✅ 第十四章：弱关键字（union、'static、dyn）
✅ 第十五章：特定标识符（macro_rules!、$crate、cfg）

还需继续补充第十六、十七章和附录。是否继续？

## 十六、运算符与符号

### 16.1 ::路径分隔符

`::` 用于路径分隔，访问模块、类型和关联项。

```rust
mod my_module {
    pub struct MyStruct;
    
    impl MyStruct {
        pub fn associated_function() {
            println!("关联函数");  // 关联函数
        }
    }
    
    pub mod nested {
        pub fn nested_func() {
            println!("嵌套函数");  // 嵌套函数
        }
    }
}

fn main() {
    // 访问模块中的项
    my_module::MyStruct::associated_function();
    
    // 访问嵌套模块
    my_module::nested::nested_func();
    
    // 访问标准库
    let v = std::vec::Vec::<i32>::new();
    println!("Vector: {:?}", v);  // Vector: []
    
    // 从根开始
    let s = ::std::string::String::from("hello");
    println!("String: {}", s);  // String: hello
}
```

### 16.2 ->返回类型

`->` 用于函数的返回类型声明。

```rust
// 基本返回类型
fn add(a: i32, b: i32) -> i32 {
    a + b
}

// 多个返回值（元组）
fn divide(a: i32, b: i32) -> (i32, i32) {
    (a / b, a % b)
}

// Result 返回类型
fn safe_divide(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        Err(String::from("除数为零"))
    } else {
        Ok(a / b)
    }
}

// 闭包返回类型
fn get_adder() -> impl Fn(i32) -> i32 {
    |x| x + 1
}

fn main() {
    println!("5 + 3 = {}", add(5, 3));  // 5 + 3 = 8
    
    let (q, r) = divide(17, 5);
    println!("17 / 5 = {} 余 {}", q, r);  // 17 / 5 = 3 余 2
    
    match safe_divide(10, 2) {
        Ok(result) => println!("10 / 2 = {}", result),  // 10 / 2 = 5
        Err(e) => println!("错误: {}", e),
    }
    
    let adder = get_adder();
    println!("adder(5) = {}", adder(5));  // adder(5) = 6
}
```

### 16.3 =>匹配臂

`=>` 用于 match 表达式中分隔模式和代码。

```rust
fn main() {
    let number = 3;
    
    // match 中使用 =>
    let description = match number {
        1 => "一",
        2 => "二",
        3 => "三",  // 匹配这个
        _ => "其他",
    };
    println!("数字: {}", description);  // 数字: 三
    
    // 带块的匹配臂
    let result = match number {
        1 | 2 => {
            println!("小数字");
            "small"
        }
        3..=10 => {
            println!("中等数字");  // 中等数字
            "medium"
        }
        _ => "large",
    };
    println!("大小: {}", result);  // 大小: medium
}
```

### 16.4 ?错误传播

`?` 用于错误传播，简化 Result/Option 处理。

```rust
use std::fs::File;
use std::io::{self, Read};

// 使用 ? 传播错误
fn read_file(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;  // 失败时自动返回 Err
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}

// Option 中使用 ?
fn get_first_char(s: Option<&str>) -> Option<char> {
    s?.chars().next()
}

fn main() {
    // Result 示例
    match read_file("test.txt") {
        Ok(content) => println!("文件内容: {}", content),
        Err(e) => println!("读取错误: {}", e),
        // 读取错误: ...
    }
    
    // Option 示例
    let text = Some("hello");
    match get_first_char(text) {
        Some(ch) => println!("首字符: {}", ch),  // 首字符: h
        None => println!("无字符"),
    }
    
    let empty: Option<&str> = None;
    match get_first_char(empty) {
        Some(ch) => println!("首字符: {}", ch),
        None => println!("无字符"),  // 无字符
    }
}
```

### 16.5 ..范围

`..` 和 `..=` 用于创建范围。

```rust
fn main() {
    // 不包含结束
    for i in 0..5 {
        print!("{} ", i);  // 0 1 2 3 4
    }
    println!();
    
    // 包含结束
    for i in 0..=5 {
        print!("{} ", i);  // 0 1 2 3 4 5
    }
    println!();
    
    // 数组切片
    let arr = [1, 2, 3, 4, 5];
    let slice = &arr[1..4];  // [2, 3, 4]
    println!("slice: {:?}", slice);  // slice: [2, 3, 4]
    
    // match 中的范围
    let age = 25;
    match age {
        0..=12 => println!("儿童"),
        13..=19 => println!("青少年"),
        20..=60 => println!("成年"),  // 成年
        _ => println!("老年"),
    }
}
```

---

## 十七、综合应用示例

### 17.1 结合多个关键字

一个综合示例，展示多个关键字的配合使用。

```rust
// 使用 trait, impl, where, dyn
trait Shape {
    fn area(&self) -> f64;
    fn name(&self) -> &str;
}

// 使用 struct, pub, impl
pub struct Circle {
    pub radius: f64,
}

impl Circle {
    pub fn new(radius: f64) -> Self {
        Self { radius }
    }
}

impl Shape for Circle {
    fn area(&self) -> f64 {
        std::f64::consts::PI * self.radius * self.radius
    }
    
    fn name(&self) -> &str {
        "Circle"
    }
}

pub struct Rectangle {
    pub width: f64,
    pub height: f64,
}

impl Shape for Rectangle {
    fn area(&self) -> f64 {
        self.width * self.height
    }
    
    fn name(&self) -> &str {
        "Rectangle"
    }
}

// 使用 fn, dyn, Vec, Box
fn print_shapes(shapes: Vec<Box<dyn Shape>>) {
    // 使用 for, let, if
    for (i, shape) in shapes.iter().enumerate() {
        let area = shape.area();
        println!("{}: {} - 面积: {:.2}", i + 1, shape.name(), area);
        
        if area > 50.0 {
            println!("  -> 大型形状");
        }
    }
}

fn main() {
    // 使用 let, mut, vec!, Box::new
    let shapes: Vec<Box<dyn Shape>> = vec![
        Box::new(Circle::new(5.0)),
        Box::new(Rectangle { width: 10.0, height: 8.0 }),
        Box::new(Circle::new(3.0)),
    ];
    
    print_shapes(shapes);
    // 1: Circle - 面积: 78.54
    //   -> 大型形状
    // 2: Rectangle - 面积: 80.00
    //   -> 大型形状
    // 3: Circle - 面积: 28.27
}
```

### 17.2 错误处理实践

```rust
use std::fs::File;
use std::io::{self, Read};

// 使用 enum, struct, impl, Result, ?
enum ConfigError {
    IoError(io::Error),
    ParseError(String),
}

impl From<io::Error> for ConfigError {
    fn from(error: io::Error) -> Self {
        ConfigError::IoError(error)
    }
}

struct Config {
    host: String,
    port: u16,
}

impl Config {
    fn load(path: &str) -> Result<Self, ConfigError> {
        let mut file = File::open(path)?;  // 使用 ?
        let mut contents = String::new();
        file.read_to_string(&mut contents)?;
        
        // 简化的解析逻辑
        let config = Config {
            host: String::from("localhost"),
            port: 8080,
        };
        
        Ok(config)
    }
}

fn main() {
    // 使用 match
    match Config::load("config.txt") {
        Ok(config) => {
            println!("配置加载成功:");
            println!("  Host: {}", config.host);
            println!("  Port: {}", config.port);
        }
        Err(ConfigError::IoError(e)) => {
            println!("文件错误: {}", e);  // 文件错误: ...
        }
        Err(ConfigError::ParseError(e)) => {
            println!("解析错误: {}", e);
        }
    }
}
```

### 17.3 并发编程示例

```rust
use std::thread;
use std::sync::{Arc, Mutex};

fn main() {
    // 使用 let, mut, Arc, Mutex
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];
    
    // 使用 for, move, thread::spawn
    for i in 0..3 {
        let counter_clone = Arc::clone(&counter);
        
        let handle = thread::spawn(move || {
            let mut num = counter_clone.lock().unwrap();
            *num += 1;
            println!("线程 {} 增加计数器", i);
        });
        
        handles.push(handle);
    }
    
    // 等待所有线程完成
    for handle in handles {
        handle.join().unwrap();
    }
    
    println!("\n最终计数: {}", *counter.lock().unwrap());
    // 线程 0 增加计数器
    // 线程 1 增加计数器
    // 线程 2 增加计数器
    // 最终计数: 3
}
```

---

## 附录

### 附录A：关键字快速查询表

#### A.1 严格关键字（当前使用中）

| 关键字   | 分类   | 作用        | 示例                      |
| -------- | ------ | ----------- | ------------------------- |
| let      | 变量   | 变量绑定    | `let x = 5;`              |
| mut      | 变量   | 可变性      | `let mut x = 5;`          |
| const    | 常量   | 常量声明    | `const MAX: i32 = 100;`   |
| static   | 常量   | 静态变量    | `static GLOBAL: i32 = 0;` |
| fn       | 函数   | 函数定义    | `fn add(a: i32) -> i32`   |
| return   | 函数   | 返回值      | `return 42;`              |
| if       | 控制流 | 条件分支    | `if x > 0 { }`            |
| else     | 控制流 | 否则分支    | `if x > 0 { } else { }`   |
| match    | 控制流 | 模式匹配    | `match x { ... }`         |
| loop     | 循环   | 无限循环    | `loop { }`                |
| while    | 循环   | 条件循环    | `while x < 10 { }`        |
| for      | 循环   | 迭代循环    | `for i in 0..10 { }`      |
| break    | 循环   | 退出循环    | `break;`                  |
| continue | 循环   | 跳过本次    | `continue;`               |
| struct   | 类型   | 结构体      | `struct Point { x: i32 }` |
| enum     | 类型   | 枚举        | `enum Color { Red }`      |
| trait    | Trait  | 特征定义    | `trait Draw { }`          |
| impl     | 实现   | 实现块      | `impl MyType { }`         |
| mod      | 模块   | 模块定义    | `mod my_mod { }`          |
| pub      | 可见性 | 公开        | `pub fn f() { }`          |
| use      | 导入   | 引入路径    | `use std::io;`            |
| as       | 转换   | 重命名/转换 | `use foo as bar;`         |
| unsafe   | 安全   | 不安全代码  | `unsafe { }`              |
| async    | 异步   | 异步函数    | `async fn f() { }`        |
| await    | 异步   | 等待Future  | `f().await`               |
| move     | 闭包   | 移动语义    | `move \|x\| x + 1`        |
| where    | 泛型   | 约束子句    | `where T: Debug`          |
| ref      | 模式   | 引用绑定    | `let ref x = 5;`          |
| type     | 类型   | 类型别名    | `type Result<T> = ...`    |

#### A.2 保留关键字（未来使用）

| 关键字   | 预期用途     |
| -------- | ------------ |
| abstract | 抽象类/trait |
| become   | 类型转换     |
| box      | 堆分配语法   |
| do       | do-while循环 |
| final    | 不可重写     |
| macro    | 宏系统       |
| override | 重写方法     |
| priv     | 私有可见性   |
| typeof   | 类型查询     |
| unsized  | 动态大小类型 |
| virtual  | 虚函数       |
| yield    | 生成器       |
| try      | 异常处理     |

### 附录B：关键字学习路线图

```
基础入门
    │
    ├── 变量与数据：let, mut, const, static
    │
    ├── 类型定义：struct, enum, type, union
    │
    ├── 函数：fn, return, move
    │
    └── 控制流：if, match, loop, while, for, break, continue

进阶学习
    │
    ├── 模块系统：mod, use, pub, crate, super, self, as
    │
    ├── Trait与泛型：trait, impl, where, dyn
    │
    └── 生命周期：ref, '生命周期注解, 'static

高级特性
    │
    ├── 不安全代码：unsafe
    │
    ├── 异步编程：async, await
    │
    ├── FFI：extern
    │
    └── 宏系统：macro_rules!, cfg
```

### 附录C：常见错误与解决

#### C.1 所有权错误

```rust
fn main() {
    // 错误：移动后使用
    // let s = String::from("hello");
    // let s2 = s;
    // println!("{}", s);  // 错误！s 已被移动
    
    // 正确：使用借用
    let s = String::from("hello");
    let s2 = &s;  // 借用而非移动
    println!("{}, {}", s, s2);  // hello, hello
}
```

#### C.2 可变性错误

```rust
fn main() {
    // 错误：修改不可变变量
    // let x = 5;
    // x = 6;  // 错误！x 是不可变的
    
    // 正确：使用 mut
    let mut x = 5;
    x = 6;
    println!("x = {}", x);  // x = 6
}
```

#### C.3 生命周期错误

```rust
fn main() {
    // 错误：悬垂引用
    // let r;
    // {
    //     let x = 5;
    //     r = &x;
    // }  // x 在这里销毁
    // println!("{}", r);  // 错误！r 引用无效数据
    
    // 正确：确保引用有效
    let x = 5;
    let r = &x;
    println!("{}", r);  // 5
}
```

### 附录D：学习资源推荐

1. **官方文档**
   - The Rust Programming Language (The Book)
   - Rust by Example
   - Rust Reference

2. **在线学习**
   - Rustlings 练习
   - Rust Playground
   - Exercism Rust Track

3. **进阶资源**
   - The Rustonomicon (Unsafe Rust)
   - Rust Async Book
   - Rust Design Patterns

---

## 结语

恭喜您完成了 Rust 关键字与特定标识符的系统学习！

**主要内容总结：**

1. ✅ **基础关键字**：掌握变量、数据类型、函数和控制流
2. ✅ **模块系统**：理解代码组织和可见性控制
3. ✅ **Trait与泛型**：学会抽象和代码复用
4. ✅ **所有权与生命周期**：Rust核心特性
5. ✅ **高级特性**：不安全代码、异步编程和FFI

**下一步建议：**

- 通过实际项目巩固所学知识
- 阅读优秀的 Rust 开源项目
- 参与 Rust 社区讨论和贡献
- 持续关注 Rust 的新特性和最佳实践

祝您在 Rust 编程之路上不断进步！🦀