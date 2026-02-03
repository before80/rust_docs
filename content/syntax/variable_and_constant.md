+++
title = "变量和常量"
date = 2026-01-21T16:49:57+08:00
weight = 10
type = "docs"
description = ""
isCJKLanguage = true
draft = false

+++

# Rust 变量和常量

## 一、基础概念

### 1.1 变量的本质

#### 1.1.1 什么是变量

变量是程序中用于存储数据的**命名存储位置**。在Rust中，变量是一个标识符，它与内存中的某个位置相关联，用于保存程序运行时需要使用的数据。

变量的三个核心要素：

- **名称**：用于在代码中引用该变量
- **类型**：决定变量可以存储什么类型的数据以及占用多少内存
- **值**：变量当前存储的数据

```rust
fn main() {
    // 声明一个名为 age 的变量，类型为 i32，值为 25
    let age: i32 = 25;
    println!("年龄是: {}", age);  // 年龄是: 25
    
    // 类型推断：编译器自动推断类型
    let name = "张三";  // 类型推断为 &str
    println!("姓名是: {}", name);  // 姓名是: 张三
}
```

#### 1.1.2 变量绑定（Variable Binding）的概念

Rust使用"**绑定**"（binding）这个术语来描述变量与值之间的关系，而不是传统的"赋值"（assignment）。这是因为在Rust中，`let` 语句实际上是将一个值**绑定**到一个名称上。

```txt
┌─────────────────────────────────────────────────────────────┐
│                     变量绑定示意图                           │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│    let x = 5;                                               │
│                                                             │
│    ┌───────┐         绑定关系          ┌───────────┐       │
│    │   x   │ ─────────────────────────▶│  值: 5    │       │
│    │(变量名)│                           │ 类型: i32 │       │
│    └───────┘                           │ 内存位置  │       │
│                                        └───────────┘       │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

绑定与赋值的区别：

- **绑定**：创建变量名与值之间的关联关系
- **赋值**：修改已存在变量的值

```rust
fn main() {
    // 这是绑定：创建新的变量名与值的关联
    let x = 5;
    println!("x 绑定到值: {}", x);  // x 绑定到值: 5
    
    // 再次使用 let 是新的绑定（遮蔽），不是赋值
    let x = 10;
    println!("x 重新绑定到值: {}", x);  // x 重新绑定到值: 10
    
    // 可变变量才能进行赋值操作
    let mut y = 20;
    println!("y 初始值: {}", y);  // y 初始值: 20
    y = 30;  // 这是赋值：修改 y 的值
    println!("y 赋值后: {}", y);  // y 赋值后: 30
}
```

#### 1.1.3 变量与内存的关系

变量在内存中占据一定的空间，不同类型的变量占用不同大小的内存：

| 类型              | 大小（字节） | 说明                       |
| ----------------- | ------------ | -------------------------- |
| `i8` / `u8`       | 1            | 8位整数                    |
| `i16` / `u16`     | 2            | 16位整数                   |
| `i32` / `u32`     | 4            | 32位整数                   |
| `i64` / `u64`     | 8            | 64位整数                   |
| `i128` / `u128`   | 16           | 128位整数                  |
| `isize` / `usize` | 4 或 8       | 指针大小（32位或64位系统） |
| `f32`             | 46.1.3       | 32位浮点数                 |
| `f64`             | 8            | 64位浮点数                 |
| `bool`            | 1            | 布尔值                     |
| `char`            | 4            | Unicode标量值（32位）      |

```rust
fn main() {
    // 使用 std::mem::size_of_val 查看变量占用的内存大小
    let a: i8 = 10;
    let b: i32 = 100;
    let c: i64 = 1000;
    let d: f64 = 3.14;
    let e: bool = true;
    let f: char = '中';
    
    println!("i8 占用 {} 字节", std::mem::size_of_val(&a));   // i8 占用 1 字节
    println!("i32 占用 {} 字节", std::mem::size_of_val(&b));  // i32 占用 4 字节
    println!("i64 占用 {} 字节", std::mem::size_of_val(&c));  // i64 占用 8 字节
    println!("f64 占用 {} 字节", std::mem::size_of_val(&d));  // f64 占用 8 字节
    println!("bool 占用 {} 字节", std::mem::size_of_val(&e)); // bool 占用 1 字节
    println!("char 占用 {} 字节", std::mem::size_of_val(&f)); // char 占用 4 字节
}
```

#### 1.1.4 Rust变量与其他语言变量的区别

| 特性         | Rust       | C/C++                                           | Java       | Python     |
| ------------ | ---------- | ----------------------------------------------- | ---------- | ---------- |
| 默认可变性   | 不可变     | 可变                                            | 可变       | 可变       |
| 类型系统     | 静态强类型 | **C 和 C++ 都是静态类型语言**（编译时确定类型） | 静态强类型 | 动态强类型 |
| 空值         | Option<T>  | NULL/nullptr                                    | null       | None       |
| 内存管理     | 所有权系统 | 手动/RAII                                       | 垃圾回收   | 垃圾回收   |
| 变量遮蔽     | 支持       | 支持                                            | 不支持     | 支持       |
| 未初始化变量 | 编译错误   | 未定义行为                                      | 编译错误   | 运行时错误 |

```rust
fn main() {
    // Rust 特有的变量特性展示
    
    // 1. 默认不可变
    let x = 5;
    // x = 6;  // 编译错误！
    
    // 2. 必须显式声明可变
    let mut y = 5;
    y = 6;  // OK
    println!("y = {}", y);  // y = 6
    
    // 3. 没有 null，使用 Option
    let maybe_value: Option<i32> = Some(42);
    match maybe_value {
        Some(v) => println!("值是: {}", v),  // 值是: 42
        None => println!("没有值"),
    }
    
    // 4. 变量遮蔽可以改变类型
    let spaces = "   ";
    println!("spaces 是字符串: {}", spaces);  // spaces 是字符串:    
    let spaces = spaces.len();
    println!("spaces 是数字: {}", spaces);    // spaces 是数字: 3
}
```

---

### 1.2 常量的本质

#### 1.2.1 什么是常量

常量是在编译时就确定值且**永远不会改变**的值。在Rust中，常量使用 `const` 关键字声明，必须显式标注类型，且必须使用常量表达式初始化。

```rust
// 全局常量
const MAX_POINTS: u32 = 100_000;
const PI: f64 = 3.141592653589793;
const APP_NAME: &str = "My Rust App";

fn main() {
    println!("最大点数: {}", MAX_POINTS);  // 最大点数: 100000
    println!("圆周率: {}", PI);            // 圆周率: 3.141592653589793
    println!("应用名称: {}", APP_NAME);    // 应用名称: My Rust App
    
    // 常量也可以在函数内部定义
    const LOCAL_CONST: i32 = 42;
    println!("局部常量: {}", LOCAL_CONST); // 局部常量: 42
}
```

#### 1.2.2 常量与变量的根本区别

```txt
┌─────────────────────────────────────────────────────────────────────────┐
│                       常量 vs 变量 对比图                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   常量 (const)                        变量 (let)                        │
│   ┌─────────────┐                    ┌─────────────┐                   │
│   │ 编译时确定   │                    │ 运行时确定   │                   │
│   │ 不可修改     │                    │ 可选可变    │                    │
│   │ 必须标注类型 │                    │ 可类型推断   │                   │
│   │ 全局/局部   │                    │ 仅限作用域内 │                   │
│   │ 内联替换    │                    │ 有内存地址   │                   │
│   └─────────────┘                    └─────────────┘                   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

| 特性       | 常量 (`const`)       | 不可变变量 (`let`)     |
| ---------- | -------------------- | ---------------------- |
| 关键字     | `const`              | `let`                  |
| 类型注解   | 必须                 | 可选（可推断）         |
| 值确定时机 | 编译时               | 运行时                 |
| 可变性     | 永远不可变           | 默认不可变，可加 `mut` |
| 作用域     | 可全局               | 仅限当前作用域         |
| 遮蔽       | 不支持               | 支持                   |
| 内存分配   | 内联替换，无固定地址 | 有固定内存地址         |

```rust
const COMPILE_TIME_VALUE: i32 = 100;  // 编译时确定

fn main() {
    // 变量可以在运行时计算
    let runtime_value = get_value();
    println!("运行时值: {}", runtime_value);  // 运行时值: 42
    
    // 常量必须是编译时已知的值
    // const INVALID: i32 = get_value();  // 错误！不能用函数返回值
    
    // 常量可以用于数组长度等需要编译时常量的地方
    const ARRAY_SIZE: usize = 5;
    let arr: [i32; ARRAY_SIZE] = [1, 2, 3, 4, 5];
    println!("数组: {:?}", arr);  // 数组: [1, 2, 3, 4, 5]
}

fn get_value() -> i32 {
    42
}
```

#### 1.2.3 常量在程序中的作用

常量的主要用途：

1. **消除魔法数字**：用有意义的名称替代数字
2. **配置参数**：定义程序的配置值
3. **编译时计算**：用于数组大小、模式匹配等
4. **提高可维护性**：集中管理程序中的固定值

```rust
// 消除魔法数字
const MAX_USERS: usize = 1000;
const MIN_PASSWORD_LENGTH: usize = 8;
const MAX_PASSWORD_LENGTH: usize = 128;

// 配置参数
const API_VERSION: &str = "v1";
const DEFAULT_TIMEOUT_SECS: u64 = 30;
const BUFFER_SIZE: usize = 4096;

// 数学常量
const PI: f64 = 3.141592653589793;
const E: f64 = 2.718281828459045;

fn main() {
    // 使用常量替代魔法数字
    let password = "mypassword123";
    
    if password.len() < MIN_PASSWORD_LENGTH {
        println!("密码太短，至少需要 {} 个字符", MIN_PASSWORD_LENGTH);
    } else if password.len() > MAX_PASSWORD_LENGTH {
        println!("密码太长，最多 {} 个字符", MAX_PASSWORD_LENGTH);
    } else {
        println!("密码长度符合要求");  // 密码长度符合要求
    }
    
    // 使用常量定义数组
    let buffer: [u8; BUFFER_SIZE] = [0; BUFFER_SIZE];
    println!("缓冲区大小: {} 字节", buffer.len());  // 缓冲区大小: 4096 字节
    
    // 使用数学常量
    let radius = 5.0;
    let area = PI * radius * radius;
    println!("半径 {} 的圆面积: {:.2}", radius, area);  // 半径 5 的圆面积: 78.54
}
```

---

### 1.3 Rust的设计哲学

#### 1.3.1 安全性优先原则

Rust的核心设计理念是**内存安全**和**线程安全**，通过编译时检查而非运行时检查来保证安全性。

```txt
┌─────────────────────────────────────────────────────────────────────┐
│                     Rust 安全性保障机制                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐         │
│  │   所有权     │    │   借用检查   │    │   生命周期   │          │
│  │  Ownership   │    │   Borrowing  │    │   Lifetime   │          │
│  └──────────────┘    └──────────────┘    └──────────────┘         │
│         │                   │                   │                  │
│         ▼                   ▼                   ▼                  │
│  ┌──────────────────────────────────────────────────────┐         │
│  │              编译时安全检查                           │         │
│  │   • 防止悬垂指针                                      │         │
│  │   • 防止数据竞争                                      │         │
│  │   • 防止缓冲区溢出                                    │         │
│  │   • 防止空指针解引用                                  │         │
│  └──────────────────────────────────────────────────────┘         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

```rust
fn main() {
    // Rust 在编译时阻止危险操作
    
    // 1. 防止使用未初始化变量
    // let x: i32;
    // println!("{}", x);  // 编译错误：使用未初始化变量
    
    // 2. 防止悬垂引用
    // let reference_to_nothing = dangle();  // 编译错误
    
    // 3. 防止数据竞争（通过借用规则）
    let mut data = vec![1, 2, 3];
    
    // 不能同时存在可变引用和不可变引用
    let r1 = &data;
    println!("r1: {:?}", r1);  // r1: [1, 2, 3]
    // let r2 = &mut data;  // 如果 r1 还在使用，这里会编译错误
    
    // r1 不再使用后，可以创建可变引用
    let r2 = &mut data;
    r2.push(4);
    println!("r2: {:?}", r2);  // r2: [1, 2, 3, 4]
}

// 这个函数会编译错误，因为它返回悬垂引用
// fn dangle() -> &String {
//     let s = String::from("hello");
//     &s  // s 在函数结束时被释放，引用将指向无效内存
// }
```

#### 1.3.2 默认不可变的设计理念

Rust选择**默认不可变**是经过深思熟虑的设计决策：

**为什么默认不可变？**

1. **减少bug**：大多数bug源于意外的状态修改
2. **并发安全**：不可变数据天然线程安全
3. **代码推理**：更容易理解代码行为
4. **编译器优化**：不可变数据允许更多优化

```rust
fn main() {
    // 默认不可变 - 防止意外修改
    let config = "production";
    println!("配置: {}", config);  // 配置: production
    // config = "development";  // 编译错误！防止意外修改配置
    
    // 需要修改时，显式声明 mut
    let mut counter = 0;
    println!("初始计数: {}", counter);  // 初始计数: 0
    
    counter += 1;
    counter += 1;
    counter += 1;
    println!("最终计数: {}", counter);  // 最终计数: 3
    
    // 函数参数默认也是不可变的
    let value = 10;
    let result = double(value);
    println!("{} 的两倍是 {}", value, result);  // 10 的两倍是 20
}

fn double(x: i32) -> i32 {
    // x += 1;  // 编译错误！参数默认不可变
    x * 2
}
```

#### 1.3.3 显式优于隐式

Rust遵循"**显式优于隐式**"的原则，要求程序员明确表达意图：

| 隐式（其他语言） | 显式（Rust）             | 好处             |
| ---------------- | ------------------------ | ---------------- |
| 自动类型转换     | 必须显式转换             | 避免精度丢失     |
| 自动解引用       | 明确解引用规则           | 代码意图清晰     |
| 默认可变         | 默认不可变，需显式 `mut` | 减少意外修改     |
| 隐式返回         | 显式返回或尾表达式       | 控制流清晰       |
| 自动内存管理     | 所有权系统               | 可预测的资源释放 |

```rust
fn main() {
    // 1. 类型转换必须显式
    let x: i32 = 10;
    // let y: i64 = x;  // 错误！不会自动转换
    let y: i64 = x as i64;  // 正确：显式转换
    println!("x: {}, y: {}", x, y);  // x: 10, y: 10
    
    // 2. 可变性必须显式
    let a = 5;        // 不可变
    let mut b = 5;    // 显式声明可变
    b += 1;
    println!("a: {}, b: {}", a, b);  // a: 5, b: 6
    
    // 3. 错误处理必须显式
    let result = "42".parse::<i32>();
    match result {
        Ok(n) => println!("解析成功: {}", n),   // 解析成功: 42
        Err(e) => println!("解析失败: {}", e),
    }
    
    // 4. 可能失败的操作返回 Result 或 Option
    let numbers = vec![1, 2, 3];
    match numbers.get(10) {
        Some(n) => println!("找到: {}", n),
        None => println!("索引越界"),  // 索引越界
    }
}
```

---

## 二、变量声明与绑定

### 2.1 `let` 关键字

#### 2.1.1 基本语法格式

`let` 关键字用于声明变量，其基本语法如下：

```txt
┌─────────────────────────────────────────────────────────────────┐
│                    let 语句语法结构                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   let [mut] 变量名 [: 类型] [= 初始值];                          │
│                                                                 │
│   ┌─────┬─────┬─────────┬────────┬────────────┬───┐            │
│   │ let │ mut │ 变量名   │ : 类型 │ = 初始值    │ ; │           │
│   └─────┴─────┴─────────┴────────┴────────────┴───┘            │
│     必须  可选    必须      可选       通常需要    必须           │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```rust
fn main() {
    // 1. 最简形式：类型推断 + 立即初始化
    let x = 5;
    println!("x = {}", x);  // x = 5
    
    // 2. 显式类型注解
    let y: i32 = 10;
    println!("y = {}", y);  // y = 10
    
    // 3. 可变变量
    let mut z = 15;
    println!("z 初始值 = {}", z);  // z 初始值 = 15
    z = 20;
    println!("z 修改后 = {}", z);  // z 修改后 = 20
    
    // 4. 可变 + 显式类型
    let mut w: f64 = 3.14;
    println!("w 初始值 = {}", w);  // w 初始值 = 3.14
    w = 2.718;
    println!("w 修改后 = {}", w);  // w 修改后 = 2.718
}
```

#### 2.1.2 声明与初始化

变量可以在声明时立即初始化，也可以先声明后初始化：

```rust
fn main() {
    // 方式1：声明时立即初始化（推荐）
    let name = "Alice";
    let age = 30;
    let is_student = false;
    
    println!("姓名: {}, 年龄: {}, 学生: {}", name, age, is_student);
    // 姓名: Alice, 年龄: 30, 学生: false
    
    // 方式2：多变量同时声明（元组解构）
    let (x, y, z) = (1, 2, 3);
    println!("x={}, y={}, z={}", x, y, z);  // x=1, y=2, z=3
    
    // 方式3：使用表达式初始化
    let sum = 10 + 20;
    let product = 5 * 6;
    let is_positive = sum > 0;
    
    println!("sum={}, product={}, is_positive={}", sum, product, is_positive);
    // sum=30, product=30, is_positive=true
    
    // 方式4：使用块表达式初始化
    let result = {
        let a = 10;
        let b = 20;
        a + b  // 块的最后一个表达式作为返回值（注意没有分号）
    };
    println!("result = {}", result);  // result = 30
}
```

#### 2.1.3 延迟初始化

Rust允许先声明变量，稍后再初始化，但**必须在使用前完成初始化**：

```rust
fn main() {
    // 延迟初始化示例
    let x: i32;  // 只声明，不初始化
    
    // 在使用前必须初始化
    x = 10;
    println!("x = {}", x);  // x = 10
    
    // 条件初始化
    let y: i32;
    let condition = true;
    
    if condition {
        y = 100;
    } else {
        y = 200;
    }
    // 编译器确保所有分支都初始化了 y
    println!("y = {}", y);  // y = 100
    
    // 循环中的初始化
    let z: i32;
    let numbers = [1, 2, 3, 4, 5];
    
    for n in numbers {
        if n == 3 {
            z = n * 10;
            break;  // 必须确保初始化后退出
        }
    }
    // 注意：这种情况编译器可能报错，因为不能保证循环一定执行
    // println!("z = {}", z);  // 可能编译错误
    
    // 更安全的方式：使用 Option
    let mut found: Option<i32> = None;
    for n in numbers {
        if n == 3 {
            found = Some(n * 10);
            break;
        }
    }
    match found {
        Some(value) => println!("找到: {}", value),  // 找到: 30
        None => println!("未找到"),
    }
}
```

#### 2.1.4 类型推断机制

Rust拥有强大的类型推断系统，大多数情况下不需要显式标注类型：

```rust
fn main() {
    // 从字面量推断
    let a = 42;        // 推断为 i32（整数默认类型）
    let b = 3.14;      // 推断为 f64（浮点数默认类型）
    let c = true;      // 推断为 bool
    let d = 'A';       // 推断为 char
    let e = "hello";   // 推断为 &'static str
    
    println!("a: {}, b: {}, c: {}, d: {}, e: {}", a, b, c, d, e);
    // a: 42, b: 3.14, c: true, d: A, e: hello
    
    // 从函数返回值推断
    let length = "hello".len();  // 推断为 usize
    // Rust 使用 usize 表示内存中索引和长度的原因：
    // 1.平台无关性：usize 的大小取决于目标平台（32位系统是32位，64位系统是64位）
    // 2.内存索引：用于数组索引、切片长度等内存相关操作
    // 3.安全保证：防止溢出和越界访问
    println!("长度: {}", length);  // 长度: 5
    
    // 从上下文推断
    let numbers: Vec<i32> = Vec::new();  // 需要指定元素类型
    println!("空向量: {:?}", numbers);  // 空向量: []
    
    // 或者通过使用方式推断
    let mut numbers = Vec::new();
    numbers.push(1);  // 从这里推断出 Vec<i32>
    numbers.push(2);
    numbers.push(3);
    println!("向量: {:?}", numbers);  // 向量: [1, 2, 3]
    
    // 使用 turbofish 语法指定类型
    let parsed = "42".parse::<i32>().unwrap();
    println!("解析结果: {}", parsed);  // 解析结果: 42
    
    // 类型推断的限制：某些情况必须显式标注
    let numbers: Vec<_> = (1..=5).collect();  // 必须指定是 Vec
    println!("收集结果: {:?}", numbers);  // 收集结果: [1, 2, 3, 4, 5]
}
```

---

### 2.2 变量命名规范

#### 2.2.1 命名规则（snake_case）

Rust使用 `snake_case` 作为变量和函数的命名规范：

```rust
fn main() {
    // ✅ 正确的命名（snake_case）
    let user_name = "Alice";
    let first_number = 42;
    let is_valid = true;
    let max_retry_count = 3;
    let http_response_code = 200;
    
    println!("用户名: {}", user_name);           // 用户名: Alice
    println!("第一个数: {}", first_number);      // 第一个数: 42
    println!("是否有效: {}", is_valid);          // 是否有效: true
    println!("最大重试次数: {}", max_retry_count); // 最大重试次数: 3
    println!("HTTP响应码: {}", http_response_code); // HTTP响应码: 200
    
    // ⚠️ 不推荐的命名（会有警告）
    let userName = "Bob";      // 驼峰命名，编译器会警告
    let FirstNumber = 100;     // 首字母大写，编译器会警告
    
    println!("userName: {}", userName);     // userName: Bob
    println!("FirstNumber: {}", FirstNumber); // FirstNumber: 100
}
```

#### 2.2.2 合法的标识符

Rust标识符的规则：

| 规则             | 说明                        | 示例              |
| ---------------- | --------------------------- | ----------------- |
| 首字符           | 字母或下划线                | `name`, `_temp`   |
| 后续字符         | 字母、数字或下划线          | `name1`, `user_2` |
| 大小写敏感       | `Name` 和 `name` 是不同变量 | -                 |
| 不能是关键字     | 不能用 `let`、`fn` 等       | -                 |
| 可以用原始标识符 | `r#关键字` 形式             | `r#type`          |

```rust
fn main() {
    // 合法的标识符
    let name = "变量";
    let _name = "以下划线开头";
    let name123 = "包含数字";
    let _123 = "下划线后可以是数字";
    let 中文变量 = "支持Unicode字符";  // Rust支持Unicode标识符
    
    println!("{}, {}, {}, {}, {}", name, _name, name123, _123, 中文变量);
    // 变量, 以下划线开头, 包含数字, 下划线后可以是数字, 支持Unicode字符
    
    // 使用原始标识符避开关键字
    let r#type = "这是类型";  // type 是关键字，用 r# 前缀
    let r#fn = "这是函数";    // fn 是关键字
    
    println!("r#type: {}", r#type);  // r#type: 这是类型
    println!("r#fn: {}", r#fn);      // r#fn: 这是函数
    
    // 非法标识符示例（取消注释会编译错误）
    // let 123abc = 1;    // 不能以数字开头
    // let my-var = 2;    // 不能包含连字符
    // let let = 3;       // 不能是关键字（除非用 r#）
}
```

#### 2.2.3 保留字与关键字

Rust的关键字分为三类：

```rust
fn main() {
    // Rust 关键字列表说明
    
    /*
    ┌─────────────────────────────────────────────────────────────────┐
    │                     Rust 关键字分类                              │
    ├─────────────────────────────────────────────────────────────────┤
    │                                                                 │
    │ 【严格关键字】- 不能用作标识符                                    │
    │ as, break, const, continue, crate, else, enum, extern,         │
    │ false, fn, for, if, impl, in, let, loop, match, mod, move,     │
    │ mut, pub, ref, return, self, Self, static, struct, super,      │
    │ trait, true, type, unsafe, use, where, while, async, await,    │
    │ dyn                                                             │
    │                                                                 │
    │ 【保留关键字】- 当前未使用，为将来保留                            │
    │ abstract, become, box, do, final, macro, override, priv,       │
    │ typeof, unsized, virtual, yield, try                           │
    │                                                                 │
    │ 【弱关键字】- 仅在特定上下文中有特殊含义                          │
    │ union, 'static                                                  │
    │                                                                 │
    └─────────────────────────────────────────────────────────────────┘
    */
    
    // 使用原始标识符来使用关键字作为名称
    let r#match = "比赛";
    let r#type = "类型";
    let r#loop = "循环";
    
    println!("match: {}", r#match);  // match: 比赛
    println!("type: {}", r#type);    // type: 类型
    println!("loop: {}", r#loop);    // loop: 循环
}
```

#### 2.2.4 命名最佳实践

```rust
fn main() {
    // ✅ 好的命名实践
    
    // 1. 使用有意义的名称
    let user_age = 25;              // 清晰表达含义
    let total_price = 99.99;        // 一目了然
    let is_logged_in = true;        // 布尔值用 is_ 前缀
    let has_permission = false;     // 或 has_ 前缀
    let can_edit = true;            // 或 can_ 前缀
    
    // 2. 避免过于简短的名称（除非是约定俗成的）
    let i = 0;  // OK - 循环变量
    let x = 1;  // OK - 数学计算中的坐标
    // let a = "something";  // 不好 - 含义不明
    
    // 3. 避免过长的名称
    // let the_total_number_of_users_in_the_system = 100;  // 太长
    let total_users = 100;  // 更好
    
    // 4. 使用一致的命名模式
    let min_value = 0;
    let max_value = 100;
    let default_value = 50;
    
    // 5. 缩写要谨慎使用
    let http_url = "https://example.com";  // OK - 常见缩写
    let db_connection = "postgres://...";   // OK - 常见缩写
    // let usrnm = "alice";  // 不好 - 不清楚的缩写
    let username = "alice";  // 更好
    
    println!("用户年龄: {}", user_age);       // 用户年龄: 25
    println!("总价: {}", total_price);        // 总价: 99.99
    println!("是否登录: {}", is_logged_in);   // 是否登录: true
    println!("总用户数: {}", total_users);    // 总用户数: 100
}
```

#### 2.2.5 下划线前缀的特殊用途

```rust
fn main() {
    // 1. 单独的下划线 _ ：完全忽略值
    let _ = compute_something();  // 明确表示不关心返回值
    
    // 2. 下划线前缀 _name：表示可能未使用，抑制警告
    let _unused_var = 42;  // 不会产生"未使用变量"警告
    
    // 3. 下划线在模式匹配中
    let point = (3, 5);
    let (x, _) = point;  // 只关心 x，忽略 y
    println!("x = {}", x);  // x = 3
    
    // 4. _ 与 _name 的区别
    let s = String::from("hello");
    
    // _ 不会绑定值，s 的所有权不会被移动
    // let _ = s;
    // println!("{}", s);  // s 仍然有效
    
    // _name 会绑定值，所有权会被移动
    let _s = s;
    // println!("{}", s);  // 编译错误：s 已被移动
    
    // 5. 数字中的下划线：提高可读性
    let million = 1_000_000;
    let binary = 0b1111_0000;
    let hex = 0xFF_FF;
    
    println!("一百万: {}", million);  // 一百万: 1000000
    println!("二进制: {}", binary);   // 二进制: 240
    println!("十六进制: {}", hex);    // 十六进制: 65535
}

fn compute_something() -> i32 {
    42
}
```

---

### 2.3 变量初始化规则

#### 2.3.1 必须初始化后才能使用

Rust强制要求变量在使用前必须被初始化，这是一个编译时检查：

```rust
fn main() {
    // ✅ 正确：先初始化再使用
    let x = 10;
    println!("x = {}", x);  // x = 10
    
    // ✅ 正确：延迟初始化，但在使用前完成
    let y: i32;
    y = 20;
    println!("y = {}", y);  // y = 20
    
    // ❌ 错误：使用未初始化的变量
    // let z: i32;
    // println!("z = {}", z);  // 编译错误：使用了可能未初始化的变量
    
    // 即使是简单的值复制也需要先初始化
    let a: i32;
    // let b = a;  // 编译错误
    a = 30;
    let b = a;
    println!("a = {}, b = {}", a, b);  // a = 30, b = 30
}
```

#### 2.3.2 编译器的初始化检查

Rust编译器会进行严格的初始化检查，确保所有代码路径都正确初始化变量：

```rust
fn main() {
    // 编译器会检查所有可能的执行路径
    
    let condition = true;
    let x: i32;
    
    // ✅ 所有分支都初始化了 x
    if condition {
        x = 1;
    } else {
        x = 2;
    }
    println!("x = {}", x);  // x = 1
    
    // ❌ 并非所有分支都初始化
    let y: i32;
    if condition {
        y = 10;
    }
    // println!("y = {}", y);  // 编译错误：y 可能未初始化
    
    // ✅ 使用 else 确保初始化
    let z: i32;
    if condition {
        z = 100;
    } else {
        z = 200;
    }
    println!("z = {}", z);  // z = 100
}
```

#### 2.3.3 条件分支中的初始化

```rust
fn main() {
    let score = 85;
    
    // 方式1：在条件分支中初始化
    let grade: &str;
    if score >= 90 {
        grade = "A";
    } else if score >= 80 {
        grade = "B";
    } else if score >= 70 {
        grade = "C";
    } else if score >= 60 {
        grade = "D";
    } else {
        grade = "F";
    }
    println!("分数 {} 的等级是 {}", score, grade);  // 分数 85 的等级是 B
    
    // 方式2：使用 match 表达式（更简洁）
    let grade2 = match score {
        90..=100 => "A",
        80..=89 => "B",
        70..=79 => "C",
        60..=69 => "D",
        _ => "F",
    };
    println!("等级2: {}", grade2);  // 等级2: B
    
    // 方式3：使用 if 表达式
    let grade3 = if score >= 90 { "A" } 
                 else if score >= 80 { "B" }
                 else if score >= 70 { "C" }
                 else if score >= 60 { "D" }
                 else { "F" };
    println!("等级3: {}", grade3);  // 等级3: B
}
```

#### 2.3.4 未初始化变量的编译错误

```rust
fn main() {
    // 常见的未初始化错误场景
    
    // 场景1：循环可能不执行
    let mut result: i32;
    let numbers: Vec<i32> = vec![];  // 空向量
    
    for n in &numbers {
        result = *n;
    }
    // println!("result = {}", result);  // 编译错误：result 可能未初始化
    
    // 解决方案：提供默认值
    let mut result = 0;  // 提供默认值
    for n in &numbers {
        result = *n;
    }
    println!("result = {}", result);  // result = 0
    
    // 场景2：复杂的控制流
    let x: i32;
    let flag = false;
    
    if flag {
        x = 1;
        // 这里有 return 或 panic!，编译器不认为 x 一定被初始化
    }
    // println!("x = {}", x);  // 编译错误
    
    // 场景3：使用 Option 处理可能未初始化的情况
    let mut maybe_value: Option<i32> = None;
    
    if flag {
        maybe_value = Some(42);
    }
    
    match maybe_value {
        Some(v) => println!("值是: {}", v),
        None => println!("没有值"),  // 没有值
    }
}
```

---

## 三、可变性（Mutability）

### 3.1 不可变变量（默认）

#### 3.1.1 不可变性的含义

在Rust中，使用 `let` 声明的变量默认是**不可变**的，这意味着一旦绑定了值，就不能再修改：

```rust
fn main() {
    let x = 5;
    println!("x 的值是: {}", x);  // x 的值是: 5
    
    // 尝试修改不可变变量会导致编译错误
    // x = 6;  // 编译错误: cannot assign twice to immutable variable `x`
    
    // 不可变性是针对绑定的，不是针对内存位置的
    let x = 10;  // 这是新的绑定（遮蔽），不是修改
    println!("新的 x 值是: {}", x);  // 新的 x 值是: 10
}
```

```txt
┌─────────────────────────────────────────────────────────────────┐
│                    不可变性示意图                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   let x = 5;          x ──────▶ [5]  (绑定建立)                 │
│                                                                 │
│   x = 6;              x ──╳──▶ [6]  (尝试修改，被阻止)          │
│                                                                 │
│   let x = 10;         x ──────▶ [10] (新的绑定，旧值被遮蔽)     │
│                       │                                         │
│                       └──────▶ [5]  (旧值仍在，但不可访问)      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

#### 3.1.2 不可变变量的优势

不可变性提供了多种好处：

| 优势       | 说明                             |
| ---------- | -------------------------------- |
| 安全性     | 防止意外修改数据                 |
| 可预测性   | 值一旦设定就不会改变             |
| 并发安全   | 不可变数据可以安全地在线程间共享 |
| 编译器优化 | 编译器可以进行更多优化           |
| 代码推理   | 更容易理解代码行为               |

```rust
fn main() {
    // 优势1：防止意外修改
    let config_path = "/etc/app/config.json";
    // 在大型程序中，不可能意外修改这个路径
    println!("配置路径: {}", config_path);  // 配置路径: /etc/app/config.json
    
    // 优势2：可预测的函数行为
    let original = vec![1, 2, 3];
    let sum = calculate_sum(&original);
    // 我们可以确定 original 没有被修改
    println!("原始数据: {:?}, 求和结果: {}", original, sum);
    // 原始数据: [1, 2, 3], 求和结果: 6
    
    // 优势3：易于追踪状态
    let user_id = 12345;
    process_user(user_id);
    // user_id 一定还是 12345，无需检查
    println!("用户ID: {}", user_id);  // 用户ID: 12345
}

fn calculate_sum(numbers: &Vec<i32>) -> i32 {
    numbers.iter().sum()
}

fn process_user(id: i32) {
    println!("处理用户: {}", id);  // 处理用户: 12345
}
```

#### 3.1.3 尝试修改不可变变量的编译错误

```rust
fn main() {
    let x = 5;
    
    // 以下代码会产生编译错误
    // x = 6;
    
    /*
    编译错误信息：
    error[E0384]: cannot assign twice to immutable variable `x`
     --> src/main.rs:5:5
      |
    2 |     let x = 5;
      |         -
      |         |
      |         first assignment to `x`
      |         help: consider making this binding mutable: `mut x`
    5 |     x = 6;
      |     ^^^^^ cannot assign twice to immutable variable
    */
    
    // 复合赋值操作也不行
    // x += 1;  // 同样的错误
    
    // 解决方案1：使用 mut
    let mut y = 5;
    y = 6;
    println!("y = {}", y);  // y = 6
    
    // 解决方案2：使用遮蔽
    let z = 5;
    let z = z + 1;
    println!("z = {}", z);  // z = 6
}
```

#### 3.1.4 不可变性与线程安全

不可变数据天然具有线程安全性，因为不存在数据竞争的可能：

```rust
use std::thread;

fn main() {
    // 不可变数据可以安全地在多线程间共享
    let data = vec![1, 2, 3, 4, 5];
    let data_ref = &data;
    
    // 多个线程可以同时读取不可变数据
    let handles: Vec<_> = (0..3).map(|i| {
        let data_clone = data.clone();  // 克隆数据给每个线程
        thread::spawn(move || {
            let sum: i32 = data_clone.iter().sum();
            println!("线程 {} 计算的和: {}", i, sum);
        })
    }).collect();
    
    for handle in handles {
        handle.join().unwrap();
    }
    // 线程 0 计算的和: 15
    // 线程 1 计算的和: 15
    // 线程 2 计算的和: 15
    
    // 原始数据保持不变
    println!("原始数据: {:?}", data);  // 原始数据: [1, 2, 3, 4, 5]
}
```

---

### 3.2 可变变量（`mut` 关键字）

#### 3.2.1 `mut` 关键字的使用

当需要修改变量的值时，必须使用 `mut` 关键字显式声明：

```rust
fn main() {
    // 声明可变变量
    let mut counter = 0;
    
    println!("初始值: {}", counter);  // 初始值: 0
    
    counter = 1;
    println!("修改后: {}", counter);  // 修改后: 1
    
    counter += 1;
    println!("增加后: {}", counter);  // 增加后: 2
    
    counter *= 2;
    println!("翻倍后: {}", counter);  // 翻倍后: 4
}
```

#### 3.2.2 可变变量的声明语法

```rust
fn main() {
    // 基本语法
    let mut x = 5;
    
    // 带类型注解
    let mut y: i32 = 10;
    
    // 可变变量也可以延迟初始化
    let mut z: i32;
    z = 15;
    z = 20;  // 可以多次赋值
    
    println!("x={}, y={}, z={}", x, y, z);  // x=5, y=10, z=20
    
    // 多个可变变量
    let (mut a, mut b) = (1, 2);
    a = 10;
    b = 20;
    println!("a={}, b={}", a, b);  // a=10, b=20
    
    // 交换两个值
    let temp = a;
    a = b;
    b = temp;
    println!("交换后: a={}, b={}", a, b);  // 交换后: a=20, b=10
    
    // 更简洁的交换方式
    std::mem::swap(&mut a, &mut b);
    println!("再次交换: a={}, b={}", a, b);  // 再次交换: a=10, b=20
}
```

#### 3.2.3 可变变量的修改操作

```rust
fn main() {
    // 数值类型的修改
    let mut num = 10;
    
    num = 20;          // 直接赋值
    num += 5;          // 加法赋值
    num -= 3;          // 减法赋值
    num *= 2;          // 乘法赋值
    num /= 4;          // 除法赋值
    num %= 3;          // 取余赋值
    
    println!("num = {}", num);  // num = 2
    
    // 布尔类型的修改
    let mut flag = true;
    flag = !flag;
    println!("flag = {}", flag);  // flag = false
    
    // 字符串的修改
    let mut text = String::from("Hello");
    text.push_str(", World!");
    text.push('!');
    println!("text = {}", text);  // text = Hello, World!!
    
    // 向量的修改
    let mut numbers = vec![1, 2, 3];
    numbers.push(4);
    numbers.push(5);
    numbers.pop();
    numbers[0] = 10;
    println!("numbers = {:?}", numbers);  // numbers = [10, 2, 3, 4]
    
    // 通过引用修改
    let mut value = 100;
    modify_value(&mut value);
    println!("value = {}", value);  // value = 200
}

fn modify_value(v: &mut i32) {
    *v *= 2;
}
```

#### 3.2.4 可变性的限制条件

```rust
fn main() {
    let mut x = 5;
    
    // 限制1：同一时间只能有一个可变引用
    let r1 = &mut x;
    // let r2 = &mut x;  // 编译错误：不能同时有两个可变引用
    println!("r1 = {}", r1);  // r1 = 5
    
    // r1 不再使用后，可以创建新的可变引用
    let r2 = &mut x;
    *r2 = 10;
    println!("r2 = {}", r2);  // r2 = 10
    
    // 限制2：不能同时有可变引用和不可变引用
    let y = 20;
    let r3 = &y;
    // let r4 = &mut y;  // 编译错误：y 不是可变的
    println!("r3 = {}", r3);  // r3 = 20
    
    // 限制3：可变性是绑定级别的，不是值级别的
    let mut s1 = String::from("hello");
    let s2 = s1;  // s1 移动到 s2
    // s2 是不可变的，即使 s1 是可变的
    // s2.push_str(" world");  // 编译错误
    println!("s2 = {}", s2);  // s2 = hello
    
    // 限制4：mut 只影响当前绑定
    let mut v1 = vec![1, 2, 3];
    v1.push(4);  // OK
    
    let v2 = v1;  // 移动，v2 是不可变的
    // v2.push(5);  // 编译错误
    println!("v2 = {:?}", v2);  // v2 = [1, 2, 3, 4]
}
```

---

### 3.3 可变性的选择策略

#### 3.3.1 何时使用不可变变量

```rust
fn main() {
    // 场景1：配置值
    let api_url = "https://api.example.com";
    let max_retries = 3;
    let timeout_secs = 30;
    
    println!("API: {}, 重试: {}, 超时: {}s", api_url, max_retries, timeout_secs);
    // API: https://api.example.com, 重试: 3, 超时: 30s
    
    // 场景2：计算的中间结果
    let base = 10;
    let multiplier = 5;
    let result = base * multiplier;  // 一次计算，不需要修改
    println!("结果: {}", result);  // 结果: 50
    
    // 场景3：函数参数（大多数情况）
    let numbers = vec![1, 2, 3, 4, 5];
    let sum = calculate_sum(&numbers);  // 只读访问
    println!("和: {}", sum);  // 和: 15
    
    // 场景4：循环中不需要修改的变量
    for i in 0..5 {
        let square = i * i;  // 每次迭代创建新的不可变绑定
        println!("{} 的平方是 {}", i, square);
    }
    // 0 的平方是 0
    // 1 的平方是 1
    // 2 的平方是 4
    // 3 的平方是 9
    // 4 的平方是 16
}

fn calculate_sum(numbers: &Vec<i32>) -> i32 {
    numbers.iter().sum()
}
```

#### 3.3.2 何时使用可变变量

```rust
fn main() {
    // 场景1：累加器/计数器
    let mut sum = 0;
    for i in 1..=10 {
        sum += i;
    }
    println!("1到10的和: {}", sum);  // 1到10的和: 55
    
    // 场景2：状态机
    let mut state = "idle";
    println!("当前状态: {}", state);  // 当前状态: idle
    
    state = "running";
    println!("当前状态: {}", state);  // 当前状态: running
    
    state = "stopped";
    println!("当前状态: {}", state);  // 当前状态: stopped
    
    // 场景3：构建集合
    let mut items = Vec::new();
    items.push("苹果");
    items.push("香蕉");
    items.push("橙子");
    println!("水果: {:?}", items);  // 水果: ["苹果", "香蕉", "橙子"]
    
    // 场景4：读取用户输入或外部数据
    let mut buffer = String::new();
    // 模拟读取数据（实际项目中可使用 std::io::stdin().read_line(&mut buffer)）
    buffer.push_str("用户输入的内容");
    println!("缓冲区: {}", buffer);  // 缓冲区: 用户输入的内容
    
    // 场景5：原地修改以提高性能
    let mut data = String::with_capacity(100);
    for i in 0..5 {
        data.push_str(&format!("item{} ", i));
    }
    println!("数据: {}", data);  // 数据: item0 item1 item2 item3 item4 
}
```

#### 3.3.3 最小可变性原则

最小可变性原则是指：**只在真正需要修改的地方使用可变性，尽可能缩小可变变量的作用范围**。

```txt
┌─────────────────────────────────────────────────────────────┐
│              最小可变性原则                                  │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   1. 默认使用 let（不可变）                                  │
│            │                                                │
│            ▼                                                │
│   2. 只有需要修改时才用 mut                                  │
│            │                                                │
│            ▼                                                │
│   3. 尽量缩小 mut 变量的作用域                               │
│            │                                                │
│            ▼                                                │
│   4. 修改完成后尽快转为不可变                                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

```rust
fn main() {
    // 好的实践：缩小可变性作用域
    let result = {
        let mut temp = Vec::new();
        temp.push(1);
        temp.push(2);
        temp.push(3);
        temp  // 返回后，result 是不可变的
    };
    // result 现在是不可变的，更安全
    println!("结果: {:?}", result);  // 结果: [1, 2, 3]
    
    // 好的实践：使用函数封装可变操作
    let numbers = build_numbers(5);
    println!("数字: {:?}", numbers);  // 数字: [0, 1, 2, 3, 4]
    
    // 好的实践：使用迭代器代替可变累加器
    let sum: i32 = (1..=10).sum();
    println!("和: {}", sum);  // 和: 55
    
    // 对比：使用可变累加器（可以避免）
    let mut sum2 = 0;
    for i in 1..=10 {
        sum2 += i;
    }
    println!("和2: {}", sum2);  // 和2: 55
}

fn build_numbers(n: usize) -> Vec<i32> {
    let mut result = Vec::with_capacity(n);
    for i in 0..n {
        result.push(i as i32);
    }
    result  // 返回后，调用者得到的是不可变的
}
```

#### 3.3.4 可变性与代码可读性

| 方面       | 不可变变量             | 可变变量                 |
| ---------- | ---------------------- | ------------------------ |
| 代码理解   | 更容易理解，值不会变化 | 需要追踪所有修改点       |
| 调试难度   | 简单，状态固定         | 较难，状态可能被多处修改 |
| 重构安全性 | 高，不担心意外修改     | 低，需要小心处理         |
| 并发安全   | 天然线程安全           | 需要额外同步机制         |
| 编译器优化 | 更多优化机会           | 优化受限                 |

```rust
fn main() {
    // 可读性差的代码：过度使用可变性
    let mut x = 5;
    x = x + 1;
    x = x * 2;
    x = x - 3;
    println!("x = {}", x);  // x = 9
    
    // 可读性好的代码：使用描述性变量名
    let initial = 5;
    let incremented = initial + 1;
    let doubled = incremented * 2;
    let final_result = doubled - 3;
    println!("final_result = {}", final_result);  // final_result = 9
    
    // 或者使用方法链（某些场景）
    let result = Some(5)
        .map(|x| x + 1)
        .map(|x| x * 2)
        .map(|x| x - 3);
    println!("result = {:?}", result);  // result = Some(9)
}
```

---

## 四、变量遮蔽（Shadowing）

### 4.1 遮蔽的基本概念

#### 4.1.1 什么是变量遮蔽

变量遮蔽（Shadowing）是指在同一作用域或嵌套作用域中，**使用相同的名字声明一个新变量**，新变量会"遮蔽"旧变量。这与修改变量不同，遮蔽实际上是**创建了一个全新的变量**。

```txt
┌─────────────────────────────────────────────────────────────┐
│                    变量遮蔽 vs 修改变量                       │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   遮蔽（Shadowing）：                                        │
│   ┌─────────┐    let x = 5;     ┌─────────┐                 │
│   │  x = 5  │ ───────────────▶  │变量A（x）│                 │
│   └─────────┘                   └─────────┘                 │
│                                       │                     │
│   ┌─────────┐    let x = 10;    ┌─────────┐                 │
│   │ x = 10  │ ───────────────▶  │变量B（x）│ ← 新变量！       │
│   └─────────┘                   └─────────┘                 │
│                                                             │
│   修改（Mutation）：                                         │
│   ┌─────────┐    let mut x = 5; ┌─────────┐                 │
│   │  x = 5  │ ───────────────▶  │变量A（x）│                 │
│   └─────────┘                   └─────────┘                 │
│                                       │                     │
│   ┌─────────┐    x = 10;        ┌─────────┐                 │
│   │ x = 10  │ ───────────────▶  │变量A（x）│ ← 同一变量！     │
│   └─────────┘                   └─────────┘                 │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

#### 4.1.2 遮蔽的语法形式

```rust
fn main() {
    let x = 5;
    println!("第一个 x = {}", x);  // 第一个 x = 5
    
    let x = x + 1;  // 遮蔽：用新的 x 遮蔽旧的 x
    println!("第二个 x = {}", x);  // 第二个 x = 6
    
    let x = x * 2;  // 再次遮蔽
    println!("第三个 x = {}", x);  // 第三个 x = 12
    
    // 遮蔽可以改变类型！
    let x = "hello";  // 从 i32 变成 &str
    println!("第四个 x = {}", x);  // 第四个 x = hello
}
```

#### 4.1.3 同一作用域内的遮蔽

```rust
fn main() {
    let spaces = "   ";  // &str 类型
    println!("spaces 字符串: '{}'", spaces);  // spaces 字符串: '   '
    
    let spaces = spaces.len();  // 遮蔽并改变类型为 usize
    println!("spaces 长度: {}", spaces);  // spaces 长度: 3
    
    // 如果用 mut，下面的代码会编译错误
    // let mut spaces2 = "   ";
    // spaces2 = spaces2.len();  // 错误：类型不匹配
}
```

#### 4.1.4 嵌套作用域中的遮蔽

```rust
fn main() {
    let x = 5;
    println!("外层 x = {}", x);  // 外层 x = 5
    
    {   // 内层作用域
        let x = 10;  // 遮蔽外层的 x
        println!("内层 x = {}", x);  // 内层 x = 10
        
        {   // 更内层的作用域
            let x = 15;
            println!("最内层 x = {}", x);  // 最内层 x = 15
        }
        
        println!("内层 x 仍然 = {}", x);  // 内层 x 仍然 = 10
    }
    
    println!("外层 x 仍然 = {}", x);  // 外层 x 仍然 = 5
}
```

```txt
┌────────────────────────────────────────────────┐
│ 作用域嵌套中的遮蔽                               │
├────────────────────────────────────────────────┤
│ 外层作用域                                      │
│ ┌────────────────────────────────────────────┐ │
│ │ let x = 5;                                 │ │
│ │                                            │ │
│ │ 内层作用域                                  │ │
│ │ ┌────────────────────────────────────────┐ │ │
│ │ │ let x = 10;  // 遮蔽外层 x              │ │ │
│ │ │                                        │ │ │
│ │ │ 最内层作用域                            │ │ │
│ │ │ ┌────────────────────────────────────┐ │ │ │
│ │ │ │ let x = 15;  // 遮蔽内层 x          │ │ │ │
│ │ │ │ // 这里 x = 15                      │ │ │ │
│ │ │ └────────────────────────────────────┘ │ │ │
│ │ │ // 这里 x = 10                         │ │ │
│ │ └────────────────────────────────────────┘ │ │
│ │ // 这里 x = 5                              │ │
│ └────────────────────────────────────────────┘ │
└────────────────────────────────────────────────┘
```

### 4.2 遮蔽与可变性的区别

#### 4.2.1 遮蔽创建新变量 vs 修改原变量

```rust
fn main() {
    // 遮蔽：创建新变量
    let a = 5;
    let ptr1 = &a as *const i32;
    
    let a = 10;  // 遮蔽
    let ptr2 = &a as *const i32;
    
    println!("遮蔽 - 地址1: {:?}, 地址2: {:?}", ptr1, ptr2);
    println!("地址是否相同: {}", ptr1 == ptr2);  // 地址是否相同: false
    
    // 修改：同一变量
    let mut b = 5;
    let ptr3 = &b as *const i32;
    
    b = 10;  // 修改
    let ptr4 = &b as *const i32;
    
    println!("修改 - 地址3: {:?}, 地址4: {:?}", ptr3, ptr4);
    println!("地址是否相同: {}", ptr3 == ptr4);  // 地址是否相同: true
}
```

#### 4.2.2 遮蔽可以改变类型

```rust
fn main() {
    // 遮蔽允许改变类型
    let value = "42";  // &str 类型
    println!("字符串: {}", value);  // 字符串: 42
    
    let value = value.parse::<i32>().unwrap();  // i32 类型
    println!("数字: {}", value);  // 数字: 42
    
    let value = value as f64;  // f64 类型
    println!("浮点数: {}", value);  // 浮点数: 42
    
    let value = vec![value, value * 2.0];  // Vec<f64> 类型
    println!("向量: {:?}", value);  // 向量: [42.0, 84.0]
}
```

| 特性     | 遮蔽（Shadowing）    | 可变性（mut）  |
| -------- | -------------------- | -------------- |
| 关键字   | `let`（重新声明）    | `mut`          |
| 类型改变 | ✅ 允许               | ❌ 不允许       |
| 内存位置 | 新的内存位置         | 同一内存位置   |
| 原变量   | 被遮蔽（不可访问）   | 被修改         |
| 不可变性 | 新变量可以是不可变的 | 必须声明为可变 |

#### 4.2.3 遮蔽后原变量的状态

```rust
fn main() {
    let x = String::from("hello");
    println!("原始 x: {}", x);  // 原始 x: hello
    
    let x = x.len();  // 原来的 String 被 drop
    println!("遮蔽后 x: {}", x);  // 遮蔽后 x: 5
    
    // 原来的 String 已经不存在了
    
    // 验证：使用引用来观察
    let y = String::from("world");
    let y_ref = &y;
    
    // 下面会编译错误，因为还有活跃的引用
    // let y = 123;  // 错误：cannot move out of `y` because it is borrowed
    
    println!("y 引用: {}", y_ref);  // y 引用: world
}
```

#### 4.2.4 编译器对两者的不同处理

```rust
fn main() {
    // 编译器对遮蔽的处理
    let x = 5;
    #[allow(unused_variables)]
    let x = 10;  // 编译器可能警告：未使用的变量（如果没有使用）
    println!("x = {}", x);  // x = 10
    
    // 编译器对可变性的处理
    let mut y = 5;
    y = 10;  // 没有警告，这是正常的修改
    println!("y = {}", y);  // y = 10
    
    // 不必要的 mut 会收到警告
    let mut z = 5;  // 警告：variable does not need to be mutable
    println!("z = {}", z);  // z = 5
}
```

### 4.3 遮蔽的应用场景

#### 4.3.1 类型转换时保持变量名

```rust
fn main() {
    // 场景：解析用户输入
    let input = "  42  ";  // 模拟用户输入（带空格）
    println!("原始输入: '{}'", input);  // 原始输入: '  42  '
    
    let input = input.trim();  // 去除空格，仍是 &str
    println!("去空格后: '{}'", input);  // 去空格后: '42'
    
    let input: i32 = input.parse().unwrap();  // 解析为数字
    println!("解析后: {}", input);  // 解析后: 42
    
    let input = input * 2;  // 计算
    println!("计算后: {}", input);  // 计算后: 84
}
```

#### 4.3.2 数据处理管道

```rust
fn main() {
    let data = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    println!("原始数据: {:?}", data);  // 原始数据: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    
    // 过滤偶数
    let data: Vec<i32> = data.into_iter().filter(|x| x % 2 == 0).collect();
    println!("偶数: {:?}", data);  // 偶数: [2, 4, 6, 8, 10]
    
    // 平方
    let data: Vec<i32> = data.into_iter().map(|x| x * x).collect();
    println!("平方: {:?}", data);  // 平方: [4, 16, 36, 64, 100]
    
    // 求和
    let data: i32 = data.into_iter().sum();
    println!("总和: {}", data);  // 总和: 220
}
```

#### 4.3.3 单位转换

```rust
fn main() {
    // 温度转换
    let temperature = 100.0_f64;  // 摄氏度
    println!("摄氏度: {}°C", temperature);  // 摄氏度: 100°C
    
    let temperature = temperature * 9.0 / 5.0 + 32.0;  // 转华氏度
    println!("华氏度: {}°F", temperature);  // 华氏度: 212°F
    
    // 距离转换
    let distance = 1000.0_f64;  // 米
    println!("米: {}m", distance);  // 米: 1000m
    
    let distance = distance / 1000.0;  // 转公里
    println!("公里: {}km", distance);  // 公里: 1km
    
    let distance = distance * 0.621371;  // 转英里
    println!("英里: {:.2}mi", distance);  // 英里: 0.62mi
}
```

#### 4.3.4 逐步细化数据

```rust
fn main() {
    // 处理可能为空的数据
    let config = Some("debug=true;level=5");
    
    let config = config.unwrap_or("debug=false;level=1");
    println!("配置字符串: {}", config);  // 配置字符串: debug=true;level=5
    
    let config: Vec<&str> = config.split(';').collect();
    println!("配置项: {:?}", config);  // 配置项: ["debug=true", "level=5"]
    
    // 解析第一个配置项
    if let Some(first) = config.get(0) {
        let parts: Vec<&str> = first.split('=').collect();
        println!("键: {}, 值: {}", parts[0], parts[1]);  // 键: debug, 值: true
    }
}
```

### 4.4 遮蔽的注意事项

#### 4.4.1 可能导致的混淆

```rust
fn main() {
    let x = 5;
    
    {
        let x = 10;  // 内层遮蔽
        println!("内层 x: {}", x);  // 内层 x: 10
    }
    
    println!("外层 x: {}", x);  // 外层 x: 5（不是 10！）
    
    // 潜在的混淆场景
    let result = "计算结果";
    // ... 很多代码 ...
    let result = 42;  // 遮蔽了字符串
    // ... 更多代码 ...
    // 这里可能忘记 result 已经是数字了
    println!("result: {}", result);  // result: 42
}
```

#### 4.4.2 调试时的影响

```rust
fn main() {
    let value = "初始值";
    println!("[1] value = {}", value);  // [1] value = 初始值
    
    let value = 100;
    println!("[2] value = {}", value);  // [2] value = 100
    
    let value = value as f64 / 3.0;
    println!("[3] value = {:.2}", value);  // [3] value = 33.33
    
    // 调试时需要注意：
    // - 每次 let value 都是新变量
    // - 类型在变化
    // - 使用 dbg! 宏可以帮助调试
    let debug_value = dbg!(value * 2.0);  // [src/main.rs:14] value * 2.0 = 66.66...
    println!("debug_value = {:.2}", debug_value);  // debug_value = 66.67
}
```

#### 4.4.3 最佳实践建议

```rust
fn main() {
    // ✅ 好的实践：用于类型转换，语义清晰
    let user_input = "42";
    let user_input: i32 = user_input.parse().unwrap();
    println!("用户输入的数字: {}", user_input);  // 用户输入的数字: 42
    
    // ✅ 好的实践：用于数据处理管道
    let raw = "  HELLO WORLD  ";
    let raw = raw.trim();
    let raw = raw.to_lowercase();
    println!("处理后: {}", raw);  // 处理后: hello world
    
    // ❌ 不好的实践：无关的类型转换
    let count = 5;  // 数量
    let count = "五个";  // 突然变成字符串，语义不清
    println!("count: {}", count);  // count: 五个
    
    // ✅ 更好的做法：使用不同的变量名
    let count_num = 5;
    let count_str = "五个";
    println!("数字: {}, 字符串: {}", count_num, count_str);
    // 数字: 5, 字符串: 五个
}
```

---

## 五、常量声明

### 5.1 `const` 关键字

#### 5.1.1 `const` 的基本语法

常量使用 `const` 关键字声明，其值在**编译时**就必须确定，并且在整个程序运行期间永远不变。

```rust
// 全局常量
const MAX_POINTS: u32 = 100_000;
const PI: f64 = 3.141592653589793;
const APP_NAME: &str = "My Rust App";

fn main() {
    println!("MAX_POINTS = {}", MAX_POINTS);  // MAX_POINTS = 100000
    println!("PI = {}", PI);  // PI = 3.141592653589793
    println!("APP_NAME = {}", APP_NAME);  // APP_NAME = My Rust App
    
    // 局部常量
    const LOCAL_CONST: i32 = 42;
    println!("LOCAL_CONST = {}", LOCAL_CONST);  // LOCAL_CONST = 42
}
```

#### 5.1.2 必须显式标注类型

```rust
const MAX_SIZE: usize = 1024;
const THRESHOLD: f64 = 0.5;
const MESSAGE: &str = "Hello";

// 错误示例（不能编译）：
// const NO_TYPE = 42;  // 错误：缺少类型注解

fn main() {
    println!("MAX_SIZE = {}", MAX_SIZE);  // MAX_SIZE = 1024
    println!("THRESHOLD = {}", THRESHOLD);  // THRESHOLD = 0.5
}
```

#### 5.1.3 必须使用常量表达式初始化

```rust
const A: i32 = 5;
const B: i32 = 10;
const SUM: i32 = A + B;  // ✅ 常量表达式
const PRODUCT: i32 = A * B;  // ✅ 常量表达式

fn main() {
    println!("SUM = {}", SUM);  // SUM = 15
    println!("PRODUCT = {}", PRODUCT);  // PRODUCT = 50
}
```

#### 5.1.4 命名规范（SCREAMING_SNAKE_CASE）

```rust
// ✅ 正确的命名风格
const MAX_CONNECTIONS: u32 = 100;
const DEFAULT_TIMEOUT_MS: u64 = 5000;
const API_BASE_URL: &str = "https://api.example.com";

fn main() {
    println!("MAX_CONNECTIONS = {}", MAX_CONNECTIONS);  // MAX_CONNECTIONS = 100
}
```

### 5.2 常量的特性

#### 5.2.1 编译时求值

```rust
const SECONDS_PER_MINUTE: u32 = 60;
const MINUTES_PER_HOUR: u32 = 60;
const HOURS_PER_DAY: u32 = 24;
const SECONDS_PER_DAY: u32 = SECONDS_PER_MINUTE * MINUTES_PER_HOUR * HOURS_PER_DAY;

fn main() {
    println!("每天有 {} 秒", SECONDS_PER_DAY);  // 每天有 86400 秒
}
```

#### 5.2.2 内联替换机制

常量会被编译器**内联**到使用它们的地方，不会占用固定的内存地址。

```rust
const MULTIPLIER: i32 = 10;

fn main() {
    let a = MULTIPLIER;  // 编译后等价于: let a = 10;
    let b = MULTIPLIER * 2;  // 编译后等价于: let b = 20;
    println!("a = {}, b = {}", a, b);  // a = 10, b = 20
}
```

#### 5.2.3 无固定内存地址

```rust
const VALUE: i32 = 42;

fn main() {
    let a = VALUE;
    let b = VALUE;
    println!("a 的地址: {:p}", &a);
    println!("b 的地址: {:p}", &b);
    // 输出两个不同的地址
}
```

#### 5.2.4 可在任意作用域声明

```rust
const GLOBAL_CONST: i32 = 100;

fn main() {
    const LOCAL_CONST: i32 = 300;
    {
        const BLOCK_CONST: i32 = 400;
        println!("BLOCK_CONST = {}", BLOCK_CONST);  // BLOCK_CONST = 400
    }
    println!("GLOBAL_CONST = {}", GLOBAL_CONST);  // GLOBAL_CONST = 100
    println!("LOCAL_CONST = {}", LOCAL_CONST);  // LOCAL_CONST = 300
}
```

### 5.3 常量表达式

#### 5.3.1 什么是常量表达式

常量表达式是可以在**编译时**完全计算的表达式。

```rust
const SUM: i32 = 10 + 20;
const BITS: u8 = 0b1010 | 0b0101;
const AND: bool = true && false;

fn main() {
    println!("SUM = {}", SUM);  // SUM = 30
    println!("BITS = {:08b}", BITS);  // BITS = 00001111
    println!("AND = {}", AND);  // AND = false
}
```

#### 5.3.2 允许的常量表达式操作

| 操作类型        | 示例               | 允许 |
| --------------- | ------------------ | ---- |
| 数字字面量      | `42`, `3.14`       | ✅    |
| 算术运算        | `+`, `-`, `*`, `/` | ✅    |
| 位运算          | `&`, `\|`, `^`     | ✅    |
| `const fn` 调用 | `const_function()` | ✅    |
| 普通函数调用    | `runtime_fn()`     | ❌    |
| 堆分配          | `String::new()`    | ❌    |

#### 5.3.3 不允许的操作

```rust
// 以下都不能编译：
// const HEAP_STRING: String = String::from("hello");  // 堆分配
// const RANDOM: i32 = rand::random();  // 运行时函数

fn main() {
    println!("查看上面注释了解不允许的操作");
}
```

#### 5.3.4 常量表达式的限制

```rust
const VALUE: i32 = if true { 10 } else { 20 };
const RESULT: i32 = match 5 { 0 => 0, _ => 100 };

fn main() {
    println!("VALUE = {}", VALUE);  // VALUE = 10
    println!("RESULT = {}", RESULT);  // RESULT = 100
}
```

### 5.4 `const fn` - 常量函数

#### 5.4.1 常量函数的定义

```rust
const fn add(a: i32, b: i32) -> i32 {
    a + b
}

const fn factorial(n: u64) -> u64 {
    if n <= 1 { 1 } else { n * factorial(n - 1) }
}

const SUM: i32 = add(10, 20);
const FACT_10: u64 = factorial(10);

fn main() {
    println!("SUM = {}", SUM);  // SUM = 30
    println!("10! = {}", FACT_10);  // 10! = 3628800
}
```

#### 5.4.2 常量函数的限制

```rust
const fn abs(x: i32) -> i32 {
    if x < 0 { -x } else { x }
}

const fn sum_to_n(n: u32) -> u32 {
    let mut sum = 0;
    let mut i = 1;
    while i <= n {
        sum += i;
        i += 1;
    }
    sum
}

const RESULT: i32 = abs(-5);
const SUM_100: u32 = sum_to_n(100);

fn main() {
    println!("RESULT = {}", RESULT);  // RESULT = 5
    println!("SUM_100 = {}", SUM_100);  // SUM_100 = 5050
}
```

#### 5.4.3 在常量表达式中调用常量函数

```rust
const fn kilobytes(kb: usize) -> usize { kb * 1024 }
const fn megabytes(mb: usize) -> usize { kilobytes(mb * 1024) }

const BUFFER_SIZE: usize = kilobytes(64);
const CACHE_SIZE: usize = megabytes(256);

fn main() {
    println!("BUFFER_SIZE = {} bytes", BUFFER_SIZE);  // BUFFER_SIZE = 65536 bytes
    println!("CACHE_SIZE = {} bytes", CACHE_SIZE);  // CACHE_SIZE = 268435456 bytes
}
```

#### 5.4.4 编译时计算的应用

```rust
const fn generate_squares() -> [i32; 10] {
    let mut result = [0; 10];
    let mut i = 0;
    while i < 10 {
        result[i] = (i * i) as i32;
        i += 1;
    }
    result
}

const SQUARES: [i32; 10] = generate_squares();

fn main() {
    println!("SQUARES = {:?}", SQUARES);  // SQUARES = [0, 1, 4, 9, 16, 25, 36, 49, 64, 81]
}
```

---

## 六、静态变量（Static Variables）

### 6.1 `static` 关键字

#### 6.1.1 `static` 的基本语法

静态变量使用 `static` 关键字声明，它在整个程序生命周期内都存在，并且有**固定的内存地址**。

```rust
static PROGRAM_NAME: &str = "MyApp";
static VERSION: &str = "1.0.0";
static MAX_THREADS: usize = 4;

fn main() {
    println!("程序: {} v{}", PROGRAM_NAME, VERSION);  // 程序: MyApp v1.0.0
    println!("最大线程数: {}", MAX_THREADS);  // 最大线程数: 4
}
```

#### 6.1.2 必须显式标注类型

```rust
static COUNT: u32 = 100;
static RATE: f64 = 0.05;
static ENABLED: bool = true;

fn main() {
    println!("COUNT = {}", COUNT);  // COUNT = 100
    println!("RATE = {}", RATE);  // RATE = 0.05
}
```

#### 6.1.3 初始化要求

​	静态变量必须在编译时可求值，但可以使用函数调用等复杂表达式：

```rust
static ARRAY: [i32; 5] = [1, 2, 3, 4, 5];
static COMPUTED: i32 = 10 * 20;

// 可以使用函数调用，但函数必须是 const fn 或编译器能在编译时求值
static LEN: usize = "hello".len();  // ✅ len() 是 const fn

fn main() {
    println!("ARRAY = {:?}", ARRAY);  // ARRAY = [1, 2, 3, 4, 5]
    println!("COMPUTED = {}", COMPUTED);  // COMPUTED = 200
    println!("LEN = {}", LEN);  // LEN = 5
}
```

#### 6.1.4 命名规范

```rust
static DATABASE_URL: &str = "postgres://localhost/mydb";
static MAX_CONNECTIONS: u32 = 100;

fn main() {
    println!("DATABASE_URL = {}", DATABASE_URL);  // DATABASE_URL = postgres://localhost/mydb
}
```

### 6.2 静态变量的特性

#### 6.2.1 固定的内存地址

```rust
static VALUE: i32 = 42;

fn main() {
    let ptr1 = &VALUE as *const i32;
    let ptr2 = &VALUE as *const i32;
    
    println!("第一次获取地址: {:?}", ptr1);
    println!("第二次获取地址: {:?}", ptr2);
    println!("地址相同: {}", ptr1 == ptr2);  // 地址相同: true
}
```

#### 6.2.2 程序整个生命周期存在

```rust
static GLOBAL_DATA: &str = "全局数据";

fn print_global() {
    println!("在函数中: {}", GLOBAL_DATA);
}

fn main() {
    println!("在 main 中: {}", GLOBAL_DATA);  // 在 main 中: 全局数据
    print_global();  // 在函数中: 全局数据
}
```

#### 6.2.3 `'static` 生命周期

```rust
static MESSAGE: &str = "Hello";

fn get_static_ref() -> &'static str {
    MESSAGE
}

fn main() {
    let s = get_static_ref();
    println!("s = {}", s);  // s = Hello
}
```

#### 6.2.4 全局可访问性

```rust
mod config {
    pub static DEBUG_MODE: bool = true;
}

fn main() {
    if config::DEBUG_MODE {
        println!("调试模式已启用");  // 调试模式已启用
    }
}
```

### 6.3 可变静态变量（`static mut`）

#### 6.3.1 声明可变静态变量

```rust
// ⚠️ 警告：static mut 非常危险，应尽量避免使用
static mut COUNTER: i32 = 0;

fn main() {
    unsafe {
        COUNTER += 1;
        println!("COUNTER = {}", COUNTER);  // COUNTER = 1
        COUNTER += 1;
        println!("COUNTER = {}", COUNTER);  // COUNTER = 2
    }
}
```

#### 6.3.2 必须使用 `unsafe` 块访问

```rust
static mut GLOBAL_COUNTER: u64 = 0;

fn increment() {
    unsafe { GLOBAL_COUNTER += 1; }
}

fn get_count() -> u64 {
    unsafe { GLOBAL_COUNTER }
}

fn main() {
    increment();
    increment();
    println!("计数: {}", get_count());  // 计数: 2
}
```

#### 6.3.3 数据竞争风险

```txt
┌───────────────────────────────────────────┐
│       static mut 的数据竞争风险              │
├───────────────────────────────────────────┤
│ 线程A: 读取x=5 → 计算x+1 → 写入x=6       │
│ 线程B: 读取x=5 → 计算x+1 → 写入x=6       │
│ 结果: x=6 (应该是7!)                      │
└───────────────────────────────────────────┘
```

#### 6.3.4 为何需要 `unsafe` 以及更好的替代方案

```rust
// static mut 是不安全的，因为：
// 1. 多线程同时访问可能导致数据竞争
// 2. 编译器无法静态检查线程安全性
// 3. 程序员必须自己保证安全
// 建议使用原子类型或同步原语代替 static mut

// 使用原子类型替代 static mut
use std::sync::atomic::{AtomicU64, Ordering};

static COUNTER: AtomicU64 = AtomicU64::new(0);

fn main() {
    // 线程安全的操作，不需要 unsafe
    COUNTER.fetch_add(1, Ordering::SeqCst);
    COUNTER.fetch_add(1, Ordering::SeqCst);
    println!("计数: {}", COUNTER.load(Ordering::SeqCst));  // 计数: 2
}

```

### 6.4 `const` vs `static` 对比

#### 6.4.1 内存分配的区别

| 特性     | const              | static     |
| -------- | ------------------ | ---------- |
| 内存分配 | 内联（无固定地址） | 固定地址   |
| 生命周期 | 无                 | `'static`  |
| 可变性   | 不可变             | 可以是 mut |
| 用途     | 编译时常量         | 全局数据   |

```rust
const CONST_VAL: i32 = 100;
static STATIC_VAL: i32 = 100;

fn main() {
    // const 被内联
    let a = CONST_VAL;
    let b = CONST_VAL;
    println!("const a 地址: {:p}", &a);
    println!("const b 地址: {:p}", &b);  // 不同地址
    
    // static 有固定地址
    let c = &STATIC_VAL;
    let d = &STATIC_VAL;
    println!("static c 地址: {:p}", c);
    println!("static d 地址: {:p}", d);  // 相同地址
}
```

#### 6.4.2 地址稳定性的区别

```rust
const CONST_STR: &str = "hello";
static STATIC_STR: &str = "hello";

fn get_const_ptr() -> *const u8 {
    CONST_STR.as_ptr()
}

fn get_static_ptr() -> *const u8 {
    STATIC_STR.as_ptr()
}

fn main() {
    // static 的指针始终相同
    let p1 = get_static_ptr();
    let p2 = get_static_ptr();
    println!("static 指针相同: {}", p1 == p2);  // true
}
```

#### 6.4.3 可变性的区别

```rust
static mut MUTABLE_STATIC: i32 = 0;
// const mut NOT_ALLOWED: i32 = 0;  // 错误: const 不能是 mut

fn main() {
    unsafe {
        MUTABLE_STATIC = 10;
        println!("MUTABLE_STATIC = {}", MUTABLE_STATIC);  // MUTABLE_STATIC = 10
    }
}
```

#### 6.4.4 使用场景的选择

```rust
// 使用 const: 编译时常量，数学常数
const PI: f64 = 3.14159265358979;
const MAX_SIZE: usize = 1024;

// 使用 static: 需要固定地址或全局状态
static VERSION: &str = "1.0.0";
static INIT_DONE: std::sync::atomic::AtomicBool = 
    std::sync::atomic::AtomicBool::new(false);

fn main() {
    println!("PI = {}", PI);  // PI = 3.14159265358979
    println!("VERSION = {}", VERSION);  // VERSION = 1.0.0
}
```

#### 6.4.5 性能考量

```rust
// const 通常更高效，因为被内联
const FACTOR: i32 = 10;

fn calculate(x: i32) -> i32 {
    x * FACTOR  // FACTOR 被内联为 10
}

fn main() {
    let result = calculate(5);
    println!("result = {}", result);  // result = 50
}
```

---

## 七、作用域与生命周期

### 7.1 变量作用域

#### 7.1.1 块作用域的定义

作用域是变量有效的代码范围，由花括号 `{}` 定义。

```rust
fn main() {
    // 主作用域开始
    let x = 5;
    println!("x = {}", x);  // x = 5
    
    {   // 内层作用域开始
        let y = 10;
        println!("y = {}", y);  // y = 10
        println!("x 在内层 = {}", x);  // x 在内层 = 5
    }   // y 在这里结束
    
    // println!("{}", y);  // 错误: y 不在作用域内
}   // x 在这里结束
```

#### 7.1.2 作用域的开始与结束

```txt
┌───────────────────────────────────────────┐
│           变量作用域生命周期                │
├───────────────────────────────────────────┤
│ let x = value;  // ← 作用域开始         │
│     │                                    │
│     │  使用 x ...                        │
│     │                                    │
│     ▼                                    │
│ }  // ← 作用域结束，x 被 drop               │
└───────────────────────────────────────────┘
```

```rust
fn main() {
    println!("主函数开始");
    
    let s = String::from("hello");
    println!("创建了: {}", s);  // 创建了: hello
    
    {
        let t = String::from("world");
        println!("内层创建: {}", t);  // 内层创建: world
    }  // t 在这里被释放
    
    println!("主函数结束前: {}", s);  // 主函数结束前: hello
}  // s 在这里被释放
```

#### 7.1.3 嵌套作用域

```rust
fn main() {
    let a = 1;
    {
        let b = 2;
        {
            let c = 3;
            println!("a={}, b={}, c={}", a, b, c);  // a=1, b=2, c=3
        }
        println!("a={}, b={}", a, b);  // a=1, b=2
    }
    println!("a={}", a);  // a=1
}
```

#### 7.1.4 作用域与变量可见性

```rust
fn main() {
    let x = "outer";
    
    {
        let x = "inner";  // 遮蔽外层的 x
        println!("内层 x = {}", x);  // 内层 x = inner
    }
    
    println!("外层 x = {}", x);  // 外层 x = outer
}
```

### 7.2 块表达式

#### 7.2.1 块作为表达式

```rust
fn main() {
    let y = {
        let x = 3;
        x + 1  // 没有分号，这是表达式，作为块的返回值
    };
    
    println!("y = {}", y);  // y = 4
}
```

#### 7.2.2 块的返回值

```rust
fn main() {
    // 块返回最后一个表达式的值
    let result = {
        let a = 10;
        let b = 20;
        a + b  // 返回 30
    };
    println!("result = {}", result);  // result = 30
    
    // 带分号的块返回 ()
    let unit = {
        let x = 5;
        x + 1;  // 注意分号
    };
    println!("unit = {:?}", unit);  // unit = ()
}
```

#### 7.2.3 使用块进行条件初始化

```rust
fn main() {
    let condition = true;
    
    let value = if condition {
        let x = 10;
        x * 2
    } else {
        let y = 5;
        y + 3
    };
    
    println!("value = {}", value);  // value = 20
}
```

#### 7.2.4 块表达式的应用场景

```rust
fn main() {
    // 场景1：复杂初始化
    let config = {
        let base = 100;
        let factor = 1.5;
        (base as f64 * factor) as i32
    };
    println!("config = {}", config);  // config = 150
    
    // 场景2：限制临时变量作用域
    let final_result = {
        let mut temp = Vec::new();
        temp.push(1);
        temp.push(2);
        temp.iter().sum::<i32>()
    };  // temp 在这里被释放
    println!("final_result = {}", final_result);  // final_result = 3
}
```

### 7.3 变量的生命周期

#### 7.3.1 生命周期的概念

生命周期是引用有效的范围，Rust 编译器使用生命周期来保证引用永远有效。

```rust
fn main() {
    let r;
    {
        let x = 5;
        r = &x;
        println!("r = {}", r);  // r = 5
    }
    // println!("{}", r);  // 错误: x 已经不存在
}
```

#### 7.3.2 变量创建与销毁的时机

```rust
struct Droppable {
    name: &'static str,
}

impl Drop for Droppable {
    fn drop(&mut self) {
        println!("{} 被销毁", self.name);
    }
}

fn main() {
    let a = Droppable { name: "A" };
    println!("创建了 A");
    
    {
        let b = Droppable { name: "B" };
        println!("创建了 B");
    }  // B 在这里被销毁
    
    println!("主函数结束");
}  // A 在这里被销毁
// 输出:
// 创建了 A
// 创建了 B
// B 被销毁
// 主函数结束
// A 被销毁
```

#### 7.3.3 作用域结束时的自动清理

```rust
fn main() {
    {
        let s = String::from("会被自动清理");
        println!("s = {}", s);  // s = 会被自动清理
    }  // s 的内存自动释放
    
    // 不需要手动 free 或 delete
}
```

#### 7.3.4 `Drop` trait 简介

```rust
struct FileHandler {
    filename: String,
}

impl Drop for FileHandler {
    fn drop(&mut self) {
        println!("关闭文件: {}", self.filename);
    }
}

fn main() {
    let file = FileHandler {
        filename: String::from("data.txt"),
    };
    println!("打开文件: {}", file.filename);  // 打开文件: data.txt
}  // 关闭文件: data.txt
```

### 7.4 常量的作用域

#### 7.4.1 全局常量

```rust
const GLOBAL: i32 = 100;

mod inner {
    pub fn use_global() {
        println!("在模块中使用 GLOBAL = {}", super::GLOBAL);
    }
}

fn main() {
    println!("GLOBAL = {}", GLOBAL);  // GLOBAL = 100
    inner::use_global();  // 在模块中使用 GLOBAL = 100
}
```

#### 7.4.2 局部常量

```rust
fn main() {
    const LOCAL: i32 = 42;
    
    {
        const BLOCK_CONST: i32 = 100;
        println!("BLOCK_CONST = {}", BLOCK_CONST);  // BLOCK_CONST = 100
    }
    // println!("{}", BLOCK_CONST);  // 错误: 不在作用域
    
    println!("LOCAL = {}", LOCAL);  // LOCAL = 42
}
```

#### 7.4.3 常量的可见性

```rust
mod config {
    pub const PUBLIC_CONST: i32 = 100;
    const PRIVATE_CONST: i32 = 200;  // 私有
    
    pub fn get_private() -> i32 {
        PRIVATE_CONST
    }
}

fn main() {
    println!("PUBLIC = {}", config::PUBLIC_CONST);  // PUBLIC = 100
    // println!("{}", config::PRIVATE_CONST);  // 错误: 私有
    println!("PRIVATE = {}", config::get_private());  // PRIVATE = 200
}
```

---

## 八、模式匹配与解构

### 8.1 `let` 语句中的模式匹配

#### 8.1.1 简单模式绑定

```rust
fn main() {
    // 最简单的模式：变量名
    let x = 5;
    println!("x = {}", x);  // x = 5
    
    // 类型注解
    let y: i32 = 10;
    println!("y = {}", y);  // y = 10
    
    // 可变绑定
    let mut z = 15;
    z += 1;
    println!("z = {}", z);  // z = 16
}
```

#### 8.1.2 元组解构

```rust
fn main() {
    let point = (3, 4);
    let (x, y) = point;
    println!("x = {}, y = {}", x, y);  // x = 3, y = 4
    
    // 嵌套元组
    let nested = ((1, 2), (3, 4));
    let ((a, b), (c, d)) = nested;
    println!("a={}, b={}, c={}, d={}", a, b, c, d);  // a=1, b=2, c=3, d=4
    
    // 部分解构
    let triple = (1, 2, 3);
    let (first, ..) = triple;
    println!("first = {}", first);  // first = 1
}
```

#### 8.1.3 结构体解构

```rust
struct Point {
    x: i32,
    y: i32,
}

struct Color(u8, u8, u8);  // 元组结构体

fn main() {
    let p = Point { x: 10, y: 20 };
    
    // 解构结构体
    let Point { x, y } = p;
    println!("x = {}, y = {}", x, y);  // x = 10, y = 20
    
    // 使用不同的变量名
    let Point { x: a, y: b } = p;
    println!("a = {}, b = {}", a, b);  // a = 10, b = 20
    
    // 解构元组结构体
    let color = Color(255, 128, 0);
    let Color(r, g, b) = color;
    println!("RGB: {}, {}, {}", r, g, b);  // RGB: 255, 128, 0
}
```

#### 8.1.4 枚举解构

```rust
enum Message {
    Quit,
    Move { x: i32, y: i32 },
    Write(String),
    ChangeColor(u8, u8, u8),
}

fn main() {
    let msg = Message::Move { x: 10, y: 20 };
    
    // 使用 if let 解构
    if let Message::Move { x, y } = msg {
        println!("移动到 ({}, {})", x, y);  // 移动到 (10, 20)
    }
    
    let msg2 = Message::Write(String::from("Hello"));
    if let Message::Write(text) = msg2 {
        println!("消息: {}", text);  // 消息: Hello
    }
}
```

### 8.2 忽略模式

#### 8.2.1 使用 `_` 忽略值

```rust
fn main() {
    let point = (1, 2, 3);
    
    // 忽略第二个值
    let (x, _, z) = point;
    println!("x = {}, z = {}", x, z);  // x = 1, z = 3
    
    // 忽略函数返回值
    let _ = some_function();
    
    // 在 match 中忽略
    let value = Some(5);
    match value {
        Some(x) => println!("值: {}", x),  // 值: 5
        _ => println!("无值"),
    }
}

fn some_function() -> i32 {
    42
}
```

#### 8.2.2 使用 `..` 忽略剩余部分

```rust
fn main() {
    let numbers = (1, 2, 3, 4, 5);
    
    // 忽略中间部分
    let (first, .., last) = numbers;
    println!("first = {}, last = {}", first, last);  // first = 1, last = 5
    
    // 忽略后面
    let (a, b, ..) = numbers;
    println!("a = {}, b = {}", a, b);  // a = 1, b = 2
    
    // 结构体中使用
    struct Point { x: i32, y: i32, z: i32 }
    let p = Point { x: 1, y: 2, z: 3 };
    let Point { x, .. } = p;
    println!("x = {}", x);  // x = 1
}
```

#### 8.2.3 `_` 前缀忽略未使用警告

```rust
fn main() {
    // 使用 _ 前缀避免未使用警告
    let _unused = 42;
    
    // 对比：不使用会有警告
    // let unused = 42;  // 警告: unused variable
    
    // 常见于临时变量或调试
    let _debug_info = get_debug_info();
}

fn get_debug_info() -> String {
    String::from("debug")
}
```

#### 8.2.4 忽略模式的应用

```rust
fn main() {
    let result: Result<i32, &str> = Ok(42);
    
    // 只关心成功情况
    if let Ok(value) = result {
        println!("成功: {}", value);  // 成功: 42
    }
    
    // 迭代时忽略索引
    let items = vec!["a", "b", "c"];
    for (_, item) in items.iter().enumerate() {
        println!("项: {}", item);
    }
    // 项: a
    // 项: b
    // 项: c
}
```

### 8.3 `if let` 与 `while let`

#### 8.3.1 条件解构绑定

```rust
fn main() {
    let some_value = Some(42);
    
    // 使用 if let
    if let Some(x) = some_value {
        println!("x = {}", x);  // x = 42
    }
    
    // 等价的 match
    match some_value {
        Some(x) => println!("match: x = {}", x),  // match: x = 42
        None => {}
    }
    
    // 带 else 的 if let
    let none_value: Option<i32> = None;
    if let Some(x) = none_value {
        println!("x = {}", x);
    } else {
        println!("没有值");  // 没有值
    }
}
```

#### 8.3.2 简化 `match` 表达式

```rust
enum Coin {
    Penny,
    Nickel,
    Dime,
    Quarter,
}

fn main() {
    let coin = Coin::Quarter;
    
    // 只关心 Quarter
    if let Coin::Quarter = coin {
        println!("这是一个 25 美分硬币");  // 这是一个 25 美分硬币
    }
}
```

#### 8.3.3 循环中的解构

```rust
fn main() {
    let mut stack = vec![1, 2, 3, 4, 5];
    
    // while let 循环
    while let Some(top) = stack.pop() {
        println!("弹出: {}", top);
    }
    // 弹出: 5
    // 弹出: 4
    // 弹出: 3
    // 弹出: 2
    // 弹出: 1
    
    println!("stack 现在为空: {:?}", stack);  // stack 现在为空: []
}
```

### 8.4 `match` 表达式中的变量绑定

#### 8.4.1 模式中的变量绑定

```rust
fn main() {
    let x = Some(5);
    
    match x {
        Some(value) => println!("值是: {}", value),  // 值是: 5
        None => println!("无值"),
    }
    
    // 在 match 分支中创建新变量
    let pair = (2, 3);
    match pair {
        (0, y) => println!("y = {}", y),
        (x, 0) => println!("x = {}", x),
        (x, y) => println!("x = {}, y = {}", x, y),  // x = 2, y = 3
    }
}
```

#### 8.4.2 守卫条件（match guards）

```rust
fn main() {
    let num = Some(4);
    
    match num {
        Some(x) if x < 5 => println!("x < 5: {}", x),  // x < 5: 4
        Some(x) => println!("x >= 5: {}", x),
        None => println!("无值"),
    }
    
    let y = 10;
    let x = Some(5);
    match x {
        Some(n) if n == y => println!("n == y = {}", n),
        Some(n) => println!("n = {}, y = {}", n, y),  // n = 5, y = 10
        None => println!("无值"),
    }
}
```

#### 8.4.3 `@` 绑定操作符

```rust
fn main() {
    let msg = Message::Hello { id: 5 };
    
    match msg {
        Message::Hello { id: id_var @ 3..=7 } => {
            println!("id 在范围内: {}", id_var);  // id 在范围内: 5
        }
        Message::Hello { id: 10..=12 } => {
            println!("id 在另一个范围内");
        }
        Message::Hello { id } => {
            println!("id: {}", id);
        }
    }
}

enum Message {
    Hello { id: i32 },
}
```

---

## 九、类型注解与推断

### 9.1 显式类型注解

#### 9.1.1 类型注解语法

```rust
fn main() {
    // 基本类型注解
    let x: i32 = 5;
    let y: f64 = 3.14;
    let z: bool = true;
    let s: &str = "hello";
    
    println!("x={}, y={}, z={}, s={}", x, y, z, s);
    // x=5, y=3.14, z=true, s=hello
    
    // 复合类型注解
    let arr: [i32; 3] = [1, 2, 3];
    let tuple: (i32, f64) = (10, 3.14);
    let vec: Vec<i32> = vec![1, 2, 3];
    
    println!("arr={:?}, tuple={:?}, vec={:?}", arr, tuple, vec);
    // arr=[1, 2, 3], tuple=(10, 3.14), vec=[1, 2, 3]
}
```

#### 9.1.2 何时必须使用类型注解

```rust
fn main() {
    // 1. 常量必须注解类型
    const MAX: u32 = 100;
    
    // 2. 静态变量必须注解类型
    static VERSION: &str = "1.0";
    
    // 3. 编译器无法推断时
    let guess: u32 = "42".parse().expect("解析失败");
    println!("guess = {}", guess);  // guess = 42
    
    // 不注解会报错
    // let guess2 = "42".parse().expect("解析失败");  // 错误!
    
    // 4. 集合类型初始化为空时
    let empty_vec: Vec<i32> = Vec::new();
    println!("empty_vec = {:?}", empty_vec);  // empty_vec = []
}
```

#### 9.1.3 类型注解的位置

```rust
fn main() {
    // 变量声明处
    let x: i32 = 5;
    
    // 解构时
    let (a, b): (i32, f64) = (1, 2.0);
    println!("a={}, b={}", a, b);  // a=1, b=2
    
    // 函数参数和返回值
    fn add(x: i32, y: i32) -> i32 {
        x + y
    }
    println!("add = {}", add(1, 2));  // add = 3
    
    // 闭包参数
    let add_one = |x: i32| -> i32 { x + 1 };
    println!("add_one = {}", add_one(5));  // add_one = 6
}
```

### 9.2 类型推断

#### 9.2.1 Rust的类型推断机制

```rust
fn main() {
    // Rust 编译器可以推断类型
    let x = 5;  // 推断为 i32
    let y = 3.14;  // 推断为 f64
    let z = true;  // 推断为 bool
    let s = "hello";  // 推断为 &str
    
    println!("x: i32 = {}", x);  // x: i32 = 5
    println!("y: f64 = {}", y);  // y: f64 = 3.14
}
```

#### 9.2.2 从初始值推断

```rust
fn main() {
    let a = 42;  // i32
    let b = 42.0;  // f64
    let c = 'a';  // char
    let d = "hello";  // &str
    let e = String::from("hello");  // String
    let f = vec![1, 2, 3];  // Vec<i32>
    let g = [1, 2, 3];  // [i32; 3]
    
    println!("f = {:?}", f);  // f = [1, 2, 3]
}
```

#### 9.2.3 从使用方式推断

```rust
fn main() {
    // 从后续使用推断类型
    let mut vec = Vec::new();  // 此时类型未知
    vec.push(1);  // 现在推断为 Vec<i32>
    vec.push(2);
    println!("vec = {:?}", vec);  // vec = [1, 2]
    
    // 从函数调用推断
    let x = returns_i32();
    println!("x = {}", x);  // x = 42
}

fn returns_i32() -> i32 {
    42
}
```

#### 9.2.4 推断的局限性

```rust
fn main() {
    // 需要明确类型的情况
    let parsed: i32 = "42".parse().unwrap();  // 必须注解
    println!("parsed = {}", parsed);  // parsed = 42
    
    // 使用 turbofish 语法
    let parsed2 = "42".parse::<i32>().unwrap();
    println!("parsed2 = {}", parsed2);  // parsed2 = 42
    
    // 集合类型需要元素类型
    let empty: Vec<i32> = Vec::new();
    // let empty2 = Vec::new();  // 错误: 无法推断类型
}
```

### 9.3 数字字面量的类型

#### 9.3.1 整数字面量后缀

```rust
fn main() {
    let a = 42i8;
    let b = 42i16;
    let c = 42i32;
    let d = 42i64;
    let e = 42i128;
    let f = 42isize;
    
    let g = 42u8;
    let h = 42u16;
    let i = 42u32;
    let j = 42u64;
    let k = 42u128;
    let l = 42usize;
    
    println!("a={}, b={}, c={}, d={}", a, b, c, d);
    // a=42, b=42, c=42, d=42
    
    // 可以用下划线分隔
    let large = 1_000_000_i64;
    println!("large = {}", large);  // large = 1000000
}
```

#### 9.3.2 浮点数字面量后缀

```rust
fn main() {
    let a = 3.14f32;
    let b = 3.14f64;
    
    println!("a = {} (f32)", a);  // a = 3.14 (f32)
    println!("b = {} (f64)", b);  // b = 3.14 (f64)
    
    // 科学计数法
    let c = 1.5e10_f64;
    let d = 2.5e-3_f32;
    println!("c = {}, d = {}", c, d);  // c = 15000000000, d = 0.0025
}
```

#### 9.3.3 默认类型

```rust
fn main() {
    // 默认整数类型是 i32
    let x = 42;
    println!("默认整数: {}", std::any::type_name::<i32>());
    
    // 默认浮点类型是 f64
    let y = 3.14;
    println!("默认浮点: {}", std::any::type_name::<f64>());
    
    println!("x = {}, y = {}", x, y);  // x = 42, y = 3.14
}
```

#### 9.3.4 进制表示

```rust
fn main() {
    // 二进制
    let binary = 0b1010;  // 10
    println!("二进制 0b1010 = {}", binary);  // 二进制 0b1010 = 10
    
    // 八进制
    let octal = 0o17;  // 15
    println!("八进制 0o17 = {}", octal);  // 八进制 0o17 = 15
    
    // 十六进制
    let hex = 0xff;  // 255
    println!("十六进制 0xff = {}", hex);  // 十六进制 0xff = 255
    
    // 字节字面量
    let byte = b'A';  // u8
    println!("字节 b'A' = {}", byte);  // 字节 b'A' = 65
}
```

### 9.4 类型转换基础

#### 9.4.1 `as` 关键字

```rust
fn main() {
    // 数值类型转换
    let a: i32 = 42;
    let b: i64 = a as i64;
    let c: f64 = a as f64;
    println!("a={}, b={}, c={}", a, b, c);  // a=42, b=42, c=42
    
    // 截断转换（可能丢失数据）
    let large: i32 = 1000;
    let small: u8 = large as u8;  // 截断为 232
    println!("large={}, small={}", large, small);  // large=1000, small=232
    
    // 字符和整数
    let ch = 'A';
    let code = ch as u32;
    println!("'{}' = {}", ch, code);  // 'A' = 65
}
```

#### 9.4.2 `From`/`Into` trait

```rust
fn main() {
    // From trait
    let s: String = String::from("hello");
    let num: i64 = i64::from(42i32);
    println!("s = {}, num = {}", s, num);  // s = hello, num = 42
    
    // Into trait (自动实现)
    let n: i32 = 42;
    let big: i64 = n.into();
    println!("big = {}", big);  // big = 42
}
```

#### 9.4.3 `TryFrom`/`TryInto` trait

```rust
use std::convert::TryInto;

fn main() {
    // 安全转换
    let big: i64 = 42;
    let small: Result<i32, _> = big.try_into();
    println!("small = {:?}", small);  // small = Ok(42)
    
    // 转换失败
    let too_big: i64 = i64::MAX;
    let result: Result<i32, _> = too_big.try_into();
    println!("result = {:?}", result);  // result = Err(...)
}
```

#### 9.4.4 类型转换的安全性

| 转换方式          | 安全性 | 说明           |
| ----------------- | ------ | -------------- |
| `as`              | 不安全 | 可能截断或溢出 |
| `From/Into`       | 安全   | 只实现安全转换 |
| `TryFrom/TryInto` | 安全   | 返回 Result    |

```rust
fn main() {
    // as 可能不安全
    let x: i32 = 1000;
    let y: u8 = x as u8;  // 截断
    println!("x={}, y={}", x, y);  // x=1000, y=232
    
    // TryInto 更安全
    use std::convert::TryInto;
    let result: Result<u8, _> = x.try_into();
    match result {
        Ok(v) => println!("转换成功: {}", v),
        Err(_) => println!("转换失败: 值太大"),  // 转换失败: 值太大
    }
}
```

---

## 十、线程安全的静态变量

### 10.1 原子类型

#### 10.1.1 原子类型简介

原子类型提供了线程安全的操作，无需使用锁。

```rust
use std::sync::atomic::{AtomicBool, AtomicI32, AtomicUsize, Ordering};

static INITIALIZED: AtomicBool = AtomicBool::new(false);
static COUNTER: AtomicI32 = AtomicI32::new(0);
static VISITOR_COUNT: AtomicUsize = AtomicUsize::new(0);

fn main() {
    // 线程安全的操作
    INITIALIZED.store(true, Ordering::SeqCst);
    COUNTER.fetch_add(1, Ordering::SeqCst);
    VISITOR_COUNT.fetch_add(1, Ordering::SeqCst);
    
    println!("初始化: {}", INITIALIZED.load(Ordering::SeqCst));  // 初始化: true
    println!("计数器: {}", COUNTER.load(Ordering::SeqCst));  // 计数器: 1
    println!("访问量: {}", VISITOR_COUNT.load(Ordering::SeqCst));  // 访问量: 1
}
```

#### 10.1.2 `AtomicBool`、`AtomicI32` 等

```rust
use std::sync::atomic::{AtomicBool, AtomicI32, AtomicI64, Ordering};

static FLAG: AtomicBool = AtomicBool::new(false);
static COUNT: AtomicI32 = AtomicI32::new(0);
static TOTAL: AtomicI64 = AtomicI64::new(0);

fn main() {
    // 布尔原子操作
    FLAG.store(true, Ordering::Relaxed);
    let was_false = FLAG.swap(false, Ordering::Relaxed);
    println!("原来是: {}", was_false);  // 原来是: true
    
    // 整数原子操作
    COUNT.fetch_add(10, Ordering::Relaxed);
    COUNT.fetch_sub(3, Ordering::Relaxed);
    println!("计数: {}", COUNT.load(Ordering::Relaxed));  // 计数: 7
    
    TOTAL.fetch_add(100, Ordering::Relaxed);
    println!("总计: {}", TOTAL.load(Ordering::Relaxed));  // 总计: 100
}
```

#### 10.1.3 原子操作方法

| 方法                 | 说明         |
| -------------------- | ------------ |
| `load()`             | 读取值       |
| `store()`            | 存储值       |
| `swap()`             | 交换值       |
| `fetch_add()`        | 加并返回旧值 |
| `fetch_sub()`        | 减并返回旧值 |
| `compare_exchange()` | CAS 操作     |

```rust
use std::sync::atomic::{AtomicI32, Ordering};

static VALUE: AtomicI32 = AtomicI32::new(0);

fn main() {
    // CAS (Compare And Swap)
    let result = VALUE.compare_exchange(0, 10, Ordering::SeqCst, Ordering::SeqCst);
    println!("CAS 结果: {:?}", result);  // CAS 结果: Ok(0)
    
    println!("当前值: {}", VALUE.load(Ordering::SeqCst));  // 当前值: 10
}
```

#### 10.1.4 内存顺序（Ordering）

​	内存顺序定义了原子操作的内存可见性顺序，有多个级别：

```rust
use std::sync::atomic::Ordering;

/*
Ordering 选项：
- Relaxed: 最宽松，仅保证原子性，不保证顺序
- Acquire: 读取操作，保证后续的读取/写入不会被重排到前面
- Release: 写入操作，保证前面的读取/写入不会被重排到后面
- AcqRel: Acquire + Release，用于读-改-写操作
- SeqCst: 最严格，顺序一致性，保证所有线程看到相同的操作顺序
*/

fn main() {
    use std::sync::atomic::AtomicI32;
    static DATA: AtomicI32 = AtomicI32::new(0);
    
    // 典型的使用模式
    DATA.store(42, Ordering::Release);  // 发布写入
    let value = DATA.load(Ordering::Acquire);  // 获取读取
    println!("value = {}", value);  // value = 42
    
    // 对于计数器，Relaxed 通常足够
    static COUNTER: AtomicI32 = AtomicI32::new(0);
    COUNTER.fetch_add(1, Ordering::Relaxed);
    println!("计数: {}", COUNTER.load(Ordering::Relaxed));  // 计数: 1
}
```

### 10.2 延迟初始化

#### 10.2.1 `OnceLock`（标准库）

```rust
use std::sync::OnceLock;

static CONFIG: OnceLock<String> = OnceLock::new();

fn get_config() -> &'static String {
    CONFIG.get_or_init(|| {
        println!("初始化配置...");  // 只会打印一次
        String::from("production")
    })
}

fn main() {
    println!("配置: {}", get_config());  // 初始化配置... 配置: production
    println!("配置: {}", get_config());  // 配置: production
    println!("配置: {}", get_config());  // 配置: production
}
```

#### 10.2.2 `LazyLock`（标准库）

​	注意：截至Rust 1.75，`LazyLock` 仍在 nightly 中，稳定版可以使用 `OnceLock` 配合 `get_or_init`。

```rust
// 稳定版替代方案
use std::sync::OnceLock;

static LAZY_VALUE: OnceLock<String> = OnceLock::new();

fn get_lazy_value() -> &'static String {
    LAZY_VALUE.get_or_init(|| {
        println!("计算懒加载值...");
        String::from("lazy initialized")
    })
}

fn main() {
    println!("程序开始");
    println!("值: {}", get_lazy_value());  // 计算懒加载值... 值: lazy initialized
    println!("值: {}", get_lazy_value());  // 值: lazy initialized
}
```

#### 10.2.3 `lazy_static` crate

```rust
// 需要在 Cargo.toml 添加: lazy_static = "1.4"
// use lazy_static::lazy_static;
// 
// lazy_static! {
//     static ref CONFIG: HashMap<String, String> = {
//         let mut m = HashMap::new();
//         m.insert("key".into(), "value".into());
//         m
//     };
// }

fn main() {
    println!("参见 lazy_static crate 文档");
}
```

#### 10.2.4 `once_cell` crate

```rust
// once_cell 已被纳入标准库为 OnceLock 和 LazyLock
// 但 once_cell crate 提供更多功能

fn main() {
    println!("参见 once_cell crate 文档");
}
```

### 10.3 线程安全的共享状态

#### 10.3.1 `Mutex` 与静态变量

```rust
use std::sync::Mutex;

static SHARED_DATA: Mutex<Vec<i32>> = Mutex::new(Vec::new());

fn main() {
    {
        let mut data = SHARED_DATA.lock().unwrap();
        data.push(1);
        data.push(2);
    }
    
    {
        let data = SHARED_DATA.lock().unwrap();
        println!("数据: {:?}", *data);  // 数据: [1, 2]
    }
}
```

#### 10.3.2 `RwLock` 与静态变量

```rust
use std::sync::RwLock;

static CACHE: RwLock<Vec<String>> = RwLock::new(Vec::new());

fn main() {
    // 写入
    {
        let mut cache = CACHE.write().unwrap();
        cache.push(String::from("item1"));
        cache.push(String::from("item2"));
    }
    
    // 读取（可以多个读者同时读）
    {
        let cache = CACHE.read().unwrap();
        println!("缓存: {:?}", *cache);  // 缓存: ["item1", "item2"]
    }
}
```

#### 10.3.3 `Arc` 的作用

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let data = Arc::new(vec![1, 2, 3]);
    let mut handles = vec![];
    
    for i in 0..3 {
        let data_clone = Arc::clone(&data);
        let handle = thread::spawn(move || {
            println!("线程 {} 读取: {:?}", i, data_clone);
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
}
```

#### 10.3.4 避免数据竞争

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn main() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];
    
    for _ in 0..10 {
        let counter_clone = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            let mut num = counter_clone.lock().unwrap();
            *num += 1;
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    println!("最终计数: {}", *counter.lock().unwrap());  // 最终计数: 10
}
```

---

## 十一、高级特性

### 11.1 常量泛型（Const Generics）

#### 11.1.1 常量泛型的概念

​	常量泛型允许将常量值作为泛型参数，常用于数组长度参数化。

```rust
// 数组长度作为泛型参数
fn print_array<const N: usize>(arr: [i32; N]) {
    println!("长度 {} 的数组: {:?}", N, arr);
}

fn main() {
    print_array([1, 2, 3]);  // 长度 3 的数组: [1, 2, 3]
    print_array([1, 2, 3, 4, 5]);  // 长度 5 的数组: [1, 2, 3, 4, 5]
}
```

#### 11.1.2 基本语法

```rust
struct ArrayWrapper<T, const N: usize> {
    data: [T; N],
}

impl<T: Default + Copy, const N: usize> ArrayWrapper<T, N> {
    fn new() -> Self {
        ArrayWrapper {
            data: [T::default(); N],
        }
    }
}

fn main() {
    let wrapper: ArrayWrapper<i32, 5> = ArrayWrapper::new();
    println!("数据: {:?}", wrapper.data);  // 数据: [0, 0, 0, 0, 0]
}
```

#### 11.1.3 数组长度参数化

```rust
fn create_array<const N: usize>() -> [i32; N] {
    [0; N]
}

fn main() {
    let arr3: [i32; 3] = create_array();
    let arr5: [i32; 5] = create_array();
    
    println!("arr3 = {:?}", arr3);  // arr3 = [0, 0, 0]
    println!("arr5 = {:?}", arr5);  // arr5 = [0, 0, 0, 0, 0]
}
```

#### 11.1.4 常量泛型的限制

```rust
// 常量泛型只能是某些类型
fn example<const N: usize>() {}  // ✅ usize
// fn example2<const S: &str>() {}  // ❌ 不支持字符串切片
// fn example3<const S: String>() {}  // ❌ 不支持堆分配类型

// 但可以支持引用（需要生命周期）
fn example4<const N: &'static usize>() {}  // ✅ 支持静态引用

fn main() {
    example::<10>();
}
```

### 11.2 关联常量

#### 11.2.1 trait 中的关联常量

```rust
trait HasSize {
    const SIZE: usize;
}

struct Small;
struct Large;

impl HasSize for Small {
    const SIZE: usize = 8;
}

impl HasSize for Large {
    const SIZE: usize = 64;
}

fn main() {
    println!("Small SIZE = {}", Small::SIZE);  // Small SIZE = 8
    println!("Large SIZE = {}", Large::SIZE);  // Large SIZE = 64
}
```

#### 11.2.2 impl 块中的关联常量

```rust
struct Circle {
    radius: f64,
}

impl Circle {
    const PI: f64 = 3.14159265358979;
    
    fn area(&self) -> f64 {
        Self::PI * self.radius * self.radius
    }
}

fn main() {
    let c = Circle { radius: 5.0 };
    println!("PI = {}", Circle::PI);  // PI = 3.14159265358979
    println!("面积 = {:.2}", c.area());  // 面积 = 78.54
}
```

#### 11.2.3 默认值与覆盖

```rust
trait Config {
    const MAX_SIZE: usize = 100;  // 默认值
}

struct DefaultConfig;
struct CustomConfig;

impl Config for DefaultConfig {}  // 使用默认值

impl Config for CustomConfig {
    const MAX_SIZE: usize = 500;  // 覆盖默认值
}

fn main() {
    println!("Default: {}", DefaultConfig::MAX_SIZE);  // Default: 100
    println!("Custom: {}", CustomConfig::MAX_SIZE);  // Custom: 500
}
```

### 11.3 编译时计算

#### 11.3.1 `const` 上下文

```rust
const RESULT: i32 = {
    let a = 10;
    let b = 20;
    a + b
};

fn main() {
    println!("RESULT = {}", RESULT);  // RESULT = 30
}
```

#### 11.3.2 `const fn` 的能力

```rust
const fn compute(x: i32, y: i32) -> i32 {
    let sum = x + y;
    let product = x * y;
    sum + product
}

const COMPUTED: i32 = compute(3, 4);

fn main() {
    println!("COMPUTED = {}", COMPUTED);  // COMPUTED = 19 (7 + 12)
}
```

#### 11.3.3 编译时断言

```rust
const fn check_size<const N: usize>() {
    assert!(N > 0, "大小必须大于0");
}

const _: () = check_size::<10>();  // 编译通过
// const _: () = check_size::<0>();  // 编译错误

fn main() {
    println!("编译时断言通过");
}
```

#### 11.3.4 编译时数组初始化

```rust
const fn init_array<const N: usize>() -> [usize; N] {
    let mut arr = [0; N];
    let mut i = 0;
    while i < N {
        arr[i] = i * i;
        i += 1;
    }
    arr
}

const SQUARES: [usize; 5] = init_array();

fn main() {
    println!("SQUARES = {:?}", SQUARES);  // SQUARES = [0, 1, 4, 9, 16]
}
```

---

## 十二、内存与性能

### 12.1 栈与堆

#### 12.1.1 栈分配的变量

```rust
fn main() {
    // 栈上分配（快速，自动管理）
    let a = 5;  // i32，栈上
    let b = 3.14;  // f64，栈上
    let arr = [1, 2, 3];  // 数组，栈上
    
    println!("a地址: {:p}", &a);
    println!("b地址: {:p}", &b);
    println!("arr地址: {:p}", &arr);
}
```

#### 12.1.2 堆分配的变量

```rust
fn main() {
    // 堆上分配（动态大小）
    let s = String::from("hello");  // 内容在堆上
    let v = vec![1, 2, 3];  // 内容在堆上
    let b = Box::new(42);  // 显式堆分配
    
    println!("s = {}", s);
    println!("v = {:?}", v);
    println!("b = {}", b);
}
```

#### 12.1.3 常量的内存布局

```rust
const CONST_VALUE: i32 = 100;  // 内联，无固定地址
static STATIC_VALUE: i32 = 200;  // 有固定地址

fn main() {
    // const 被内联到使用位置
    let a = CONST_VALUE;
    let b = CONST_VALUE;
    println!("a地址: {:p}, b地址: {:p}", &a, &b);  // 不同地址
    
    // static 有固定地址
    println!("STATIC_VALUE地址: {:p}", &STATIC_VALUE);
}
```

#### 12.1.4 静态变量的内存位置

```rust
static DATA: [i32; 3] = [1, 2, 3];

fn main() {
    // 静态变量存储在程序的数据段
    println!("DATA地址: {:p}", &DATA);
    println!("DATA = {:?}", DATA);  // DATA = [1, 2, 3]
}
```

### 12.2 性能优化

#### 12.2.1 不可变性带来的优化

```rust
fn main() {
    // 不可变变量更容易优化
    let x = 5;
    let y = x * 2 + 1;  // 编译器知道 x 不会变
    
    println!("y = {}", y);  // y = 11
}
```

#### 12.2.2 常量内联的优势

```rust
const FACTOR: i32 = 10;

fn multiply(x: i32) -> i32 {
    x * FACTOR  // 编译时内联为 x * 10
}

fn main() {
    let result = multiply(5);
    println!("result = {}", result);  // result = 50
}
```

#### 12.2.3 避免不必要的可变性

```rust
fn main() {
    // 不好: 不必要的 mut
    let mut sum = 0;
    for i in 1..=10 {
        sum += i;
    }
    println!("sum = {}", sum);  // sum = 55
    
    // 更好: 使用迭代器
    let sum2: i32 = (1..=10).sum();
    println!("sum2 = {}", sum2);  // sum2 = 55
}
```

#### 12.2.4 预分配与容量规划

```rust
fn main() {
    // 不预分配：可能多次重分配
    let mut v1 = Vec::new();
    for i in 0..1000 {
        v1.push(i);
    }
    
    // 预分配：一次分配
    let mut v2 = Vec::with_capacity(1000);
    for i in 0..1000 {
        v2.push(i);
    }
    
    println!("v1容量: {}", v1.capacity());  // >= 1000
    println!("v2容量: {}", v2.capacity());  // 1000
}
```

### 12.3 零成本抽象

#### 12.3.1 编译时 vs 运行时

```rust
// 编译时计算
const FACTORIAL_10: u64 = {
    let mut result = 1u64;
    let mut i = 1u64;
    while i <= 10 {
        result *= i;
        i += 1;
    }
    result
};

fn main() {
    // 运行时直接使用预计算的值
    println!("10! = {}", FACTORIAL_10);  // 10! = 3628800
}
```

#### 12.3.2 常量传播

```rust
const BASE: i32 = 10;
const MULTIPLIER: i32 = 5;
const RESULT: i32 = BASE * MULTIPLIER;  // 编译时计算为 50

fn main() {
    let x = RESULT;  // 直接使用 50
    println!("x = {}", x);  // x = 50
}
```

#### 12.3.3 死代码消除

```rust
const DEBUG: bool = false;

fn main() {
    if DEBUG {
        // 这段代码会被编译器优化掉
        println!("调试信息");
    }
    
    println!("程序运行");  // 程序运行
}
```

---

## 十三、最佳实践

### 13.1 命名约定

#### 13.1.1 变量命名（snake_case）

```rust
fn main() {
    // ✅ 正确的命名
    let user_name = "Alice";
    let total_count = 100;
    let is_valid = true;
    let http_response = "200 OK";
    
    // ❌ 不推荐的命名
    let userName = "Bob";  // 警告: 应使用 snake_case
    let TotalCount = 200;  // 警告
    
    println!("{}, {}, {}, {}", user_name, total_count, is_valid, http_response);
}
```

#### 13.1.2 常量命名（SCREAMING_SNAKE_CASE）

```rust
const MAX_CONNECTIONS: u32 = 100;
const DEFAULT_TIMEOUT_MS: u64 = 5000;
const API_BASE_URL: &str = "https://api.example.com";
const HTTP_STATUS_OK: u16 = 200;

fn main() {
    println!("MAX_CONNECTIONS = {}", MAX_CONNECTIONS);  // MAX_CONNECTIONS = 100
}
```

#### 13.1.3 有意义的名称

```rust
fn main() {
    // ✅ 好的命名
    let user_age = 25;
    let items_count = 10;
    let is_authenticated = true;
    
    // ❌ 不好的命名
    let x = 25;  // 不清晰
    let n = 10;  // 不清晰
    let flag = true;  // 不具体
    
    println!("用户年龄: {}, 物品数量: {}, 已认证: {}", 
             user_age, items_count, is_authenticated);
}
```

#### 13.1.4 避免缩写

```rust
fn main() {
    // ✅ 清晰的名称
    let configuration = "config.json";
    let message = "Hello";
    let connection = "database";
    
    // ❌ 过度缩写
    let cfg = "config.json";
    let msg = "Hello";
    let conn = "database";
    
    // 常见的可接受缩写
    let i = 0;  // 循环索引
    let n = 10;  // 数量（在短函数中）
    let s = "text";  // 字符串（在短函数中）
    
    println!("{}, {}, {}", configuration, message, connection);
}
```

### 13.2 可变性管理

#### 13.2.1 最小可变性原则

```rust
fn main() {
    // ✅ 好: 只在需要时使用 mut
    let data = vec![1, 2, 3];
    let sum: i32 = data.iter().sum();
    println!("和: {}", sum);  // 和: 6
    
    // ❌ 不好: 不必要的 mut
    let mut x = 5;  // 警告: x 不需要 mut
    println!("x = {}", x);  // x = 5
}
```

#### 13.2.2 优先使用不可变变量

```rust
fn main() {
    // 优先使用不可变
    let config = load_config();
    let result = process(&config);
    println!("结果: {}", result);
}

fn load_config() -> String {
    String::from("default")
}

fn process(config: &str) -> String {
    format!("处理: {}", config)
}
```

#### 13.2.3 限制可变变量的作用域

```rust
fn main() {
    let result = {
        let mut temp = Vec::new();
        temp.push(1);
        temp.push(2);
        temp.push(3);
        temp  // 返回后变为不可变
    };
    
    // result 是不可变的
    println!("结果: {:?}", result);  // 结果: [1, 2, 3]
}
```

#### 13.2.4 文档化可变性需求

```rust
/// 计算并更新累加器
/// 
/// # 参数
/// * `accumulator` - 可变引用，会被修改
/// * `value` - 要加的值
fn add_to_accumulator(accumulator: &mut i32, value: i32) {
    *accumulator += value;
}

fn main() {
    let mut total = 0;
    add_to_accumulator(&mut total, 10);
    add_to_accumulator(&mut total, 20);
    println!("总计: {}", total);  // 总计: 30
}
```

### 13.3 常量的使用

#### 13.3.1 用常量替代魔法数字

```rust
// ❌ 不好: 魔法数字
fn bad_example() {
    let price = 100 * 108 / 100;  // 108 是什么？
    println!("价格: {}", price);
}

// ✅ 好: 使用常量
const TAX_RATE_PERCENT: i32 = 108;  // 含税率
const PERCENT_BASE: i32 = 100;

fn good_example() {
    let base_price = 100;
    let price = base_price * TAX_RATE_PERCENT / PERCENT_BASE;
    println!("价格: {}", price);  // 价格: 108
}

fn main() {
    bad_example();
    good_example();
}
```

#### 13.3.2 相关常量的组织

```rust
mod http_status {
    pub const OK: u16 = 200;
    pub const CREATED: u16 = 201;
    pub const BAD_REQUEST: u16 = 400;
    pub const NOT_FOUND: u16 = 404;
    pub const INTERNAL_ERROR: u16 = 500;
}

mod limits {
    pub const MAX_CONNECTIONS: u32 = 100;
    pub const MAX_RETRIES: u32 = 3;
    pub const TIMEOUT_MS: u64 = 5000;
}

fn main() {
    println!("HTTP OK = {}", http_status::OK);  // HTTP OK = 200
    println!("最大连接 = {}", limits::MAX_CONNECTIONS);  // 最大连接 = 100
}
```

#### 13.3.3 `const` vs `static` 的选择

| 场景     | 使用     | 原因         |
| -------- | -------- | ------------ |
| 数学常数 | `const`  | 不需要地址   |
| 配置值   | `const`  | 编译时内联   |
| 需要地址 | `static` | 固定地址     |
| 全局状态 | `static` | 共享状态     |
| 大型数据 | `static` | 避免重复内联 |

```rust
// 使用 const
const PI: f64 = 3.14159;
const MAX_SIZE: usize = 1024;

// 使用 static
static VERSION: &str = "1.0.0";
static LARGE_DATA: [i32; 1000] = [0; 1000];

fn main() {
    println!("PI = {}", PI);
    println!("VERSION = {}", VERSION);
}
```

#### 13.3.4 常量的可维护性

```rust
// 集中管理常量
mod config {
    pub const APP_NAME: &str = "MyApp";
    pub const VERSION: &str = "1.0.0";
    pub const MAX_USERS: u32 = 1000;
    
    pub mod database {
        pub const HOST: &str = "localhost";
        pub const PORT: u16 = 5432;
    }
}

fn main() {
    println!("{} v{}", config::APP_NAME, config::VERSION);
    // MyApp v1.0.0
    
    println!("数据库: {}:{}", config::database::HOST, config::database::PORT);
    // 数据库: localhost:5432
}
```

### 13.4 代码审查清单

| 检查项           | 说明                   |
| ---------------- | ---------------------- |
| 变量是否需要可变 | 如果不修改，移除 `mut` |
| 作用域是否最小化 | 尽量缩小变量的作用范围 |
| 命名是否清晰     | 使用有意义的名称       |
| 类型注解是否必要 | 只在需要时添加         |
| 是否使用魔法数字 | 用常量替代             |

```rust
fn main() {
    // 审查通过的代码
    const MAX_ITEMS: usize = 100;
    
    let items = vec![1, 2, 3];
    let count = items.len();
    
    if count < MAX_ITEMS {
        println!("物品数量: {}", count);  // 物品数量: 3
    }
}
```

---

## 十四、常见陷阱与错误

### 14.1 所有权相关

#### 14.1.1 移动后使用（use after move）

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;  // s1 被移动
    
    // println!("{}", s1);  // 错误: s1 已被移动
    println!("s2 = {}", s2);  // s2 = hello
    
    // 解决方案: 使用克隆
    let s3 = String::from("world");
    let s4 = s3.clone();
    println!("s3 = {}, s4 = {}", s3, s4);  // s3 = world, s4 = world
}
```

#### 14.1.2 部分移动

```rust
struct Person {
    name: String,
    age: u32,
}

fn main() {
    let person = Person {
        name: String::from("Alice"),
        age: 30,
    };
    
    let name = person.name;  // name 被移动
    // println!("{}", person.name);  // 错误: name 已被移动
    println!("年龄: {}", person.age);  // OK: age 是 Copy 类型
    println!("名字: {}", name);  // 名字: Alice
}
```

#### 14.1.3 借用与移动的混淆

```rust
fn main() {
    let s = String::from("hello");
    
    // 借用：不转移所有权
    let len = calculate_length(&s);
    println!("长度: {}", len);  // 长度: 5
    println!("s 仍然可用: {}", s);  // s 仍然可用: hello
    
    // 移动：转移所有权
    let s2 = take_ownership(s);
    // println!("{}", s);  // 错误: s 已被移动
    println!("s2 = {}", s2);  // s2 = hello
}

fn calculate_length(s: &String) -> usize {
    s.len()
}

fn take_ownership(s: String) -> String {
    s
}
```

### 14.2 可变性相关

#### 14.2.1 忘记添加 `mut`

```rust
fn main() {
    let x = 5;
    // x = 6;  // 错误: cannot assign twice to immutable variable
    
    // 正确做法
    let mut y = 5;
    y = 6;
    println!("y = {}", y);  // y = 6
}
```

#### 14.2.2 不必要的 `mut`

```rust
fn main() {
    // 编译器会警告: variable does not need to be mutable
    let mut x = 5;  // 警告
    println!("x = {}", x);  // x = 5
    
    // 正确做法
    let y = 5;
    println!("y = {}", y);  // y = 5
}
```

#### 14.2.3 可变借用冲突

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &s;  // 不可变借用
    let r2 = &s;  // 不可变借用
    println!("r1={}, r2={}", r1, r2);  // OK
    
    // r1 和 r2 不再使用后，可以创建可变借用
    let r3 = &mut s;
    r3.push_str(" world");
    println!("r3 = {}", r3);  // r3 = hello world
}
```

### 14.3 生命周期相关

#### 14.3.1 悬垂引用

```rust
// 错误示例（不能编译）
// fn dangling() -> &String {
//     let s = String::from("hello");
//     &s  // 错误: 返回了悬垂引用
// }

// 正确做法: 返回所有权
fn not_dangling() -> String {
    let s = String::from("hello");
    s  // 转移所有权
}

fn main() {
    let s = not_dangling();
    println!("s = {}", s);  // s = hello
}
```

#### 14.3.2 生命周期不匹配

```rust
// 需要生命周期注解
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

fn main() {
    let s1 = String::from("hello");
    let s2 = String::from("world!");
    
    let result = longest(&s1, &s2);
    println!("最长: {}", result);  // 最长: world!
}
```

#### 14.3.3 返回局部变量的引用

```rust
// 错误: 返回局部变量的引用
// fn bad() -> &i32 {
//     let x = 5;
//     &x  // 错误: x 在函数结束后不存在
// }

// 正确做法
fn good() -> i32 {
    let x = 5;
    x  // 返回值，不是引用
}

fn main() {
    let result = good();
    println!("result = {}", result);  // result = 5
}
```

### 14.4 类型相关

#### 14.4.1 类型推断失败

```rust
fn main() {
    // 需要类型注解
    let parsed: i32 = "42".parse().unwrap();
    println!("parsed = {}", parsed);  // parsed = 42
    
    // 或使用 turbofish
    let parsed2 = "42".parse::<i32>().unwrap();
    println!("parsed2 = {}", parsed2);  // parsed2 = 42
}
```

#### 14.4.2 数值溢出

```rust
fn main() {
    // debug 模式下会 panic，release 模式下会回绕
    let x: u8 = 255;
    // let y = x + 1;  // 可能 panic 或回绕为 0
    
    // 安全做法
    let y = x.checked_add(1);
    println!("y = {:?}", y);  // y = None
    
    let z = x.saturating_add(1);
    println!("z = {}", z);  // z = 255 (饱和)
    
    let w = x.wrapping_add(1);
    println!("w = {}", w);  // w = 0 (回绕)
}
```

#### 14.4.3 类型转换精度丢失

```rust
fn main() {
    // 精度丢失
    let x: f64 = 3.9;
    let y: i32 = x as i32;  // 截断为 3
    println!("x={}, y={}", x, y);  // x=3.9, y=3
    
    // 更安全的方式
    let z = x.round() as i32;  // 四舍五入
    println!("z = {}", z);  // z = 4
}
```

---

## 十五、实践练习建议

### 15.1 基础练习

#### 15.1.1 变量声明与修改

```rust
// 练习: 声明并修改变量
fn main() {
    // 1. 声明不可变变量
    let x = 10;
    println!("x = {}", x);
    
    // 2. 声明可变变量并修改
    let mut y = 20;
    println!("修改前 y = {}", y);
    y = 30;
    println!("修改后 y = {}", y);
    
    // 3. 练习遮蔽
    let z = 5;
    let z = z + 1;
    let z = z * 2;
    println!("z = {}", z);  // 12
}
```

#### 15.1.2 常量定义与使用

```rust
// 练习: 定义和使用常量
const SECONDS_PER_MINUTE: u32 = 60;
const MINUTES_PER_HOUR: u32 = 60;
const HOURS_PER_DAY: u32 = 24;

const fn seconds_per_day() -> u32 {
    SECONDS_PER_MINUTE * MINUTES_PER_HOUR * HOURS_PER_DAY
}

const SECONDS_PER_DAY: u32 = seconds_per_day();

fn main() {
    println!("每天有 {} 秒", SECONDS_PER_DAY);  // 86400
}
```

#### 15.1.3 遮蔽练习

```rust
// 练习: 变量遮蔽和类型转换
fn main() {
    let input = "  42  ";
    let input = input.trim();
    let input: i32 = input.parse().unwrap();
    let input = input * 2;
    println!("结果: {}", input);  // 84
}
```

#### 15.1.4 作用域理解

```rust
// 练习: 理解作用域
fn main() {
    let outer = "outer";
    
    {
        let inner = "inner";
        println!("内层: {} {}", outer, inner);
    }
    
    println!("外层: {}", outer);
    // println!("{}", inner);  // 错误: inner 不在作用域
}
```

### 15.2 进阶练习

#### 15.2.1 模式匹配与解构

```rust
// 练习: 解构元组和结构体
struct Point { x: i32, y: i32 }

fn main() {
    let point = (10, 20);
    let (x, y) = point;
    println!("x={}, y={}", x, y);
    
    let p = Point { x: 30, y: 40 };
    let Point { x, y } = p;
    println!("x={}, y={}", x, y);
}
```

#### 15.2.2 静态变量的安全使用

```rust
use std::sync::atomic::{AtomicUsize, Ordering};

static COUNTER: AtomicUsize = AtomicUsize::new(0);

fn increment() -> usize {
    COUNTER.fetch_add(1, Ordering::SeqCst)
}

fn main() {
    for _ in 0..5 {
        println!("计数: {}", increment());
    }
    // 计数: 0
    // 计数: 1
    // ...
}
```

#### 15.2.3 编译时计算

```rust
// 练习: 编译时计算查找表
const fn build_lookup() -> [i32; 10] {
    let mut table = [0; 10];
    let mut i = 0;
    while i < 10 {
        table[i] = (i * i) as i32;
        i += 1;
    }
    table
}

const SQUARES: [i32; 10] = build_lookup();

fn main() {
    println!("5² = {}", SQUARES[5]);  // 25
}
```

#### 15.2.4 常量泛型应用

```rust
// 练习: 常量泛型
struct Buffer<const N: usize> {
    data: [u8; N],
}

impl<const N: usize> Buffer<N> {
    fn new() -> Self {
        Buffer { data: [0; N] }
    }
    
    fn size(&self) -> usize {
        N
    }
}

fn main() {
    let small: Buffer<64> = Buffer::new();
    let large: Buffer<1024> = Buffer::new();
    
    println!("小缓冲区: {} 字节", small.size());  // 64
    println!("大缓冲区: {} 字节", large.size());  // 1024
}
```

### 15.3 综合项目

#### 15.3.1 配置管理模块

```rust
// 练习: 简单的配置管理
mod config {
    pub const APP_NAME: &str = "MyApp";
    pub const VERSION: &str = "1.0.0";
    pub const DEBUG: bool = true;
    
    pub struct Settings {
        pub max_connections: u32,
        pub timeout_ms: u64,
    }
    
    impl Default for Settings {
        fn default() -> Self {
            Settings {
                max_connections: 100,
                timeout_ms: 5000,
            }
        }
    }
}

fn main() {
    println!("{} v{}", config::APP_NAME, config::VERSION);
    
    let settings = config::Settings::default();
    println!("最大连接: {}", settings.max_connections);
    println!("超时: {}ms", settings.timeout_ms);
}
```

#### 15.3.2 全局状态管理

```rust
use std::sync::{Mutex, OnceLock};

struct AppState {
    counter: i32,
    message: String,
}

fn get_state() -> &'static Mutex<AppState> {
    static STATE: OnceLock<Mutex<AppState>> = OnceLock::new();
    STATE.get_or_init(|| {
        Mutex::new(AppState {
            counter: 0,
            message: String::from("初始化"),
        })
    })
}

fn main() {
    {
        let mut state = get_state().lock().unwrap();
        state.counter += 1;
        state.message = String::from("已更新");
    }
    
    let state = get_state().lock().unwrap();
    println!("计数: {}, 消息: {}", state.counter, state.message);
}
```

---

## 附录

### A. 关键字速查

| 关键字   | 用途         | 示例                            |
| -------- | ------------ | ------------------------------- |
| `let`    | 变量声明     | `let x = 5;`                    |
| `mut`    | 可变性标记   | `let mut x = 5;`                |
| `const`  | 常量声明     | `const MAX: i32 = 100;`         |
| `static` | 静态变量声明 | `static VERSION: &str = "1.0";` |
| `unsafe` | 不安全代码块 | `unsafe { ... }`                |

### B. 常见编译错误

| 错误代码 | 描述                     | 解决方案              |
| -------- | ------------------------ | --------------------- |
| E0384    | 不能对不可变变量二次赋值 | 添加 `mut` 或使用遮蔽 |
| E0381    | 使用可能未初始化的变量   | 确保变量已初始化      |
| E0133    | 不安全操作需要 unsafe 块 | 添加 `unsafe` 块      |
| E0382    | 移动后使用               | 使用克隆或引用        |
| E0499    | 多个可变借用             | 调整借用范围          |

### C. 推荐资源

| 资源            | 链接                                      |
| --------------- | ----------------------------------------- |
| Rust 官方文档   | https://doc.rust-lang.org                 |
| Rust By Example | https://doc.rust-lang.org/rust-by-example |
| The Rust Book   | https://doc.rust-lang.org/book            |
| Rust Reference  | https://doc.rust-lang.org/reference       |
| Rust Playground | https://play.rust-lang.org                |

---

*本文档基于 Rust 2021 版本编写*