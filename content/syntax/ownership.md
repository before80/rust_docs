+++
title = "所有权"
date = 2026-01-21T16:49:57+08:00
weight = 50
type = "docs"
description = ""
isCJKLanguage = true
draft = false

+++

# Rust所有权系统

所有权（Ownership）是Rust最独特且最重要的特性，它使Rust能够在没有垃圾回收器的情况下保证内存安全。对于初学者来说，理解所有权系统是掌握Rust的关键，也是最具挑战性的部分。

本教程将从最基础的概念开始，通过大量的代码示例和详细的说明，帮助您循序渐进地掌握Rust的所有权系统。

---

## 一、所有权基础概念

### 1.1 什么是所有权

#### 所有权的定义

所有权是Rust用来管理内存的一套规则系统。在大多数编程语言中，内存管理要么是手动的（如C/C++），要么依赖垃圾回收器（如Java、Python）。而Rust采用了第三种方式：通过所有权系统，在编译时检查内存的分配和释放，从而在不需要垃圾回收器的情况下保证内存安全。

**核心概念**：

- 每个值在Rust中都有一个变量作为它的"所有者"
- 所有者负责在离开作用域时清理该值占用的内存
- 所有权可以转移，但不能共享（除非使用引用）

```rust
fn main() {
    // s 是 String 类型值的所有者
    let s = String::from("hello");
    println!("s 的值: {}", s);  // s 的值: hello
    
    // 当 s 离开作用域时，String 的内存会被自动释放
} // s 在这里离开作用域，内存被释放
```

#### 为什么需要所有权系统

在传统的编程语言中，内存管理存在诸多问题：

1. **手动管理**（C/C++）：
   - 容易忘记释放内存，导致内存泄漏
   - 可能重复释放内存，导致程序崩溃
   - 可能在释放后继续使用内存，导致未定义行为

2. **垃圾回收**（Java/Python）：
   - 运行时开销大
   - 不可预测的暂停时间
   - 无法精确控制内存释放时机

Rust的所有权系统完美地解决了这些问题：

- 编译时检查，零运行时开销
- 自动管理内存，不会遗忘释放
- 防止内存错误，如悬垂指针、重复释放
- 保证线程安全

```rust
fn main() {
    // Rust 自动管理内存，无需手动 free
    let s1 = String::from("hello");
    
    // 编译器确保内存安全
    let s2 = s1;  // s1 的所有权转移给 s2
    
    // println!("{}", s1);  // 编译错误！s1 已经不再有效
    println!("s2: {}", s2);  // s2: hello
} // s2 离开作用域，内存自动释放
```

#### Rust内存管理的独特性

Rust的内存管理方式在编程语言中独树一帜：

**对比表**：

| 特性         | C/C++  | Java/Python  | Rust       |
| ------------ | ------ | ------------ | ---------- |
| 内存管理方式 | 手动   | 垃圾回收     | 所有权系统 |
| 运行时开销   | 无     | 有（GC暂停） | 无         |
| 内存安全     | 否     | 是           | 是         |
| 检查时机     | 运行时 | 运行时       | 编译时     |
| 控制粒度     | 精确   | 粗糙         | 精确       |
| 学习曲线     | 陡峭   | 平缓         | 陡峭       |

```rust
fn main() {
    // Rust 的独特性：编译时保证内存安全
    let data = String::from("Rust");
    
    // 所有权转移
    let moved_data = data;
    
    // 以下代码无法编译，因为 data 的所有权已转移
    // println!("{}", data);  // 编译错误
    
    // 只能使用新的所有者
    println!("所有者: {}", moved_data);  // 所有者: Rust
}
```

#### 所有权与其他语言的对比

让我们通过具体的例子来看Rust与其他语言在内存管理上的区别：

**C++示例（需要手动管理）**：

```cpp
// C++ 代码（仅供对比，无法在 Rust 中运行）
std::string* s = new std::string("hello");
delete s;  // 必须手动释放
// 如果忘记 delete，就会内存泄漏
```

**Java示例（垃圾回收）**：

```java
// Java 代码（仅供对比）
String s = new String("hello");
// GC 会在某个时刻自动回收，但时机不确定
```

**Rust示例（所有权系统）**：

```rust
fn main() {
    let s = String::from("hello");
    println!("{}", s);  // hello
    // 离开作用域时自动释放，时机明确
}
```

**实际对比示例**：

```rust
fn main() {
    // Python/Java 风格：可以多次赋值
    // let s1 = "hello";
    // let s2 = s1;
    // let s3 = s1;  // 在 Python/Java 中这是允许的
    
    // Rust 风格：所有权转移
    let s1 = String::from("hello");
    let s2 = s1;  // s1 的所有权转移给 s2
    
    // let s3 = s1;  // 编译错误！s1 已经无效
    let s3 = s2;  // s2 的所有权转移给 s3
    
    println!("最终所有者: {}", s3);  // 最终所有者: hello
}
```

### 1.2 三大所有权规则

Rust的所有权系统建立在三条基本规则之上，理解这三条规则是掌握所有权系统的关键。

#### 规则1：每个值都有一个所有者

在Rust中，每个值都必须有且只有一个所有者。所有者是一个变量，它负责管理这个值的生命周期。

```rust
fn main() {
    // s 是字符串 "hello" 的所有者
    let s = String::from("hello");
    println!("所有者 s: {}", s);  // 所有者 s: hello
    
    // x 是整数 5 的所有者
    let x = 5;
    println!("所有者 x: {}", x);  // 所有者 x: 5
    
    // v 是 Vec 的所有者
    let v = vec![1, 2, 3];
    println!("所有者 v: {:?}", v);  // 所有者 v: [1, 2, 3]
}
```

**重要说明**：

- 每个值只能有一个所有者
- 所有者是一个变量
- 所有者负责值的内存管理

#### 规则2：同一时间只能有一个所有者

当一个值被赋值给另一个变量时，所有权会发生转移。原来的变量将不再有效，新的变量成为唯一的所有者。

```rust
fn main() {
    let s1 = String::from("hello");
    println!("s1: {}", s1);  // s1: hello
    
    // 所有权从 s1 转移到 s2
    let s2 = s1;
    
    // s1 不再有效，只有 s2 是所有者
    // println!("s1: {}", s1);  // 编译错误！s1 已失效
    println!("s2: {}", s2);  // s2: hello
    
    // 再次转移所有权
    let s3 = s2;
    // println!("s2: {}", s2);  // 编译错误！s2 已失效
    println!("s3: {}", s3);  // s3: hello
}
```

**所有权转移示意图（通过代码展示）**：

```rust
fn main() {
    // 阶段1: s1 拥有所有权
    let s1 = String::from("data");
    println!("阶段1 - 所有者: s1, 值: {}", s1);  // 阶段1 - 所有者: s1, 值: data
    
    // 阶段2: 所有权转移到 s2
    let s2 = s1;
    println!("阶段2 - 所有者: s2, 值: {}", s2);  // 阶段2 - 所有者: s2, 值: data
    // s1 此时已失效
    
    // 阶段3: 所有权转移到 s3
    let s3 = s2;
    println!("阶段3 - 所有者: s3, 值: {}", s3);  // 阶段3 - 所有者: s3, 值: data
    // s2 此时已失效
}
```

#### 规则3：当所有者离开作用域，值将被丢弃

当所有者变量离开其作用域时，Rust会自动调用`drop`函数来释放该值占用的内存。

```rust
fn main() {
    {
        let s = String::from("hello");
        println!("内部作用域: {}", s);  // 内部作用域: hello
    } // s 在这里离开作用域，内存被释放
    
    // println!("{}", s);  // 编译错误！s 已经不存在
    
    println!("外部作用域继续执行");  // 外部作用域继续执行
}
```

**多层作用域示例**：

```rust
fn main() {
    let outer = String::from("外部");
    println!("1. 外部作用域: {}", outer);  // 1. 外部作用域: 外部
    
    {
        let inner = String::from("内部");
        println!("2. 内部作用域: {}", inner);  // 2. 内部作用域: 内部
        println!("3. 仍可访问外部: {}", outer);  // 3. 仍可访问外部: 外部
    } // inner 在这里被丢弃
    
    // println!("{}", inner);  // 编译错误！inner 已被丢弃
    println!("4. 外部仍然有效: {}", outer);  // 4. 外部仍然有效: 外部
} // outer 在这里被丢弃
```

**三大规则总结表**：

| 规则  | 含义                       | 示例                         | 结果                   |
| ----- | -------------------------- | ---------------------------- | ---------------------- |
| 规则1 | 每个值都有一个所有者       | `let s = String::from("x");` | s 是所有者             |
| 规则2 | 同一时间只能有一个所有者   | `let s2 = s1;`               | s1 失效，s2 成为所有者 |
| 规则3 | 所有者离开作用域，值被丢弃 | `{ let s = ...; }`           | s 离开作用域后内存释放 |

### 1.3 变量作用域

#### 作用域的概念

作用域（Scope）是程序中变量有效的代码区域。在Rust中，作用域由花括号 `{}` 界定。当变量离开其作用域时，它就会被销毁。

```rust
fn main() {
    // 外部作用域开始
    println!("进入外部作用域");  // 进入外部作用域
    
    let x = 10;
    println!("x 在外部作用域: {}", x);  // x 在外部作用域: 10
    
    {
        // 内部作用域开始
        println!("进入内部作用域");  // 进入内部作用域
        
        let y = 20;
        println!("y 在内部作用域: {}", y);  // y 在内部作用域: 20
        println!("x 仍可访问: {}", x);  // x 仍可访问: 10
        
    } // 内部作用域结束，y 被销毁
    
    println!("回到外部作用域");  // 回到外部作用域
    // println!("{}", y);  // 编译错误！y 已被销毁
    println!("x 仍然有效: {}", x);  // x 仍然有效: 10
    
} // 外部作用域结束，x 被销毁
```

#### 变量的有效范围

变量从声明点开始有效，直到它所在的作用域结束。

```rust
fn main() {
    // x 还未声明，不可访问
    // println!("{}", x);  // 编译错误！
    
    let x = 5;  // x 从这里开始有效
    println!("x 有效: {}", x);  // x 有效: 5
    
    {
        let y = 10;  // y 从这里开始有效
        println!("x: {}, y: {}", x, y);  // x: 5, y: 10
        
        let z = 15;  // z 从这里开始有效
        println!("x: {}, y: {}, z: {}", x, y, z);  // x: 5, y: 10, z: 15
    } // z 和 y 在这里结束有效期
    
    // println!("{}", y);  // 编译错误！y 已失效
    // println!("{}", z);  // 编译错误！z 已失效
    println!("只有 x 仍有效: {}", x);  // 只有 x 仍有效: 5
    
} // x 在这里结束有效期
```

**作用域的层次关系**：

```rust
fn main() {
    let a = 1;
    println!("层级1 - a: {}", a);  // 层级1 - a: 1
    
    {
        let b = 2;
        println!("层级2 - a: {}, b: {}", a, b);  // 层级2 - a: 1, b: 2
        
        {
            let c = 3;
            println!("层级3 - a: {}, b: {}, c: {}", a, b, c);
            // 层级3 - a: 1, b: 2, c: 3
            
            {
                let d = 4;
                println!("层级4 - a: {}, b: {}, c: {}, d: {}", a, b, c, d);
                // 层级4 - a: 1, b: 2, c: 3, d: 4
            } // d 结束
            
        } // c 结束
        
    } // b 结束
    
    println!("回到层级1 - 只有 a: {}", a);  // 回到层级1 - 只有 a: 1
}
```

#### 作用域与生命周期的关系

作用域决定了变量的生命周期。变量的生命周期从它被创建开始，到它离开作用域结束。

```rust
fn main() {
    let s1 = String::from("hello");
    println!("s1 创建: {}", s1);  // s1 创建: hello
    
    {
        let s2 = String::from("world");
        println!("s2 创建: {}", s2);  // s2 创建: world
        println!("s1 和 s2 都存在: {} {}", s1, s2);  // s1 和 s2 都存在: hello world
    } // s2 的生命周期结束
    
    println!("s2 已结束，s1 仍存在: {}", s1);  // s2 已结束，s1 仍存在: hello
    
    let s3 = s1;  // s1 的所有权转移到 s3
    // s1 的生命周期实际上提前结束了
    
    println!("s3 接管: {}", s3);  // s3 接管: hello
 // s3 的生命周期结束
```

#### 嵌套作用域

嵌套作用域允许我们在一个作用域内创建新的作用域，这对于控制变量的生命周期非常有用。

```rust
fn main() {
    let outer_value = String::from("外层");
    
    // 第一层嵌套
    {
        let inner_value1 = String::from("内层1");
        println!("层1: {}, {}", outer_value, inner_value1);
        // 层1: 外层, 内层1
        
        // 第二层嵌套
        {
            let inner_value2 = String::from("内层2");
            println!("层2: {}, {}, {}", outer_value, inner_value1, inner_value2);
            // 层2: 外层, 内层1, 内层2
        } // inner_value2 在这里被销毁
        
        println!("层1: {}, {}", outer_value, inner_value1);
        // 层1: 外层, 内层1
    } // inner_value1 在这里被销毁
    
    println!("外层: {}", outer_value);  // 外层: 外层
}
```

**作用域与所有权对比表**：

| 概念     | 定义               | 示例                        | 影响                   |
| -------- | ------------------ | --------------------------- | ---------------------- |
| 作用域   | 变量有效的代码区域 | `{ let x = 5; }`            | 离开作用域后变量被销毁 |
| 所有权   | 值的管理权         | `let s = String::from("x")` | 所有权转移后原变量失效 |
| 生命周期 | 变量存在的时间段   | 从声明到离开作用域          | 决定内存何时释放       |

### 1.4 内存管理基础

#### 栈（Stack）与堆（Heap）

在理解所有权之前，我们需要先了解两种主要的内存存储区域：栈和堆。

**栈（Stack）**：

- 后进先出（LIFO）的数据结构
- 存储固定大小的数据
- 分配和释放速度快
- 编译时确定大小的数据存储在栈上

**堆（Heap）**：

- 更灵活的存储方式
- 存储运行时大小可变的数据
- 分配和释放速度较慢
- 需要通过指针访问

```rust
fn main() {
    // 栈上的数据：大小在编译时已知
    let x = 5;           // i32，4字节，存储在栈上
    let y = 10.5;        // f64，8字节，存储在栈上
    let b = true;        // bool，1字节，存储在栈上
    
    println!("栈上的数据: x={}, y={}, b={}", x, y, b);
    // 栈上的数据: x=5, y=10.5, b=true
    
    // 堆上的数据：大小在运行时才能确定
    let s = String::from("hello");  // String 数据存储在堆上
    let v = vec![1, 2, 3];           // Vec 数据存储在堆上
    
    println!("堆上的数据: s={}, v={:?}", s, v);
    // 堆上的数据: s=hello, v=[1, 2, 3]
}
```

**栈与堆的对比表**：

| 特性     | 栈（Stack）          | 堆（Heap）           |
| -------- | -------------------- | -------------------- |
| 存储方式 | 后进先出             | 无序                 |
| 分配速度 | 非常快               | 较慢                 |
| 访问速度 | 快                   | 较慢（需要通过指针） |
| 大小     | 编译时确定           | 运行时可变           |
| 数据类型 | i32, f64, bool等     | String, Vec, Box等   |
| 管理方式 | 自动（作用域结束时） | 需要跟踪所有权       |

#### 栈内存的特点和使用

栈内存的分配和释放非常高效，因为它只需要移动栈指针。

```rust
fn main() {
    // 所有这些数据都存储在栈上
    let a: i32 = 10;
    let b: f64 = 3.14;
    let c: char = 'R';
    let d: bool = true;
    let e: (i32, i32) = (5, 10);
    let f: [i32; 3] = [1, 2, 3];
    
    println!("整数: {}", a);        // 整数: 10
    println!("浮点数: {}", b);      // 浮点数: 3.14
    println!("字符: {}", c);        // 字符: R
    println!("布尔: {}", d);        // 布尔: true
    println!("元组: {:?}", e);      // 元组: (5, 10)
    println!("数组: {:?}", f);      // 数组: [1, 2, 3]
    
    // 栈上的数据复制非常快
    let x = 100;
    let y = x;  // 复制，不是移动
    println!("x: {}, y: {}", x, y);  // x: 100, y: 100
}
```

#### 堆内存的分配和释放

堆内存的分配需要请求操作系统分配空间，释放需要通知操作系统回收。

```rust
fn main() {
    // String 在堆上分配内存
    let s1 = String::from("hello");
    println!("s1: {}", s1);  // s1: hello
    
    // Vec 也在堆上分配内存
    let mut v = Vec::new();
    v.push(1);
    v.push(2);
    v.push(3);
    println!("v: {:?}", v);  // v: [1, 2, 3]
    
    // Box 显式地在堆上分配
    let b = Box::new(5);
    println!("b: {}", b);  // b: 5
    
    // 离开作用域时，堆内存自动释放
}
```

**堆内存分配示例**：

```rust
fn main() {
    println!("程序开始");
    
    {
        let s = String::from("分配堆内存");
        println!("s 持有堆内存: {}", s);  // s 持有堆内存: 分配堆内存
    } // s 离开作用域，堆内存被释放
    
    println!("堆内存已释放");
    
    {
        let v = vec![1, 2, 3, 4, 5];
        println!("v 持有堆内存: {:?}", v);  // v 持有堆内存: [1, 2, 3, 4, 5]
    } // v 离开作用域，堆内存被释放
    
    println!("程序结束");
}
```

#### Rust如何自动管理内存

Rust通过所有权系统自动管理内存，当所有者离开作用域时，Rust会自动调用`drop`函数释放内存。

```rust
fn main() {
    // 创建字符串，分配堆内存
    let s = String::from("Rust管理内存");
    println!("创建: {}", s);  // 创建: Rust管理内存
    
    {
        let inner_s = String::from("内部字符串");
        println!("内部: {}", inner_s);  // 内部: 内部字符串
    } // inner_s 的 drop 在这里被自动调用，内存释放
    
    println!("外部: {}", s);  // 外部: Rust管理内存
    
    // 所有权转移
    let s2 = s;  // s 的所有权转移到 s2
    println!("转移后: {}", s2);  // 转移后: Rust管理内存
} // s2 的 drop 在这里被调用，内存释放
```

**自动内存管理流程**：

```rust
fn main() {
    println!("=== 自动内存管理演示 ===")
    
    // 阶段1：分配
    let data = String::from("数据");
    println!("阶段1：分配内存 - {}", data);  // 阶段1：分配内存 - 数据
    
    {
        // 阶段2：使用
        let temp = String::from("临时");
        println!("阶段2：使用内存 - {} 和 {}", data, temp);
        // 阶段2：使用内存 - 数据 和 临时
    } // 阶段3：自动释放 temp
    
    println!("阶段3：temp 已释放，data 仍存在 - {}", data);
    // 阶段3：temp 已释放，data 仍存在 - 数据
} // 阶段4：自动释放 data
```

---

## 二、移动语义（Move Semantics）

### 2.1 移动的概念

#### 什么是移动

移动（Move）是Rust中所有权转移的机制。当一个值被赋值给另一个变量或传递给函数时，它的所有权会"移动"到新的位置，原来的变量将不再有效。

**移动的本质**：

- 不是数据的物理拷贝
- 而是所有权的转移
- 原变量失效，新变量获得所有权

```rust
fn main() {
    // 创建一个字符串
    let s1 = String::from("hello");
    println!("s1: {}", s1);  // s1: hello
    
    // 移动：s1 的所有权转移到 s2
    let s2 = s1;
    
    // s1 不再有效
    // println!("s1: {}", s1);  // 编译错误！值已被移动
    
    println!("s2: {}", s2);  // s2: hello
    
    // 再次移动：s2 的所有权转移到 s3
    let s3 = s2;
    println!("s3: {}", s3);  // s3: hello
}
```

#### 移动与复制的区别

移动和复制是Rust中两种不同的数据转移方式：

**移动（Move）**：

- 所有权转移
- 原变量失效
- 适用于堆分配的类型
- 无性能开销

**复制（Copy）**：

- 按位复制数据
- 原变量仍然有效
- 适用于栈分配的简单类型
- 有小量性能开销

```rust
fn main() {
    // 复制：整数类型实现了 Copy trait
    let x = 5;
    let y = x;  // x 的值被复制到 y
    println!("x: {}, y: {}", x, y);  // x: 5, y: 5
    // x 和 y 都有效
    
    println!("---");
    
    // 移动：String 类型没有实现 Copy trait
    let s1 = String::from("hello");
    let s2 = s1;  // s1 的所有权移动到 s2
    // println!("s1: {}", s1);  // 错误！s1 已无效
    println!("s2: {}", s2);  // s2: hello
}
```

**移动 vs 复制对比表**：

| 特性     | 移动（Move）     | 复制（Copy）         |
| -------- | ---------------- | -------------------- |
| 原变量   | 失效             | 仍有效               |
| 性能     | 无开销           | 有小量开销           |
| 应用类型 | String, Vec, Box | i32, f64, bool, char |
| Trait    | 默认行为         | 需要实现 Copy        |
| 内存     | 堆或复杂类型     | 栈上的简单类型       |

#### 移动发生的时机

移动在以下情况下发生：

1. **赋值给另一个变量**
2. **传递给函数参数**
3. **从函数返回**

```rust
fn main() {
    // 情况1：赋值
    let s1 = String::from("赋值移动");
    let s2 = s1;  // 移动发生
    println!("s2: {}", s2);  // s2: 赋值移动
    
    // 情况2：作为函数参数
    fn take_ownership(s: String) {
        println!("函数内: {}", s);  // 函数内: 函数参数移动
    } // s 在这里被丢弃
    
    let s3 = String::from("函数参数移动");
    take_ownership(s3);  // s3 的所有权移动到函数内
    // println!("{}", s3);  // 错误！s3 已无效
    
    // 情况3：从函数返回
    fn give_ownership() -> String {
        let s = String::from("返回值移动");
        s  // 移动到调用者
    }
    
    let s4 = give_ownership();  // 返回值移动到 s4
    println!("s4: {}", s4);  // s4: 返回值移动
}
```

### 2.2 简单类型的移动

#### 基本数据类型（整数、浮点数、布尔值）

基本数据类型实现了`Copy` trait，因此它们不会发生移动，而是复制。

```rust
fn main() {
    // 整数类型 - 复制而不是移动
    let x: i32 = 5;
    let y = x;
    println!("x: {}, y: {}", x, y);  // x: 5, y: 5
    // x 和 y 都有效
    
    // 浮点数类型 - 复制
    let a: f64 = 3.14;
    let b = a;
    println!("a: {}, b: {}", a, b);  // a: 3.14, b: 3.14
    
    // 布尔类型 - 复制
    let flag1 = true;
    let flag2 = flag1;
    println!("flag1: {}, flag2: {}", flag1, flag2);  // flag1: true, flag2: true
    
    // 字符类型 - 复制
    let c1 = 'R';
    let c2 = c1;
    println!("c1: {}, c2: {}", c1, c2);  // c1: R, c2: R
}
```

**实现Copy的基本类型表**：

| 类型                              | 大小     | 示例                 | 行为 |
| --------------------------------- | -------- | -------------------- | ---- |
| `i8`, `i16`, `i32`, `i64`, `i128` | 1-16字节 | `let x: i32 = 5;`    | 复制 |
| `u8`, `u16`, `u32`, `u64`, `u128` | 1-16字节 | `let x: u32 = 5;`    | 复制 |
| `f32`, `f64`                      | 4-8字节  | `let x: f64 = 3.14;` | 复制 |
| `bool`                            | 1字节    | `let x = true;`      | 复制 |
| `char`                            | 4字节    | `let x = 'a';`       | 复制 |

#### 复合类型的栈分配

元组和数组如果所有元素都实现了Copy，则整体也实现Copy。

```rust
fn main() {
    // 元组 - 所有元素都是Copy类型
    let t1 = (1, 2, 3);
    let t2 = t1;  // 复制
    println!("t1: {:?}, t2: {:?}", t1, t2);  // t1: (1, 2, 3), t2: (1, 2, 3)
    
    // 数组 - 元素是Copy类型
    let arr1 = [1, 2, 3, 4, 5];
    let arr2 = arr1;  // 复制
    println!("arr1: {:?}, arr2: {:?}", arr1, arr2);
    // arr1: [1, 2, 3, 4, 5], arr2: [1, 2, 3, 4, 5]
    
    // 包含引用的元组 - 引用实现了Copy
    let x = 10;
    let t3 = (&x, &x);
    let t4 = t3;  // 复制引用
    println!("t3: {:?}, t4: {:?}", t3, t4);  // t3: (10, 10), t4: (10, 10)
}
```

#### 移动语义的底层实现

移动在底层只是转移所有权，而不复制堆数据。

```rust
fn main() {
    // String 的内部结构包含：
    // 1. 指向堆数据的指针
    // 2. 长度
    // 3. 容量
    
    let s1 = String::from("hello");
    // s1 在栈上：[指针 | 长度:5 | 容量:5]
    // 堆上：['h', 'e', 'l', 'l', 'o']
    
    let s2 = s1;  // 移动：只复制栈上的指针、长度、容量
    // s2 在栈上：[指针 | 长度:5 | 容量:5] (相同的指针)
    // 堆上的数据不变
    // s1 被标记为无效
    
    println!("s2: {}", s2);  // s2: hello
}
```

### 2.3 复杂类型的移动

#### String类型的移动

String是最常见的会发生移动的类型。

```rust
fn main() {
    // 创建String
    let s1 = String::from("Rust");
    println!("s1: {}", s1);  // s1: Rust
    
    // 移动到s2
    let s2 = s1;
    println!("s2: {}", s2);  // s2: Rust
    // s1已失效
    
    // 通过函数移动
    fn process_string(s: String) -> String {
        println!("处理: {}", s);  // 处理: Rust
        s  // 返回所有权
    }
    
    let s3 = process_string(s2);
    println!("s3: {}", s3);  // s3: Rust
}
```

#### Vec类型的移动

Vec（动态数组）也会发生移动。

```rust
fn main() {
    let v1 = vec![1, 2, 3, 4, 5];
    println!("v1: {:?}", v1);  // v1: [1, 2, 3, 4, 5]
    
    let v2 = v1;  // 移动
    println!("v2: {:?}", v2);  // v2: [1, 2, 3, 4, 5]
    // v1已失效
    
    // 函数中的移动
    fn sum_vec(v: Vec<i32>) -> i32 {
        v.iter().sum()
    }
    
    let v3 = vec![10, 20, 30];
    let total = sum_vec(v3);  // v3移动到函数
    println!("总和: {}", total);  // 总和: 60
    // v3已失效
}
```

#### 自定义结构体的移动

默认情况下，自定义结构体会发生移动。

```rust
fn main() {
    struct Person {
        name: String,
        age: u32,
    }
    
    let p1 = Person {
        name: String::from("Alice"),
        age: 30,
    };
    
    println!("p1: {} - {}", p1.name, p1.age);  // p1: Alice - 30
    
    let p2 = p1;  // 移动整个结构体
    println!("p2: {} - {}", p2.name, p2.age);  // p2: Alice - 30
    // p1已失效
    
    // 结构体作为函数参数
    fn print_person(p: Person) {
        println!("函数内: {} - {}", p.name, p.age);  // 函数内: Alice - 30
    }
    
    print_person(p2);  // p2移动到函数
    // p2已失效
}
```

#### 移动对性能的影响

移动是一个零成本操作，不涉及堆数据的复制。

```rust
fn main() {
    // 创建一个大的Vec
    let large_vec = vec![0; 1_000_000];  // 100万个元素
    println!("创建大Vec");
    
    // 移动是O(1)操作，只是转移所有权
    let moved_vec = large_vec;  // 非常快，不复制100万个元素
    println!("移动完成，元素数量: {}", moved_vec.len());  // 移动完成，元素数量: 1000000
    
    // 如果是复制（clone），会很慢
    let cloned_vec = moved_vec.clone();  // 复制100万个元素，较慢
    println!("克隆完成，元素数量: {}", cloned_vec.len());  // 克隆完成，元素数量: 1000000
}
```

**移动性能对比表**：

| 操作          | 数据大小 | 时间复杂度 | 说明           |
| ------------- | -------- | ---------- | -------------- |
| 移动          | 任意     | O(1)       | 只转移指针     |
| 复制（Copy）  | 小       | O(1)       | 栈上按位复制   |
| 克隆（Clone） | 任意     | O(n)       | 深拷贝所有数据 |

### 2.4 移动后的状态

#### 被移动后的变量状态

变量被移动后，编译器会阻止对它的任何访问。

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;  // s1被移动
    
    // 以下所有操作都会导致编译错误：
    // println!("{}", s1);        // 错误：值已被移动
    // let s3 = s1;                // 错误：值已被移动
    // s1.push_str("world");       // 错误：值已被移动
    
    // 只能使用s2
    println!("s2有效: {}", s2);  // s2有效: hello
}
```

#### 编译时检查机制

Rust的借用检查器在编译时验证所有权规则。

```rust
fn main() {
    let data = String::from("数据");
    
    // 场景1：移动后尝试使用
    let moved_data = data;
    // println!("{}", data);  // 编译错误：borrow of moved value
    
    println!("使用moved_data: {}", moved_data);  // 使用moved_data: 数据
    
    // 场景2：部分移动
    struct Container {
        field1: String,
        field2: String,
    }
    
    let c = Container {
        field1: String::from("字段1"),
        field2: String::from("字段2"),
    };
    
    let f1 = c.field1;  // 移动field1
    // println!("{}", c.field1);  // 错误：field1已被移动
    println!("f1: {}", f1);  // f1: 字段1
    println!("c.field2仍可用: {}", c.field2);  // c.field2仍可用: 字段2
}
```

### 2.5 函数与移动

#### 函数参数的移动

将值传递给函数会转移所有权。

```rust
fn main() {
    fn take_string(s: String) {
        println!("函数接收: {}", s);  // 函数接收: hello
    }  // s在这里被丢弃
    
    let my_string = String::from("hello");
    take_string(my_string);  // my_string的所有权移动到函数
    // println!("{}", my_string);  // 错误：值已被移动
    
    // 如果想继续使用，需要返回所有权
    fn take_and_return(s: String) -> String {
        println!("函数内: {}", s);  // 函数内: world
        s  // 返回所有权
    }
    
    let s2 = String::from("world");
    let s3 = take_and_return(s2);  // s2移入，s3接收返回值
    println!("返回后: {}", s3);  // 返回后: world
}
```

#### 函数返回值的移动

从函数返回值会将所有权转移给调用者。

```rust
fn main() {
    fn create_string() -> String {
        let s = String::from("创建的字符串");
        s  // 移动到调用者
    }
    
    let result = create_string();
    println!("接收到: {}", result);  // 接收到: 创建的字符串
    
    // 返回多个值
    fn create_multiple() -> (String, Vec<i32>) {
        let s = String::from("字符串");
        let v = vec![1, 2, 3];
        (s, v)  // 移动两个值
    }
    
    let (string, vector) = create_multiple();
    println!("字符串: {}, 向量: {:?}", string, vector);
    // 字符串: 字符串, 向量: [1, 2, 3]
}
```

---

## 三、克隆（Clone）

### 3.1 克隆的基本概念

#### Clone trait介绍

`Clone` trait允许我们显式地创建一个值的深拷贝。当我们需要保留原始值的同时创建一个副本时，可以使用clone。

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1.clone();  // 显式克隆
    
    // s1和s2都有效
    println!("s1: {}, s2: {}", s1, s2);  // s1: hello, s2: hello
    
    // Vec的克隆
    let v1 = vec![1, 2, 3, 4, 5];
    let v2 = v1.clone();
    println!("v1: {:?}, v2: {:?}", v1, v2);  // v1: [1, 2, 3, 4, 5], v2: [1, 2, 3, 4, 5]
}
```

#### 深拷贝vs浅拷贝

**深拷贝（Deep Copy）**：

- 复制所有数据，包括堆上的数据
- 创建完全独立的副本
- Rust的clone属于深拷贝

**浅拷贝（Shallow Copy）**：

- 只复制栈上的数据
- 不复制堆上的数据
- Rust不允许浅拷贝（防止重复释放）

```rust
fn main() {
    // 深拷贝示例
    let s1 = String::from("Rust");
    let s2 = s1.clone();  // 深拷贝：复制所有数据
    
    // s1和s2指向不同的堆内存
    println!("s1: {}", s1);  // s1: Rust
    println!("s2: {}", s2);  // s2: Rust
    
    // 嵌套结构的深拷贝
    let v1 = vec![vec![1, 2], vec![3, 4]];
    let v2 = v1.clone();  // 递归地深拷贝所有层级
    println!("v1: {:?}", v1);  // v1: [[1, 2], [3, 4]]
    println!("v2: {:?}", v2);  // v2: [[1, 2], [3, 4]]
}
```

**深拷贝vs浅拷贝对比表**：

| 特性     | 深拷贝（Clone） | 浅拷贝（移动） |
| -------- | --------------- | -------------- |
| 堆数据   | 复制            | 不复制         |
| 性能     | 较慢            | 快             |
| 内存占用 | 翻倍            | 不增加         |
| 原变量   | 仍有效          | 失效           |
| 安全性   | 安全            | 安全           |

#### 克隆的性能开销

克隆操作需要分配内存并复制数据，有一定的性能开销。

```rust
fn main() {
    // 小数据的克隆开销小
    let small = vec![1, 2, 3];
    let small_clone = small.clone();
    println!("小向量: {:?}", small_clone);  // 小向量: [1, 2, 3]
    
    // 大数据的克隆开销大
    let large = vec![0; 1_000_000];  // 100万个元素
    println!("大向量长度: {}", large.len());  // 大向量长度: 1000000
    let large_clone = large.clone();  // 需要复制100万个元素
    println!("克隆完成，长度: {}", large_clone.len());  // 克隆完成，长度: 1000000
}
```

### 3.2 实现Clone

#### 为自定义类型实现Clone

我们可以为自定义类型实现Clone trait。

```rust
fn main() {
    // 手动实现Clone
    #[derive(Debug)]
    struct Point {
        x: i32,
        y: i32,
    }
    
    impl Clone for Point {
        fn clone(&self) -> Self {
            Point {
                x: self.x,
                y: self.y,
            }
        }
    }
    
    let p1 = Point { x: 10, y: 20 };
    let p2 = p1.clone();
    println!("p1: {:?}", p1);  // p1: Point { x: 10, y: 20 }
    println!("p2: {:?}", p2);  // p2: Point { x: 10, y: 20 }
}
```

#### 自动派生Clone

大多数情况下，我们可以使用`#[derive(Clone)]`自动实现。

```rust
fn main() {
    #[derive(Clone, Debug)]
    struct Person {
        name: String,
        age: u32,
    }
    
    let p1 = Person {
        name: String::from("Alice"),
        age: 30,
    };
    
    let p2 = p1.clone();  // 自动生成的clone方法
    println!("p1: {:?}", p1);  // p1: Person { name: "Alice", age: 30 }
    println!("p2: {:?}", p2);  // p2: Person { name: "Alice", age: 30 }
}
```

---

## 四、复制语义（Copy Semantics）

### 4.1 Copy trait

#### Copy trait的定义

`Copy` trait表明一个类型的值可以通过简单的按位复制来复制。实现了Copy的类型在赋值时不会移动，而是复制。

```rust
fn main() {
    // i32实现了Copy
    let x = 5;
    let y = x;  // x被复制，不是移动
    println!("x: {}, y: {}", x, y);  // x: 5, y: 5
    
    // 传递给函数也是复制
    fn use_value(v: i32) {
        println!("函数内: {}", v);  // 函数内: 5
    }
    
    use_value(x);
    println!("x仍然有效: {}", x);  // x仍然有效: 5
}
```

#### Copy与Clone的关系

Copy是Clone的子trait，实现Copy的类型必须先实现Clone。

```rust
fn main() {
    #[derive(Copy, Clone, Debug)]
    struct Point {
        x: i32,
        y: i32,
    }
    
    let p1 = Point { x: 1, y: 2 };
    let p2 = p1;  // 复制，不是移动
    println!("p1: {:?}, p2: {:?}", p1, p2);
    // p1: Point { x: 1, y: 2 }, p2: Point { x: 1, y: 2 }
}
```

**Copy vs Clone对比表**：

| 特性      | Copy             | Clone              |
| --------- | ---------------- | ------------------ |
| 调用方式  | 隐式             | 显式（`.clone()`） |
| 复制方式  | 按位复制         | 可自定义           |
| 适用类型  | 简单类型         | 任意类型           |
| 开销      | 很小             | 可能很大           |
| trait关系 | 是Clone的子trait | 基trait            |

### 4.2 实现Copy的类型

#### 基本类型

所有基本数据类型都实现了Copy。

```rust
fn main() {
    // 整数类型
    let a: i32 = 10;
    let b = a;
    println!("a: {}, b: {}", a, b);  // a: 10, b: 10
    
    // 浮点数
    let x: f64 = 3.14;
    let y = x;
    println!("x: {}, y: {}", x, y);  // x: 3.14, y: 3.14
    
    // 布尔值
    let flag1 = true;
    let flag2 = flag1;
    println!("flag1: {}, flag2: {}", flag1, flag2);  // flag1: true, flag2: true
    
    // 字符
    let c1 = 'R';
    let c2 = c1;
    println!("c1: {}, c2: {}", c1, c2);  // c1: R, c2: R
}
```

---

## 五、引用与借用（References and Borrowing）

### 5.1 引用的基本概念

#### 什么是引用

引用允许我们使用值而不获取其所有权。引用类似于指针，但保证在其生命周期内总是指向有效的值。

```rust
fn main() {
    let s1 = String::from("hello");
    
    // 创建引用，不获取所有权
    let len = calculate_length(&s1);
    
    // s1仍然有效
    println!("'{}'的长度是 {}", s1, len);  // 'hello'的长度是 5
    
    fn calculate_length(s: &String) -> usize {
        s.len()  // 使用引用访问值
    }  // s离开作用域，但不会丢弃数据
}
```

#### 引用的语法（&）

使用`&`符号创建引用，这个过程称为"借用"。

```rust
fn main() {
    let x = 5;
    let r = &x;  // r是x的引用
    
    println!("x: {}", x);   // x: 5
    println!("r: {}", r);   // r: 5
    println!("*r: {}", *r); // *r: 5 (解引用)
    
    // 字符串引用
    let s = String::from("hello");
    let s_ref = &s;
    println!("s: {}, s_ref: {}", s, s_ref);  // s: hello, s_ref: hello
}
```

#### 引用vs指针

Rust的引用与传统指针类似，但有重要区别。

**引用vs指针对比表**：

| 特性     | Rust引用   | C/C++指针  |
| -------- | ---------- | ---------- |
| 空值     | 不允许     | 允许NULL   |
| 安全性   | 编译时保证 | 运行时检查 |
| 生命周期 | 必须有效   | 可能悬垂   |
| 借用检查 | 有         | 无         |
| 语法     | `&T`       | `T*`       |

```rust
fn main() {
    let value = 42;
    let reference = &value;
    
    // Rust引用总是有效的
    println!("引用值: {}", reference);  // 引用值: 42
    
    // 不能创建空引用
    // let null_ref: &i32 = null;  // 编译错误！
    
    // 引用必须指向有效数据
    fn get_reference() -> &'static i32 {
        &10  // 返回静态引用
    }
    
    let r = get_reference();
    println!("r: {}", r);  // r: 10
}
```

### 5.2 不可变引用（Immutable References）

#### 不可变引用的创建

不可变引用允许我们读取值，但不能修改。

```rust
fn main() {
    let s = String::from("hello");
    
    // 创建不可变引用
    let r1 = &s;
    let r2 = &s;
    
    println!("r1: {}", r1);  // r1: hello
    println!("r2: {}", r2);  // r2: hello
    println!("s: {}", s);    // s: hello
    
    // 使用引用调用方法
    println!("s的长度: {}", r1.len());  // s的长度: 5
}
```

#### 多个不可变引用

可以同时存在任意数量的不可变引用。

```rust
fn main() {
    let data = vec![1, 2, 3, 4, 5];
    
    // 多个不可变引用
    let r1 = &data;
    let r2 = &data;
    let r3 = &data;
    
    println!("r1: {:?}", r1);  // r1: [1, 2, 3, 4, 5]
    println!("r2: {:?}", r2);  // r2: [1, 2, 3, 4, 5]
    println!("r3: {:?}", r3);  // r3: [1, 2, 3, 4, 5]
    
    // 所有引用和原始值都有效
    println!("data: {:?}", data);  // data: [1, 2, 3, 4, 5]
}
```

### 5.3 可变引用（Mutable References）

#### 可变引用的创建（&mut）

可变引用允许我们修改借用的值。

```rust
fn main() {
    let mut s = String::from("hello");
    
    // 创建可变引用
    let r = &mut s;
    r.push_str(", world");
    
    println!("r: {}", r);  // r: hello, world
    // println!("{}", s);  // 错误！当r存在时，s不能使用
}
```

#### 可变引用的独占性

在特定作用域内，一个值只能有一个可变引用。

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &mut s;
    // let r2 = &mut s;  // 错误！不能同时有两个可变引用
    
    r1.push_str(", world");
    println!("r1: {}", r1);  // r1: hello, world
    
    // r1使用完毕后，可以创建新的可变引用
    let r2 = &mut s;
    r2.push_str("!");
    println!("r2: {}", r2);  // r2: hello, world!
}
```

### 5.4 借用规则

Rust的借用规则是所有权系统的核心。

**借用规则总结表**：

| 规则  | 说明                         | 示例                        |
| ----- | ---------------------------- | --------------------------- |
| 规则1 | 可以有任意数量的不可变引用   | `let r1 = &x; let r2 = &x;` |
| 规则2 | 只能有一个可变引用           | `let r = &mut x;`           |
| 规则3 | 不可变和可变引用不能同时存在 | 不能`&x`和`&mut x`同时存在  |

```rust
fn main() {
    let mut data = String::from("data");
    
    // 场景1：多个不可变引用 - 允许
    let r1 = &data;
    let r2 = &data;
    println!("r1: {}, r2: {}", r1, r2);  // r1: data, r2: data
    
    // 场景2：不可变和可变引用同时存在 - 不允许
    // let r3 = &data;
    // let r4 = &mut data;  // 错误！
    
    // 场景3：只有一个可变引用 - 允许
    let r5 = &mut data;
    r5.push_str(" modified");
    println!("r5: {}", r5);  // r5: data modified
}
```

---

## 六、切片（Slices）

### 6.1 切片的基本概念

#### 什么是切片

切片是对一个连续序列的引用，它不拥有数据的所有权。

```rust
fn main() {
    let s = String::from("hello world");
    
    // 创建切片
    let hello = &s[0..5];   // "hello"
    let world = &s[6..11];  // "world"
    
    println!("hello: {}", hello);  // hello: hello
    println!("world: {}", world);  // world: world
    println!("s: {}", s);          // s: hello world
}
```

#### 切片的语法

切片使用范围语法`[start..end]`。

```rust
fn main() {
    let s = String::from("hello");
    
    // 完整语法
    let slice1 = &s[0..5];
    println!("slice1: {}", slice1);  // slice1: hello
    
    // 省略起始索引
    let slice2 = &s[..2];
    println!("slice2: {}", slice2);  // slice2: he
    
    // 省略结束索引
    let slice3 = &s[3..];
    println!("slice3: {}", slice3);  // slice3: lo
    
    // 完整切片
    let slice4 = &s[..];
    println!("slice4: {}", slice4);  // slice4: hello
}
```

### 6.2 字符串切片

#### 字符串切片类型（&str）

字符串切片类型为`&str`，是对String的部分引用。

```rust
fn main() {
    let s = String::from("hello world");
    
    // 返回字符串切片
    fn first_word(s: &String) -> &str {
        let bytes = s.as_bytes();
        
        for (i, &item) in bytes.iter().enumerate() {
            if item == b' ' {
                return &s[0..i];
            }
        }
        
        &s[..]
    }
    
    let word = first_word(&s);
    println!("第一个单词: {}", word);  // 第一个单词: hello
}
```

#### 字符串字面量与切片

字符串字面量就是切片类型`&str`。

```rust
fn main() {
    // 字符串字面量是&str类型
    let s: &str = "Hello, world!";
    println!("s: {}", s);  // s: Hello, world!
    
    // String与&str的转换
    let string = String::from("hello");
    let slice: &str = &string[..];
    println!("slice: {}", slice);  // slice: hello
}
```

### 6.3 其他类型的切片

#### 数组切片

数组也可以使用切片。

```rust
fn main() {
    let a = [1, 2, 3, 4, 5];
    
    // 数组切片类型为 &[T]
    let slice = &a[1..3];
    println!("slice: {:?}", slice);  // slice: [2, 3]
    
    // 完整切片
    let full_slice = &a[..];
    println!("full_slice: {:?}", full_slice);  // full_slice: [1, 2, 3, 4, 5]
}
```

---

## 七、生命周期（Lifetimes）

### 7.1 生命周期的基本概念

#### 什么是生命周期

生命周期是Rust用来确保引用始终有效的机制。每个引用都有一个生命周期，即引用保持有效的作用域。

```rust
fn main() {
    let r;                // ----------+-- 'a
                          //           |
    {                     //           |
        let x = 5;        // -+-- 'b   |
        r = &x;           //  |        |
    }                     // -+        |
                          //           |
    // println!("r: {}", r);  // 错误！r引用的x已离开作用域
    
    // 正确的方式
    let x = 5;            // ----------+-- 'a
    let r = &x;           // --+-- 'b  |
                          //   |       |
    println!("r: {}", r); //   |       |  // r: 5
}                         // --+-------+
```

#### 生命周期注解语法

生命周期参数名称必须以撑号`'`开头，通常使用小写字母。

```rust
fn main() {
    // 生命周期注解示例
    fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
        if x.len() > y.len() {
            x
        } else {
            y
        }
    }
    
    let string1 = String::from("long string is long");
    let string2 = String::from("xyz");
    
    let result = longest(&string1, &string2);
    println!("最长的字符串: {}", result);  // 最长的字符串: long string is long
}
```

### 7.2 生命周期注解

#### 函数中的生命周期注解

当函数返回引用时，可能需要生命周期注解。

```rust
fn main() {
    // 示例1：比较两个字符串切片
    fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
        if x.len() > y.len() {
            x
        } else {
            y
        }
    }
    
    let s1 = "abc";
    let s2 = "defgh";
    let result = longest(s1, s2);
    println!("最长: {}", result);  // 最长: defgh
    
    // 示例2：不同生命周期的参数
    fn first_word<'a>(s: &'a str) -> &'a str {
        let bytes = s.as_bytes();
        for (i, &item) in bytes.iter().enumerate() {
            if item == b' ' {
                return &s[0..i];
            }
        }
        &s[..]
    }
    
    let sentence = "hello world";
    let word = first_word(sentence);
    println!("第一个词: {}", word);  // 第一个词: hello
}
```

### 7.3 生命周期省略

Rust编译器能够在某些情况下推断生命周期，这称为生命周期省略。

```rust
fn main() {
    // 不需要显式注解的情况
    fn first_word(s: &str) -> &str {  // 编译器自动推断
        &s[..1]
    }
    
    let s = "hello";
    let word = first_word(s);
    println!("第一个字符: {}", word);  // 第一个字符: h
}
```

---

## 八、智能指针

### 8.1 Box<T>

#### Box的基本使用

`Box<T>`是最简单的智能指针，用于在堆上分配数据。

```rust
fn main() {
    // 在堆上分配一个整数
    let b = Box::new(5);
    println!("b = {}", b);  // b = 5
    
    // 分配字符串
    let s = Box::new(String::from("hello"));
    println!("s = {}", s);  // s = hello
    
    // Box离开作用域时自动释放堆内存
}
```

#### Box的所有权

Box拥有其指向数据的所有权。

```rust
fn main() {
    let b1 = Box::new(10);
    let b2 = b1;  // 移动所有权
    
    // println!("{}", b1);  // 错误！b1已移动
    println!("b2 = {}", b2);  // b2 = 10
}
```

### 8.2 Rc<T>

#### 引用计数

`Rc<T>`允许多个所有者共享数据，通过引用计数管理。

```rust
use std::rc::Rc;

fn main() {
    let a = Rc::new(5);
    println!("a的引用计数: {}", Rc::strong_count(&a));  // a的引用计数: 1
    
    let b = Rc::clone(&a);
    println!("a的引用计数: {}", Rc::strong_count(&a));  // a的引用计数: 2
    
    {
        let c = Rc::clone(&a);
        println!("a的引用计数: {}", Rc::strong_count(&a));  // a的引用计数: 3
    }
    
    println!("a的引用计数: {}", Rc::strong_count(&a));  // a的引用计数: 2
}
```

### 8.3 RefCell<T>

#### 内部可变性

`RefCell<T>`允许在运行时检查借用规则，实现内部可变性。

```rust
use std::cell::RefCell;

fn main() {
    let value = RefCell::new(5);
    
    // 不可变借用
    let borrowed = value.borrow();
    println!("borrowed: {}", borrowed);  // borrowed: 5
    drop(borrowed);  // 释放借用
    
    // 可变借用
    let mut borrowed_mut = value.borrow_mut();
    *borrowed_mut += 10;
    println!("borrowed_mut: {}", borrowed_mut);  // borrowed_mut: 15
}
```

---

## 九、所有权模式

### 9.1 RAII模式

#### 资源获取即初始化

RAII（Resource Acquisition Is Initialization）是Rust所有权系统的基础。

```rust
use std::fs::File;
use std::io::Write;

fn main() {
    // 文件自动在离开作用域时关闭
    {
        let mut file = File::create("test.txt").unwrap();
        file.write_all(b"Hello, RAII!").unwrap();
        println!("文件写入完成");
    }  // file在这里自动关闭
    
    println!("文件已关闭");
}
```

### 9.2 转移所有权模式

#### 通过返回值转移所有权

```rust
fn main() {
    fn create_string() -> String {
        let s = String::from("创建的数据");
        s  // 转移所有权
    }
    
    let data = create_string();
    println!("data: {}", data);  // data: 创建的数据
}
```

---

## 十、所有权与并发

### 10.1 Send和Sync trait

#### Send trait

`Send` trait表明类型的所有权可以在线程间转移。

```rust
use std::thread;

fn main() {
    let v = vec![1, 2, 3];
    
    let handle = thread::spawn(move || {
        println!("线程中的向量: {:?}", v);  // 线程中的向量: [1, 2, 3]
    });
    
    handle.join().unwrap();
}
```

### 10.2 Arc<T>

#### 线程安全的引用计数

`Arc<T>`是线程安全的`Rc<T>`。

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let data = Arc::new(vec![1, 2, 3]);
    let mut handles = vec![];
    
    for i in 0..3 {
        let data_clone = Arc::clone(&data);
        let handle = thread::spawn(move || {
            println!("线程{}: {:?}", i, data_clone);  // 线程0/1/2: [1, 2, 3]
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
}
```

---

## 十一、高级所有权主题

### 11.1 Drop trait

#### 自定义清理逻辑

`Drop` trait允许我们在值离开作用域时执行自定义代码。

```rust
fn main() {
    struct CustomDrop {
        data: String,
    }
    
    impl Drop for CustomDrop {
        fn drop(&mut self) {
            println!("清理: {}", self.data);
        }
    }
    
    {
        let _c = CustomDrop {
            data: String::from("测试数据"),
        };
        println!("创建完成");
    }  // _c在这里调用drop
    
    println!("程序继续");
}
// 输出:
// 创建完成
// 清理: 测试数据
// 程序继续
```

### 11.2 内部可变性模式

#### Cell和RefCell

内部可变性允许在不可变引用下修改数据。

```rust
use std::cell::Cell;

fn main() {
    let c = Cell::new(5);
    c.set(10);
    println!("c: {}", c.get());  // c: 10
}
```

---

## 十二、常见所有权错误

### 12.1 移动后使用

#### 错误示例

```rust
fn main() {
    let s = String::from("hello");
    let t = s;  // s被移动
    
    // 编译错误！
    // println!("{}", s);  // error: borrow of moved value: `s`
    
    println!("t: {}", t);  // t: hello
}
```

#### 解决方案

```rust
fn main() {
    // 方案1：使用克隆
    let s = String::from("hello");
    let t = s.clone();
    println!("s: {}, t: {}", s, t);  // s: hello, t: hello
    
    // 方案2：使用引用
    let s2 = String::from("world");
    let t2 = &s2;
    println!("s2: {}, t2: {}", s2, t2);  // s2: world, t2: world
}
```

### 12.2 借用规则冲突

#### 同时存在不可变和可变引用

```rust
fn main() {
    let mut s = String::from("hello");
    
    let r1 = &s;  // 不可变引用
    // let r2 = &mut s;  // 错误！不能同时存在
    
    println!("r1: {}", r1);
    
    // r1使用完毕后，可以创建可变引用
    let r2 = &mut s;
    r2.push_str(", world");
    println!("r2: {}", r2);  // r2: hello, world
}
```

### 12.3 悬垂引用

#### 返回本地变量的引用

```rust
fn main() {
    // 错误：返回悬垂引用
    // fn dangle() -> &String {
    //     let s = String::from("hello");
    //     &s  // 错误！s将被丢弃
    // }
    
    // 正确：返回所有权
    fn no_dangle() -> String {
        let s = String::from("hello");
        s  // 转移所有权
    }
    
    let s = no_dangle();
    println!("s: {}", s);  // s: hello
}
```

---

## 十三、所有权最佳实践

### 13.1 优先使用引用

#### 函数参数使用引用

```rust
fn main() {
    // 推荐：使用引用
    fn print_string(s: &String) {
        println!("s: {}", s);
    }
    
    let data = String::from("hello");
    print_string(&data);
    println!("data仍可用: {}", data);  // data仍可用: hello
}
```

### 13.2 避免不必要的克隆

#### 使用引用代替克隆

```rust
fn main() {
    let large_data = vec![0; 1000];
    
    // 不好：不必要的克隆
    // let copy = large_data.clone();
    
    // 好：使用引用
    let reference = &large_data;
    println!("数据长度: {}", reference.len());  // 数据长度: 1000
}
```

### 13.3 合理使用智能指针

#### Box、Rc、Arc的选择

**智能指针选择表**：

| 类型   | 场景               | 线程安全 | 性能 |
| ------ | ------------------ | -------- | ---- |
| Box<T> | 单一所有者，堆分配 | 是       | 最佳 |
| Rc<T>  | 多个所有者，单线程 | 否       | 较好 |
| Arc<T> | 多个所有者，多线程 | 是       | 较低 |

```rust
fn main() {
    // 场景1：单一所有者 - 使用Box
    let b = Box::new(5);
    println!("Box: {}", b);  // Box: 5
    
    // 场景2：单线程多所有者 - 使用Rc
    use std::rc::Rc;
    let rc = Rc::new(10);
    let rc_clone = Rc::clone(&rc);
    println!("Rc: {}, 克隆: {}", rc, rc_clone);  // Rc: 10, 克隆: 10
}
```

---

## 十四、实战案例分析

### 14.1 构建链表

#### 使用Box实现单链表

```rust
fn main() {
    #[derive(Debug)]
    enum List {
        Cons(i32, Box<List>),
        Nil,
    }
    
    use List::{Cons, Nil};
    
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
    println!("链表: {:?}", list);
    // 链表: Cons(1, Cons(2, Cons(3, Nil)))
}
```

### 14.2 共享数据结构

#### 使用Rc共享数据

```rust
use std::rc::Rc;

fn main() {
    let shared = Rc::new(vec![1, 2, 3]);
    let a = Rc::clone(&shared);
    let b = Rc::clone(&shared);
    
    println!("shared: {:?}", shared);  // shared: [1, 2, 3]
    println!("a: {:?}", a);            // a: [1, 2, 3]
    println!("b: {:?}", b);            // b: [1, 2, 3]
    println!("引用计数: {}", Rc::strong_count(&shared));  // 引用计数: 3
}
```

---

## 十五、所有权设计哲学

### 15.1 零成本抽象

Rust的所有权系统在编译时完成检查，运行时零开销。

```rust
fn main() {
    // 编译时检查，运行时无开销
    let data = vec![1, 2, 3];
    let reference = &data;
    println!("数据: {:?}", reference);  // 数据: [1, 2, 3]
}
```

### 15.2 Rust vs 其他语言

**内存管理对比表**：

| 语言    | 内存管理方式      | 安全性 | 性能 | 复杂度 |
| ------- | ----------------- | ------ | ---- | ------ |
| Rust    | 所有权+编译时检查 | 高     | 高   | 中     |
| C/C++   | 手动管理          | 低     | 高   | 高     |
| Java/Go | 垃圾回收          | 高     | 中   | 低     |
| Python  | 引用计数+GC       | 中     | 低   | 低     |

```rust
fn main() {
    // Rust：编译时保证内存安全
    let s = String::from("Rust");
    let r = &s;
    println!("{}", r);  // Rust
    // 编译器保证r总是有效的
}
```

---

## 附录

### 附录A：所有权规则速查表

| 规则  | 描述                       | 示例                 |
| ----- | -------------------------- | -------------------- |
| 规则1 | 每个值都有一个所有者       | `let x = 5;`         |
| 规则2 | 同一时间只有一个所有者     | `let y = x;` (x失效) |
| 规则3 | 所有者离开作用域时值被丢弃 | `}` (自动drop)       |

### 附录B：借用规则速查表

| 规则       | 描述                 | 示例                        |
| ---------- | -------------------- | --------------------------- |
| 不可变引用 | 可有多个             | `let r1 = &x; let r2 = &x;` |
| 可变引用   | 只能有一个           | `let r = &mut x;`           |
| 混合引用   | 不可变和可变不能同在 | 不能`&x`和`&mut x`同时存在  |

### 附录C：常见类型的Copy和Clone

| 类型          | Copy | Clone | 说明         |
| ------------- | ---- | ----- | ------------ |
| i32, u32, f64 | ✓    | ✓     | 基本数值类型 |
| bool, char    | ✓    | ✓     | 基本类型     |
| &T            | ✓    | ✓     | 引用         |
| String        | ✗    | ✓     | 堆分配类型   |
| Vec<T>        | ✗    | ✓     | 堆分配类型   |
| Box<T>        | ✗    | ✓     | 智能指针     |

### 附录D：智能指针对比表

| 类型       | 所有者 | 线程安全 | 可变性   | 开销 | 使用场景           |
| ---------- | ------ | -------- | -------- | ---- | ------------------ |
| Box<T>     | 单一   | 是       | 可变     | 最小 | 堆分配             |
| Rc<T>      | 多个   | 否       | 不可变   | 小   | 单线程共享         |
| Arc<T>     | 多个   | 是       | 不可变   | 较大 | 多线程共享         |
| RefCell<T> | 单一   | 否       | 内部可变 | 小   | 运行时检查         |
| Mutex<T>   | 多个   | 是       | 内部可变 | 较大 | 线程安全的内部可变 |

### 附录E：生命周期注解场景

| 场景           | 是否需要注解 | 示例                                |
| -------------- | ------------ | ----------------------------------- |
| 函数返回引用   | 通常需要     | `fn foo<'a>(x: &'a str) -> &'a str` |
| 结构体包含引用 | 必须         | `struct S<'a> { r: &'a str }`       |
| 方法返回引用   | 可能需要     | `fn method(&self) -> &str`          |
| 单个参数引用   | 通常不需要   | 编译器自动推断                      |

---

## 总结

Rust的所有权系统是语言的核心特性，它通过三大基本规则保证了内存安全：

1. **每个值都有一个所有者**
2. **同一时间只能有一个所有者**
3. **所有者离开作用域时值被丢弃**

通过理解和掌握所有权、借用、生命周期等概念，我们可以编写出既安全又高效的Rust代码。虽然初期会有一定的学习曲线，但一旦掌握，就能享受到Rust带来的内存安全保障和零成本抽象的优势。

**学习建议**：

1. 从基础概念开始，逐步深入
2. 多编写代码，实践是最好的老师
3. 不要怕编译错误，Rust编译器会给出详细的错误信息
4. 参考官方文档和社区资源
5. 加入Rust社区，与其他开发者交流学习