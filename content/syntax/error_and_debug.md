+++
title = "error_and_debug"
date = 2026-01-23T09:32:20+08:00
weight = 0
type = "docs"
description = ""
isCJKLanguage = true
draft = false
+++

# Rust 错误处理与调试

## 前言

### 为什么要深入学习 Rust 的错误处理与调试？

​	Rust 被誉为"最安全的系统编程语言"，但同时也是"学习曲线最陡峭的语言之一"。这两个特点都指向一个核心：**Rust 独特而严格的错误处理机制**。

​	作为初学者，您可能已经被以下场景困扰过：
- ❌ 代码明明逻辑正确，却通不过编译
- ❌ 满屏的红色错误信息，不知从何改起
- ❌ `unwrap()`、`expect()`、`?` 运算符分不清何时使用
- ❌ 编译通过了，运行时却 `panic!` 崩溃
- ❌ 第三方库返回的错误类型五花八门，难以统一处理

**好消息是**：这些问题都有系统的解决方案！本大纲将带你从零开始，逐步掌握 Rust 错误处理与调试的全部精髓。

---

### Rust 错误处理与传统语言的核心差异

| 对比维度     | Java/Python/C++                         | Rust                                      |
| ------------ | --------------------------------------- | ----------------------------------------- |
| **错误机制** | 异常（Exception）<br>`try-catch` 语句块 | 类型系统<br>`Result<T, E>` 和 `Option<T>` |
| **错误传播** | 隐式向上抛出<br>可能被忽略              | 显式处理<br>`?` 运算符或模式匹配          |
| **空值处理** | `null` / `None`<br>运行时空指针异常     | `Option<T>`<br>编译期强制检查             |
| **强制性**   | 可以不处理异常<br>（编译器不强制）      | **必须**处理所有错误<br>（否则无法编译）  |
| **性能**     | 有运行时开销<br>栈展开消耗资源          | 零成本抽象<br>编译后无额外开销            |
| **错误信息** | 运行时动态生成                          | 编译期详细提示                            |

**Rust 的哲学**：
> "让错误处理成为类型系统的一部分，在编译期就消灭 80% 的 Bug！"

---

### 本大纲的设计理念

#### 🎯 四大核心目标

1. **系统性**：覆盖从基础到高级的全部知识点
2. **渐进性**：从简单到复杂，符合认知规律
3. **实战性**：每个知识点都结合真实场景
4. **工程化**：不仅教理论，更教如何在生产环境应用

#### 📚 五个学习阶段

```txt
【第一阶段】基础入门（第1-4章）
├─ 掌握 panic!、Result、Option 核心概念
├─ 理解错误处理的基本原理
└─ 能写出基本的错误处理代码

【第二阶段】进阶应用（第5-8章）
├─ 自定义错误类型设计
├─ 错误转换与传播
└─ 调试工具的使用

【第三阶段】高级特性（第9-12章）
├─ 异步代码错误处理
├─ 错误处理库生态（anyhow/thiserror）
└─ 生产环境错误监控

【第四阶段】工程实践（第13-17章）
├─ Web/CLI/网络服务实战案例
├─ 性能优化与调试技术
└─ 跨语言 FFI 错误处理

【第五阶段】精通调试（第18-22章）
├─ 编译器深度解析
├─ 内存与并发调试
└─ 生产环境故障排查
```

---

### 通过本大纲你将获得的能力

#### ✅ 基础能力层
- 完全理解 `Result<T, E>` 和 `Option<T>` 的设计哲学
- 熟练使用 `?` 运算符进行错误传播
- 知道何时使用 `panic!`，何时返回 `Result`
- 能设计符合 Rust 惯例的自定义错误类型

#### ✅ 进阶能力层
- 使用 `thiserror` 快速定义库错误
- 使用 `anyhow` 简化应用程序错误处理
- 在异步代码（async/await）中优雅处理错误
- 运用 GDB/LLDB 调试器定位问题

#### ✅ 高级能力层
- 构建生产级错误监控系统
- 实现断路器、重试等错误恢复策略
- 调试内存泄漏、数据竞争等复杂问题
- 在 Web 框架（Axum/Actix）中设计统一错误处理

#### ✅ 工程能力层
- 为开源库设计专业的错误 API
- 在企业级项目中建立错误处理规范
- 优化错误处理的性能（零成本抽象验证）
- 跨语言（C/Python/WASM）FFI 错误处理

---

### 学习建议与路线图

#### 📖 学习方法

1. **顺序学习，不要跳章**  
   每章的知识都是后续内容的基础，特别是前 5 章

2. **必须动手实践**  
   ⚠️ 警告：只看不练 = 白学！每个示例都要亲自运行

3. **拥抱编译器错误**  
   Rust 编译器是最好的老师，学会解读错误信息

4. **阶段性项目练习**  
   - 第 4 章后：写一个命令行文件处理工具
   - 第 8 章后：写一个 HTTP 客户端库
   - 第 12 章后：写一个异步 Web 服务
   - 第 17 章后：为开源项目贡献代码

5. **建立错误处理清单**  
   将常见错误和解决方案整理成速查表

#### ⏱️ 学习时间规划

| 阶段 | 章节  | 建议时间 | 核心目标                 |
| ---- | ----- | -------- | ------------------------ |
| 入门 | 1-4   | 1周      | 能写出基本的错误处理代码 |
| 进阶 | 5-8   | 2周      | 能设计自定义错误并调试   |
| 高级 | 9-12  | 2周      | 掌握异步错误处理与生态库 |
| 实战 | 13-17 | 2周      | 能在实际项目中应用       |
| 精通 | 18-22 | 2周      | 具备解决复杂问题的能力   |

**总计**：约 9 周（每天 1-2 小时）

---

### 配套资源

#### 推荐开发环境
- **编辑器**：VS Code + rust-analyzer 插件
- **调试器**：CodeLLDB 插件（Windows 推荐）
- **Rust 版本**：1.75+ （支持最新特性）

#### 必备工具
```bash
# 安装 Rust
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 安装辅助工具
cargo install cargo-expand      # 查看宏展开
cargo install cargo-flamegraph  # 性能分析
cargo install cargo-watch       # 自动重新编译
```

#### 在线资源
- [The Rust Book](https://doc.rust-lang.org/book/) - 官方权威教程
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/) - 代码示例库
- [Rust 错误处理专题](https://doc.rust-lang.org/book/ch09-00-error-handling.html)

---

### 如何使用本大纲

#### 对于完全初学者
1. 从第 1 章开始，按顺序学习
2. 确保完成每章的实践项目
3. 遇到困难时，参考附录 C 的错误解读指南

#### 对于有其他语言经验者
1. 快速浏览第 1-2 章（建立 Rust 概念）
2. 重点学习第 3-5 章（自定义错误设计）
3. 直接进入第 9 章（异步错误处理）

#### 对于准备面试者
1. 重点掌握第 1-5 章（基础概念）
2. 阅读第 15 章（错误处理反模式）
3. 研究第 13 章（实战案例分析）

---

让我们开始这段充满挑战但收获满满的 Rust 错误处理与调试学习之旅吧！🚀

---

## 一、Rust错误处理基础（第一阶段核心）

> 本章目标：理解 Rust 错误处理的基本哲学，掌握 panic! 和 Result 的使用场景

### 1.1 错误处理哲学 - 为什么 Rust 与众不同

#### 1.1.1 传统语言的困境

在传统语言如 Java、Python 或 C++ 中，错误处理主要依赖异常（Exception）机制。当函数遇到错误时，它会抛出一个异常，这个异常会沿着调用栈向上传递，直到被某个 `try-catch` 块捕获。虽然这种机制看起来很灵活，但它有几个根本性问题：

1. **异常可能被忽略**：开发者可以选择不捕获异常，导致程序在运行时崩溃
2. **控制流不明确**：从函数签名无法看出它可能抛出哪些异常
3. **性能开销**：异常处理需要运行时支持，有额外的内存和CPU开销
4. **错误处理与正常逻辑混杂**：异常改变了正常的控制流，使得代码逻辑变得复杂

让我们看一个 Java 的例子：
```java
// Java 示例：异常可以被忽略
public void readFile() {
    // 可能抛出 IOException，但编译器不强制处理
    FileReader reader = new FileReader("missing.txt");
    // ... 如果文件不存在，这里会崩溃
}
```

在 Rust 中，这种"忽略错误"的情况在编译期就会被捕获！

#### 1.1.2 Rust 的解决方案

Rust 采用了一种完全不同的错误处理哲学：

1. **错误就是值**：错误不是特殊的控制流，而是普通的返回值
2. **类型系统强制**：编译器强制你处理所有可能的错误
3. **零成本抽象**：错误处理在编译期完成，运行时没有额外开销
4. **明确性**：从函数签名就能看出可能发生的错误

Rust 的核心错误处理类型是 `Result<T, E>`，它是一个枚举：
```rust
enum Result<T, E> {
    Ok(T),   // 成功，包含结果值
    Err(E),  // 失败，包含错误信息
}
```

#### 1.1.3 可恢复错误 vs 不可恢复错误

Rust 将错误分为两类：

1. **不可恢复错误**：程序遇到了无法继续执行的严重问题
   - 例如：数组越界、除零错误、内存不足
   - 使用 `panic!` 宏处理，会终止当前线程

2. **可恢复错误**：程序可以从中恢复并继续执行
   - 例如：文件不存在、网络连接失败、无效的用户输入
   - 使用 `Result<T, E>` 类型处理

决策树示例：
```txt
遇到错误时
├── 是程序员错误（bug）吗？
│   ├── 是 → 使用 panic!（例如：数组越界）
│   └── 否 → 继续判断
└── 错误可以优雅处理吗？
    ├── 是 → 使用 Result（例如：文件不存在）
    └── 否 → 使用 panic!（例如：内存不足）
```

#### 1.1.4 零成本抽象验证

Rust 的 `Result` 类型是"零成本抽象"的典范。这意味着它在编译后几乎没有运行时开销。让我们验证一下：

```rust
// 示例 1.1.4: Result 的零成本抽象验证
fn divide_result(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        Err(String::from("除零错误"))
    } else {
        Ok(a / b)
    }
}

fn divide_option(a: i32, b: i32) -> Option<i32> {
    if b == 0 {
        None
    } else {
        Some(a / b)
    }
}

fn main() {
    // 测试 Result
    match divide_result(10, 2) {
        Ok(result) => println!("结果: {}", result),  // 输出: 结果: 5
        Err(e) => println!("错误: {}", e),
    }
    
    match divide_result(10, 0) {
        Ok(result) => println!("结果: {}", result),
        Err(e) => println!("错误: {}", e),  // 输出: 错误: 除零错误
    }
    
    // 测试 Option
    match divide_option(10, 2) {
        Some(result) => println!("结果: {}", result),  // 输出: 结果: 5
        None => println!("除零错误"),
    }
}
```

使用 `cargo expand` 查看宏展开，或查看编译后的汇编代码，你会发现 `Result` 和普通的枚举在内存中占用相同的空间，没有额外的运行时检查。

### 1.2 panic! 与不可恢复错误

#### 1.2.1 什么时候应该 panic

`panic!` 是 Rust 中处理不可恢复错误的方式。当程序遇到无法继续执行的严重问题时，它会终止当前线程并输出错误信息。以下是应该使用 `panic!` 的场景：

1. **程序员错误**：代码中的逻辑错误，如数组越界、除零
2. **不可能发生的情况**：根据程序逻辑不可能到达的代码路径
3. **原型开发**：快速失败以暴露问题
4. **测试中断言失败**：`assert!` 宏内部会调用 `panic!`

```rust
// 示例 1.2.1: 何时应该 panic
fn get_element(arr: &[i32], index: usize) -> i32 {
    // 场景 1: 程序员错误 - 越界访问
    if index >= arr.len() {
        panic!("数组越界: 索引 {} 但长度只有 {}", index, arr.len());
    }
    arr[index]
}

fn parse_config(config_str: &str) -> (String, u32) {
    let parts: Vec<&str> = config_str.split(':').collect();
    
    // 场景 2: 不可能发生的情况
    if parts.len() != 2 {
        panic!("配置字符串格式错误: {}", config_str);
    }
    
    let name = parts[0].to_string();
    let value = parts[1].parse().unwrap_or_else(|_| {
        panic!("无法解析数字: {}", parts[1]);
    });
    
    (name, value)
}

fn main() {
    let arr = [1, 2, 3];
    
    // 正常情况
    println!("arr[1] = {}", get_element(&arr, 1));  // 输出: arr[1] = 2
    
    // 这会 panic!
    // println!("arr[5] = {}", get_element(&arr, 5));
    
    // 正常解析
    let config = parse_config("timeout:30");
    println!("配置: {:?}", config);  // 输出: 配置: ("timeout", 30)
    
    // 这也会 panic!
    // let bad_config = parse_config("timeout");
}
```

#### 1.2.2 panic! 宏的基本用法

`panic!` 宏有多种使用方式：

```rust
// 示例 1.2.2: panic! 宏的多种用法
fn demonstrate_panic() {
    // 1. 最简单的 panic
    // panic!("程序崩溃了！");
    
    // 2. 带格式化的 panic
    let error_code = 404;
    let error_msg = "Not Found";
    // panic!("错误 {}: {}", error_code, error_msg);
    
    // 3. 间接触发 panic 的方式
    let v = vec![1, 2, 3];
    
    // a) 数组越界访问
    // let _ = v[10];  // 这会 panic!
    
    // b) 除零
    // let _ = 1 / 0;  // 这会 panic!
    
    // c) unwrap None
    let maybe_value: Option<i32> = None;
    // let value = maybe_value.unwrap();  // 这会 panic!
    
    // d) expect 方法
    // let value = maybe_value.expect("值不应该为空");  // 这会 panic!
    
    println!("程序正常执行");
}

fn main() {
    demonstrate_panic();
    println!("main 函数继续执行");
}
```

#### 1.2.3 panic 的两种模式

Rust 提供了两种 panic 处理模式：

1. **展开模式（unwinding）**：默认模式，会清理栈上的对象（调用析构函数）
2. **中止模式（abort）**：立即终止程序，不进行清理

配置方法：在 `Cargo.toml` 中添加：
```toml
[profile.release]
panic = 'abort'  # 发布版本使用中止模式以减少二进制大小
```

```rust
// 示例 1.2.3: panic 模式演示
struct Resource {
    name: String,
}

impl Resource {
    fn new(name: &str) -> Self {
        println!("创建资源: {}", name);
        Resource { name: name.to_string() }
    }
}

impl Drop for Resource {
    fn drop(&mut self) {
        println!("释放资源: {}", self.name);
    }
}

fn function_with_panic() {
    let _resource = Resource::new("函数内资源");
    panic!("测试 panic!");
}

fn main() {
    println!("=== 默认展开模式 ===");
    let _resource = Resource::new("main函数资源");
    
    // 使用 catch_unwind 捕获 panic（仅在展开模式下有效）
    let result = std::panic::catch_unwind(|| {
        function_with_panic();
    });
    
    match result {
        Ok(_) => println!("没有发生 panic"),
        Err(_) => println!("捕获到 panic"),
    }
    
    println!("main 函数继续执行");
    // 注意：_resource 的 drop 会被调用
}
```

#### 1.2.4 自定义 panic 处理

你可以自定义 panic 时的行为：

```rust
// 示例 1.2.4: 自定义 panic 处理
use std::panic;

fn setup_panic_hook() {
    panic::set_hook(Box::new(|panic_info| {
        // 获取 panic 位置
        let location = panic_info.location().unwrap();
        
        // 获取 panic 信息
        let message = panic_info.payload().downcast_ref::<&str>().unwrap_or(&"未知错误");
        
        // 自定义 panic 输出
        eprintln!("=== 自定义 panic 处理 ===");
        eprintln!("文件: {}", location.file());
        eprintln!("行号: {}", location.line());
        eprintln!("错误: {}", message);
        eprintln!("=== panic 结束 ===");
        
        // 可以在这里记录日志、发送错误报告等
    }));
}

fn dangerous_operation() {
    // 模拟一个危险操作
    panic!("操作失败: 除以零");
}

fn main() {
    setup_panic_hook();
    
    println!("程序开始执行");
    
    // 测试 catch_unwind
    let result = panic::catch_unwind(|| {
        dangerous_operation();
    });
    
    match result {
        Ok(_) => println!("操作成功"),
        Err(_) => {
            println!("操作失败，但程序继续运行");
            // 可以在这里执行恢复操作
        }
    }
    
    println!("程序结束");
}
```

### 1.3 Result<T, E> 类型 - 可恢复错误的基石

#### 1.3.1 Result 的定义与设计

`Result` 是 Rust 标准库中定义的一个枚举，用于表示可能成功或失败的操作：

```rust
// 标准库中的定义（简化版）
enum Result<T, E> {
    Ok(T),   // T 是成功时的返回值类型
    Err(E),  // E 是错误时的返回值类型
}
```

`Result` 的设计哲学：
- **显式性**：函数签名明确表示了可能的错误
- **类型安全**：编译器强制处理所有可能的情况
- **组合性**：可以很容易地组合多个可能失败的操作

```rust
// 示例 1.3.1: Result 的基本用法
use std::fs::File;
use std::io::{self, Read};

// 一个返回 Result 的函数
fn read_file_contents(path: &str) -> Result<String, io::Error> {
    // 打开文件，可能失败
    let mut file = File::open(path)?;
    
    // 读取内容，可能失败
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    
    // 成功返回内容
    Ok(contents)
}

// 另一个返回 Result 的函数
fn parse_number(s: &str) -> Result<i32, String> {
    s.parse::<i32>()
        .map_err(|e| format!("解析失败 '{}': {}", s, e))
}

fn main() {
    // 使用 match 处理 Result
    match read_file_contents("hello.txt") {
        Ok(contents) => {
            println!("文件内容: {}", contents);
            
            // 链式处理
            match parse_number(&contents) {
                Ok(number) => println!("解析到的数字: {}", number),
                Err(e) => println!("解析错误: {}", e),
            }
        }
        Err(e) => {
            println!("读取文件失败: {}", e);
        }
    }
    
    // 处理 parse_number
    match parse_number("123") {
        Ok(n) => println!("成功解析: {}", n),  // 输出: 成功解析: 123
        Err(e) => println!("错误: {}", e),
    }
    
    match parse_number("abc") {
        Ok(n) => println!("成功解析: {}", n),
        Err(e) => println!("错误: {}", e),  // 输出: 错误: 解析失败 'abc': invalid digit found in string
    }
}
```

#### 1.3.2 Result 与模式匹配

模式匹配是处理 `Result` 最直接的方式：

```rust
// 示例 1.3.2: Result 的模式匹配
fn divide(a: f64, b: f64) -> Result<f64, String> {
    if b == 0.0 {
        Err(String::from("除数不能为零"))
    } else {
        Ok(a / b)
    }
}

fn process_division(a: f64, b: f64) {
    // 1. 完整的 match 表达式
    match divide(a, b) {
        Ok(result) => println!("{}/{} = {}", a, b, result),
        Err(e) => println!("错误: {}", e),
    }
    
    // 2. if let 简化处理（只关心成功情况）
    if let Ok(result) = divide(a, b) {
        println!("成功得到结果: {}", result);
    }
    
    // 3. while let 循环处理多个结果
    let mut values = vec![(a, b), (a, 0.0), (0.0, b)];
    while let Some((x, y)) = values.pop() {
        match divide(x, y) {
            Ok(r) => println!("{}/{} = {}", x, y, r),
            Err(e) => println!("{}/{} 失败: {}", x, y, e),
        }
    }
}

fn main() {
    println!("=== 正常情况 ===");
    process_division(10.0, 2.0);
    // 输出:
    // 10/2 = 5
    // 成功得到结果: 5
    // 0/2 = 0
    // 10/0 失败: 除数不能为零
    // 10/2 = 5
    
    println!("\n=== 除零情况 ===");
    process_division(10.0, 0.0);
    // 输出:
    // 错误: 除数不能为零
    // 10/0 失败: 除数不能为零
}
```

#### 1.3.3 unwrap 系列方法详解

`Result` 提供了一系列 `unwrap` 方法，用于简化错误处理：

```rust
// 示例 1.3.3: unwrap 系列方法
fn get_config_value(key: &str) -> Result<String, String> {
    let config = vec![
        ("timeout", "30"),
        ("retries", "3"),
        ("debug", "true"),
    ];
    
    for (k, v) in config {
        if k == key {
            return Ok(v.to_string());
        }
    }
    
    Err(format!("配置项 '{}' 不存在", key))
}

fn demonstrate_unwrap_methods() {
    // 1. unwrap() - 成功返回值，失败则 panic
    let timeout = get_config_value("timeout").unwrap();
    println!("timeout = {}", timeout);  // 输出: timeout = 30
    
    // 这会 panic!
    // let missing = get_config_value("missing").unwrap();
    
    // 2. expect() - 带自定义消息的 unwrap
    let retries = get_config_value("retries")
        .expect("retries 配置必须存在");
    println!("retries = {}", retries);  // 输出: retries = 3
    
    // 3. unwrap_or() - 失败时返回默认值
    let missing = get_config_value("missing")
        .unwrap_or("default".to_string());
    println!("missing = {}", missing);  // 输出: missing = default
    
    // 4. unwrap_or_else() - 失败时调用闭包
    let missing = get_config_value("missing")
        .unwrap_or_else(|err| {
            println!("警告: {}", err);
            "fallback".to_string()
        });
    println!("missing = {}", missing);  // 输出: 警告: 配置项 'missing' 不存在
                                        // missing = fallback
    
    // 5. unwrap_or_default() - 失败时返回类型的默认值
    let missing: String = get_config_value("missing")
        .unwrap_or_default();
    println!("missing = '{}'", missing);  // 输出: missing = ''
}

fn main() {
    demonstrate_unwrap_methods();
}
```

#### 1.3.4 何时使用 unwrap

正确使用 `unwrap` 方法的指南：

```rust
// 示例 1.3.4: 何时使用 unwrap
fn safe_division(a: i32, b: i32) -> Option<i32> {
    if b == 0 {
        None
    } else {
        Some(a / b)
    }
}

fn main() {
    // ✅ 适合使用 unwrap 的场景：
    
    // 1. 测试代码中
    #[cfg(test)]
    {
        let result = safe_division(10, 2).unwrap();
        assert_eq!(result, 5);
    }
    
    // 2. 原型开发中
    let config = std::fs::read_to_string("config.json")
        .unwrap_or_else(|_| {
            // 快速原型：使用默认配置
            String::from(r#"{"timeout": 30}"#)
        });
    
    // 3. 100% 确定不会失败的情况
    let always_true: Result<i32, &str> = Ok(42);
    let value = always_true.unwrap();  // 安全，因为总是 Ok
    
    // 4. 后面会立即检查错误的情况
    let maybe_file = std::fs::File::open("data.txt");
    if maybe_file.is_err() {
        println!("文件不存在，使用默认数据");
        return;
    }
    let file = maybe_file.unwrap();  // 安全，因为已经检查过了
    
    // ❌ 不适合使用 unwrap 的场景：
    
    // 1. 用户提供的输入
    let user_input = "123";
    // 危险：如果用户输入 "abc" 会 panic
    // let number = user_input.parse::<i32>().unwrap();
    
    // 应该这样处理：
    match user_input.parse::<i32>() {
        Ok(num) => println!("数字: {}", num),
        Err(_) => println!("无效的数字"),
    }
    
    // 2. 外部资源访问
    // 危险：网络请求、文件访问都可能失败
    // let response = reqwest::get("http://example.com").unwrap();
    
    println!("所有操作完成");
}
```

#### 1.3.5 Result 与布尔值对比

让我们对比一下使用布尔值和 `Result` 处理错误的不同：

```rust
// 示例 1.3.5: Result 与布尔值对比
use std::collections::HashMap;

// 版本 1: 使用布尔值
fn find_user_v1(users: &HashMap<&str, i32>, name: &str) -> Option<i32> {
    users.get(name).copied()
}

// 版本 2: 使用 Result
fn find_user_v2(users: &HashMap<&str, i32>, name: &str) -> Result<i32, String> {
    users.get(name)
        .copied()
        .ok_or_else(|| format!("用户 '{}' 不存在", name))
}

// 使用布尔值的缺点：错误信息丢失
fn process_user_v1(users: &HashMap<&str, i32>, name: &str) {
    if let Some(age) = find_user_v1(users, name) {
        println!("用户 {} 的年龄是 {}", name, age);
    } else {
        // 只知道失败，不知道原因
        println!("找不到用户");
    }
}

// 使用 Result 的优点：保留错误信息
fn process_user_v2(users: &HashMap<&str, i32>, name: &str) {
    match find_user_v2(users, name) {
        Ok(age) => println!("用户 {} 的年龄是 {}", name, age),
        Err(e) => println!("错误: {}", e),  // 详细的错误信息
    }
}

// 使用 Result 的另一个优点：错误传播
fn get_user_age(users: &HashMap<&str, i32>, name: &str) -> Result<i32, String> {
    let age = find_user_v2(users, name)?;  // ? 运算符自动传播错误
    Ok(age + 1)  // 假设我们想要年龄加1
}

fn main() {
    let mut users = HashMap::new();
    users.insert("Alice", 30);
    users.insert("Bob", 25);
    
    println!("=== 使用布尔值 ===");
    process_user_v1(&users, "Alice");  // 输出: 用户 Alice 的年龄是 30
    process_user_v1(&users, "Charlie"); // 输出: 找不到用户
    
    println!("\n=== 使用 Result ===");
    process_user_v2(&users, "Bob");    // 输出: 用户 Bob 的年龄是 25
    process_user_v2(&users, "Charlie"); // 输出: 错误: 用户 'Charlie' 不存在
    
    println!("\n=== 错误传播 ===");
    match get_user_age(&users, "Alice") {
        Ok(age) => println!("明年 Alice 的年龄: {}", age),  // 输出: 明年 Alice 的年龄: 31
        Err(e) => println!("错误: {}", e),
    }
    
    match get_user_age(&users, "Charlie") {
        Ok(age) => println!("明年 Charlie 的年龄: {}", age),
        Err(e) => println!("错误: {}", e),  // 输出: 错误: 用户 'Charlie' 不存在
    }
}
```

对比表格总结：

| 特性         | 使用布尔值/Option  | 使用 Result            |
| ------------ | ------------------ | ---------------------- |
| **表达能力** | 只能表示成功/失败  | 可以携带详细的错误信息 |
| **强制处理** | 否，可以忽略 None  | 是，编译器强制处理 Err |
| **错误传播** | 困难，需要手动检查 | 简单，使用 ? 运算符    |
| **错误信息** | 丢失，只知道失败   | 保留，可以显示具体原因 |
| **类型安全** | 中，可能误用       | 高，错误类型明确       |
| **可组合性** | 低，需要嵌套检查   | 高，可以使用组合器     |

---

## 二、Result 深入应用（掌握错误传播）

> 本章目标：精通 ? 运算符和 Result 的组合器方法，实现优雅的错误传播

### 2.1 ? 运算符 - 错误传播的糖衣

#### 2.1.1 ? 运算符的语法与原理

`?` 运算符是 Rust 中错误处理的语法糖，它极大地简化了错误传播代码。它的工作原理是：

1. 如果值是 `Ok(x)`，则提取 `x` 并继续执行
2. 如果值是 `Err(e)`，则立即从当前函数返回 `Err(e)`

```rust
// 示例 2.1.1: ? 运算符的基本用法
use std::fs::File;
use std::io::{self, Read, Write};

// 传统方式：使用 match
fn read_file_match(path: &str) -> Result<String, io::Error> {
    let mut file = match File::open(path) {
        Ok(f) => f,
        Err(e) => return Err(e),
    };
    
    let mut contents = String::new();
    match file.read_to_string(&mut contents) {
        Ok(_) => Ok(contents),
        Err(e) => Err(e),
    }
}

// 现代方式：使用 ? 运算符
fn read_file_question(path: &str) -> Result<String, io::Error> {
    let mut file = File::open(path)?;  // 如果失败，立即返回错误
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;  // 如果失败，立即返回错误
    Ok(contents)
}

// 更简洁的写法
fn read_file_concise(path: &str) -> Result<String, io::Error> {
    let mut contents = String::new();
    File::open(path)?.read_to_string(&mut contents)?;
    Ok(contents)
}

// 链式调用
fn process_file(path: &str) -> Result<usize, io::Error> {
    // 读取文件
    let contents = read_file_concise(path)?;
    
    // 处理内容
    let processed = contents.to_uppercase();
    
    // 写入新文件
    let output_path = format!("{}.uppercase", path);
    let mut output = File::create(output_path)?;
    let bytes_written = output.write(processed.as_bytes())?;
    
    Ok(bytes_written)
}

fn main() {
    // 创建测试文件
    let test_content = "Hello, Rust!\nThis is a test file.";
    let _ = std::fs::write("test.txt", test_content);
    
    println!("=== 使用 match ===");
    match read_file_match("test.txt") {
        Ok(contents) => println!("内容: {}", contents),
        Err(e) => println!("错误: {}", e),
    }
    
    println!("\n=== 使用 ? 运算符 ===");
    match read_file_question("test.txt") {
        Ok(contents) => println!("内容: {}", contents),
        Err(e) => println!("错误: {}", e),
    }
    
    println!("\n=== 链式处理 ===");
    match process_file("test.txt") {
        Ok(bytes) => println!("成功写入 {} 字节", bytes),
        Err(e) => println!("处理失败: {}", e),
    }
    
    // 清理测试文件
    let _ = std::fs::remove_file("test.txt");
    let _ = std::fs::remove_file("test.txt.uppercase");
}
```

#### 2.1.2 ? 运算符的错误传播机制

`?` 运算符在多层函数调用中自动传播错误：

```rust
// 示例 2.1.2: 错误传播机制
use std::num::ParseIntError;

// 底层函数：可能失败
fn parse_number(s: &str) -> Result<i32, ParseIntError> {
    s.parse::<i32>()
}

// 中层函数：调用底层，使用 ? 传播错误
fn double_number(s: &str) -> Result<i32, ParseIntError> {
    let n = parse_number(s)?;  // 如果失败，错误会从这里返回
    Ok(n * 2)
}

// 高层函数：调用中层，继续传播错误
fn process_input(s: &str) -> Result<String, ParseIntError> {
    let doubled = double_number(s)?;  // 如果失败，错误会从这里返回
    Ok(format!("两倍值是: {}", doubled))
}

// 更复杂的调用链
fn complex_processing(inputs: &[&str]) -> Result<Vec<String>, ParseIntError> {
    let mut results = Vec::new();
    
    for input in inputs {
        // 如果任何一个失败，整个函数立即返回错误
        let result = process_input(input)?;
        results.push(result);
    }
    
    Ok(results)
}

fn main() {
    println!("=== 正常情况 ===");
    match process_input("42") {
        Ok(result) => println!("成功: {}", result),  // 输出: 成功: 两倍值是: 84
        Err(e) => println!("错误: {}", e),
    }
    
    println!("\n=== 错误情况 ===");
    match process_input("abc") {
        Ok(result) => println!("成功: {}", result),
        Err(e) => println!("错误: {}", e),  // 输出: 错误: invalid digit found in string
    }
    
    println!("\n=== 复杂处理 ===");
    let inputs = ["10", "20", "30"];
    match complex_processing(&inputs) {
        Ok(results) => {
            for r in results {
                println!("{}", r);
            }
            // 输出:
            // 两倍值是: 20
            // 两倍值是: 40
            // 两倍值是: 60
        }
        Err(e) => println!("错误: {}", e),
    }
    
    println!("\n=== 错误传播 ===");
    let inputs_with_error = ["10", "abc", "30"];
    match complex_processing(&inputs_with_error) {
        Ok(results) => {
            for r in results {
                println!("{}", r);
            }
        }
        Err(e) => println!("遇到错误: {}", e),  // 输出: 遇到错误: invalid digit found in string
    }
}
```

#### 2.1.3 ? 运算符的类型转换

`?` 运算符可以自动进行错误类型转换，这是通过 `From` trait 实现的：

```rust
// 示例 2.1.3: 错误类型转换
use std::fs::File;
use std::io::{self, Read};
use std::num::ParseIntError;
use std::string::FromUtf8Error;

// 自定义错误类型
#[derive(Debug)]
enum MyError {
    Io(io::Error),
    Parse(ParseIntError),
    Utf8(FromUtf8Error),
    Custom(String),
}

// 实现 From trait 来自动转换
impl From<io::Error> for MyError {
    fn from(error: io::Error) -> Self {
        MyError::Io(error)
    }
}

impl From<ParseIntError> for MyError {
    fn from(error: ParseIntError) -> Self {
        MyError::Parse(error)
    }
}

impl From<FromUtf8Error> for MyError {
    fn from(error: FromUtf8Error) -> Self {
        MyError::Utf8(error)
    }
}

// 使用 ? 运算符自动转换错误类型
fn read_and_parse_file(path: &str) -> Result<i32, MyError> {
    // 这里会发生两次自动转换：
    // 1. File::open 返回 io::Error，? 将其转换为 MyError::Io
    // 2. parse 返回 ParseIntError，? 将其转换为 MyError::Parse
    let content = std::fs::read_to_string(path)?;
    let number: i32 = content.trim().parse()?;
    Ok(number)
}

// 处理多种错误类型
fn process_data(path: &str) -> Result<String, MyError> {
    // 读取二进制文件
    let data = std::fs::read(path)?;
    
    // 转换为字符串（可能失败）
    let string = String::from_utf8(data)?;
    
    // 解析数字（可能失败）
    let _number: i32 = string.trim().parse()?;
    
    Ok(string)
}

// 使用 Box<dyn Error> 处理任意错误
fn process_any_error(path: &str) -> Result<String, Box<dyn std::error::Error>> {
    let content = std::fs::read_to_string(path)?;
    let number: i32 = content.trim().parse()?;
    Ok(number.to_string())
}

fn main() {
    // 创建测试文件
    let _ = std::fs::write("number.txt", "42");
    let _ = std::fs::write("binary.txt", b"Hello\x80World");  // 无效 UTF-8
    
    println!("=== 自动类型转换 ===");
    match read_and_parse_file("number.txt") {
        Ok(n) => println!("解析结果: {}", n),  // 输出: 解析结果: 42
        Err(e) => println!("错误: {:?}", e),
    }
    
    println!("\n=== 多种错误类型 ===");
    match process_data("number.txt") {
        Ok(s) => println!("成功: {}", s),  // 输出: 成功: 42
        Err(e) => println!("错误: {:?}", e),
    }
    
    match process_data("binary.txt") {
        Ok(s) => println!("成功: {}", s),
        Err(e) => println!("错误: {:?}", e),  // 输出: 错误: Utf8( invalid utf-8 sequence of 1 bytes from index 5)
    }
    
    match process_data("missing.txt") {
        Ok(s) => println!("成功: {}", s),
        Err(e) => println!("错误: {:?}", e),  // 输出: 错误: Io( No such file or directory (os error 2))
    }
    
    println!("\n=== 使用 Box<dyn Error> ===");
    match process_any_error("number.txt") {
        Ok(s) => println!("结果: {}", s),  // 输出: 结果: 42
        Err(e) => println!("错误: {}", e),
    }
    
    // 清理
    let _ = std::fs::remove_file("number.txt");
    let _ = std::fs::remove_file("binary.txt");
}
```

#### 2.1.4 在 main 函数中使用 ?

从 Rust 1.26 开始，`main` 函数也可以返回 `Result`：

```rust
// 示例 2.1.4: 在 main 函数中使用 ?
use std::error::Error;
use std::fs::File;
use std::io::{self, Write};

// main 函数返回 Result
fn main() -> Result<(), Box<dyn Error>> {
    println!("程序开始");
    
    // 可以在 main 中直接使用 ?
    let mut file = File::create("output.txt")?;
    file.write_all(b"Hello, Rust!")?;
    
    // 读取并解析
    let content = std::fs::read_to_string("output.txt")?;
    println!("文件内容: {}", content);
    
    // 尝试解析数字
    let number: i32 = "42".parse()?;
    println!("解析的数字: {}", number);
    
    // 如果一切正常，返回 Ok(())
    Ok(())
    
    // 注意：如果返回 Err，程序会以非零退出码退出
    // 并且会打印错误信息
}
```

#### 2.1.5 ? 运算符的限制

`?` 运算符有一些使用限制：

```rust
// 示例 2.1.5: ? 运算符的限制
use std::error::Error;

fn returns_result() -> Result<i32, String> {
    Ok(42)
}

fn returns_option() -> Option<i32> {
    Some(42)
}

fn demonstrate_limitations() -> Result<(), Box<dyn Error>> {
    // 1. ? 只能用在返回 Result 或 Option 的函数中
    let value = returns_result()?;  // 正确
    println!("值: {}", value);
    
    // 2. 在闭包中使用需要明确类型
    let closure = || -> Result<i32, String> {
        let x = returns_result()?;  // 正确：闭包返回 Result
        Ok(x * 2)
    };
    
    // 错误示例：下面的代码无法编译
    /*
    fn cannot_use_here() -> i32 {
        let x = returns_result()?;  // 错误：函数不返回 Result
        42
    }
    
    let bad_closure = || {
        let x = returns_result()?;  // 错误：闭包类型不明确
        x
    };
    */
    
    // 3. ? 也可以用于 Option
    let maybe_value = returns_option();
    if let Some(value) = maybe_value {
        println!("Option 值: {}", value);
    }
    
    // 在返回 Option 的函数中使用 ?
    fn process_option() -> Option<i32> {
        let x = returns_option()?;  // 正确：函数返回 Option
        Some(x * 2)
    }
    
    match process_option() {
        Some(v) => println!("处理结果: {}", v),  // 输出: 处理结果: 84
        None => println!("没有值"),
    }
    
    Ok(())
}

fn main() -> Result<(), Box<dyn Error>> {
    demonstrate_limitations()?;
    Ok(())
}
```

### 2.2 Result 的组合器方法 - 函数式编程风格

Rust 的 `Result` 类型提供了一系列组合器方法，让你可以用函数式编程风格处理错误。

#### 2.2.1 map() 方法 - 转换成功值

`map()` 方法用于转换 `Result` 中的成功值，如果结果是 `Ok`，则应用转换函数；如果是 `Err`，则保持不变。

```rust
// 示例 2.2.1: map() 方法
use std::num::ParseIntError;

fn parse_and_double(s: &str) -> Result<i32, ParseIntError> {
    // 传统方式
    match s.parse::<i32>() {
        Ok(n) => Ok(n * 2),
        Err(e) => Err(e),
    }
}

fn parse_and_double_map(s: &str) -> Result<i32, ParseIntError> {
    // 使用 map
    s.parse::<i32>().map(|n| n * 2)
}

// 链式 map 调用
fn parse_transform_format(s: &str) -> Result<String, ParseIntError> {
    s.parse::<i32>()
        .map(|n| n * 3)          // 转换为 i32 并乘以 3
        .map(|n| n.to_string())  // 转换为字符串
        .map(|s| format!("结果: {}", s))  // 添加前缀
}

fn main() {
    println!("=== 传统方式 vs map ===");
    
    match parse_and_double("10") {
        Ok(n) => println!("传统方式: {}", n),  // 输出: 传统方式: 20
        Err(e) => println!("错误: {}", e),
    }
    
    match parse_and_double_map("10") {
        Ok(n) => println!("map 方式: {}", n),  // 输出: map 方式: 20
        Err(e) => println!("错误: {}", e),
    }
    
    println!("\n=== 链式 map ===");
    match parse_transform_format("10") {
        Ok(s) => println!("{}", s),  // 输出: 结果: 30
        Err(e) => println!("错误: {}", e),
    }
    
    match parse_transform_format("abc") {
        Ok(s) => println!("{}", s),
        Err(e) => println!("错误: {}", e),  // 输出: 错误: invalid digit found in string
    }
    
    println!("\n=== 实际应用 ===");
    let inputs = ["1", "2", "3", "four", "5"];
    
    // 处理一批数据，只保留成功的
    let results: Vec<_> = inputs.iter()
        .filter_map(|s| s.parse::<i32>().ok())  // 过滤掉错误
        .map(|n| n * 10)  // 转换成功的值
        .collect();
    
    println!("成功处理的结果: {:?}", results);  // 输出: 成功处理的结果: [10, 20, 30, 50]
    
    // 使用 map 处理文件操作
    let file_content = std::fs::read_to_string("Cargo.toml")
        .map(|content| content.lines().count())
        .map(|count| format!("文件有 {} 行", count));
    
    match file_content {
        Ok(info) => println!("{}", info),
        Err(_) => println!("无法读取文件"),
    }
}
```

#### 2.2.2 map_err() 方法 - 转换错误值

`map_err()` 方法用于转换 `Result` 中的错误值，如果结果是 `Err`，则应用转换函数；如果是 `Ok`，则保持不变。

```rust
// 示例 2.2.2: map_err() 方法
use std::fs::File;
use std::io::{self, Read};
use std::num::ParseIntError;

// 自定义错误类型
#[derive(Debug)]
enum AppError {
    Io(String),
    Parse(String),
    Validation(String),
}

// 添加错误上下文
fn read_file_with_context(path: &str) -> Result<String, AppError> {
    std::fs::read_to_string(path)
        .map_err(|e| AppError::Io(format!("读取文件 '{}' 失败: {}", path, e)))
}

// 转换错误类型
fn parse_number_with_context(s: &str) -> Result<i32, AppError> {
    s.parse::<i32>()
        .map_err(|e: ParseIntError| AppError::Parse(format!("解析 '{}' 失败: {}", s, e)))
}

// 验证并转换
fn validate_and_process(age_str: &str) -> Result<String, AppError> {
    let age = age_str.parse::<i32>()
        .map_err(|e| AppError::Parse(format!("年龄格式错误: {}", e)))?;
    
    if age < 0 {
        return Err(AppError::Validation("年龄不能为负数".to_string()));
    }
    
    if age > 150 {
        return Err(AppError::Validation("年龄超出合理范围".to_string()));
    }
    
    Ok(format!("年龄 {} 验证通过", age))
}

fn main() {
    // 创建测试文件
    let _ = std::fs::write("test_data.txt", "25");
    
    println!("=== map_err 添加上下文 ===");
    
    match read_file_with_context("test_data.txt") {
        Ok(content) => println!("文件内容: {}", content),  // 输出: 文件内容: 25
        Err(e) => println!("错误: {:?}", e),
    }
    
    match read_file_with_context("missing.txt") {
        Ok(content) => println!("文件内容: {}", content),
        Err(e) => println!("错误: {:?}", e),  // 输出: 错误: Io("读取文件 'missing.txt' 失败: No such file or directory (os error 2)")
    }
    
    println!("\n=== 错误类型转换 ===");
    match parse_number_with_context("42") {
        Ok(n) => println!("解析成功: {}", n),  // 输出: 解析成功: 42
        Err(e) => println!("错误: {:?}", e),
    }
    
    match parse_number_with_context("abc") {
        Ok(n) => println!("解析成功: {}", n),
        Err(e) => println!("错误: {:?}", e),  // 输出: 错误: Parse("解析 'abc' 失败: invalid digit found in string")
    }
    
    println!("\n=== 验证和处理 ===");
    let test_cases = ["25", "-5", "200", "abc"];
    
    for test in test_cases {
        match validate_and_process(test) {
            Ok(result) => println!("✓ {}", result),
            Err(e) => println!("✗ {}: {:?}", test, e),
        }
    }
    // 输出:
    // ✓ 25: 年龄 25 验证通过
    // ✗ -5: Validation("年龄不能为负数")
    // ✗ 200: Validation("年龄超出合理范围")
    // ✗ abc: Parse("年龄格式错误: invalid digit found in string")
    
    // 清理
    let _ = std::fs::remove_file("test_data.txt");
}
```

#### 2.2.3 and_then() 方法 - 链式错误处理

`and_then()` 方法用于链式调用多个可能失败的操作。它与 `map()` 的区别在于：`map()` 接受一个返回普通值的函数，而 `and_then()` 接受一个返回 `Result` 的函数。

```rust
// 示例 2.2.3: and_then() 方法
use std::num::ParseIntError;

// 模拟数据库操作
fn get_user_id(name: &str) -> Result<i32, String> {
    match name {
        "alice" => Ok(1),
        "bob" => Ok(2),
        "charlie" => Ok(3),
        _ => Err(format!("用户 '{}' 不存在", name)),
    }
}

fn get_user_age(id: i32) -> Result<i32, String> {
    match id {
        1 => Ok(30),
        2 => Ok(25),
        3 => Ok(35),
        _ => Err(format!("ID {} 的用户年龄未知", id)),
    }
}

fn get_user_status(age: i32) -> Result<String, String> {
    if age < 0 {
        Err("年龄不能为负数".to_string())
    } else if age < 18 {
        Ok("未成年".to_string())
    } else if age < 65 {
        Ok("成年".to_string())
    } else {
        Ok("老年".to_string())
    }
}

// 传统方式：嵌套 match
fn get_user_info_nested(name: &str) -> Result<String, String> {
    match get_user_id(name) {
        Ok(id) => {
            match get_user_age(id) {
                Ok(age) => {
                    match get_user_status(age) {
                        Ok(status) => Ok(format!("用户 {}: {} 岁, {}", name, age, status)),
                        Err(e) => Err(e),
                    }
                }
                Err(e) => Err(e),
            }
        }
        Err(e) => Err(e),
    }
}

// 使用 and_then：链式调用
fn get_user_info_and_then(name: &str) -> Result<String, String> {
    get_user_id(name)
        .and_then(|id| get_user_age(id))
        .and_then(|age| get_user_status(age))
        .map(|status| {
            // 这里我们需要重新获取数据，这不是最佳方式
            // 实际中可能需要重构函数结构
            format!("用户 {}: {}", name, status)
        })
}

// 更好的方式：保持数据流
fn get_user_info_better(name: &str) -> Result<String, String> {
    get_user_id(name).and_then(|id| {
        get_user_age(id).and_then(|age| {
            get_user_status(age).map(|status| {
                format!("用户 {} (ID:{}): {} 岁, {}", name, id, age, status)
            })
        })
    })
}

// 使用 ? 运算符（最简洁）
fn get_user_info_question(name: &str) -> Result<String, String> {
    let id = get_user_id(name)?;
    let age = get_user_age(id)?;
    let status = get_user_status(age)?;
    Ok(format!("用户 {} (ID:{}): {} 岁, {}", name, id, age, status))
}

fn main() {
    println!("=== 用户信息查询 ===");
    
    let users = ["alice", "bob", "charlie", "david"];
    
    println!("\n1. 嵌套 match 方式:");
    for user in users {
        match get_user_info_nested(user) {
            Ok(info) => println!("  {}", info),
            Err(e) => println!("  {}: {}", user, e),
        }
    }
    
    println!("\n2. and_then 方式:");
    for user in users {
        match get_user_info_and_then(user) {
            Ok(info) => println!("  {}", info),
            Err(e) => println!("  {}: {}", user, e),
        }
    }
    
    println!("\n3. 更好的 and_then 方式:");
    for user in users {
        match get_user_info_better(user) {
            Ok(info) => println!("  {}", info),
            Err(e) => println!("  {}: {}", user, e),
        }
    }
    
    println!("\n4. ? 运算符方式（推荐）:");
    for user in users {
        match get_user_info_question(user) {
            Ok(info) => println!("  {}", info),
            Err(e) => println!("  {}: {}", user, e),
        }
    }
    
    // 输出:
    // === 用户信息查询 ===
    // 
    // 1. 嵌套 match 方式:
    //   用户 alice: 30 岁, 成年
    //   用户 bob: 25 岁, 成年
    //   用户 charlie: 35 岁, 成年
    //   david: 用户 'david' 不存在
    // 
    // 2. and_then 方式:
    //   用户 alice: 成年
    //   用户 bob: 成年
    //   用户 charlie: 成年
    //   david: 用户 'david' 不存在
    // 
    // 3. 更好的 and_then 方式:
    //   用户 alice (ID:1): 30 岁, 成年
    //   用户 bob (ID:2): 25 岁, 成年
    //   用户 charlie (ID:3): 35 岁, 成年
    //   david: 用户 'david' 不存在
    // 
    // 4. ? 运算符方式（推荐）:
    //   用户 alice (ID:1): 30 岁, 成年
    //   用户 bob (ID:2): 25 岁, 成年
    //   用户 charlie (ID:3): 35 岁, 成年
    //   david: 用户 'david' 不存在
}
```

#### 2.2.4 or() 与 or_else() - 提供备用选项

`or()` 和 `or_else()` 方法用于在 `Result` 为 `Err` 时提供备用值或备用计算。

```rust
// 示例 2.2.4: or() 与 or_else()
use std::fs;

// 模拟从多个位置读取配置
fn read_primary_config() -> Result<String, String> {
    // 模拟失败
    Err("主配置文件损坏".to_string())
}

fn read_secondary_config() -> Result<String, String> {
    Ok("备用配置数据".to_string())
}

fn read_fallback_config() -> Result<String, String> {
    Ok("回退配置数据".to_string())
}

// 从环境变量读取配置
fn read_env_config() -> Result<String, String> {
    match std::env::var("APP_CONFIG") {
        Ok(value) => Ok(value),
        Err(_) => Err("环境变量未设置".to_string()),
    }
}

// 使用 or() 提供备用值
fn get_config_or() -> Result<String, String> {
    read_primary_config()
        .or(read_secondary_config())  // 如果主配置失败，尝试备用配置
        .or(read_fallback_config())   // 如果备用也失败，尝试回退配置
}

// 使用 or_else() 进行惰性计算
fn get_config_or_else() -> Result<String, String> {
    read_primary_config().or_else(|primary_err| {
        println!("主配置失败: {}", primary_err);
        
        // 只有需要时才读取备用配置
        read_secondary_config().or_else(|secondary_err| {
            println!("备用配置失败: {}", secondary_err);
            
            // 尝试环境变量
            read_env_config().or_else(|env_err| {
                println!("环境变量失败: {}", env_err);
                
                // 最后使用默认值
                Ok("默认配置".to_string())
            })
        })
    })
}

// 从多个文件读取，直到成功
fn read_any_file(paths: &[&str]) -> Result<String, String> {
    for path in paths {
        match fs::read_to_string(path) {
            Ok(content) => return Ok(content),
            Err(e) => println!("无法读取 {}: {}", path, e),
        }
    }
    Err("所有文件都无法读取".to_string())
}

// 使用 or_else 实现相同功能
fn read_any_file_or_else(paths: &[&str]) -> Result<String, String> {
    if paths.is_empty() {
        return Err("没有提供文件路径".to_string());
    }
    
    let mut result = fs::read_to_string(paths[0])
        .map_err(|e| format!("无法读取 {}: {}", paths[0], e));
    
    for path in &paths[1..] {
        result = result.or_else(|_| {
            fs::read_to_string(path)
                .map_err(|e| format!("无法读取 {}: {}", path, e))
        });
    }
    
    result
}

fn main() {
    // 创建测试文件
    let _ = fs::write("config1.txt", "配置文件1");
    let _ = fs::write("config3.txt", "配置文件3");
    
    println!("=== 使用 or() ===");
    match get_config_or() {
        Ok(config) => println!("配置: {}", config),  // 输出: 配置: 备用配置数据
        Err(e) => println!("错误: {}", e),
    }
    
    println!("\n=== 使用 or_else() ===");
    match get_config_or_else() {
        Ok(config) => println!("最终配置: {}", config),  // 输出: 主配置失败: 主配置文件损坏
                                                        // 最终配置: 默认配置
        Err(e) => println!("错误: {}", e),
    }
    
    println!("\n=== 读取任意文件 ===");
    let paths = ["missing1.txt", "config1.txt", "missing2.txt", "config3.txt"];
    
    match read_any_file(&paths) {
        Ok(content) => println!("读取到内容: {}", content),  // 输出: 无法读取 missing1.txt: No such file or directory (os error 2)
                                                            // 读取到内容: 配置文件1
        Err(e) => println!("错误: {}", e),
    }
    
    println!("\n=== 使用 or_else 读取任意文件 ===");
    match read_any_file_or_else(&paths) {
        Ok(content) => println!("读取到内容: {}", content),  // 输出: 读取到内容: 配置文件1
        Err(e) => println!("错误: {}", e),
    }
    
    // 测试环境变量
    println!("\n=== 测试环境变量回退 ===");
    // 设置环境变量
    std::env::set_var("APP_CONFIG", "环境变量配置");
    
    match get_config_or_else() {
        Ok(config) => println!("最终配置: {}", config),  // 输出: 主配置失败: 主配置文件损坏
                                                        // 最终配置: 环境变量配置
        Err(e) => println!("错误: {}", e),
    }
    
    // 清理
    let _ = fs::remove_file("config1.txt");
    let _ = fs::remove_file("config3.txt");
}
```

#### 2.2.5 其他实用方法

```rust
// 示例 2.2.5: 其他实用方法
fn demonstrate_other_methods() {
    println!("=== map_or ===");
    
    // map_or: 提供默认值
    let success: Result<i32, &str> = Ok(10);
    let failure: Result<i32, &str> = Err("错误");
    
    let success_value = success.map_or(0, |x| x * 2);
    let failure_value = failure.map_or(0, |x| x * 2);
    
    println!("success.map_or: {}", success_value);  // 输出: 20
    println!("failure.map_or: {}", failure_value);  // 输出: 0
    
    println!("\n=== map_or_else ===");
    
    // map_or_else: 分别处理成功和失败
    let success_value2 = success.map_or_else(
        |e| {
            println!("错误处理: {}", e);
            -1
        },
        |x| x * 3,
    );
    
    let failure_value2 = failure.map_or_else(
        |e| {
            println!("错误处理: {}", e);  // 输出: 错误处理: 错误
            -1
        },
        |x| x * 3,
    );
    
    println!("success.map_or_else: {}", success_value2);  // 输出: 30
    println!("failure.map_or_else: {}", failure_value2);  // 输出: -1
    
    println!("\n=== flatten ===");
    
    // flatten: 展平嵌套的 Result
    let nested_ok: Result<Result<i32, &str>, &str> = Ok(Ok(42));
    let flattened_ok = nested_ok.flatten();
    println!("flattened_ok: {:?}", flattened_ok);  // 输出: Ok(42)
    
    let nested_err_inner: Result<Result<i32, &str>, &str> = Ok(Err("内部错误"));
    let flattened_err_inner = nested_err_inner.flatten();
    println!("flattened_err_inner: {:?}", flattened_err_inner);  // 输出: Err("内部错误")
    
    let nested_err_outer: Result<Result<i32, &str>, &str> = Err("外部错误");
    let flattened_err_outer = nested_err_outer.flatten();
    println!("flattened_err_outer: {:?}", flattened_err_outer);  // 输出: Err("外部错误")
    
    println!("\n=== 实际应用示例 ===");
    
    // 从多个来源获取配置值
    fn get_config_value(key: &str) -> Result<String, String> {
        // 模拟从不同来源读取
        let sources = [
            || std::env::var(key).map_err(|_| format!("环境变量 {} 未设置", key)),
            || Ok(format!("hardcoded_{}", key)),  // 硬编码值
            || Ok("default_value".to_string()),   // 默认值
        ];
        
        // 尝试每个来源，直到成功
        let mut last_error = None;
        
        for source in sources {
            match source() {
                Ok(value) => return Ok(value),
                Err(e) => {
                    println!("来源失败: {}", e);
                    last_error = Some(e);
                }
            }
        }
        
        Err(last_error.unwrap_or("所有来源都失败".to_string()))
    }
    
    match get_config_value("DATABASE_URL") {
        Ok(value) => println!("数据库URL: {}", value),  // 输出: 来源失败: 环境变量 DATABASE_URL 未设置
                                                       // 数据库URL: hardcoded_DATABASE_URL
        Err(e) => println!("错误: {}", e),
    }
}

fn main() {
    demonstrate_other_methods();
}
```

### 2.3 Result 的高级模式

#### 2.3.1 Result 与迭代器的结合

迭代器与 `Result` 的组合可以优雅地处理批量操作中的错误。

```rust
// 示例 2.3.1: Result 与迭代器
use std::num::ParseIntError;

// 解析字符串数组为整数数组
fn parse_numbers_strings(strings: &[&str]) -> Vec<Result<i32, ParseIntError>> {
    strings.iter()
        .map(|s| s.parse::<i32>())
        .collect()
}

// 使用 filter_map 过滤掉错误
fn parse_numbers_success_only(strings: &[&str]) -> Vec<i32> {
    strings.iter()
        .filter_map(|s| s.parse::<i32>().ok())
        .collect()
}

// 分离成功和失败
fn parse_numbers_partition(strings: &[&str]) -> (Vec<i32>, Vec<(&str, ParseIntError)>) {
    let mut successes = Vec::new();
    let mut failures = Vec::new();
    
    for s in strings {
        match s.parse::<i32>() {
            Ok(n) => successes.push(n),
            Err(e) => failures.push((*s, e)),
        }
    }
    
    (successes, failures)
}

// 使用迭代器适配器
fn process_numbers(strings: &[&str]) -> Result<Vec<i32>, ParseIntError> {
    strings.iter()
        .map(|s| s.parse::<i32>())
        .collect()  // Result<Vec<i32>, ParseIntError>
}

// 使用 try_fold 手动控制
fn sum_numbers(strings: &[&str]) -> Result<i32, ParseIntError> {
    strings.iter()
        .try_fold(0, |acc, s| {
            s.parse::<i32>().map(|n| acc + n)
        })
}

fn main() {
    let test_data = ["1", "2", "three", "4", "five", "6"];
    
    println!("=== 基本解析 ===");
    let results = parse_numbers_strings(&test_data);
    for (i, result) in results.iter().enumerate() {
        match result {
            Ok(n) => println!("  {} -> {}", test_data[i], n),
            Err(e) => println!("  {} -> 错误: {}", test_data[i], e),
        }
    }
    // 输出:
    // 1 -> 1
    // 2 -> 2
    // three -> 错误: invalid digit found in string
    // 4 -> 4
    // five -> 错误: invalid digit found in string
    // 6 -> 6
    
    println!("\n=== 只保留成功的 ===");
    let successes = parse_numbers_success_only(&test_data);
    println!("成功解析: {:?}", successes);  // 输出: 成功解析: [1, 2, 4, 6]
    
    println!("\n=== 分离成功和失败 ===");
    let (successes2, failures) = parse_numbers_partition(&test_data);
    println!("成功: {:?}", successes2);  // 输出: 成功: [1, 2, 4, 6]
    println!("失败:");
    for (s, e) in failures {
        println!("  {}: {}", s, e);
    }
    // 输出:
    // three: invalid digit found in string
    // five: invalid digit found in string
    
    println!("\n=== 使用 collect() 收集 Result ===");
    match process_numbers(&["1", "2", "3"]) {
        Ok(numbers) => println!("全部成功: {:?}", numbers),  // 输出: 全部成功: [1, 2, 3]
        Err(e) => println!("错误: {}", e),
    }
    
    match process_numbers(&test_data) {
        Ok(numbers) => println!("全部成功: {:?}", numbers),
        Err(e) => println!("遇到错误: {}", e),  // 输出: 遇到错误: invalid digit found in string
    }
    
    println!("\n=== 使用 try_fold 求和 ===");
    match sum_numbers(&["1", "2", "3"]) {
        Ok(sum) => println!("和: {}", sum),  // 输出: 和: 6
        Err(e) => println!("错误: {}", e),
    }
    
    match sum_numbers(&test_data) {
        Ok(sum) => println!("和: {}", sum),
        Err(e) => println!("遇到错误: {}", e),  // 输出: 遇到错误: invalid digit found in string
    }
    
    println!("\n=== 复杂迭代器操作 ===");
    
    // 处理文件中的数字
    let file_content = "10\n20\n30\nforty\n50\nsixty\n70";
    let lines = file_content.lines();
    
    // 方法1: 收集所有结果，然后处理
    let all_results: Vec<Result<i32, _>> = lines
        .map(|line| line.parse::<i32>())
        .collect();
    
    let (successes3, errors3): (Vec<_>, Vec<_>) = all_results
        .into_iter()
        .partition(Result::is_ok);
    
    let numbers: Vec<i32> = successes3.into_iter()
        .map(Result::unwrap)
        .collect();
    
    let errors: Vec<ParseIntError> = errors3.into_iter()
        .map(Result::unwrap_err)
        .collect();
    
    println!("成功解析的数字: {:?}", numbers);  // 输出: 成功解析的数字: [10, 20, 30, 50, 70]
    println!("错误数量: {}", errors.len());    // 输出: 错误数量: 2
    
    // 方法2: 使用 scan 跟踪状态
    let lines2 = file_content.lines();
    let processed: Vec<_> = lines2
        .enumerate()
        .map(|(i, line)| {
            line.parse::<i32>()
                .map(|n| (i, n, "成功"))
                .map_err(|e| (i, line, e.to_string()))
        })
        .collect();
    
    println!("\n处理结果:");
    for result in processed {
        match result {
            Ok((i, n, status)) => println!("  行 {}: {} -> {} ({})", i + 1, n, n * 2, status),
            Err((i, line, error)) => println!("  行 {}: '{}' -> 错误: {}", i + 1, line, error),
        }
    }
}
```

#### 2.3.2 collect() 收集 Result

`collect()` 方法可以将 `Iterator<Item = Result<T, E>>` 转换为 `Result<Vec<T>, E>`，这在批量操作中非常有用。

```rust
// 示例 2.3.2: collect() 收集 Result
use std::num::ParseIntError;

// 批量解析数字，全部成功或失败
fn parse_all_or_none(strings: &[&str]) -> Result<Vec<i32>, ParseIntError> {
    strings.iter()
        .map(|s| s.parse::<i32>())
        .collect()
}

// 批量处理文件
fn read_multiple_files(paths: &[&str]) -> Result<Vec<String>, std::io::Error> {
    paths.iter()
        .map(|path| std::fs::read_to_string(path))
        .collect()
}

// 处理部分成功的情况
fn process_with_tolerance(strings: &[&str]) -> (Vec<i32>, Vec<String>) {
    let mut numbers = Vec::new();
    let mut errors = Vec::new();
    
    for (i, s) in strings.iter().enumerate() {
        match s.parse::<i32>() {
            Ok(n) => numbers.push(n),
            Err(e) => errors.push(format!("索引 {}: '{}' -> {}", i, s, e)),
        }
    }
    
    (numbers, errors)
}

// 使用 partition_map (来自 itertools crate，这里手动实现)
fn partition_results<T, E>(results: Vec<Result<T, E>>) -> (Vec<T>, Vec<E>) {
    let mut ok_values = Vec::new();
    let mut err_values = Vec::new();
    
    for result in results {
        match result {
            Ok(value) => ok_values.push(value),
            Err(error) => err_values.push(error),
        }
    }
    
    (ok_values, err_values)
}

fn main() {
    println!("=== collect() 全部成功 ===");
    let good_data = ["1", "2", "3", "4", "5"];
    match parse_all_or_none(&good_data) {
        Ok(numbers) => {
            println!("全部成功: {:?}", numbers);  // 输出: 全部成功: [1, 2, 3, 4, 5]
            let sum: i32 = numbers.iter().sum();
            println!("总和: {}", sum);  // 输出: 总和: 15
        }
        Err(e) => println!("错误: {}", e),
    }
    
    println!("\n=== collect() 遇到错误 ===");
    let mixed_data = ["1", "2", "three", "4", "5"];
    match parse_all_or_none(&mixed_data) {
        Ok(numbers) => println!("全部成功: {:?}", numbers),
        Err(e) => println!("遇到错误: {}", e),  // 输出: 遇到错误: invalid digit found in string
    }
    
    println!("\n=== 读取多个文件 ===");
    
    // 创建测试文件
    let _ = std::fs::write("file1.txt", "文件1内容");
    let _ = std::fs::write("file2.txt", "文件2内容");
    
    let paths = ["file1.txt", "file2.txt", "missing.txt"];
    match read_multiple_files(&paths) {
        Ok(contents) => {
            for (i, content) in contents.iter().enumerate() {
                println!("  文件{}: {} 字符", i + 1, content.len());
            }
        }
        Err(e) => println!("读取文件失败: {}", e),  // 输出: 读取文件失败: No such file or directory (os error 2)
    }
    
    println!("\n=== 容错处理 ===");
    let (numbers, errors) = process_with_tolerance(&mixed_data);
    println!("成功解析: {:?}", numbers);  // 输出: 成功解析: [1, 2, 4, 5]
    println!("错误:");
    for error in errors {
        println!("  {}", error);  // 输出: 索引 2: 'three' -> invalid digit found in string
    }
    
    println!("\n=== 分离成功和失败结果 ===");
    let results: Vec<Result<i32, String>> = vec![
        Ok(1),
        Err("错误1".to_string()),
        Ok(2),
        Err("错误2".to_string()),
        Ok(3),
    ];
    
    let (ok_values, err_values) = partition_results(results);
    println!("成功值: {:?}", ok_values);  // 输出: 成功值: [1, 2, 3]
    println!("错误值: {:?}", err_values); // 输出: 错误值: ["错误1", "错误2"]
    
    // 清理
    let _ = std::fs::remove_file("file1.txt");
    let _ = std::fs::remove_file("file2.txt");
    
    println!("\n=== 实际应用：配置文件解析 ===");
    
    let config_lines = [
        "timeout=30",
        "retries=3",
        "debug=true",
        "port=8080",
        "invalid_line",
        "max_connections=100",
    ];
    
    struct Config {
        timeout: i32,
        retries: i32,
        port: i32,
        max_connections: i32,
    }
    
    fn parse_config_line(line: &str) -> Result<(&str, i32), String> {
        let parts: Vec<&str> = line.split('=').collect();
        if parts.len() != 2 {
            return Err(format!("无效格式: {}", line));
        }
        
        let key = parts[0];
        let value = parts[1].parse::<i32>()
            .map_err(|e| format!("{}: 无法解析 '{}': {}", key, parts[1], e))?;
        
        Ok((key, value))
    }
    
    let mut timeout = None;
    let mut retries = None;
    let mut port = None;
    let mut max_connections = None;
    let mut errors = Vec::new();
    
    for line in config_lines {
        match parse_config_line(line) {
            Ok((key, value)) => {
                match key {
                    "timeout" => timeout = Some(value),
                    "retries" => retries = Some(value),
                    "port" => port = Some(value),
                    "max_connections" => max_connections = Some(value),
                    _ => errors.push(format!("未知配置项: {}", key)),
                }
            }
            Err(e) => errors.push(e),
        }
    }
    
    // 检查必需配置
    let config = if let (Some(timeout), Some(retries), Some(port), Some(max_connections)) = 
        (timeout, retries, port, max_connections) 
    {
        Ok(Config {
            timeout,
            retries,
            port,
            max_connections,
        })
    } else {
        Err("缺少必需配置项".to_string())
    };
    
    match config {
        Ok(cfg) => {
            println!("配置加载成功:");
            println!("  timeout: {}", cfg.timeout);
            println!("  retries: {}", cfg.retries);
            println!("  port: {}", cfg.port);
            println!("  max_connections: {}", cfg.max_connections);
        }
        Err(e) => {
            println!("配置错误: {}", e);
        }
    }
    
    if !errors.is_empty() {
        println!("警告: 解析过程中遇到错误:");
        for error in errors {
            println!("  {}", error);
        }
    }
}
```

#### 2.3.3 partition() 分离成功与失败

虽然标准库没有直接提供 `partition()` 方法，但我们可以很容易地实现类似功能：

```rust
// 示例 2.3.3: 分离成功与失败
fn demonstrate_partition() {
    println!("=== 分离 Result ===");
    
    let results: Vec<Result<i32, &str>> = vec![
        Ok(1),
        Err("错误1"),
        Ok(2),
        Err("错误2"),
        Ok(3),
        Ok(4),
        Err("错误3"),
    ];
    
    // 方法1: 使用 for 循环
    let mut successes = Vec::new();
    let mut failures = Vec::new();
    
    for result in &results {
        match result {
            Ok(value) => successes.push(*value),
            Err(error) => failures.push(*error),
        }
    }
    
    println!("方法1 - 成功: {:?}", successes);  // 输出: 成功: [1, 2, 3, 4]
    println!("方法1 - 失败: {:?}", failures);   // 输出: 失败: ["错误1", "错误2", "错误3"]
    
    // 方法2: 使用迭代器
    let (successes2, failures2): (Vec<i32>, Vec<&str>) = results
        .iter()
        .fold((Vec::new(), Vec::new()), |(mut succ, mut fail), item| {
            match item {
                Ok(v) => succ.push(*v),
                Err(e) => fail.push(*e),
            }
            (succ, fail)
        });
    
    println!("方法2 - 成功: {:?}", successes2);  // 输出: 成功: [1, 2, 3, 4]
    println!("方法2 - 失败: {:?}", failures2);   // 输出: 失败: ["错误1", "错误2", "错误3"]
    
    // 方法3: 使用 partition 和 map
    let (ok_results, err_results): (Vec<_>, Vec<_>) = results
        .into_iter()
        .partition(Result::is_ok);
    
    let successes3: Vec<i32> = ok_results
        .into_iter()
        .map(Result::unwrap)
        .collect();
    
    let failures3: Vec<&str> = err_results
        .into_iter()
        .map(Result::unwrap_err)
        .collect();
    
    println!("方法3 - 成功: {:?}", successes3);  // 输出: 成功: [1, 2, 3, 4]
    println!("方法3 - 失败: {:?}", failures3);   // 输出: 失败: ["错误1", "错误2", "错误3"]
    
    println!("\n=== 实际应用：批量文件操作 ===");
    
    // 创建测试文件
    let files_to_create = ["file_a.txt", "file_b.txt", "file_c.txt"];
    for file in &files_to_create {
        let _ = std::fs::write(file, format!("{}的内容", file));
    }
    
    // 尝试删除多个文件
    let files_to_delete = ["file_a.txt", "missing.txt", "file_b.txt", "file_c.txt"];
    
    let delete_results: Vec<Result<(), std::io::Error>> = files_to_delete
        .iter()
        .map(|file| std::fs::remove_file(file))
        .collect();
    
    let (successful_deletes, failed_deletes): (Vec<_>, Vec<_>) = delete_results
        .into_iter()
        .enumerate()
        .fold((Vec::new(), Vec::new()), |(mut succ, mut fail), (i, result)| {
            match result {
                Ok(_) => succ.push(files_to_delete[i]),
                Err(e) => fail.push((files_to_delete[i], e)),
            }
            (succ, fail)
        });
    
    println!("成功删除的文件:");
    for file in successful_deletes {
        println!("  ✓ {}", file);
    }
    
    println!("删除失败的文件:");
    for (file, error) in failed_deletes {
        println!("  ✗ {}: {}", file, error);
    }
    
    // 清理剩余文件
    let _ = std::fs::remove_file("file_a.txt");
    let _ = std::fs::remove_file("file_b.txt");
    let _ = std::fs::remove_file("file_c.txt");
}

fn main() {
    demonstrate_partition();
}
```

#### 2.3.4 提前返回模式（Early Return）

提前返回模式通过尽早返回错误来减少代码嵌套，提高可读性。

```rust
// 示例 2.3.4: 提前返回模式
use std::fs::File;
use std::io::{self, Read, Write};

// 传统方式：深度嵌套
fn process_file_nested(path: &str) -> Result<String, io::Error> {
    let mut file = match File::open(path) {
        Ok(f) => f,
        Err(e) => return Err(e),
    };
    
    let mut contents = String::new();
    match file.read_to_string(&mut contents) {
        Ok(_) => {
            // 处理内容
            if contents.is_empty() {
                return Err(io::Error::new(
                    io::ErrorKind::InvalidData,
                    "文件为空"
                ));
            }
            
            // 更多处理...
            Ok(contents.to_uppercase())
        }
        Err(e) => Err(e),
    }
}

// 使用 ? 运算符：扁平结构
fn process_file_flat(path: &str) -> Result<String, io::Error> {
    // 尽早返回错误
    let mut file = File::open(path)?;
    
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    
    // 验证条件
    if contents.is_empty() {
        return Err(io::Error::new(
            io::ErrorKind::InvalidData,
            "文件为空"
        ));
    }
    
    // 更多验证
    if contents.len() > 1024 * 1024 {
        return Err(io::Error::new(
            io::ErrorKind::InvalidData,
            "文件太大"
        ));
    }
    
    // 正常处理
    Ok(contents.to_uppercase())
}

// 复杂示例：用户注册验证
#[derive(Debug)]
enum ValidationError {
    UsernameTooShort,
    UsernameTooLong,
    UsernameInvalidChars,
    PasswordTooWeak,
    EmailInvalid,
    AgeInvalid,
}

struct User {
    username: String,
    password: String,
    email: String,
    age: u8,
}

// 嵌套验证（难以阅读）
fn validate_user_nested(user: &User) -> Result<(), ValidationError> {
    // 验证用户名
    if user.username.len() < 3 {
        return Err(ValidationError::UsernameTooShort);
    } else if user.username.len() > 20 {
        return Err(ValidationError::UsernameTooLong);
    } else if !user.username.chars().all(|c| c.is_alphanumeric()) {
        return Err(ValidationError::UsernameInvalidChars);
    }
    
    // 验证密码
    if user.password.len() < 8 {
        return Err(ValidationError::PasswordTooWeak);
    }
    
    // 验证邮箱
    if !user.email.contains('@') {
        return Err(ValidationError::EmailInvalid);
    }
    
    // 验证年龄
    if user.age < 13 || user.age > 120 {
        return Err(ValidationError::AgeInvalid);
    }
    
    Ok(())
}

// 使用提前返回和辅助函数（更清晰）
fn validate_username(username: &str) -> Result<(), ValidationError> {
    if username.len() < 3 {
        return Err(ValidationError::UsernameTooShort);
    }
    
    if username.len() > 20 {
        return Err(ValidationError::UsernameTooLong);
    }
    
    if !username.chars().all(|c| c.is_alphanumeric()) {
        return Err(ValidationError::UsernameInvalidChars);
    }
    
    Ok(())
}

fn validate_password(password: &str) -> Result<(), ValidationError> {
    if password.len() < 8 {
        return Err(ValidationError::PasswordTooWeak);
    }
    
    // 更多密码规则...
    Ok(())
}

fn validate_email(email: &str) -> Result<(), ValidationError> {
    if !email.contains('@') {
        return Err(ValidationError::EmailInvalid);
    }
    
    Ok(())
}

fn validate_age(age: u8) -> Result<(), ValidationError> {
    if age < 13 || age > 120 {
        return Err(ValidationError::AgeInvalid);
    }
    
    Ok(())
}

fn validate_user_structured(user: &User) -> Result<(), ValidationError> {
    // 每个验证失败都立即返回
    validate_username(&user.username)?;
    validate_password(&user.password)?;
    validate_email(&user.email)?;
    validate_age(user.age)?;
    
    Ok(())
}

// 使用守卫条件（Guard Clauses）
fn process_data(data: &str) -> Result<String, &'static str> {
    // 守卫条件：尽早返回错误情况
    if data.is_empty() {
        return Err("数据不能为空");
    }
    
    if data.len() > 1000 {
        return Err("数据太长");
    }
    
    if !data.starts_with("data:") {
        return Err("数据格式错误");
    }
    
    // 正常处理
    let content = &data[5..]; // 跳过 "data:"
    Ok(content.to_uppercase())
}

fn main() {
    // 创建测试文件
    let _ = std::fs::write("test.txt", "Hello, World!");
    let _ = std::fs::write("empty.txt", "");
    
    println!("=== 文件处理对比 ===");
    
    match process_file_nested("test.txt") {
        Ok(result) => println!("嵌套方式: {}", result),  // 输出: 嵌套方式: HELLO, WORLD!
        Err(e) => println!("错误: {}", e),
    }
    
    match process_file_flat("test.txt") {
        Ok(result) => println!("扁平方式: {}", result),  // 输出: 扁平方式: HELLO, WORLD!
        Err(e) => println!("错误: {}", e),
    }
    
    println!("\n=== 用户验证 ===");
    
    let test_users = [
        User {
            username: "al".to_string(),  // 太短
            password: "1234567".to_string(),  // 太弱
            email: "invalid-email".to_string(),
            age: 10,  // 太小
        },
        User {
            username: "valid_user".to_string(),
            password: "strong_password123".to_string(),
            email: "test@example.com".to_string(),
            age: 25,
        },
        User {
            username: "user with spaces".to_string(),  // 无效字符
            password: "password".to_string(),
            email: "test@example.com".to_string(),
            age: 30,
        },
    ];
    
    for (i, user) in test_users.iter().enumerate() {
        println!("用户 {}:", i + 1);
        
        match validate_user_nested(user) {
            Ok(_) => println!("  嵌套验证: 通过"),
            Err(e) => println!("  嵌套验证: 失败 - {:?}", e),
        }
        
        match validate_user_structured(user) {
            Ok(_) => println!("  结构验证: 通过"),
            Err(e) => println!("  结构验证: 失败 - {:?}", e),
        }
        println!();
    }
    
    println!("=== 守卫条件 ===");
    
    let test_data = [
        "",
        "data:hello",
        "invalid",
        &"x".repeat(2000),
    ];
    
    for data in test_data {
        match process_data(data) {
            Ok(result) => println!("'{}' -> {}", data, result),
            Err(e) => println!("'{}' -> 错误: {}", data, e),
        }
    }
    
    // 清理
    let _ = std::fs::remove_file("test.txt");
    let _ = std::fs::remove_file("empty.txt");
}
```

#### 2.3.5 Result 组合器对比表

让我们通过一个综合示例展示各种组合器的使用场景：

```rust
// 示例 2.3.5: Result 组合器综合对比
use std::num::ParseIntError;

fn demonstrate_combinators() {
    println!("=== Result 组合器对比表 ===\n");
    
    // 测试数据
    let test_cases = ["42", "100", "abc", "-5", "999"];
    
    println!("原始数据: {:?}", test_cases);
    println!();
    
    // 1. map - 转换成功值
    println!("1. map() - 转换成功值:");
    for s in test_cases {
        let result = s.parse::<i32>().map(|n| n * 2);
        print_result(s, result);
    }
    
    // 2. map_err - 转换错误值
    println!("\n2. map_err() - 转换错误值:");
    for s in test_cases {
        let result = s.parse::<i32>()
            .map_err(|e: ParseIntError| format!("解析错误: {}", e));
        print_result(s, result);
    }
    
    // 3. and_then - 链式操作
    println!("\n3. and_then() - 链式操作:");
    for s in test_cases {
        let result = s.parse::<i32>()
            .and_then(|n| {
                if n > 0 {
                    Ok(n * 10)
                } else {
                    Err(ParseIntError::__dtvt())  // 创建错误的简化方式
                }
            });
        print_result(s, result);
    }
    
    // 4. or_else - 错误恢复
    println!("\n4. or_else() - 错误恢复:");
    for s in test_cases {
        let result = s.parse::<i32>()
            .or_else(|_| {
                println!("   尝试恢复 '{}'...", s);
                Ok(-1)  // 恢复为默认值
            });
        print_result(s, result);
    }
    
    // 5. map_or - 提供默认值
    println!("\n5. map_or() - 提供默认值:");
    for s in test_cases {
        let result = s.parse::<i32>().map_or(0, |n| n * 3);
        println!("  '{}' -> {}", s, result);
    }
    
    // 6. map_or_else - 分别处理
    println!("\n6. map_or_else() - 分别处理:");
    for s in test_cases {
        let result = s.parse::<i32>().map_or_else(
            |e| {
                format!("错误: {}", e)
            },
            |n| {
                format!("成功: {}", n * 4)
            },
        );
        println!("  '{}' -> {}", s, result);
    }
    
    // 7. 组合使用
    println!("\n7. 组合使用示例:");
    for s in test_cases {
        let result = s.parse::<i32>()
            .map(|n| n * 5)           // 转换值
            .map_err(|e| format!("失败: {}", e))  // 转换错误
            .or(Ok(-999));            // 失败时使用默认值
        
        print_result(s, result);
    }
}

fn print_result<T, E>(input: &str, result: Result<T, E>)
where
    T: std::fmt::Display,
    E: std::fmt::Display,
{
    match result {
        Ok(value) => println!("  '{}' -> Ok({})", input, value),
        Err(error) => println!("  '{}' -> Err({})", input, error),
    }
}

// 模拟 ParseIntError
impl ParseIntError {
    fn __dtvt() -> Self {
        "模拟错误".parse::<i32>().unwrap_err()
    }
}

// 实际应用示例：配置处理管道
fn process_config_value(key: &str, value: &str) -> Result<i32, String> {
    value.parse::<i32>()
        .map_err(|e| format!("配置项 '{}': 解析错误 - {}", key, e))
        .and_then(|n| {
            if n >= 0 {
                Ok(n)
            } else {
                Err(format!("配置项 '{}': 值不能为负数", key))
            }
        })
        .map(|n| n * 1000)  // 单位转换
}

fn main() {
    demonstrate_combinators();
    
    println!("\n=== 实际应用：配置处理 ===");
    
    let config = [
        ("timeout", "30"),
        ("retries", "3"),
        ("delay", "-5"),
        ("max_size", "invalid"),
        ("port", "8080"),
    ];
    
    for (key, value) in config {
        match process_config_value(key, value) {
            Ok(processed) => println!("  {} = {} -> {}", key, value, processed),
            Err(e) => println!("  {} = {} -> 错误: {}", key, value, e),
        }
    }
}
```

组合器对比表总结：

| 方法          | Ok 时行为       | Err 时行为          | 返回类型       | 常用场景                 | 示例                                              |
| ------------- | --------------- | ------------------- | -------------- | ------------------------ | ------------------------------------------------- |
| `map`         | 转换值          | 保持不变            | `Result<U, E>` | 类型转换、数据处理       | `.map(\|n\| n * 2)`                               |
| `map_err`     | 保持不变        | 转换错误            | `Result<T, F>` | 错误类型转换、添加上下文 | `.map_err(\|e\| format!("错误: {}", e))`          |
| `and_then`    | 继续返回 Result | 保持不变            | `Result<U, E>` | 链式操作、条件处理       | `.and_then(\|n\| if n>0 {Ok(n)} else {Err(...)})` |
| `or`          | 保持不变        | 返回另一个 Result   | `Result<T, F>` | 提供备用值               | `.or(Ok(default))`                                |
| `or_else`     | 保持不变        | 执行闭包返回 Result | `Result<T, F>` | 错误恢复、降级处理       | `.or_else(\|_\| calculate_fallback())`            |
| `map_or`      | 转换值          | 返回默认值          | `U`            | 总是需要返回值           | `.map_or(0, \|n\| n * 2)`                         |
| `map_or_else` | 转换值          | 执行错误处理闭包    | `U`            | 需要分别处理成功和失败   | `.map_or_else(\|e\| e.len(), \|n\| n)`            |



## 三、自定义错误类型（设计健壮的 API）

> 本章目标：学会设计符合 Rust 惯例的错误类型，掌握 Error trait 的实现

### 3.1 为什么需要自定义错误类型

#### 3.1.1 字符串错误的局限

使用 `String` 作为错误类型看起来简单，但在实际项目中存在严重问题：

```rust
// 示例 3.1.1: 字符串错误的局限性
use std::fs;
use std::io;

// 使用 String 作为错误类型
fn read_config_string(path: &str) -> Result<String, String> {
    fs::read_to_string(path)
        .map_err(|e| format!("IO错误: {}", e))
}

fn parse_config_string(content: &str) -> Result<Config, String> {
    // 模拟解析
    if content.contains("timeout=") {
        Ok(Config { timeout: 30 })
    } else {
        Err("配置格式错误".to_string())
    }
}

struct Config {
    timeout: u32,
}

fn main() {
    // 问题1: 无法程序化处理错误
    match read_config_string("missing.txt") {
        Ok(_) => println!("成功"),
        Err(e) => {
            // 我们只能显示错误，无法根据错误类型采取不同行动
            if e.contains("IO错误") {
                println!("这是IO错误，尝试使用默认配置");
            } else if e.contains("配置格式错误") {
                println!("这是解析错误，需要用户修复");
            } else {
                println!("未知错误: {}", e);
            }
        }
    }
    
    // 问题2: 错误信息可能不一致
    let error1 = "IO错误: No such file or directory".to_string();
    let error2 = "IO错误: File not found".to_string();
    // error1 和 error2 实际上是相同的错误，但字符串不同
    
    // 问题3: 难以构建错误链
    fn process_file_string(path: &str) -> Result<Config, String> {
        let content = read_config_string(path)?;
        let config = parse_config_string(&content)?;
        Ok(config)
    }
    
    // 当发生错误时，我们丢失了底层错误的细节
    match process_file_string("missing.txt") {
        Ok(config) => println!("配置: {:?}", config),
        Err(e) => println!("错误: {}", e),  // 只知道最外层的错误
    }
}

// 问题4: 缺少类型安全
fn handle_string_error(error: String) {
    // 任何字符串都可以传进来，可能是错误消息，也可能不是
    println!("处理错误: {}", error);
}
```

#### 3.1.2 自定义错误的优势

让我们通过对比来看自定义错误的优势：

```rust
// 示例 3.1.2: 自定义错误的优势
use std::fmt;
use std::io;

// 自定义错误类型
#[derive(Debug)]
enum ConfigError {
    Io(io::Error),           // 携带底层错误
    Parse(String),           // 携带详细描述
    Validation {             // 携带结构化数据
        field: String,
        reason: String,
    },
    NotFound,                // 简单变体
}

// 实现 Display 以便友好显示
impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            ConfigError::Io(e) => write!(f, "IO错误: {}", e),
            ConfigError::Parse(msg) => write!(f, "解析错误: {}", msg),
            ConfigError::Validation { field, reason } => 
                write!(f, "字段 '{}' 验证失败: {}", field, reason),
            ConfigError::NotFound => write!(f, "配置未找到"),
        }
    }
}

// 实现 Error trait
impl std::error::Error for ConfigError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            ConfigError::Io(e) => Some(e),  // 提供错误链
            _ => None,
        }
    }
}

// 使用自定义错误
fn read_config(path: &str) -> Result<String, ConfigError> {
    std::fs::read_to_string(path)
        .map_err(ConfigError::Io)  // 自动包装
}

fn parse_config(content: &str) -> Result<Config, ConfigError> {
    if content.is_empty() {
        return Err(ConfigError::Parse("内容为空".to_string()));
    }
    
    // 模拟解析逻辑
    let timeout = content
        .lines()
        .find(|line| line.starts_with("timeout="))
        .and_then(|line| line.split('=').nth(1))
        .ok_or_else(|| ConfigError::Parse("找不到timeout配置".to_string()))?
        .parse::<u32>()
        .map_err(|_| ConfigError::Parse("timeout格式错误".to_string()))?;
    
    if timeout > 1000 {
        return Err(ConfigError::Validation {
            field: "timeout".to_string(),
            reason: "值不能超过1000".to_string(),
        });
    }
    
    Ok(Config { timeout })
}

struct Config {
    timeout: u32,
}

fn process_file(path: &str) -> Result<Config, ConfigError> {
    let content = read_config(path)?;
    let config = parse_config(&content)?;
    Ok(config)
}

fn main() {
    println!("=== 自定义错误优势演示 ===\n");
    
    // 创建测试文件
    let _ = std::fs::write("config.txt", "timeout=1500");  // 超时值太大
    let _ = std::fs::write("empty.txt", "");
    
    // 优势1: 类型安全，可程序化处理
    let test_cases = [
        ("config.txt", "正常配置"),
        ("missing.txt", "文件不存在"),
        ("empty.txt", "空文件"),
        ("invalid.txt", "无效内容"),
    ];
    
    for (path, description) in test_cases {
        println!("测试: {} ({})", path, description);
        
        match process_file(path) {
            Ok(config) => println!("  成功: timeout = {}", config.timeout),
            Err(e) => {
                // 可以根据错误类型采取不同行动
                match e {
                    ConfigError::Io(_) => {
                        println!("  IO错误，使用默认配置");
                        // 可以使用默认配置继续运行
                    }
                    ConfigError::Parse(msg) => {
                        println!("  解析错误: {}", msg);
                        // 可以提示用户修复配置文件
                    }
                    ConfigError::Validation { field, reason } => {
                        println!("  验证错误: {} - {}", field, reason);
                        // 可以自动修正或记录日志
                    }
                    ConfigError::NotFound => {
                        println!("  配置未找到");
                        // 可以创建默认配置
                    }
                }
                
                // 优势2: 错误链
                if let Some(source) = e.source() {
                    println!("  根本原因: {}", source);
                }
            }
        }
        println!();
    }
    
    // 优势3: 模式匹配更安全
    fn handle_error_safely(error: ConfigError) {
        match error {
            ConfigError::Io(e) if e.kind() == io::ErrorKind::NotFound => {
                println!("文件未找到，这是可恢复错误");
            }
            ConfigError::Io(_) => {
                println!("其他IO错误");
            }
            // 编译器会检查是否处理了所有情况
            ConfigError::Parse(_) | 
            ConfigError::Validation { .. } | 
            ConfigError::NotFound => {
                println!("配置相关错误");
            }
        }
    }
    
    // 优势4: 易于测试
    #[cfg(test)]
    mod tests {
        use super::*;
        
        #[test]
        fn test_parse_config() {
            assert!(matches!(
                parse_config(""),
                Err(ConfigError::Parse(_))
            ));
            
            assert!(matches!(
                parse_config("timeout=abc"),
                Err(ConfigError::Parse(_))
            ));
            
            assert!(matches!(
                parse_config("timeout=1500"),
                Err(ConfigError::Validation { .. })
            ));
        }
    }
    
    // 清理
    let _ = std::fs::remove_file("config.txt");
    let _ = std::fs::remove_file("empty.txt");
}
```

自定义错误与字符串错误的对比表：

| 特性             | 字符串错误 (`Result<T, String>`) | 自定义错误 (`Result<T, MyError>`) |
| ---------------- | -------------------------------- | --------------------------------- |
| **类型安全**     | ✗ 任何字符串都可以是"错误"       | ✓ 只有特定类型能表示错误          |
| **程序化处理**   | 困难（需要字符串匹配）           | 简单（模式匹配）                  |
| **携带额外信息** | 只能放在字符串中                 | 结构体/枚举字段                   |
| **错误链**       | 无法构建                         | 内置支持（source()方法）          |
| **编译器检查**   | 无                               | 有（match必须覆盖所有变体）       |
| **文档性**       | 差（无类型文档）                 | 好（类型即文档）                  |
| **重构安全**     | 低（字符串变化破坏代码）         | 高（类型变化被编译器捕获）        |

#### 3.1.3 错误类型设计的两种方式

Rust 中有两种主要方式设计错误类型：

```rust
// 示例 3.1.3: 错误类型设计的两种方式
use std::fmt;
use std::io;

// 方式1: 结构体错误 - 适用于单一类型的错误
#[derive(Debug)]
struct ValidationError {
    field: String,
    value: String,
    constraint: String,
    message: String,
}

impl fmt::Display for ValidationError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(
            f, 
            "字段 '{}' 的值 '{}' 违反约束 '{}': {}", 
            self.field, self.value, self.constraint, self.message
        )
    }
}

impl std::error::Error for ValidationError {}

// 方式2: 枚举错误 - 适用于多种错误类型（更常用）
#[derive(Debug)]
enum DatabaseError {
    ConnectionFailed(io::Error),
    QueryFailed {
        sql: String,
        reason: String,
    },
    TransactionFailed,
    NotFound,
    ConstraintViolation(ValidationError),
    Timeout,
}

impl fmt::Display for DatabaseError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            DatabaseError::ConnectionFailed(e) => 
                write!(f, "数据库连接失败: {}", e),
            DatabaseError::QueryFailed { sql, reason } => 
                write!(f, "查询失败: {}\nSQL: {}", reason, sql),
            DatabaseError::TransactionFailed => 
                write!(f, "事务失败"),
            DatabaseError::NotFound => 
                write!(f, "记录未找到"),
            DatabaseError::ConstraintViolation(ve) => 
                write!(f, "约束违反: {}", ve),
            DatabaseError::Timeout => 
                write!(f, "操作超时"),
        }
    }
}

impl std::error::Error for DatabaseError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            DatabaseError::ConnectionFailed(e) => Some(e),
            DatabaseError::ConstraintViolation(ve) => Some(ve),
            _ => None,
        }
    }
}

// 使用示例
fn validate_user_age(age: i32) -> Result<(), ValidationError> {
    if age < 0 {
        return Err(ValidationError {
            field: "age".to_string(),
            value: age.to_string(),
            constraint: ">= 0".to_string(),
            message: "年龄不能为负数".to_string(),
        });
    }
    
    if age > 150 {
        return Err(ValidationError {
            field: "age".to_string(),
            value: age.to_string(),
            constraint: "<= 150".to_string(),
            message: "年龄超出合理范围".to_string(),
        });
    }
    
    Ok(())
}

fn execute_query(sql: &str) -> Result<(), DatabaseError> {
    // 模拟数据库操作
    if sql.contains("DROP") {
        return Err(DatabaseError::QueryFailed {
            sql: sql.to_string(),
            reason: "不允许执行DROP语句".to_string(),
        });
    }
    
    if sql.contains("SELECT * FROM users WHERE age < 0") {
        validate_user_age(-1)
            .map_err(DatabaseError::ConstraintViolation)?;
    }
    
    Ok(())
}

fn main() {
    println!("=== 结构体错误示例 ===");
    
    match validate_user_age(-5) {
        Ok(_) => println!("验证通过"),
        Err(e) => {
            println!("验证失败: {}", e);
            println!("调试信息: {:?}", e);
            println!("字段: {}", e.field);
            println!("值: {}", e.value);
        }
    }
    
    println!("\n=== 枚举错误示例 ===");
    
    let test_queries = [
        "SELECT * FROM users",
        "DROP TABLE users",
        "SELECT * FROM users WHERE age < 0",
    ];
    
    for sql in test_queries {
        println!("\n执行查询: {}", sql);
        
        match execute_query(sql) {
            Ok(_) => println!("  查询成功"),
            Err(e) => {
                println!("  错误: {}", e);
                
                // 错误链
                if let Some(source) = e.source() {
                    println!("  原因: {}", source);
                }
                
                // 根据错误类型采取不同行动
                match e {
                    DatabaseError::ConnectionFailed(_) => {
                        println!("  需要重连数据库");
                    }
                    DatabaseError::QueryFailed { .. } => {
                        println!("  需要记录审计日志");
                    }
                    DatabaseError::ConstraintViolation(_) => {
                        println!("  需要向用户显示友好错误");
                    }
                    DatabaseError::Timeout => {
                        println!("  需要实现重试逻辑");
                    }
                    _ => {
                        println!("  通用错误处理");
                    }
                }
            }
        }
    }
    
    // 设计选择指南
    println!("\n=== 设计选择指南 ===");
    println!("使用结构体错误当:");
    println!("  - 只有一种错误类型");
    println!("  - 需要携带多个相关字段");
    println!("  - 错误有复杂的内部结构");
    println!();
    println!("使用枚举错误当:");
    println!("  - 有多种不同类型的错误");
    println!("  - 错误之间是互斥的");
    println!("  - 需要模式匹配处理不同错误");
    println!("  - 大多数库应该使用枚举错误");
}

// 更复杂的错误层次设计
mod advanced {
    use std::error::Error;
    use std::fmt;
    
    // 基础错误类型
    #[derive(Debug)]
    pub enum BaseError {
        Io(std::io::Error),
        Parse(String),
        Network(String),
    }
    
    impl fmt::Display for BaseError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            match self {
                BaseError::Io(e) => write!(f, "IO错误: {}", e),
                BaseError::Parse(msg) => write!(f, "解析错误: {}", msg),
                BaseError::Network(msg) => write!(f, "网络错误: {}", msg),
            }
        }
    }
    
    impl Error for BaseError {
        fn source(&self) -> Option<&(dyn Error + 'static)> {
            match self {
                BaseError::Io(e) => Some(e),
                _ => None,
            }
        }
    }
    
    // 模块特定错误
    #[derive(Debug)]
    pub enum ApiError {
        Http(BaseError),
        Authentication(String),
        Authorization(String),
        RateLimited { retry_after: u32 },
        Validation(String),
    }
    
    impl fmt::Display for ApiError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            match self {
                ApiError::Http(e) => write!(f, "HTTP错误: {}", e),
                ApiError::Authentication(msg) => write!(f, "认证失败: {}", msg),
                ApiError::Authorization(msg) => write!(f, "授权失败: {}", msg),
                ApiError::RateLimited { retry_after } => 
                    write!(f, "请求频率限制，{}秒后重试", retry_after),
                ApiError::Validation(msg) => write!(f, "验证失败: {}", msg),
            }
        }
    }
    
    impl Error for ApiError {
        fn source(&self) -> Option<&(dyn Error + 'static)> {
            match self {
                ApiError::Http(e) => Some(e),
                _ => None,
            }
        }
    }
    
    // 从基础错误转换
    impl From<BaseError> for ApiError {
        fn from(error: BaseError) -> Self {
            ApiError::Http(error)
        }
    }
}
```

#### 3.1.4 错误类型命名规范

遵循一致的命名规范使代码更易理解：

```rust
// 示例 3.1.4: 错误类型命名规范
use std::fmt;

// ✅ 好的命名 - 清晰、一致
#[derive(Debug)]
pub enum ParseError {  // 使用 Error 后缀
    InvalidFormat,
    MissingField { field: String },
    TypeMismatch { expected: String, found: String },
    OutOfRange { value: i32, min: i32, max: i32 },
}

#[derive(Debug)]
pub struct ValidationError {  // 使用 Error 后缀
    pub field: String,
    pub message: String,
}

#[derive(Debug)]
pub enum DatabaseErr {  // 也可以使用 Err 后缀
    ConnectionFailed,
    QueryFailed,
}

// ❌ 不好的命名 - 模糊、不一致
#[derive(Debug)]
pub enum Error {  // 太通用了
    E1,           // 无意义的名字
    E2,
}

#[derive(Debug)]
pub struct Problem {  // 不使用 Error/Err 后缀
    desc: String,
}

#[derive(Debug)]
pub enum AppErrors {  // 复数形式，但表示单数错误
    SomeError,
}

// 模块化错误命名
pub mod network {
    #[derive(Debug)]
    pub enum Error {  // 模块内的 Error 类型
        Timeout,
        ConnectionRefused,
        DnsFailure,
    }
}

pub mod database {
    #[derive(Debug)]
    pub enum Error {  // 另一个模块的 Error 类型
        ConnectionFailed,
        QueryError,
    }
}

// 项目级别的错误类型
#[derive(Debug)]
pub enum AppError {
    Network(network::Error),
    Database(database::Error),
    Config(ParseError),
    Validation(ValidationError),
    IO(std::io::Error),
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            AppError::Network(e) => write!(f, "网络错误: {:?}", e),
            AppError::Database(e) => write!(f, "数据库错误: {:?}", e),
            AppError::Config(e) => write!(f, "配置错误: {:?}", e),
            AppError::Validation(e) => write!(f, "验证错误: {}", e.message),
            AppError::IO(e) => write!(f, "IO错误: {}", e),
        }
    }
}

impl std::error::Error for AppError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            AppError::IO(e) => Some(e),
            _ => None,
        }
    }
}

// From trait 实现，便于错误转换
impl From<std::io::Error> for AppError {
    fn from(error: std::io::Error) -> Self {
        AppError::IO(error)
    }
}

impl From<network::Error> for AppError {
    fn from(error: network::Error) -> Self {
        AppError::Network(error)
    }
}

impl From<database::Error> for AppError {
    fn from(error: database::Error) -> Self {
        AppError::Database(error)
    }
}

fn main() {
    println!("=== 错误命名规范示例 ===\n");
    
    // 好的命名示例
    let parse_error = ParseError::MissingField { 
        field: "username".to_string() 
    };
    println!("解析错误: {:?}", parse_error);
    
    let validation_error = ValidationError {
        field: "email".to_string(),
        message: "无效的邮箱格式".to_string(),
    };
    println!("验证错误: {} - {}", validation_error.field, validation_error.message);
    
    // 使用项目级错误类型
    fn load_config() -> Result<(), AppError> {
        // 模拟各种错误
        let content = std::fs::read_to_string("config.toml")?;  // IO错误
        
        if content.is_empty() {
            return Err(AppError::Config(
                ParseError::InvalidFormat
            ));
        }
        
        // 模拟网络操作
        let network_result: Result<(), network::Error> = Err(network::Error::Timeout);
        network_result?;  // 网络错误，通过 From trait 转换为 AppError
        
        Ok(())
    }
    
    match load_config() {
        Ok(_) => println!("\n配置加载成功"),
        Err(e) => {
            println!("\n配置加载失败: {}", e);
            
            // 可以根据错误类型采取不同行动
            match e {
                AppError::IO(_) => println!("  请检查文件权限和路径"),
                AppError::Config(_) => println!("  请检查配置文件格式"),
                AppError::Network(_) => println!("  网络连接失败，请检查网络"),
                AppError::Database(_) => println!("  数据库连接失败"),
                AppError::Validation(_) => println!("  数据验证失败"),
            }
        }
    }
    
    // 命名规范总结
    println!("\n=== 命名规范总结 ===");
    println!("1. 使用 Error 或 Err 作为后缀");
    println!("2. 错误类型名应该描述错误的性质");
    println!("3. 避免使用过于通用的名字（如 Error, Problem）");
    println!("4. 在模块内可以使用 Error，在项目级使用 AppError/CrateError");
    println!("5. 变体名应该使用 PascalCase，描述错误的具体情况");
    println!("6. 对于简单的错误变体，可以使用单元变体（如 NotFound）");
    println!("7. 对于需要额外数据的错误，使用结构体变体或元组变体");
}
```

### 3.2 实现 Error trait

#### 3.2.1 std::error::Error trait 详解

`Error` trait 是 Rust 错误处理的核心，它定义了错误类型的基本接口：

```rust
// 示例 3.2.1: Error trait 详解
use std::error::Error;
use std::fmt;

// Error trait 的简化定义
pub trait Error: Debug + Display {
    // 1. 返回错误的根本原因（错误链）
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        None
    }
    
    // 2. 获取错误的后端表示（实验性）
    fn backtrace(&self) -> Option<&Backtrace> {
        None
    }
    
    // 3. 获取错误的类型 ID（实验性）
    fn type_id(&self, _: private::Internal) -> TypeId
    where
        Self: 'static,
    {
        TypeId::of::<Self>()
    }
    
    // 4. 其他实验性方法...
}

// 自定义错误类型
#[derive(Debug)]
struct CustomError {
    message: String,
    cause: Option<Box<dyn Error>>,
    code: u32,
}

impl fmt::Display for CustomError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "错误[{}]: {}", self.code, self.message)
    }
}

impl Error for CustomError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        // 返回底层错误，形成错误链
        self.cause.as_ref().map(|c| c.as_ref())
    }
}

// 创建错误链
fn create_error_chain() -> CustomError {
    // 底层错误
    let io_error = std::io::Error::new(
        std::io::ErrorKind::NotFound,
        "文件不存在"
    );
    
    // 中间错误
    let parse_error = CustomError {
        message: "解析配置文件失败".to_string(),
        cause: Some(Box::new(io_error)),
        code: 1001,
    };
    
    // 顶层错误
    CustomError {
        message: "应用程序启动失败".to_string(),
        cause: Some(Box::new(parse_error)),
        code: 2001,
    }
}

// 遍历错误链
fn print_error_chain(error: &dyn Error) {
    println!("错误链:");
    
    let mut current_error: &dyn Error = error;
    let mut level = 1;
    
    loop {
        println!("  {}级: {}", level, current_error);
        
        // 如果有底层错误，继续向下遍历
        match current_error.source() {
            Some(source) => {
                current_error = source;
                level += 1;
            }
            None => break,
        }
    }
    
    println!("错误链深度: {} 级", level);
}

// 动态错误类型
fn demonstrate_dynamic_error() -> Result<(), Box<dyn Error>> {
    // 可以返回任何实现了 Error trait 的类型
    let result: Result<(), _> = if std::env::var("DEBUG").is_ok() {
        Err(CustomError {
            message: "调试模式错误".to_string(),
            cause: None,
            code: 3001,
        })
    } else {
        std::fs::read_to_string("missing.txt")?  // 返回 io::Error
    };
    
    result.map_err(|e| Box::new(e) as Box<dyn Error>)
}

fn main() {
    println!("=== Error trait 详解 ===\n");
    
    // 1. 创建和显示错误
    let error = CustomError {
        message: "测试错误".to_string(),
        cause: None,
        code: 9999,
    };
    
    println!("1. 错误显示:");
    println!("   Display: {}", error);      // 使用 Display
    println!("   Debug: {:?}", error);      // 使用 Debug
    println!("   类型: {}", error.type_id());  // 获取类型 ID
    
    // 2. 错误链
    println!("\n2. 错误链演示:");
    let chained_error = create_error_chain();
    print_error_chain(&chained_error);
    
    // 3. 动态错误处理
    println!("\n3. 动态错误处理:");
    match demonstrate_dynamic_error() {
        Ok(_) => println!("  操作成功"),
        Err(e) => {
            println!("  操作失败: {}", e);
            print_error_chain(e.as_ref());
            
            // 向下转型尝试
            if let Some(custom_error) = e.downcast_ref::<CustomError>() {
                println!("  这是 CustomError，代码: {}", custom_error.code);
            } else if let Some(io_error) = e.downcast_ref::<std::io::Error>() {
                println!("  这是 io::Error，类型: {:?}", io_error.kind());
            }
        }
    }
    
    // 4. Error trait 的其他用法
    println!("\n4. Error trait 的其他特性:");
    
    // 判断错误类型
    let errors: Vec<Box<dyn Error>> = vec![
        Box::new(CustomError {
            message: "错误1".to_string(),
            cause: None,
            code: 1,
        }),
        Box::new(std::io::Error::new(
            std::io::ErrorKind::Other,
            "错误2"
        )),
    ];
    
    for (i, error) in errors.iter().enumerate() {
        println!("  错误{}:", i + 1);
        println!("    描述: {}", error);
        
        // 检查是否为特定类型
        if error.is::<CustomError>() {
            println!("    类型: CustomError");
        } else if error.is::<std::io::Error>() {
            println!("    类型: io::Error");
        }
        
        // 获取后端的错误信息
        if let Some(backtrace) = error.backtrace() {
            println!("    回溯: {:?}", backtrace);
        }
    }
    
    // 5. 实用函数：收集所有错误
    fn collect_errors(errors: Vec<Box<dyn Error>>) -> String {
        errors.iter()
            .map(|e| e.to_string())
            .collect::<Vec<_>>()
            .join("; ")
    }
    
    println!("\n5. 错误收集:");
    let collected = collect_errors(errors);
    println!("  收集的错误: {}", collected);
}

// 为现有类型实现 Error trait
#[derive(Debug)]
struct SimpleError(&'static str);

impl fmt::Display for SimpleError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "简单错误: {}", self.0)
    }
}

impl Error for SimpleError {}  // 使用默认实现

// 为第三方类型包装 Error trait
struct ThirdPartyError {
    inner: some_crate::Error,
}

impl fmt::Debug for ThirdPartyError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        fmt::Debug::fmt(&self.inner, f)
    }
}

impl fmt::Display for ThirdPartyError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "第三方错误: {}", self.inner)
    }
}

impl Error for ThirdPartyError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        Some(&self.inner)
    }
}

// 模拟第三方crate
mod some_crate {
    #[derive(Debug)]
    pub struct Error(pub String);
    
    impl std::fmt::Display for Error {
        fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
            write!(f, "{}", self.0)
        }
    }
    
    impl std::error::Error for Error {}
}
```

#### 3.2.2 实现 Display trait - 用户友好的错误消息

`Display` trait 决定了错误如何显示给用户，应该提供友好、有用的信息：

```rust
// 示例 3.2.2: 实现 Display trait
use std::fmt;
use std::num::ParseIntError;

// 自定义错误类型
#[derive(Debug)]
enum AppError {
    Io(std::io::Error),
    Parse(ParseIntError),
    Validation {
        field: String,
        value: String,
        constraint: String,
    },
    Network {
        url: String,
        status_code: u16,
    },
    BusinessLogic(String),
}

// 实现 Display - 用户友好的错误消息
impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            AppError::Io(io_error) => {
                // 为不同类型的 IO 错误提供不同的消息
                match io_error.kind() {
                    std::io::ErrorKind::NotFound => {
                        write!(f, "文件或目录不存在。请检查路径是否正确。")
                    }
                    std::io::ErrorKind::PermissionDenied => {
                        write!(f, "权限被拒绝。请检查您是否有足够的权限。")
                    }
                    std::io::ErrorKind::AlreadyExists => {
                        write!(f, "文件已存在。")
                    }
                    _ => {
                        write!(f, "输入输出错误: {}.", io_error)
                    }
                }
            }
            
            AppError::Parse(parse_error) => {
                write!(f, "解析错误: {}. 请输入有效的数字。", parse_error)
            }
            
            AppError::Validation { field, value, constraint } => {
                write!(
                    f, 
                    "验证失败: 字段 '{}' 的值 '{}' 不符合要求 '{}'.", 
                    field, value, constraint
                )
            }
            
            AppError::Network { url, status_code } => {
                write!(
                    f,
                    "网络请求失败: 请求 {} 返回状态码 {}. ",
                    url, status_code
                )?;
                
                // 根据状态码提供建议
                match *status_code {
                    400 => write!(f, "请检查请求参数。"),
                    401 => write!(f, "请先登录或提供有效的认证信息。"),
                    403 => write!(f, "您没有权限访问此资源。"),
                    404 => write!(f, "请求的资源不存在。"),
                    429 => write!(f, "请求过于频繁，请稍后重试。"),
                    500..=599 => write!(f, "服务器内部错误，请稍后重试。"),
                    _ => write!(f, "请检查网络连接后重试。"),
                }
            }
            
            AppError::BusinessLogic(message) => {
                write!(f, "业务逻辑错误: {}.", message)
            }
        }
    }
}

impl std::error::Error for AppError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            AppError::Io(e) => Some(e),
            AppError::Parse(e) => Some(e),
            _ => None,
        }
    }
}

// 创建用户友好的错误报告
fn create_error_report(error: &AppError) -> String {
    format!(
        "=== 错误报告 ===\n\
         错误: {}\n\
         时间: {}\n\
         建议操作: {}\n\
         ===============",
        error,
        chrono::Local::now().format("%Y-%m-%d %H:%M:%S"),
        suggest_action(error)
    )
}

fn suggest_action(error: &AppError) -> &'static str {
    match error {
        AppError::Io(io_error) => match io_error.kind() {
            std::io::ErrorKind::NotFound => "检查文件路径是否正确，或文件是否存在",
            std::io::ErrorKind::PermissionDenied => "检查文件权限，或使用管理员权限运行",
            std::io::ErrorKind::AlreadyExists => "删除已存在的文件，或使用不同的文件名",
            _ => "检查磁盘空间和文件系统状态",
        },
        AppError::Parse(_) => "检查输入是否为有效的数字格式",
        AppError::Validation { .. } => "根据提示修正输入值",
        AppError::Network { status_code, .. } => match status_code {
            400..=499 => "检查请求参数和认证信息",
            500..=599 => "稍后重试，或联系服务提供商",
            _ => "检查网络连接后重试",
        },
        AppError::BusinessLogic(_) => "联系技术支持获取帮助",
    }
}

// 本地化错误消息（简化示例）
struct LocalizedError {
    error: AppError,
    locale: Locale,
}

#[derive(Debug, Clone)]
enum Locale {
    En,    // 英语
    Zh,    // 中文
    Ja,    // 日语
}

impl fmt::Display for LocalizedError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self.locale {
            Locale::En => write!(f, "{}", self.error),
            Locale::Zh => {
                // 中文错误消息
                match &self.error {
                    AppError::Io(io_error) => match io_error.kind() {
                        std::io::ErrorKind::NotFound => 
                            write!(f, "文件或目录不存在。请检查路径。"),
                        std::io::ErrorKind::PermissionDenied => 
                            write!(f, "权限被拒绝。请检查权限设置。"),
                        _ => write!(f, "IO错误: {}", io_error),
                    },
                    AppError::Parse(_) => 
                        write!(f, "解析错误。请输入有效的数字。"),
                    AppError::Validation { field, value, constraint } => 
                        write!(f, "验证失败: 字段'{}'的值'{}'不符合要求'{}'。", 
                               field, value, constraint),
                    AppError::Network { url, status_code } => 
                        write!(f, "网络请求失败: {} 返回状态码 {}.", url, status_code),
                    AppError::BusinessLogic(msg) => 
                        write!(f, "业务逻辑错误: {}.", msg),
                }
            }
            Locale::Ja => {
                // 日语错误消息（简化）
                write!(f, "[JA] {}", self.error)
            }
        }
    }
}

fn main() {
    println!("=== 用户友好的错误消息 ===\n");
    
    // 创建各种错误
    let errors = vec![
        AppError::Io(std::io::Error::new(
            std::io::ErrorKind::NotFound,
            "/path/to/missing/file.txt"
        )),
        AppError::Parse("abc".parse::<i32>().unwrap_err()),
        AppError::Validation {
            field: "email".to_string(),
            value: "invalid-email".to_string(),
            constraint: "有效的邮箱地址".to_string(),
        },
        AppError::Network {
            url: "https://api.example.com/data".to_string(),
            status_code: 404,
        },
        AppError::BusinessLogic("用户余额不足".to_string()),
    ];
    
    // 显示标准错误消息
    println!("1. 标准错误消息:");
    for (i, error) in errors.iter().enumerate() {
        println!("  错误{}: {}", i + 1, error);
    }
    
    // 显示详细的错误报告
    println!("\n2. 详细错误报告:");
    for (i, error) in errors.iter().enumerate() {
        println!("  错误{}报告:", i + 1);
        println!("{}", create_error_report(error));
        println!();
    }
    
    // 多语言错误消息
    println!("3. 多语言错误消息:");
    let locales = [Locale::En, Locale::Zh, Locale::Ja];
    
    let sample_error = AppError::Io(std::io::Error::new(
        std::io::ErrorKind::PermissionDenied,
        "/root/file.txt"
    ));
    
    for locale in locales {
        let localized = LocalizedError {
            error: sample_error.clone(),
            locale: locale.clone(),
        };
        println!("  {:?}: {}", locale, localized);
    }
    
    // 错误消息最佳实践示例
    println!("\n4. 错误消息最佳实践:");
    
    // ✅ 好的错误消息
    let good_error = AppError::Validation {
        field: "密码".to_string(),
        value: "123".to_string(),
        constraint: "至少8个字符".to_string(),
    };
    println!("  ✅ 好的错误消息: {}", good_error);
    println!("     特点: 明确、具体、可操作");
    
    // ❌ 差的错误消息
    #[derive(Debug)]
    struct BadError(String);
    
    impl fmt::Display for BadError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            // 太模糊
            write!(f, "错误发生")
        }
    }
    
    let bad_error = BadError("something went wrong".to_string());
    println!("  ❌ 差的错误消息: {}", bad_error);
    println!("     问题: 没有提供有用信息");
    
    // 错误消息模板
    println!("\n5. 错误消息模板:");
    
    fn format_error(context: &str, operation: &str, details: &str) -> String {
        format!(
            "在{}时发生错误。\n\
             操作: {}\n\
             详情: {}\n\
             建议: 请检查相关配置或联系支持。",
            context, operation, details
        )
    }
    
    let templated_error = format_error(
        "加载用户配置",
        "读取配置文件 config.yaml",
        "文件不存在或无法访问"
    );
    
    println!("模板化的错误消息:\n{}", templated_error);
}

// 为自定义错误实现 Clone
impl Clone for AppError {
    fn clone(&self) -> Self {
        match self {
            AppError::Io(e) => AppError::Io(std::io::Error::new(e.kind(), e.to_string())),
            AppError::Parse(e) => AppError::Parse(
                std::num::ParseIntError::__dtvt()  // 简化处理
            ),
            AppError::Validation { field, value, constraint } => 
                AppError::Validation {
                    field: field.clone(),
                    value: value.clone(),
                    constraint: constraint.clone(),
                },
            AppError::Network { url, status_code } => 
                AppError::Network {
                    url: url.clone(),
                    status_code: *status_code,
                },
            AppError::BusinessLogic(msg) => 
                AppError::BusinessLogic(msg.clone()),
        }
    }
}

// 模拟 ParseIntError 的克隆
impl ParseIntError {
    fn __dtvt() -> Self {
        "0".parse::<i32>().unwrap_err()
    }
}
```

#### 3.2.3 实现 Debug trait - 开发者调试信息

`Debug` trait 提供开发者调试信息，通常比 `Display` 更详细，包含内部状态：

```rust
// 示例 3.2.3: 实现 Debug trait
use std::fmt;

// 自定义错误类型
#[derive(Debug)]  // 自动派生 Debug
struct AutoDebugError {
    code: u32,
    message: String,
    timestamp: std::time::SystemTime,
}

impl fmt::Display for AutoDebugError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "错误[{}]: {}", self.code, self.message)
    }
}

impl std::error::Error for AutoDebugError {}

// 需要自定义 Debug 实现的错误
struct SensitiveError {
    error_code: u32,
    user_message: String,
    internal_details: String,  // 敏感信息，不应直接显示
    stack_trace: Vec<String>,  // 调用栈信息
    context: std::collections::HashMap<String, String>,
}

// 自定义 Debug 实现，隐藏敏感信息
impl fmt::Debug for SensitiveError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        // 创建一个结构化的调试输出
        f.debug_struct("SensitiveError")
            .field("error_code", &self.error_code)
            .field("user_message", &self.user_message)
            .field("internal_details", &"<隐藏>")  // 隐藏敏感信息
            .field("stack_trace_length", &self.stack_trace.len())
            .field("context_keys", &self.context.keys().collect::<Vec<_>>())
            .finish()
    }
}

impl fmt::Display for SensitiveError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "错误 {}: {}", self.error_code, self.user_message)
    }
}

impl std::error::Error for SensitiveError {}

// 美化调试输出
#[derive(Debug)]
struct PrettyError {
    module: String,
    function: String,
    line: u32,
    column: u32,
    description: String,
    metadata: Vec<(String, String)>,
}

impl PrettyError {
    fn new(module: &str, function: &str, line: u32, column: u32, description: &str) -> Self {
        PrettyError {
            module: module.to_string(),
            function: function.to_string(),
            line,
            column,
            description: description.to_string(),
            metadata: Vec::new(),
        }
    }
    
    fn add_metadata(&mut self, key: &str, value: &str) {
        self.metadata.push((key.to_string(), value.to_string()));
    }
}

// 实现自定义的 Debug 输出
impl fmt::Debug for PrettyError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        if f.alternate() {  // 使用 {:#?} 格式化时
            writeln!(f, "╔══════════════════════════════════════╗")?;
            writeln!(f, "║          错误详情 (美化版)           ║")?;
            writeln!(f, "╠══════════════════════════════════════╣")?;
            writeln!(f, "║ 模块:     {:28} ║", self.module)?;
            writeln!(f, "║ 函数:     {:28} ║", self.function)?;
            writeln!(f, "║ 位置:     {}:{}:{:20} ║", 
                    self.module, self.line, self.column)?;
            writeln!(f, "║ 描述:     {:28} ║", self.description)?;
            
            if !self.metadata.is_empty() {
                writeln!(f, "╠══════════════════════════════════════╣")?;
                writeln!(f, "║              元数据                  ║")?;
                for (key, value) in &self.metadata {
                    writeln!(f, "║  {}: {:26} ║", key, value)?;
                }
            }
            
            writeln!(f, "╚══════════════════════════════════════╝")
        } else {  // 使用 {:?} 格式化时
            f.debug_struct("PrettyError")
                .field("module", &self.module)
                .field("function", &self.function)
                .field("location", &format!("{}:{}:{}", self.module, self.line, self.column))
                .field("description", &self.description)
                .field("metadata", &self.metadata)
                .finish()
        }
    }
}

impl fmt::Display for PrettyError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{}: {}", self.module, self.description)
    }
}

impl std::error::Error for PrettyError {}

// 性能优化的 Debug 实现
struct PerformanceCriticalError {
    id: u64,
    error_type: ErrorType,
    timestamp: u64,
    // 很多其他字段...
}

#[derive(Debug, Clone)]
enum ErrorType {
    Timeout,
    ResourceExhausted,
    InvalidState,
}

impl fmt::Debug for PerformanceCriticalError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        // 最小化的 Debug 输出，避免分配
        f.debug_struct("PerformanceCriticalError")
            .field("id", &self.id)
            .field("type", &self.error_type)
            .field("timestamp", &self.timestamp)
            .finish()
    }
}

impl fmt::Display for PerformanceCriticalError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "错误 {}: {:?}", self.id, self.error_type)
    }
}

impl std::error::Error for PerformanceCriticalError {}

fn main() {
    println!("=== Debug trait 实现示例 ===\n");
    
    // 1. 自动派生 Debug
    println!("1. 自动派生 Debug:");
    let auto_error = AutoDebugError {
        code: 1001,
        message: "测试错误".to_string(),
        timestamp: std::time::SystemTime::now(),
    };
    
    println!("  Display: {}", auto_error);
    println!("  Debug: {:?}", auto_error);
    println!("  Pretty Debug: {:#?}", auto_error);
    
    // 2. 自定义 Debug（隐藏敏感信息）
    println!("\n2. 自定义 Debug（隐藏敏感信息）:");
    let sensitive_error = SensitiveError {
        error_code: 2001,
        user_message: "操作失败".to_string(),
        internal_details: "密码: secret123, API密钥: xyz789".to_string(),
        stack_trace: vec![
            "main.rs:10".to_string(),
            "processor.rs:25".to_string(),
            "validator.rs:42".to_string(),
        ],
        context: {
            let mut map = std::collections::HashMap::new();
            map.insert("user_id".to_string(), "12345".to_string());
            map.insert("session_id".to_string(), "abcde".to_string());
            map.insert("request_id".to_string(), "req_789".to_string());
            map
        },
    };
    
    println!("  Display: {}", sensitive_error);
    println!("  Debug: {:?}", sensitive_error);
    println!("  Pretty Debug: {:#?}", sensitive_error);
    
    // 3. 美化调试输出
    println!("\n3. 美化调试输出:");
    let mut pretty_error = PrettyError::new(
        "auth_module",
        "authenticate_user",
        42,
        15,
        "用户认证失败"
    );
    
    pretty_error.add_metadata("user_id", "12345");
    pretty_error.add_metadata("ip_address", "192.168.1.1");
    pretty_error.add_metadata("user_agent", "Mozilla/5.0");
    
    println!("  Display: {}", pretty_error);
    println!("  Debug: {:?}", pretty_error);
    println!("  Pretty Debug:");
    println!("{:#?}", pretty_error);
    
    // 4. 性能优化的 Debug
    println!("\n4. 性能优化的 Debug:");
    let perf_error = PerformanceCriticalError {
        id: 9999999999,
        error_type: ErrorType::ResourceExhausted,
        timestamp: 1672531200,
    };
    
    println!("  Display: {}", perf_error);
    println!("  Debug: {:?}", perf_error);
    
    // 5. Debug 与日志记录
    println!("\n5. Debug 在日志记录中的应用:");
    
    fn log_error<E: std::error::Error>(error: &E) {
        // 使用 Debug 格式记录到日志
        println!("  [ERROR] {:?}", error);
        
        // 遍历错误链
        let mut source = error.source();
        while let Some(s) = source {
            println!("  [CAUSE] {:?}", s);
            source = s.source();
        }
    }
    
    // 创建嵌套错误
    let io_error = std::io::Error::new(
        std::io::ErrorKind::Other,
        "底层IO错误"
    );
    
    let wrapper_error = SensitiveError {
        error_code: 3001,
        user_message: "文件处理失败".to_string(),
        internal_details: format!("底层错误: {:?}", io_error),
        stack_trace: vec![],
        context: std::collections::HashMap::new(),
    };
    
    println!("  错误日志记录:");
    log_error(&wrapper_error);
    
    // 6. 使用 dbg! 宏
    println!("\n6. 使用 dbg! 宏调试:");
    
    fn parse_number(s: &str) -> Result<i32, PrettyError> {
        s.parse::<i32>().map_err(|_| {
            let mut error = PrettyError::new(
                "parser",
                "parse_number",
                100,
                10,
                &format!("无法解析 '{}' 为数字", s)
            );
            error.add_metadata("input", s);
            error.add_metadata("timestamp", &chrono::Local::now().to_rfc3339());
            
            // 使用 dbg! 调试
            dbg!(&error);
            
            error
        })
    }
    
    let _ = parse_number("abc");
    
    // 7. 条件编译的 Debug 信息
    println!("\n7. 条件编译的 Debug 信息:");
    
    #[derive(Debug)]
    struct ConditionalDebugError {
        message: String,
        #[cfg(debug_assertions)]  // 只在调试构建中包含
        debug_info: String,
    }
    
    #[cfg(debug_assertions)]
    impl fmt::Debug for ConditionalDebugError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            f.debug_struct("ConditionalDebugError")
                .field("message", &self.message)
                .field("debug_info", &self.debug_info)
                .finish()
        }
    }
    
    #[cfg(not(debug_assertions))]
    impl fmt::Debug for ConditionalDebugError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            f.debug_struct("ConditionalDebugError")
                .field("message", &self.message)
                .finish()
        }
    }
    
    #[cfg(debug_assertions)]
    let cond_error = ConditionalDebugError {
        message: "测试错误".to_string(),
        debug_info: "详细的调试信息".to_string(),
    };
    
    #[cfg(not(debug_assertions))]
    let cond_error = ConditionalDebugError {
        message: "测试错误".to_string(),
    };
    
    println!("  条件编译的 Debug: {:?}", cond_error);
}

// 为复杂结构实现 Debug
#[derive(Clone)]
struct ComplexError {
    id: uuid::Uuid,
    timestamp: std::time::SystemTime,
    severity: Severity,
    components: Vec<ComponentError>,
    trace_id: String,
    span_id: String,
}

#[derive(Debug, Clone)]
enum Severity {
    Low,
    Medium,
    High,
    Critical,
}

#[derive(Debug, Clone)]
struct ComponentError {
    name: String,
    code: u32,
    message: String,
}

impl fmt::Debug for ComplexError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        let mut debug = f.debug_struct("ComplexError");
        
        debug.field("id", &self.id);
        
        // 格式化时间戳
        if let Ok(duration) = self.timestamp.duration_since(std::time::UNIX_EPOCH) {
            debug.field("timestamp", &duration.as_secs());
        }
        
        debug.field("severity", &self.severity);
        debug.field("trace_id", &self.trace_id);
        debug.field("span_id", &self.span_id);
        
        // 只在详细模式下显示组件错误
        if f.alternate() || !self.components.is_empty() {
            debug.field("components", &self.components);
        }
        
        debug.finish()
    }
}

// 模拟 uuid
mod uuid {
    #[derive(Clone)]
    pub struct Uuid([u8; 16]);
    
    impl std::fmt::Debug for Uuid {
        fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
            write!(f, "UUID(...)")
        }
    }
}
```

#### 3.2.4 source() 方法与错误链

`source()` 方法是错误链（Error Chaining）的关键，它允许错误携带底层原因：

```rust
// 示例 3.2.4: source() 方法与错误链
use std::error::Error;
use std::fmt;
use std::io;

// 简单的错误链示例
#[derive(Debug)]
struct Layer1Error {
    message: String,
    cause: Option<Box<dyn Error>>,
}

impl fmt::Display for Layer1Error {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "第一层错误: {}", self.message)
    }
}

impl Error for Layer1Error {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        self.cause.as_ref().map(|c| c.as_ref())
    }
}

#[derive(Debug)]
struct Layer2Error {
    message: String,
    cause: Option<Box<dyn Error>>,
}

impl fmt::Display for Layer2Error {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "第二层错误: {}", self.message)
    }
}

impl Error for Layer2Error {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        self.cause.as_ref().map(|c| c.as_ref())
    }
}

#[derive(Debug)]
struct Layer3Error {
    message: String,
    cause: Option<Box<dyn Error>>,
}

impl fmt::Display for Layer3Error {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "第三层错误: {}", self.message)
    }
}

impl Error for Layer3Error {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        self.cause.as_ref().map(|c| c.as_ref())
    }
}

// 创建多层错误链
fn create_error_chain() -> Layer1Error {
    // 底层错误（原因）
    let root_cause = io::Error::new(
        io::ErrorKind::NotFound,
        "文件 /data/config.json 不存在"
    );
    
    // 中间层错误
    let layer3 = Layer3Error {
        message: "无法读取配置文件".to_string(),
        cause: Some(Box::new(root_cause)),
    };
    
    let layer2 = Layer2Error {
        message: "配置加载失败".to_string(),
        cause: Some(Box::new(layer3)),
    };
    
    // 顶层错误
    Layer1Error {
        message: "应用程序初始化失败".to_string(),
        cause: Some(Box::new(layer2)),
    }
}

// 遍历错误链的工具函数
fn print_error_chain(error: &dyn Error) {
    println!("错误链分析:");
    println!("{}", "=".repeat(50));
    
    let mut current = error;
    let mut depth = 1;
    
    loop {
        println!("第{}层: {}", depth, current);
        
        if let Some(source) = current.source() {
            current = source;
            depth += 1;
        } else {
            println!("这是根本原因。");
            break;
        }
    }
    
    println!("错误链深度: {} 层", depth);
    println!("{}", "=".repeat(50));
}

// 从错误链中提取所有错误消息
fn collect_error_messages(error: &dyn Error) -> Vec<String> {
    let mut messages = Vec::new();
    let mut current = error;
    
    loop {
        messages.push(current.to_string());
        
        if let Some(source) = current.source() {
            current = source;
        } else {
            break;
        }
    }
    
    messages
}

// 查找特定类型的错误
fn find_error_of_type<T: Error + 'static>(error: &dyn Error) -> Option<&T> {
    let mut current = error;
    
    loop {
        if let Some(found) = current.downcast_ref::<T>() {
            return Some(found);
        }
        
        if let Some(source) = current.source() {
            current = source;
        } else {
            break;
        }
    }
    
    None
}

// 实际应用：文件处理错误链
#[derive(Debug)]
enum FileProcessingError {
    Io(io::Error),
    Parse(serde_json::Error),
    Validation(String),
    BusinessRule(String),
}

impl fmt::Display for FileProcessingError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            FileProcessingError::Io(e) => write!(f, "文件IO错误: {}", e),
            FileProcessingError::Parse(e) => write!(f, "解析错误: {}", e),
            FileProcessingError::Validation(msg) => write!(f, "验证错误: {}", msg),
            FileProcessingError::BusinessRule(msg) => write!(f, "业务规则错误: {}", msg),
        }
    }
}

impl Error for FileProcessingError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            FileProcessingError::Io(e) => Some(e),
            FileProcessingError::Parse(e) => Some(e),
            _ => None,
        }
    }
}

// 模拟 JSON 解析错误
mod serde_json {
    #[derive(Debug)]
    pub struct Error(pub String);
    
    impl fmt::Display for Error {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            write!(f, "{}", self.0)
        }
    }
    
    impl std::error::Error for Error {}
}

fn process_data_file(path: &str) -> Result<(), FileProcessingError> {
    // 读取文件
    let content = std::fs::read_to_string(path)
        .map_err(FileProcessingError::Io)?;
    
    // 解析 JSON
    let data: serde_json::Value = serde_json::from_str(&content)
        .map_err(FileProcessingError::Parse)?;
    
    // 验证数据
    if !data["enabled"].as_bool().unwrap_or(false) {
        return Err(FileProcessingError::Validation(
            "数据文件未启用".to_string()
        ));
    }
    
    // 业务规则检查
    let value = data["value"].as_i64().unwrap_or(0);
    if value < 0 {
        return Err(FileProcessingError::BusinessRule(
            "值不能为负数".to_string()
        ));
    }
    
    Ok(())
}

// 错误包装器模式
#[derive(Debug)]
struct ErrorWithContext {
    context: String,
    cause: Box<dyn Error>,
}

impl fmt::Display for ErrorWithContext {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{}: {}", self.context, self.cause)
    }
}

impl Error for ErrorWithContext {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        Some(self.cause.as_ref())
    }
}

// 为 Result 添加上下文
trait ResultExt<T, E> {
    fn context(self, context: &str) -> Result<T, ErrorWithContext>;
}

impl<T, E: Error + 'static> ResultExt<T, E> for Result<T, E> {
    fn context(self, context: &str) -> Result<T, ErrorWithContext> {
        self.map_err(|e| ErrorWithContext {
            context: context.to_string(),
            cause: Box::new(e),
        })
    }
}

fn main() {
    println!("=== source() 方法与错误链 ===\n");
    
    // 1. 基本错误链示例
    println!("1. 基本错误链:");
    let error_chain = create_error_chain();
    print_error_chain(&error_chain);
    
    // 2. 收集错误消息
    println!("\n2. 收集所有错误消息:");
    let messages = collect_error_messages(&error_chain);
    for (i, msg) in messages.iter().enumerate() {
        println!("  {}. {}", i + 1, msg);
    }
    
    // 3. 查找特定类型的错误
    println!("\n3. 查找特定类型的错误:");
    if let Some(io_error) = find_error_of_type::<io::Error>(&error_chain) {
        println!("  找到 io::Error: {}", io_error);
        println!("  错误类型: {:?}", io_error.kind());
    }
    
    // 4. 实际应用：文件处理
    println!("\n4. 实际应用 - 文件处理错误链:");
    
    // 创建测试文件
    let test_cases = [
        ("valid.json", r#"{"enabled": true, "value": 100}"#),
        ("missing.json", ""),  // 文件不存在
        ("invalid.json", r#"{"enabled": true, "value": "abc"}"#),
        ("disabled.json", r#"{"enabled": false, "value": 50}"#),
        ("negative.json", r#"{"enabled": true, "value": -10}"#),
    ];
    
    for (filename, content) in test_cases {
        if !content.is_empty() {
            let _ = std::fs::write(filename, content);
        }
        
        println!("\n处理文件: {}", filename);
        match process_data_file(filename) {
            Ok(_) => println!("  成功"),
            Err(e) => {
                println!("  失败: {}", e);
                
                // 分析错误链
                let mut depth = 1;
                let mut current = &e as &dyn Error;
                
                while let Some(source) = current.source() {
                    println!("    ↓ 原因{}: {}", depth, source);
                    current = source;
                    depth += 1;
                }
            }
        }
        
        // 清理
        if !content.is_empty() {
            let _ = std::fs::remove_file(filename);
        }
    }
    
    // 5. 错误包装器模式
    println!("\n5. 错误包装器模式:");
    
    fn complex_operation() -> Result<(), io::Error> {
        // 模拟一个可能失败的操作
        Err(io::Error::new(io::ErrorKind::Other, "操作失败"))
    }
    
    fn business_logic() -> Result<(), ErrorWithContext> {
        complex_operation()
            .context("执行业务逻辑时")?;
        
        Ok(())
    }
    
    fn api_endpoint() -> Result<(), ErrorWithContext> {
        business_logic()
            .context("处理API请求时")?;
        
        Ok(())
    }
    
    match api_endpoint() {
        Ok(_) => println!("  API调用成功"),
        Err(e) => {
            println!("  API调用失败: {}", e);
            print_error_chain(&e);
        }
    }
    
    // 6. 错误链的实用工具
    println!("\n6. 错误链的实用工具:");
    
    // 获取错误的根本原因
    fn root_cause(error: &dyn Error) -> &dyn Error {
        let mut current = error;
        while let Some(source) = current.source() {
            current = source;
        }
        current
    }
    
    // 检查错误是否由特定类型引起
    fn is_caused_by<T: Error + 'static>(error: &dyn Error) -> bool {
        find_error_of_type::<T>(error).is_some()
    }
    
    let test_error = create_error_chain();
    println!("  根本原因: {}", root_cause(&test_error));
    println!("  是否由 io::Error 引起: {}", is_caused_by::<io::Error>(&test_error));
    
    // 7. 错误链序列化（用于日志/报告）
    println!("\n7. 错误链序列化:");
    
    #[derive(serde::Serialize)]
    struct ErrorReport {
        timestamp: String,
        errors: Vec<ErrorEntry>,
    }
    
    #[derive(serde::Serialize)]
    struct ErrorEntry {
        message: String,
        r#type: String,
    }
    
    fn create_error_report(error: &dyn Error) -> ErrorReport {
        let mut errors = Vec::new();
        let mut current = error;
        
        loop {
            errors.push(ErrorEntry {
                message: current.to_string(),
                r#type: format!("{:?}", current.type_id()),
            });
            
            if let Some(source) = current.source() {
                current = source;
            } else {
                break;
            }
        }
        
        ErrorReport {
            timestamp: chrono::Local::now().to_rfc3339(),
            errors,
        }
    }
    
    let report = create_error_report(&test_error);
    println!("  错误报告包含 {} 个错误", report.errors.len());
    for (i, entry) in report.errors.iter().enumerate() {
        println!("    {}. [{}] {}", i + 1, entry.r#type, entry.message);
    }
}

// 为测试目的模拟 serde::Serialize
mod serde {
    pub trait Serialize {}
    
    impl Serialize for String {}
    impl<T: Serialize> Serialize for Vec<T> {}
}
```

#### 3.2.5 错误类型的文档注释

良好的文档注释对于错误类型特别重要：

```rust
// 示例 3.2.5: 错误类型的文档注释
//! 错误处理模块 - 定义应用程序的所有错误类型
//!
//! 本模块包含了应用程序中可能出现的各种错误类型，
//! 以及相关的处理函数和工具。

use std::error::Error;
use std::fmt;

/// 应用程序的主要错误类型。
///
/// 这个枚举包含了应用程序中可能出现的所有错误。
/// 每个变体都对应一种特定的错误情况，并携带了
/// 处理错误所需的信息。
///
/// # 示例
///
/// ```rust
/// use crate::errors::AppError;
///
/// // 创建错误
/// let error = AppError::Validation {
///     field: "email".to_string(),
///     message: "invalid format".to_string(),
/// };
///
/// // 处理错误
/// match error {
///     AppError::Validation { field, message } => {
///         println!("字段 {} 验证失败: {}", field, message);
///     }
///     _ => {}
/// }
/// ```
///
/// # 错误处理建议
///
/// 1. 使用 `match` 或 `if let` 处理特定错误
/// 2. 使用 `?` 运算符传播错误
/// 3. 在生产环境中记录错误日志
/// 4. 为用户提供友好的错误消息
#[derive(Debug, Clone)]
pub enum AppError {
    /// 输入输出错误。
    ///
    /// 当文件读写、网络操作等IO操作失败时返回此错误。
    /// 包含了底层的 `std::io::Error`。
    ///
    /// # 示例场景
    ///
    /// - 读取不存在的文件
    /// - 写入无权限的文件
    /// - 网络连接断开
    Io {
        /// 底层的IO错误
        source: std::io::Error,
        /// 操作上下文，用于更好地理解错误发生的位置
        context: String,
    },
    
    /// 配置解析错误。
    ///
    /// 当配置文件格式不正确或包含无效值时返回此错误。
    ///
    /// # 可能的原因
    ///
    /// 1. JSON/TOML/YAML 格式错误
    /// 2. 缺少必需的配置项
    /// 3. 配置值类型不匹配
    /// 4. 配置值超出有效范围
    Config {
        /// 配置文件路径
        path: String,
        /// 具体的错误描述
        reason: String,
        /// 有问题的配置行（如果可用）
        line: Option<u32>,
    },
    
    /// 数据验证错误。
    ///
    /// 当用户输入或数据不符合业务规则时返回此错误。
    /// 这个错误应该向用户显示，帮助他们修正输入。
    ///
    /// # 示例
    ///
    /// - 邮箱格式不正确
    /// - 密码太短
    /// - 年龄超出合理范围
    Validation {
        /// 验证失败的字段名
        field: String,
        /// 用户友好的错误消息
        message: String,
        /// 验证规则（用于调试）
        rule: String,
    },
    
    /// 网络请求错误。
    ///
    /// 当HTTP请求失败时返回此错误。
    /// 包含了状态码和可能的响应体。
    ///
    /// # HTTP 状态码处理
    ///
    /// - 4xx: 客户端错误，需要修正请求
    /// - 5xx: 服务器错误，需要重试或联系管理员
    Network {
        /// 请求的URL
        url: String,
        /// HTTP状态码
        status_code: u16,
        /// 响应体（如果有）
        response_body: Option<String>,
        /// 请求方法
        method: String,
    },
    
    /// 数据库操作错误。
    ///
    /// 当数据库查询或事务失败时返回此错误。
    ///
    /// # 常见情况
    ///
    /// - 连接池耗尽
    /// - SQL语法错误
    /// - 唯一约束冲突
    /// - 死锁
    Database {
        /// 数据库错误消息
        message: String,
        /// SQL语句（用于调试）
        sql: Option<String>,
        /// 错误代码（数据库特定）
        code: Option<String>,
    },
    
    /// 业务逻辑错误。
    ///
    /// 当违反业务规则时返回此错误。
    /// 这些错误通常需要特别的处理逻辑。
    ///
    /// # 与验证错误的区别
    ///
    /// - 验证错误：输入格式不正确
    /// - 业务逻辑错误：输入格式正确，但不符合业务规则
    BusinessLogic {
        /// 业务规则标识符
        rule_id: String,
        /// 错误描述
        message: String,
        /// 相关的业务对象ID
        entity_id: Option<String>,
    },
    
    /// 外部服务错误。
    ///
    /// 当调用第三方API失败时返回此错误。
    ///
    /// # 处理建议
    ///
    /// 1. 实现重试逻辑
    /// 2. 添加断路器模式
    /// 3. 提供降级方案
    ExternalService {
        /// 服务名称
        service: String,
        /// 错误描述
        message: String,
        /// 是否可重试
        retryable: bool,
        /// 建议的重试延迟（秒）
        retry_after: Option<u32>,
    },
    
    /// 身份验证/授权错误。
    ///
    /// 当用户认证失败或权限不足时返回此错误。
    Auth {
        /// 错误类型
        kind: AuthErrorKind,
        /// 用户标识符（如果知道）
        user_id: Option<String>,
        /// 操作需要的权限
        required_permission: Option<String>,
    },
}

/// 身份验证错误的具体类型。
///
/// 用于更精细地区分不同的认证失败原因。
#[derive(Debug, Clone, PartialEq)]
pub enum AuthErrorKind {
    /// 无效的凭证（用户名/密码错误）
    InvalidCredentials,
    /// 令牌已过期
    TokenExpired,
    /// 令牌无效
    InvalidToken,
    /// 权限不足
    InsufficientPermissions,
    /// 账户被锁定
    AccountLocked,
    /// 需要二次验证
    Requires2FA,
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            AppError::Io { source, context } => {
                write!(f, "IO错误: {} (上下文: {})", source, context)
            }
            AppError::Config { path, reason, line } => {
                if let Some(line_num) = line {
                    write!(f, "配置错误: {}:{} - {}", path, line_num, reason)
                } else {
                    write!(f, "配置错误: {} - {}", path, reason)
                }
            }
            AppError::Validation { field, message, .. } => {
                write!(f, "验证错误: {} - {}", field, message)
            }
            AppError::Network { url, status_code, .. } => {
                write!(f, "网络错误: {} (状态码: {})", url, status_code)
            }
            AppError::Database { message, .. } => {
                write!(f, "数据库错误: {}", message)
            }
            AppError::BusinessLogic { rule_id, message, .. } => {
                write!(f, "业务逻辑错误[{}]: {}", rule_id, message)
            }
            AppError::ExternalService { service, message, .. } => {
                write!(f, "外部服务错误[{}]: {}", service, message)
            }
            AppError::Auth { kind, user_id, .. } => {
                if let Some(uid) = user_id {
                    write!(f, "认证错误[{:?}]: 用户 {}", kind, uid)
                } else {
                    write!(f, "认证错误: {:?}", kind)
                }
            }
        }
    }
}

impl Error for AppError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            AppError::Io { source, .. } => Some(source),
            _ => None,
        }
    }
    
    /// 提供错误处理的建议。
    ///
    /// 这个方法返回针对当前错误的处理建议，
    /// 可以用于向用户显示或记录日志。
    fn provide_advice(&self) -> Option<String> {
        match self {
            AppError::Io { context, .. } => Some(format!(
                "请检查相关资源是否可用，然后重试操作：{}", 
                context
            )),
            
            AppError::Config { path, .. } => Some(format!(
                "请检查配置文件 {} 的格式和内容是否正确",
                path
            )),
            
            AppError::Validation { field, message, .. } => Some(format!(
                "请修正字段 '{}' 的值：{}",
                field, message
            )),
            
            AppError::Network { status_code, .. } => {
                let advice = match *status_code {
                    400 => "请检查请求参数是否正确",
                    401 => "请重新登录或检查认证信息",
                    403 => "您没有执行此操作的权限",
                    404 => "请求的资源不存在",
                    429 => "请求过于频繁，请稍后重试",
                    500..=599 => "服务器内部错误，请稍后重试",
                    _ => "请检查网络连接后重试",
                };
                Some(advice.to_string())
            }
            
            AppError::Database { .. } => Some(
                "数据库操作失败，请检查数据库连接和查询语句".to_string()
            ),
            
            AppError::BusinessLogic { .. } => Some(
                "操作违反业务规则，请检查输入或联系管理员".to_string()
            ),
            
            AppError::ExternalService { service, retryable, .. } => {
                if *retryable {
                    Some(format!("服务 {} 暂时不可用，请稍后重试", service))
                } else {
                    Some(format!("服务 {} 发生错误，请检查配置或联系支持", service))
                }
            }
            
            AppError::Auth { kind, .. } => {
                let advice = match kind {
                    AuthErrorKind::InvalidCredentials => 
                        "用户名或密码错误，请重新输入",
                    AuthErrorKind::TokenExpired => 
                        "登录已过期，请重新登录",
                    AuthErrorKind::InvalidToken => 
                        "无效的认证令牌，请重新登录",
                    AuthErrorKind::InsufficientPermissions => 
                        "权限不足，请联系管理员",
                    AuthErrorKind::AccountLocked => 
                        "账户已被锁定，请联系管理员",
                    AuthErrorKind::Requires2FA => 
                        "需要进行二次验证",
                };
                Some(advice.to_string())
            }
        }
    }
}

/// 创建配置错误的辅助函数。
///
/// 这个函数简化了配置错误的创建过程，
/// 自动提取错误的相关信息。
///
/// # 参数
///
/// * `path` - 配置文件的路径
/// * `error` - 底层解析错误
/// * `content` - 配置文件内容（可选，用于提取行号）
///
/// # 返回值
///
/// 返回一个配置错误的 `Result`。
///
/// # 示例
///
/// ```rust
/// use crate::errors::{config_error, AppError};
/// use std::fs;
///
/// fn load_config(path: &str) -> Result<(), AppError> {
///     let content = fs::read_to_string(path)
///         .map_err(|e| config_error(path, &e, None))?;
///     
///     // 解析配置...
///     Ok(())
/// }
/// ```
pub fn config_error(
    path: &str, 
    error: &dyn Error, 
    content: Option<&str>
) -> AppError {
    // 尝试从内容中提取行号（简化实现）
    let line = content.and_then(|c| {
        // 在实际实现中，这里会分析错误位置
        // 这里返回 None 作为示例
        None
    });
    
    AppError::Config {
        path: path.to_string(),
        reason: error.to_string(),
        line,
    }
}

/// 检查错误是否可恢复。
///
/// 可恢复错误表示操作可以重试或用户可以通过修正输入来解决问题。
/// 不可恢复错误通常表示系统级问题或数据损坏。
///
/// # 参数
///
/// * `error` - 要检查的错误
///
/// # 返回值
///
/// 如果错误可恢复则返回 `true`，否则返回 `false`。
///
/// # 示例
///
/// ```rust
/// use crate::errors::{is_recoverable, AppError};
///
/// let error = AppError::Validation {
///     field: "email".to_string(),
///     message: "invalid format".to_string(),
///     rule: "must contain @".to_string(),
/// };
///
/// assert!(is_recoverable(&error));  // 验证错误是可恢复的
/// ```
pub fn is_recoverable(error: &AppError) -> bool {
    match error {
        // 可恢复的错误
        AppError::Validation { .. }
        | AppError::Config { .. }
        | AppError::Network { .. }
        | AppError::Auth { .. }
        | AppError::ExternalService { retryable: true, .. } => true,
        
        // 可能不可恢复的错误
        AppError::Io { .. }
        | AppError::Database { .. }
        | AppError::BusinessLogic { .. }
        | AppError::ExternalService { retryable: false, .. } => false,
    }
}

/// 错误严重性级别。
///
/// 用于确定错误的处理优先级和日志级别。
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum ErrorSeverity {
    /// 低严重性：不影响主要功能，可以忽略或自动恢复
    Low,
    /// 中严重性：影响次要功能，需要记录但不需要立即处理
    Medium,
    /// 高严重性：影响主要功能，需要尽快处理
    High,
    /// 严重：导致服务不可用，需要立即处理
    Critical,
}

impl AppError {
    /// 获取错误的严重性级别。
    ///
    /// 这个信息可以用于：
    /// 1. 决定日志级别
    /// 2. 确定处理优先级
    /// 3. 发送告警
    ///
    /// # 返回值
    ///
    /// 错误的严重性级别。
    pub fn severity(&self) -> ErrorSeverity {
        match self {
            AppError::Validation { .. } => ErrorSeverity::Low,
            AppError::Config { .. } => ErrorSeverity::Medium,
            AppError::Network { .. } => ErrorSeverity::Medium,
            AppError::Auth { .. } => ErrorSeverity::Medium,
            AppError::ExternalService { .. } => ErrorSeverity::Medium,
            AppError::Io { .. } => ErrorSeverity::High,
            AppError::Database { .. } => ErrorSeverity::High,
            AppError::BusinessLogic { .. } => ErrorSeverity::High,
        }
    }
    
    /// 获取错误的唯一标识符。
    ///
    /// 这个标识符可以用于：
    /// 1. 错误分类和统计
    /// 2. 创建错误文档链接
    /// 3. 多语言错误消息查找
    ///
    /// # 返回值
    ///
    /// 错误的唯一标识符字符串。
    pub fn error_code(&self) -> String {
        match self {
            AppError::Io { .. } => "ERR-IO-001".to_string(),
            AppError::Config { .. } => "ERR-CFG-001".to_string(),
            AppError::Validation { .. } => "ERR-VAL-001".to_string(),
            AppError::Network { .. } => "ERR-NET-001".to_string(),
            AppError::Database { .. } => "ERR-DB-001".to_string(),
            AppError::BusinessLogic { .. } => "ERR-BIZ-001".to_string(),
            AppError::ExternalService { .. } => "ERR-EXT-001".to_string(),
            AppError::Auth { kind, .. } => match kind {
                AuthErrorKind::InvalidCredentials => "ERR-AUTH-001".to_string(),
                AuthErrorKind::TokenExpired => "ERR-AUTH-002".to_string(),
                AuthErrorKind::InvalidToken => "ERR-AUTH-003".to_string(),
                AuthErrorKind::InsufficientPermissions => "ERR-AUTH-004".to_string(),
                AuthErrorKind::AccountLocked => "ERR-AUTH-005".to_string(),
                AuthErrorKind::Requires2FA => "ERR-AUTH-006".to_string(),
            },
        }
    }
}

fn main() {
    println!("=== 错误类型文档示例 ===\n");
    
    // 1. 创建各种错误示例
    let errors = vec![
        AppError::Io {
            source: std::io::Error::new(
                std::io::ErrorKind::NotFound,
                "文件不存在"
            ),
            context: "读取用户配置文件".to_string(),
        },
        AppError::Config {
            path: "/etc/app/config.toml".to_string(),
            reason: "无效的TOML格式".to_string(),
            line: Some(42),
        },
        AppError::Validation {
            field: "email".to_string(),
            message: "邮箱格式不正确".to_string(),
            rule: "必须包含@符号".to_string(),
        },
        AppError::Network {
            url: "https://api.example.com/users".to_string(),
            status_code: 404,
            response_body: Some("{\"error\":\"Not found\"}".to_string()),
            method: "GET".to_string(),
        },
        AppError::Auth {
            kind: AuthErrorKind::InvalidCredentials,
            user_id: Some("user123".to_string()),
            required_permission: None,
        },
    ];
    
    // 2. 显示错误信息
    for (i, error) in errors.iter().enumerate() {
        println!("错误 {}:", i + 1);
        println!("  显示: {}", error);
        println!("  错误码: {}", error.error_code());
        println!("  严重性: {:?}", error.severity());
        println!("  可恢复: {}", is_recoverable(error));
        
        if let Some(advice) = error.provide_advice() {
            println!("  建议: {}", advice);
        }
        
        if let Some(source) = error.source() {
            println!("  原因: {}", source);
        }
        
        println!();
    }
    
    // 3. 使用辅助函数
    println!("使用辅助函数创建配置错误:");
    let io_error = std::io::Error::new(
        std::io::ErrorKind::InvalidData,
        "无效的UTF-8序列"
    );
    
    let config_content = r#"
        [database]
        host = "localhost"
        port = 5432
        username = "admin"
        # 这里有一个无效的UTF-8字符
    "#;
    
    let config_err = config_error(
        "config.toml",
        &io_error,
        Some(config_content)
    );
    
    println!("创建的配置错误: {}", config_err);
    
    // 4. 文档生成示例
    println!("\n文档注释会被 rustdoc 提取:");
    println!("运行 `cargo doc --open` 查看生成的文档");
    
    // 5. 测试文档中的示例代码
    println!("\n测试文档中的示例代码:");
    
    // 从文档注释中复制的示例
    let error = AppError::Validation {
        field: "email".to_string(),
        message: "invalid format".to_string(),
        rule: "must contain @".to_string(),
    };
    
    // 处理错误
    match error {
        AppError::Validation { field, message, .. } => {
            println!("字段 {} 验证失败: {}", field, message);
        }
        _ => {}
    }
}

// 模块级文档测试
#[cfg(test)]
mod tests {
    use super::*;
    
    /// 测试错误严重性计算。
    #[test]
    fn test_error_severity() {
        let validation_error = AppError::Validation {
            field: "test".to_string(),
            message: "test".to_string(),
            rule: "test".to_string(),
        };
        
        assert_eq!(validation_error.severity(), ErrorSeverity::Low);
        
        let io_error = AppError::Io {
            source: std::io::Error::new(std::io::ErrorKind::Other, "test"),
            context: "test".to_string(),
        };
        
        assert_eq!(io_error.severity(), ErrorSeverity::High);
    }
    
    /// 测试错误是否可恢复。
    #[test]
    fn test_recoverable_errors() {
        let recoverable = AppError::Validation {
            field: "email".to_string(),
            message: "invalid".to_string(),
            rule: "rule".to_string(),
        };
        
        assert!(is_recoverable(&recoverable));
        
        let unrecoverable = AppError::Database {
            message: "connection failed".to_string(),
            sql: None,
            code: None,
        };
        
        assert!(!is_recoverable(&unrecoverable));
    }
    
    /// 测试错误码生成。
    #[test]
    fn test_error_codes() {
        let io_error = AppError::Io {
            source: std::io::Error::new(std::io::ErrorKind::Other, "test"),
            context: "test".to_string(),
        };
        
        assert_eq!(io_error.error_code(), "ERR-IO-001");
        
        let auth_error = AppError::Auth {
            kind: AuthErrorKind::TokenExpired,
            user_id: None,
            required_permission: None,
        };
        
        assert_eq!(auth_error.error_code(), "ERR-AUTH-002");
    }
}
```

### 3.3 错误转换与传播

#### 3.3.1 From trait 实现错误转换

`From` trait 是实现错误类型转换的关键，它允许使用 `?` 运算符自动转换错误类型：

```rust
// 示例 3.3.1: From trait 实现错误转换
use std::error::Error;
use std::fmt;
use std::io;
use std::num::ParseIntError;

// 模块特定的错误类型
mod parser {
    use super::*;
    
    #[derive(Debug)]
    pub enum Error {
        Io(io::Error),
        Parse(ParseIntError),
        InvalidFormat(String),
    }
    
    impl fmt::Display for Error {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            match self {
                Error::Io(e) => write!(f, "IO错误: {}", e),
                Error::Parse(e) => write!(f, "解析错误: {}", e),
                Error::InvalidFormat(msg) => write!(f, "格式错误: {}", msg),
            }
        }
    }
    
    impl std::error::Error for Error {
        fn source(&self) -> Option<&(dyn Error + 'static)> {
            match self {
                Error::Io(e) => Some(e),
                Error::Parse(e) => Some(e),
                _ => None,
            }
        }
    }
    
    // 实现 From trait 以便自动转换
    impl From<io::Error> for Error {
        fn from(error: io::Error) -> Self {
            Error::Io(error)
        }
    }
    
    impl From<ParseIntError> for Error {
        fn from(error: ParseIntError) -> Self {
            Error::Parse(error)
        }
    }
    
    pub fn parse_file(path: &str) -> Result<Vec<i32>, Error> {
        // 使用 ? 自动转换 io::Error 到 parser::Error
        let content = std::fs::read_to_string(path)?;
        
        let mut numbers = Vec::new();
        for line in content.lines() {
            // 使用 ? 自动转换 ParseIntError 到 parser::Error
            let num = line.parse::<i32>()?;
            numbers.push(num);
        }
        
        if numbers.is_empty() {
            return Err(Error::InvalidFormat("文件为空".to_string()));
        }
        
        Ok(numbers)
    }
}

// 应用程序级别的错误类型
mod app {
    use super::*;
    
    #[derive(Debug)]
    pub enum Error {
        Parser(parser::Error),
        Validation(String),
        BusinessLogic(String),
        Network(String),
    }
    
    impl fmt::Display for Error {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            match self {
                Error::Parser(e) => write!(f, "解析器错误: {}", e),
                Error::Validation(msg) => write!(f, "验证错误: {}", msg),
                Error::BusinessLogic(msg) => write!(f, "业务逻辑错误: {}", msg),
                Error::Network(msg) => write!(f, "网络错误: {}", msg),
            }
        }
    }
    
    impl std::error::Error for Error {
        fn source(&self) -> Option<&(dyn Error + 'static)> {
            match self {
                Error::Parser(e) => Some(e),
                _ => None,
            }
        }
    }
    
    // 实现 From trait 链
    impl From<parser::Error> for Error {
        fn from(error: parser::Error) -> Self {
            Error::Parser(error)
        }
    }
    
    // 从底层错误直接转换
    impl From<io::Error> for Error {
        fn from(error: io::Error) -> Self {
            Error::Parser(parser::Error::from(error))
        }
    }
    
    impl From<ParseIntError> for Error {
        fn from(error: ParseIntError) -> Self {
            Error::Parser(parser::Error::from(error))
        }
    }
    
    pub fn process_data_file(path: &str) -> Result<Vec<i32>, Error> {
        // 直接使用 ?，会自动通过 From trait 链转换
        let numbers = parser::parse_file(path)?;
        
        // 验证数据
        for &num in &numbers {
            if num < 0 {
                return Err(Error::Validation(
                    format!("发现负数: {}", num)
                ));
            }
            
            if num > 1000 {
                return Err(Error::BusinessLogic(
                    format!("数值 {} 超出业务范围", num)
                ));
            }
        }
        
        Ok(numbers)
    }
}

// 更复杂的转换场景
mod advanced {
    use super::*;
    
    // 数据库模块错误
    #[derive(Debug)]
    pub enum DbError {
        ConnectionFailed(io::Error),
        QueryFailed(String),
        TransactionFailed,
    }
    
    impl fmt::Display for DbError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            match self {
                DbError::ConnectionFailed(e) => write!(f, "数据库连接失败: {}", e),
                DbError::QueryFailed(msg) => write!(f, "查询失败: {}", msg),
                DbError::TransactionFailed => write!(f, "事务失败"),
            }
        }
    }
    
    impl std::error::Error for DbError {
        fn source(&self) -> Option<&(dyn Error + 'static)> {
            match self {
                DbError::ConnectionFailed(e) => Some(e),
                _ => None,
            }
        }
    }
    
    impl From<io::Error> for DbError {
        fn from(error: io::Error) -> Self {
            DbError::ConnectionFailed(error)
        }
    }
    
    // API 模块错误
    #[derive(Debug)]
    pub enum ApiError {
        Db(DbError),
        Http(u16),  // HTTP 状态码
        Timeout,
    }
    
    impl fmt::Display for ApiError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            match self {
                ApiError::Db(e) => write!(f, "数据库错误: {}", e),
                ApiError::Http(code) => write!(f, "HTTP错误: 状态码 {}", code),
                ApiError::Timeout => write!(f, "请求超时"),
            }
        }
    }
    
    impl std::error::Error for ApiError {
        fn source(&self) -> Option<&(dyn Error + 'static)> {
            match self {
                ApiError::Db(e) => Some(e),
                _ => None,
            }
        }
    }
    
    impl From<DbError> for ApiError {
        fn from(error: DbError) -> Self {
            ApiError::Db(error)
        }
    }
    
    // 从底层错误直接转换到顶层错误
    impl From<io::Error> for ApiError {
        fn from(error: io::Error) -> Self {
            ApiError::Db(DbError::from(error))
        }
    }
    
    // 模拟 API 函数
    pub fn fetch_user_data(user_id: i32) -> Result<String, ApiError> {
        // 模拟数据库操作
        let db_result: Result<(), DbError> = if user_id < 0 {
            Err(DbError::QueryFailed("无效的用户ID".to_string()))
        } else {
            // 模拟 IO 错误
            let io_result: Result<(), io::Error> = 
                Err(io::Error::new(io::ErrorKind::Other, "连接断开"));
            
            // 使用 ? 转换 io::Error -> DbError -> ApiError
            io_result?;
            
            Ok(())
        };
        
        // 使用 ? 转换 DbError -> ApiError
        db_result?;
        
        Ok(format!("用户 {} 的数据", user_id))
    }
}

fn main() {
    println!("=== From trait 错误转换示例 ===\n");
    
    // 1. 简单的转换链
    println!("1. 简单的转换链示例:");
    
    // 创建测试文件
    let test_cases = [
        ("valid.txt", "10\n20\n30"),
        ("invalid.txt", "10\ntwenty\n30"),
        ("negative.txt", "-5\n10\n20"),
        ("large.txt", "10\n2000\n30"),
        ("missing.txt", ""),  // 文件不存在
    ];
    
    for (filename, content) in test_cases {
        if !content.is_empty() {
            let _ = std::fs::write(filename, content);
        }
        
        println!("\n处理文件: {}", filename);
        match app::process_data_file(filename) {
            Ok(numbers) => {
                println!("  成功: {:?}", numbers);
            }
            Err(e) => {
                println!("  失败: {}", e);
                
                // 遍历错误链
                let mut source = e.source();
                let mut depth = 1;
                while let Some(s) = source {
                    println!("    ↓ 原因{}: {}", depth, s);
                    source = s.source();
                    depth += 1;
                }
            }
        }
        
        // 清理
        if !content.is_empty() {
            let _ = std::fs::remove_file(filename);
        }
    }
    
    // 2. 复杂的转换链
    println!("\n2. 复杂的转换链示例:");
    
    let test_users = [-1, 1, 2];
    
    for user_id in test_users {
        println!("\n获取用户 {} 的数据:", user_id);
        match advanced::fetch_user_data(user_id) {
            Ok(data) => println!("  成功: {}", data),
            Err(e) => {
                println!("  失败: {}", e);
                
                // 显示完整的错误链
                let mut current: &dyn Error = &e;
                let mut chain = Vec::new();
                
                loop {
                    chain.push(current.to_string());
                    
                    if let Some(source) = current.source() {
                        current = source;
                    } else {
                        break;
                    }
                }
                
                println!("  错误链:");
                for (i, error) in chain.iter().enumerate() {
                    println!("    {}. {}", i + 1, error);
                }
            }
        }
    }
    
    // 3. From trait 的自动转换
    println!("\n3. From trait 的自动转换:");
    
    fn demonstrate_automatic_conversion() -> Result<(), app::Error> {
        // 这些都会自动转换
        
        // io::Error -> app::Error
        let _ = std::fs::read_to_string("nonexistent.txt")?;
        
        // ParseIntError -> app::Error  
        let _ = "not_a_number".parse::<i32>()?;
        
        // parser::Error -> app::Error
        let _ = parser::parse_file("missing.txt")?;
        
        Ok(())
    }
    
    match demonstrate_automatic_conversion() {
        Ok(_) => println!("  没有错误（这不应该发生）"),
        Err(e) => {
            println!("  自动转换错误: {}", e);
            println!("  错误类型: {:?}", e);
        }
    }
    
    // 4. 自定义转换逻辑
    println!("\n4. 自定义转换逻辑:");
    
    #[derive(Debug)]
    enum CustomError {
        Simple(String),
        Complex { code: u32, message: String },
    }
    
    impl fmt::Display for CustomError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            match self {
                CustomError::Simple(msg) => write!(f, "简单错误: {}", msg),
                CustomError::Complex { code, message } => 
                    write!(f, "复杂错误[{}]: {}", code, message),
            }
        }
    }
    
    impl std::error::Error for CustomError {}
    
    // 带有条件的 From 实现
    impl From<io::Error> for CustomError {
        fn from(error: io::Error) -> Self {
            match error.kind() {
                io::ErrorKind::NotFound => 
                    CustomError::Simple("文件未找到".to_string()),
                io::ErrorKind::PermissionDenied => 
                    CustomError::Complex { 
                        code: 403, 
                        message: "权限被拒绝".to_string() 
                    },
                _ => CustomError::Simple(error.to_string()),
            }
        }
    }
    
    // 测试自定义转换
    let io_errors = [
        io::Error::new(io::ErrorKind::NotFound, "file.txt"),
        io::Error::new(io::ErrorKind::PermissionDenied, "/root/file"),
        io::Error::new(io::ErrorKind::Other, "其他错误"),
    ];
    
    for io_error in io_errors {
        let custom_error: CustomError = io_error.into();
        println!("  IO错误转换: {}", custom_error);
    }
    
    // 5. 转换链的循环依赖问题
    println!("\n5. 避免转换链的循环依赖:");
    
    mod safe_conversion {
        use super::*;
        
        #[derive(Debug)]
        pub enum ErrorA {
            Io(io::Error),
            Other(String),
        }
        
        #[derive(Debug)]
        pub enum ErrorB {
            A(ErrorA),
            Network(String),
        }
        
        // 安全的方式：只实现必要的转换
        impl From<io::Error> for ErrorA {
            fn from(error: io::Error) -> Self {
                ErrorA::Io(error)
            }
        }
        
        impl From<ErrorA> for ErrorB {
            fn from(error: ErrorA) -> Self {
                ErrorB::A(error)
            }
        }
        
        // 不实现 From<ErrorB> for ErrorA 以避免循环
        // impl From<ErrorB> for ErrorA { ... } // ❌ 这会导致循环
        
        pub fn safe_function() -> Result<(), ErrorB> {
            // 只能从 ErrorA 转换到 ErrorB，不能反过来
            let a_result: Result<(), ErrorA> = 
                Err(ErrorA::Io(io::Error::new(io::ErrorKind::Other, "test")));
            
            // 这是安全的
            a_result?;
            
            Ok(())
        }
    }
    
    match safe_conversion::safe_function() {
        Ok(_) => println!("  安全转换成功"),
        Err(e) => println!("  安全转换错误: {:?}", e),
    }
}

// 为测试实现的辅助代码
impl parser::Error {
    // 为了示例的完整性
}
```

#### 3.3.2 自动错误类型转换

`?` 运算符结合 `From` trait 实现了强大的自动错误类型转换：

```rust
// 示例 3.3.2: 自动错误类型转换
use std::error::Error;
use std::fmt;
use std::io;

// 模拟网络错误
#[derive(Debug)]
struct NetworkError {
    url: String,
    status: u16,
    message: String,
}

impl fmt::Display for NetworkError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "网络错误: {} (状态码: {}) - {}", 
               self.url, self.status, self.message)
    }
}

impl Error for NetworkError {}

// 模拟数据库错误
#[derive(Debug)]
struct DatabaseError {
    operation: String,
    sql_state: String,
    detail: String,
}

impl fmt::Display for DatabaseError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "数据库错误: {} - {} ({})", 
               self.operation, self.detail, self.sql_state)
    }
}

impl Error for DatabaseError {}

// 模拟验证错误
#[derive(Debug)]
struct ValidationError {
    field: String,
    rule: String,
    value: String,
}

impl fmt::Display for ValidationError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "验证错误: 字段 '{}' 的值 '{}' 违反规则 '{}'", 
               self.field, self.value, self.rule)
    }
}

impl Error for ValidationError {}

// 应用程序级别的统一错误类型
#[derive(Debug)]
enum AppError {
    // 直接包装各种错误
    Io(io::Error),
    Network(NetworkError),
    Database(DatabaseError),
    Validation(ValidationError),
    
    // 应用程序特有的错误
    Configuration(String),
    BusinessLogic(String),
    
    // 带有上下文的错误
    Context {
        context: String,
        source: Box<dyn Error>,
    },
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            AppError::Io(e) => write!(f, "IO错误: {}", e),
            AppError::Network(e) => write!(f, "{}", e),
            AppError::Database(e) => write!(f, "{}", e),
            AppError::Validation(e) => write!(f, "{}", e),
            AppError::Configuration(msg) => write!(f, "配置错误: {}", msg),
            AppError::BusinessLogic(msg) => write!(f, "业务逻辑错误: {}", msg),
            AppError::Context { context, source } => 
                write!(f, "{}: {}", context, source),
        }
    }
}

impl Error for AppError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            AppError::Io(e) => Some(e),
            AppError::Network(e) => Some(e),
            AppError::Database(e) => Some(e),
            AppError::Validation(e) => Some(e),
            AppError::Context { source, .. } => Some(source.as_ref()),
            _ => None,
        }
    }
}

// 关键部分：实现 From trait 来自动转换
impl From<io::Error> for AppError {
    fn from(error: io::Error) -> Self {
        AppError::Io(error)
    }
}

impl From<NetworkError> for AppError {
    fn from(error: NetworkError) -> Self {
        AppError::Network(error)
    }
}

impl From<DatabaseError> for AppError {
    fn from(error: DatabaseError) -> Self {
        AppError::Database(error)
    }
}

impl From<ValidationError> for AppError {
    fn from(error: ValidationError) -> Self {
        AppError::Validation(error)
    }
}

// 模拟一些会返回不同类型错误的函数
fn fetch_from_network(url: &str) -> Result<String, NetworkError> {
    if url.contains("error") {
        Err(NetworkError {
            url: url.to_string(),
            status: 500,
            message: "模拟网络错误".to_string(),
        })
    } else {
        Ok(format!("来自 {} 的数据", url))
    }
}

fn query_database(query: &str) -> Result<String, DatabaseError> {
    if query.contains("DROP") {
        Err(DatabaseError {
            operation: "执行查询".to_string(),
            sql_state: "42501".to_string(),  // 权限被拒绝
            detail: "不允许执行DROP语句".to_string(),
        })
    } else {
        Ok(format!("查询结果: {}", query))
    }
}

fn validate_input(input: &str) -> Result<(), ValidationError> {
    if input.is_empty() {
        Err(ValidationError {
            field: "input".to_string(),
            rule: "非空".to_string(),
            value: "空字符串".to_string(),
        })
    } else {
        Ok(())
    }
}

fn read_config_file(path: &str) -> Result<String, io::Error> {
    if path.contains("missing") {
        Err(io::Error::new(
            io::ErrorKind::NotFound,
            "配置文件不存在"
        ))
    } else {
        Ok("配置内容".to_string())
    }
}

// 使用自动错误类型转换的高层函数
fn complex_operation(config_path: &str, user_input: &str) -> Result<String, AppError> {
    // 所有这些 ? 运算符都会自动转换错误类型
    
    // io::Error -> AppError
    let config = read_config_file(config_path)?;
    println!("读取配置: {}", config);
    
    // ValidationError -> AppError
    validate_input(user_input)?;
    println!("输入验证通过: {}", user_input);
    
    // NetworkError -> AppError
    let network_data = fetch_from_network("https://api.example.com/data")?;
    println!("获取网络数据: {}", network_data);
    
    // DatabaseError -> AppError
    let db_result = query_database("SELECT * FROM users")?;
    println!("查询数据库: {}", db_result);
    
    // 如果一切顺利，返回结果
    Ok(format!("操作成功: {} + {} + {}", 
               config, network_data, db_result))
}

// 添加错误上下文的辅助函数
fn with_context<T, E: Error + 'static>(result: Result<T, E>, context: &str) -> Result<T, AppError> {
    result.map_err(|e| AppError::Context {
        context: context.to_string(),
        source: Box::new(e),
    })
}

// 使用错误上下文的例子
fn process_with_context() -> Result<String, AppError> {
    // 使用 with_context 添加错误上下文
    let config = with_context(
        read_config_file("config.txt"),
        "读取配置文件时"
    )?;
    
    let data = with_context(
        fetch_from_network("https://api.example.com/api"),
        "调用API时"
    )?;
    
    Ok(format!("配置: {}, 数据: {}", config, data))
}

// 错误转换的另一种模式：使用 map_err
fn process_with_map_err() -> Result<String, AppError> {
    // 使用 map_err 进行更灵活的错误转换
    let config = read_config_file("config.txt")
        .map_err(|e| AppError::Configuration(format!("配置文件错误: {}", e)))?;
    
    let data = fetch_from_network("https://api.example.com/data")
        .map_err(|e| {
            AppError::BusinessLogic(format!(
                "无法获取所需数据: {}", e
            ))
        })?;
    
    Ok(format!("结果: {} + {}", config, data))
}

fn main() {
    println!("=== 自动错误类型转换示例 ===\n");
    
    // 1. 演示自动错误转换
    println!("1. 自动错误转换演示:");
    
    let test_cases = [
        ("valid_config.txt", "正常输入"),
        ("missing_config.txt", "正常输入"),
        ("valid_config.txt", ""),  // 空输入
        ("config_with_error.txt", "正常输入"),
    ];
    
    for (config_path, user_input) in test_cases {
        println!("\n测试: 配置={}, 输入={}", config_path, user_input);
        
        match complex_operation(config_path, user_input) {
            Ok(result) => println!("  成功: {}", result),
            Err(e) => {
                println!("  失败: {}", e);
                
                // 显示错误链
                let mut depth = 1;
                let mut current = &e as &dyn Error;
                
                while let Some(source) = current.source() {
                    println!("    ↓ 原因{}: {}", depth, source);
                    current = source;
                    depth += 1;
                }
                
                // 根据错误类型采取不同行动
                match e {
                    AppError::Io(_) => println!("  行动: 检查文件系统和权限"),
                    AppError::Network(_) => println!("  行动: 检查网络连接和API状态"),
                    AppError::Database(_) => println!("  行动: 检查数据库连接和查询"),
                    AppError::Validation(_) => println!("  行动: 提示用户修正输入"),
                    AppError::Configuration(_) => println!("  行动: 检查配置文件"),
                    AppError::BusinessLogic(_) => println!("  行动: 记录日志并通知管理员"),
                    AppError::Context { context, .. } => 
                        println!("  行动: 关注上下文: {}", context),
                }
            }
        }
    }
    
    // 2. 错误上下文演示
    println!("\n2. 错误上下文演示:");
    
    match process_with_context() {
        Ok(result) => println!("  成功: {}", result),
        Err(e) => {
            println!("  失败: {}", e);
            if let AppError::Context { context, source } = &e {
                println!("  上下文: {}", context);
                println!("  底层错误: {}", source);
            }
        }
    }
    
    // 3. map_err 演示
    println!("\n3. map_err 演示:");
    
    match process_with_map_err() {
        Ok(result) => println!("  成功: {}", result),
        Err(e) => {
            println!("  失败: {}", e);
            // 注意：这里使用了 map_err 转换，所以错误链可能不同
        }
    }
    
    // 4. ? 运算符的转换机制
    println!("\n4. ? 运算符的转换机制:");
    
    fn demonstrate_question_mark() -> Result<(), AppError> {
        // 这些调用展示了 ? 如何自动转换错误
        
        // 情况1: 直接匹配的错误类型
        let io_result: Result<(), io::Error> = 
            Err(io::Error::new(io::ErrorKind::Other, "测试"));
        io_result?;  // io::Error -> AppError (通过 From<io::Error>)
        
        // 情况2: 多层转换
        let network_result: Result<(), NetworkError> = 
            Err(NetworkError {
                url: "test".to_string(),
                status: 500,
                message: "测试".to_string(),
            });
        network_result?;  // NetworkError -> AppError (通过 From<NetworkError>)
        
        // 情况3: 使用 map_err 配合 ?
        let string_result: Result<(), String> = 
            Err("字符串错误".to_string());
        
        // 需要手动转换，因为没有实现 From<String>
        string_result
            .map_err(|s| AppError::BusinessLogic(s))?;
        
        Ok(())
    }
    
    match demonstrate_question_mark() {
        Ok(_) => println!("  没有错误（这不应该发生）"),
        Err(e) => {
            println!("  捕获错误: {}", e);
            println!("  错误类型: {}", 
                match e {
                    AppError::Io(_) => "IO错误",
                    AppError::Network(_) => "网络错误",
                    AppError::Database(_) => "数据库错误",
                    AppError::Validation(_) => "验证错误",
                    AppError::Configuration(_) => "配置错误",
                    AppError::BusinessLogic(_) => "业务逻辑错误",
                    AppError::Context { .. } => "上下文错误",
                }
            );
        }
    }
    
    // 5. 转换性能考虑
    println!("\n5. 转换性能考虑:");
    
    // 测试转换的开销
    use std::time::Instant;
    
    fn test_conversion_overhead() {
        let start = Instant::now();
        let mut count = 0;
        
        for _ in 0..100_000 {
            let io_error = io::Error::new(io::ErrorKind::Other, "test");
            let _: AppError = io_error.into();  // 转换
            count += 1;
        }
        
        let duration = start.elapsed();
        println!("  转换 {} 次耗时: {:?}", count, duration);
        println!("  平均每次转换: {:?}", duration / count);
    }
    
    test_conversion_overhead();
    
    // 6. 转换表总结
    println!("\n6. 错误转换表总结:");
    
    println!("  原始错误类型 -> 目标错误类型");
    println!("  -----------------------------");
    println!("  io::Error       -> AppError::Io");
    println!("  NetworkError    -> AppError::Network");
    println!("  DatabaseError   -> AppError::Database");
    println!("  ValidationError -> AppError::Validation");
    println!("  String          -> 需要手动转换");
    println!("  &str            -> 需要手动转换");
    println!("  Box<dyn Error>  -> 可以向下转型或包装");
}

// 为测试添加的额外实现
impl Clone for NetworkError {
    fn clone(&self) -> Self {
        NetworkError {
            url: self.url.clone(),
            status: self.status,
            message: self.message.clone(),
        }
    }
}

impl Clone for DatabaseError {
    fn clone(&self) -> Self {
        DatabaseError {
            operation: self.operation.clone(),
            sql_state: self.sql_state.clone(),
            detail: self.detail.clone(),
        }
    }
}

impl Clone for ValidationError {
    fn clone(&self) -> Self {
        ValidationError {
            field: self.field.clone(),
            rule: self.rule.clone(),
            value: self.value.clone(),
        }
    }
}

impl Clone for AppError {
    fn clone(&self) -> Self {
        match self {
            AppError::Io(e) => AppError::Io(io::Error::new(e.kind(), e.to_string())),
            AppError::Network(e) => AppError::Network(e.clone()),
            AppError::Database(e) => AppError::Database(e.clone()),
            AppError::Validation(e) => AppError::Validation(e.clone()),
            AppError::Configuration(msg) => AppError::Configuration(msg.clone()),
            AppError::BusinessLogic(msg) => AppError::BusinessLogic(msg.clone()),
            AppError::Context { context, source } => {
                // 注意：这里简化处理，实际中 Box<dyn Error> 可能无法克隆
                AppError::Configuration(format!("{}: [无法克隆的源错误]", context))
            }
        }
    }
}
```

### 3.3.3 错误包装（Error Wrapping）

错误包装是将底层错误包装在更高层次的错误类型中，同时保留原始错误信息的技术：

```rust
// 示例 3.3.3: 错误包装（Error Wrapping）
use std::error::Error;
use std::fmt;
use std::io;

// 基础错误类型
#[derive(Debug)]
enum BaseError {
    Io(io::Error),
    Parse(String),
    Network(String),
}

impl fmt::Display for BaseError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            BaseError::Io(e) => write!(f, "IO错误: {}", e),
            BaseError::Parse(msg) => write!(f, "解析错误: {}", msg),
            BaseError::Network(msg) => write!(f, "网络错误: {}", msg),
        }
    }
}

impl Error for BaseError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            BaseError::Io(e) => Some(e),
            _ => None,
        }
    }
}

// 错误包装器：添加上下文信息
#[derive(Debug)]
struct WrappedError {
    context: String,          // 包装的上下文
    inner: Box<dyn Error>,    // 被包装的错误
    timestamp: String,        // 额外信息
}

impl fmt::Display for WrappedError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{}: {}", self.context, self.inner)
    }
}

impl Error for WrappedError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        Some(self.inner.as_ref())
    }
}

// 自动包装的 trait
trait WrapError<T, E> {
    fn wrap(self, context: &str) -> Result<T, WrappedError>;
}

impl<T, E: Error + 'static> WrapError<T, E> for Result<T, E> {
    fn wrap(self, context: &str) -> Result<T, WrappedError> {
        self.map_err(|e| WrappedError {
            context: context.to_string(),
            inner: Box::new(e),
            timestamp: chrono::Local::now().to_rfc3339(),
        })
    }
}

// 带层级的错误包装
#[derive(Debug)]
struct LayeredError {
    layer: String,           // 当前层级
    inner: Box<dyn Error>,   // 下层错误
    extra_info: String,      // 层级特有信息
}

impl fmt::Display for LayeredError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "[{}层] {} - 额外信息: {}", 
               self.layer, self.inner, self.extra_info)
    }
}

impl Error for LayeredError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        Some(self.inner.as_ref())
    }
}

// 创建多层包装的错误
fn create_layered_error() -> LayeredError {
    // 最底层错误
    let io_error = io::Error::new(
        io::ErrorKind::NotFound,
        "文件 config.json 不存在"
    );
    
    let base_error = BaseError::Io(io_error);
    
    // 第一层包装
    let layer1 = LayeredError {
        layer: "配置".to_string(),
        inner: Box::new(base_error),
        extra_info: "尝试从默认路径加载".to_string(),
    };
    
    // 第二层包装
    let layer2 = LayeredError {
        layer: "初始化".to_string(),
        inner: Box::new(layer1),
        extra_info: "应用程序启动阶段".to_string(),
    };
    
    // 第三层包装
    LayeredError {
        layer: "应用程序".to_string(),
        inner: Box::new(layer2),
        extra_info: "用户 alice 的操作".to_string(),
    }
}

// 实际应用：文件处理管道
fn process_file_pipeline(path: &str) -> Result<String, WrappedError> {
    // 每个步骤都可能失败，并包装错误
    
    // 步骤1: 读取文件
    let content = std::fs::read_to_string(path)
        .wrap("读取文件时")?;
    
    // 步骤2: 解析内容
    let parsed = parse_content(&content)
        .wrap("解析内容时")?;
    
    // 步骤3: 验证数据
    validate_data(&parsed)
        .wrap("验证数据时")?;
    
    Ok(parsed)
}

fn parse_content(content: &str) -> Result<String, BaseError> {
    if content.is_empty() {
        return Err(BaseError::Parse("内容为空".to_string()));
    }
    
    // 模拟解析逻辑
    Ok(content.to_uppercase())
}

fn validate_data(data: &str) -> Result<(), BaseError> {
    if data.len() > 1000 {
        return Err(BaseError::Parse("数据太长".to_string()));
    }
    
    Ok(())
}

// 智能错误包装：根据错误类型添加不同的上下文
#[derive(Debug)]
struct SmartWrappedError {
    operation: String,
    resource: String,
    error_type: String,
    inner: Box<dyn Error>,
}

impl fmt::Display for SmartWrappedError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "在{} {} 时发生{}错误: {}", 
               self.operation, self.resource, self.error_type, self.inner)
    }
}

impl Error for SmartWrappedError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        Some(self.inner.as_ref())
    }
}

trait SmartWrap<T, E> {
    fn smart_wrap(self, operation: &str, resource: &str) -> Result<T, SmartWrappedError>;
}

impl<T, E: Error + 'static> SmartWrap<T, E> for Result<T, E> {
    fn smart_wrap(self, operation: &str, resource: &str) -> Result<T, SmartWrappedError> {
        self.map_err(|e| {
            let error_type = if e.is::<io::Error>() {
                "IO"
            } else if e.is::<BaseError>() {
                "基础"
            } else {
                "未知"
            }.to_string();
            
            SmartWrappedError {
                operation: operation.to_string(),
                resource: resource.to_string(),
                error_type,
                inner: Box::new(e),
            }
        })
    }
}

// 错误包装的性能优化版本（避免堆分配）
#[derive(Debug)]
enum OptimizedError {
    Io(io::Error),
    Parse(String),
    // 不使用 Box，直接内联常见的错误类型
}

impl fmt::Display for OptimizedError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            OptimizedError::Io(e) => write!(f, "IO错误: {}", e),
            OptimizedError::Parse(msg) => write!(f, "解析错误: {}", msg),
        }
    }
}

impl Error for OptimizedError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            OptimizedError::Io(e) => Some(e),
            _ => None,
        }
    }
}

// 使用泛型避免动态分发
#[derive(Debug)]
struct GenericWrappedError<E: Error> {
    context: String,
    inner: E,  // 静态类型，无动态分配
}

impl<E: Error> fmt::Display for GenericWrappedError<E> {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{}: {}", self.context, self.inner)
    }
}

impl<E: Error> Error for GenericWrappedError<E> {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        Some(&self.inner)
    }
}

fn main() {
    println!("=== 错误包装（Error Wrapping）示例 ===\n");
    
    // 1. 基本错误包装
    println!("1. 基本错误包装:");
    let io_error = io::Error::new(io::ErrorKind::Other, "测试错误");
    let wrapped = WrappedError {
        context: "文件操作".to_string(),
        inner: Box::new(io_error),
        timestamp: "2024-01-01T00:00:00Z".to_string(),
    };
    
    println!("  包装后: {}", wrapped);
    println!("  原始错误: {}", wrapped.source().unwrap());
    
    // 2. 使用包装 trait
    println!("\n2. 使用包装 trait:");
    
    fn read_config() -> Result<String, io::Error> {
        Err(io::Error::new(io::ErrorKind::NotFound, "config.txt"))
    }
    
    match read_config().wrap("加载配置") {
        Ok(config) => println!("  配置: {}", config),
        Err(e) => {
            println!("  错误: {}", e);
            println!("  时间戳: {}", e.timestamp);
            println!("  根本原因: {}", e.source().unwrap());
        }
    }
    
    // 3. 多层错误包装
    println!("\n3. 多层错误包装:");
    let layered_error = create_layered_error();
    
    // 遍历错误链
    let mut current: &dyn Error = &layered_error;
    let mut depth = 1;
    
    println!("  错误链:");
    loop {
        println!("  第{}层: {}", depth, current);
        
        if let Some(source) = current.source() {
            current = source;
            depth += 1;
        } else {
            break;
        }
    }
    println!("  总深度: {} 层", depth);
    
    // 4. 文件处理管道
    println!("\n4. 文件处理管道:");
    
    // 创建测试文件
    let _ = std::fs::write("test.txt", "Hello, World!");
    let _ = std::fs::write("empty.txt", "");
    let _ = std::fs::write("large.txt", "x".repeat(2000));
    
    let test_files = ["test.txt", "missing.txt", "empty.txt", "large.txt"];
    
    for file in test_files {
        println!("\n  处理文件: {}", file);
        match process_file_pipeline(file) {
            Ok(result) => println!("    成功: {}", result),
            Err(e) => {
                println!("    失败: {}", e);
                
                // 显示完整的错误链
                let mut chain = Vec::new();
                let mut current_err: &dyn Error = &e;
                
                while let Some(source) = current_err.source() {
                    chain.push(current_err.to_string());
                    current_err = source;
                }
                chain.push(current_err.to_string());
                
                println!("    错误链:");
                for (i, err_msg) in chain.iter().enumerate() {
                    println!("      {}. {}", i + 1, err_msg);
                }
            }
        }
    }
    
    // 5. 智能错误包装
    println!("\n5. 智能错误包装:");
    
    fn smart_operation() -> Result<(), io::Error> {
        Err(io::Error::new(io::ErrorKind::PermissionDenied, "无权限"))
    }
    
    match smart_operation().smart_wrap("读取", "/etc/passwd") {
        Ok(_) => println!("  操作成功"),
        Err(e) => {
            println!("  智能包装错误: {}", e);
            println!("  操作: {}", e.operation);
            println!("  资源: {}", e.resource);
            println!("  错误类型: {}", e.error_type);
        }
    }
    
    // 6. 性能优化包装
    println!("\n6. 性能优化包装:");
    
    // 比较堆分配 vs 栈分配
    use std::time::Instant;
    
    fn test_wrapping_performance() {
        let iterations = 100_000;
        
        // 动态分配版本
        let start = Instant::now();
        for i in 0..iterations {
            let _ = WrappedError {
                context: "test".to_string(),
                inner: Box::new(io::Error::new(io::ErrorKind::Other, i.to_string())),
                timestamp: "".to_string(),
            };
        }
        let dynamic_duration = start.elapsed();
        
        // 静态类型版本（模拟）
        let start = Instant::now();
        for i in 0..iterations {
            let _ = GenericWrappedError {
                context: "test".to_string(),
                inner: io::Error::new(io::ErrorKind::Other, i.to_string()),
            };
        }
        let static_duration = start.elapsed();
        
        println!("  动态分配: {:?}", dynamic_duration);
        println!("  静态类型: {:?}", static_duration);
        println!("  性能提升: {:.1}%", 
            (dynamic_duration.as_nanos() as f64 / static_duration.as_nanos() as f64 - 1.0) * 100.0);
    }
    
    test_wrapping_performance();
    
    // 7. 错误包装的最佳实践
    println!("\n7. 错误包装的最佳实践:");
    
    println!("  ✅ 应该包装的情况:");
    println!("    1. 跨越模块/层边界时");
    println!("    2. 需要添加上下文信息时");
    println!("    3. 统一错误类型供上层处理时");
    
    println!("\n  ❌ 不应该包装的情况:");
    println!("    1. 模块内部处理时（除非需要额外上下文）");
    println!("    2. 性能关键路径上（考虑使用静态类型）");
    println!("    3. 错误已经包含足够信息时");
    
    println!("\n  📝 包装指导原则:");
    println!("    1. 保持错误链完整（实现 source() 方法）");
    println!("    2. 提供有意义的上下文信息");
    println!("    3. 避免过度包装（通常不超过3层）");
    println!("    4. 考虑性能影响");
    
    // 清理测试文件
    let _ = std::fs::remove_file("test.txt");
    let _ = std::fs::remove_file("empty.txt");
    let _ = std::fs::remove_file("large.txt");
}

// 为 GenericWrappedError 实现 Clone
impl<E: Error + Clone> Clone for GenericWrappedError<E> {
    fn clone(&self) -> Self {
        GenericWrappedError {
            context: self.context.clone(),
            inner: self.inner.clone(),
        }
    }
}
```

#### 3.3.4 错误上下文添加

添加上下文信息可以帮助理解错误发生时的环境和状态：

```rust
// 示例 3.3.4: 错误上下文添加
use std::error::Error;
use std::fmt;
use std::io;

// 基础错误类型
#[derive(Debug)]
enum CoreError {
    Io(io::Error),
    Parse(String),
    Validation { field: String, value: String },
}

impl fmt::Display for CoreError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            CoreError::Io(e) => write!(f, "IO错误: {}", e),
            CoreError::Parse(msg) => write!(f, "解析错误: {}", msg),
            CoreError::Validation { field, value } => 
                write!(f, "验证错误: 字段 '{}' 的值 '{}' 无效", field, value),
        }
    }
}

impl Error for CoreError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            CoreError::Io(e) => Some(e),
            _ => None,
        }
    }
}

// 上下文错误：携带丰富的环境信息
#[derive(Debug)]
struct ContextError {
    // 错误本身
    inner: Box<dyn Error>,
    
    // 上下文信息
    timestamp: String,
    location: ErrorLocation,
    user_id: Option<String>,
    request_id: Option<String>,
    environment: EnvironmentInfo,
    additional_context: Vec<ContextItem>,
}

#[derive(Debug, Clone)]
struct ErrorLocation {
    file: String,
    line: u32,
    column: u32,
    function: String,
    module: String,
}

#[derive(Debug, Clone)]
struct EnvironmentInfo {
    os: String,
    rust_version: String,
    app_version: String,
    hostname: String,
}

#[derive(Debug, Clone)]
struct ContextItem {
    key: String,
    value: String,
    data_type: String,  // "string", "number", "bool", "json"
}

impl fmt::Display for ContextError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        // 简洁显示
        if f.alternate() {
            // 详细模式
            writeln!(f, "上下文错误详情:")?;
            writeln!(f, "  错误: {}", self.inner)?;
            writeln!(f, "  时间: {}", self.timestamp)?;
            writeln!(f, "  位置: {}:{}:{}", 
                     self.location.file, self.location.line, self.location.column)?;
            writeln!(f, "  函数: {}::{}", self.location.module, self.location.function)?;
            
            if let Some(user_id) = &self.user_id {
                writeln!(f, "  用户: {}", user_id)?;
            }
            
            if let Some(req_id) = &self.request_id {
                writeln!(f, "  请求ID: {}", req_id)?;
            }
            
            if !self.additional_context.is_empty() {
                writeln!(f, "  附加上下文:")?;
                for item in &self.additional_context {
                    writeln!(f, "    {}: {} ({})", 
                             item.key, item.value, item.data_type)?;
                }
            }
            
            Ok(())
        } else {
            // 普通模式
            write!(f, "{} [{} @ {}:{}]", 
                   self.inner, 
                   self.location.function,
                   self.location.file, 
                   self.location.line)
        }
    }
}

impl Error for ContextError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        Some(self.inner.as_ref())
    }
}

// 上下文构建器（Builder模式）
struct ContextBuilder {
    inner: Option<Box<dyn Error>>,
    location: Option<ErrorLocation>,
    user_id: Option<String>,
    request_id: Option<String>,
    environment: Option<EnvironmentInfo>,
    additional_context: Vec<ContextItem>,
}

impl ContextBuilder {
    fn new() -> Self {
        ContextBuilder {
            inner: None,
            location: None,
            user_id: None,
            request_id: None,
            environment: None,
            additional_context: Vec::new(),
        }
    }
    
    fn error<E: Error + 'static>(mut self, error: E) -> Self {
        self.inner = Some(Box::new(error));
        self
    }
    
    fn location(mut self, file: &str, line: u32, column: u32, function: &str, module: &str) -> Self {
        self.location = Some(ErrorLocation {
            file: file.to_string(),
            line,
            column,
            function: function.to_string(),
            module: module.to_string(),
        });
        self
    }
    
    fn user(mut self, user_id: &str) -> Self {
        self.user_id = Some(user_id.to_string());
        self
    }
    
    fn request(mut self, request_id: &str) -> Self {
        self.request_id = Some(request_id.to_string());
        self
    }
    
    fn env(mut self, os: &str, rust_ver: &str, app_ver: &str, hostname: &str) -> Self {
        self.environment = Some(EnvironmentInfo {
            os: os.to_string(),
            rust_version: rust_ver.to_string(),
            app_version: app_ver.to_string(),
            hostname: hostname.to_string(),
        });
        self
    }
    
    fn add_context(mut self, key: &str, value: &str, data_type: &str) -> Self {
        self.additional_context.push(ContextItem {
            key: key.to_string(),
            value: value.to_string(),
            data_type: data_type.to_string(),
        });
        self
    }
    
    fn build(self) -> Result<ContextError, String> {
        let inner = self.inner.ok_or("必须提供错误对象")?;
        let location = self.location.ok_or("必须提供错误位置")?;
        
        Ok(ContextError {
            inner,
            timestamp: chrono::Local::now().to_rfc3339(),
            location,
            user_id: self.user_id,
            request_id: self.request_id,
            environment: self.environment.unwrap_or_else(|| EnvironmentInfo {
                os: "unknown".to_string(),
                rust_version: "unknown".to_string(),
                app_version: "unknown".to_string(),
                hostname: "unknown".to_string(),
            }),
            additional_context: self.additional_context,
        })
    }
}

// 宏辅助：自动捕获位置信息
macro_rules! context_error {
    ($error:expr) => {{
        let file = file!();
        let line = line!();
        let column = column!();
        let function = std::any::type_name::<fn()>();
        let module = module_path!();
        
        ContextBuilder::new()
            .error($error)
            .location(file, line, column, function, module)
            .build()
            .unwrap()
    }};
    
    ($error:expr, $($key:expr => $value:expr),*) => {{
        let mut builder = ContextBuilder::new()
            .error($error)
            .location(file!(), line!(), column!(), 
                     std::any::type_name::<fn()>(), module_path!());
        
        $(
            builder = builder.add_context($key, &$value.to_string(), "string");
        )*
        
        builder.build().unwrap()
    }};
}

// 使用宏简化上下文添加
fn process_with_macro(user_input: &str) -> Result<(), ContextError> {
    if user_input.is_empty() {
        let core_error = CoreError::Validation {
            field: "input".to_string(),
            value: "空字符串".to_string(),
        };
        
        // 使用宏添加上下文
        return Err(context_error!(
            core_error,
            "user_input" => user_input,
            "operation" => "process_with_macro",
            "timestamp" => chrono::Local::now().timestamp()
        ));
    }
    
    Ok(())
}

// 线程局部上下文
use std::cell::RefCell;

thread_local! {
    static ERROR_CONTEXT: RefCell<Vec<ContextItem>> = RefCell::new(Vec::new());
}

fn add_thread_context(key: &str, value: &str) {
    ERROR_CONTEXT.with(|context| {
        context.borrow_mut().push(ContextItem {
            key: key.to_string(),
            value: value.to_string(),
            data_type: "string".to_string(),
        });
    });
}

fn clear_thread_context() {
    ERROR_CONTEXT.with(|context| {
        context.borrow_mut().clear();
    });
}

fn get_thread_context() -> Vec<ContextItem> {
    ERROR_CONTEXT.with(|context| {
        context.borrow().clone()
    })
}

// 自动捕获线程上下文的错误包装
fn with_thread_context<T, E: Error + 'static>(
    result: Result<T, E>
) -> Result<T, ContextError> {
    result.map_err(|e| {
        let thread_context = get_thread_context();
        
        ContextBuilder::new()
            .error(e)
            .location(file!(), line!(), column!(), 
                     std::any::type_name::<fn()>(), module_path!())
            .build()
            .map(|mut ctx| {
                ctx.additional_context.extend(thread_context);
                ctx
            })
            .unwrap()
    })
}

// 结构化日志上下文
#[derive(Debug, serde::Serialize)]
struct LogContext {
    error_id: String,
    error_type: String,
    context: std::collections::HashMap<String, String>,
    stack_trace: Vec<String>,
    #[serde(flatten)]
    extra: std::collections::HashMap<String, serde_json::Value>,
}

impl LogContext {
    fn from_error(error: &ContextError) -> Self {
        let mut context = std::collections::HashMap::new();
        let mut extra = std::collections::HashMap::new();
        
        // 提取基本信息
        context.insert("timestamp".to_string(), error.timestamp.clone());
        context.insert("file".to_string(), error.location.file.clone());
        context.insert("line".to_string(), error.location.line.to_string());
        context.insert("function".to_string(), error.location.function.clone());
        
        // 提取附加上下文
        for item in &error.additional_context {
            context.insert(item.key.clone(), item.value.clone());
        }
        
        // 额外信息
        extra.insert("environment.os".to_string(), 
                    serde_json::Value::String(error.environment.os.clone()));
        extra.insert("environment.rust_version".to_string(), 
                    serde_json::Value::String(error.environment.rust_version.clone()));
        
        LogContext {
            error_id: uuid::Uuid::new_v4().to_string(),
            error_type: std::any::type_name::<ContextError>().to_string(),
            context,
            stack_trace: vec![], // 实际中会收集真正的堆栈
            extra,
        }
    }
}

fn main() {
    println!("=== 错误上下文添加示例 ===\n");
    
    // 1. 基本上下文错误
    println!("1. 基本上下文错误:");
    
    let io_error = io::Error::new(io::ErrorKind::NotFound, "文件不存在");
    let core_error = CoreError::Io(io_error);
    
    let context_error = ContextBuilder::new()
        .error(core_error)
        .location("config_loader.rs", 42, 10, "load_config", "config")
        .user("alice")
        .request("req-12345")
        .env("Linux", "1.75.0", "1.0.0", "server-01")
        .add_context("config_path", "/etc/app/config.toml", "string")
        .add_context("attempt", "3", "number")
        .build()
        .unwrap();
    
    println!("  简洁显示: {}", context_error);
    println!("\n  详细显示:");
    println!("{:#}", context_error);
    
    // 2. 使用宏添加上下文
    println!("\n2. 使用宏添加上下文:");
    
    match process_with_macro("") {
        Ok(_) => println!("  成功"),
        Err(e) => {
            println!("  错误: {}", e);
            println!("\n  详细上下文:");
            println!("{:#}", e);
        }
    }
    
    // 3. 线程局部上下文
    println!("\n3. 线程局部上下文:");
    
    // 添加线程上下文
    add_thread_context("session_id", "sess-abc123");
    add_thread_context("client_ip", "192.168.1.100");
    add_thread_context("user_agent", "Mozilla/5.0");
    
    // 模拟一个可能失败的操作
    let result: Result<(), CoreError> = 
        Err(CoreError::Parse("无效的JSON".to_string()));
    
    match with_thread_context(result) {
        Ok(_) => println!("  成功"),
        Err(e) => {
            println!("  错误: {}", e);
            println!("\n  包含线程上下文:");
            println!("{:#}", e);
        }
    }
    
    clear_thread_context();
    
    // 4. 结构化日志上下文
    println!("\n4. 结构化日志上下文:");
    
    let log_context = LogContext::from_error(&context_error);
    println!("  日志上下文结构:");
    println!("    错误ID: {}", log_context.error_id);
    println!("    错误类型: {}", log_context.error_type);
    println!("    上下文字段数: {}", log_context.context.len());
    
    for (key, value) in &log_context.context {
        println!("      {}: {}", key, value);
    }
    
    // 5. 上下文信息的实际应用
    println!("\n5. 上下文信息的实际应用:");
    
    // 模拟Web请求处理
    fn handle_web_request(
        user_id: &str,
        request_id: &str,
        endpoint: &str,
        body: &str
    ) -> Result<String, ContextError> {
        // 设置请求级上下文
        add_thread_context("endpoint", endpoint);
        add_thread_context("body_size", &body.len().to_string());
        
        // 处理请求
        let result = process_request_data(body)
            .map_err(|e| {
                // 添加用户和请求信息
                ContextBuilder::new()
                    .error(e)
                    .location(file!(), line!(), column!(), 
                             "handle_web_request", "web")
                    .user(user_id)
                    .request(request_id)
                    .add_context("endpoint", endpoint, "string")
                    .add_context("body_preview", &body[..body.len().min(100)], "string")
                    .build()
                    .unwrap()
            });
        
        // 清理线程上下文
        clear_thread_context();
        
        result
    }
    
    fn process_request_data(data: &str) -> Result<String, CoreError> {
        if data.len() > 1024 * 1024 {
            return Err(CoreError::Validation {
                field: "data".to_string(),
                value: format!("{} bytes", data.len()),
            });
        }
        
        // 模拟处理
        Ok(data.to_uppercase())
    }
    
    // 测试请求处理
    let test_requests = vec![
        ("user1", "req-1", "/api/data", "正常数据"),
        ("user2", "req-2", "/api/upload", &"x".repeat(2 * 1024 * 1024)), // 太大
    ];
    
    for (user_id, req_id, endpoint, body) in test_requests {
        println!("\n  处理请求: {} {}", endpoint, req_id);
        
        match handle_web_request(user_id, req_id, endpoint, body) {
            Ok(result) => println!("    成功: {} 字符", result.len()),
            Err(e) => {
                println!("    失败: {}", e);
                
                // 提取关键上下文用于监控
                let user = e.user_id.as_ref().unwrap_or(&"unknown".to_string());
                let endpoint = e.additional_context
                    .iter()
                    .find(|item| item.key == "endpoint")
                    .map(|item| &item.value)
                    .unwrap_or(&"unknown".to_string());
                
                println!("    监控指标 - 用户: {}, 端点: {}", user, endpoint);
            }
        }
    }
    
    // 6. 上下文存储和检索
    println!("\n6. 上下文存储和检索:");
    
    // 错误上下文数据库（简化模拟）
    struct ErrorContextStore {
        errors: std::collections::HashMap<String, ContextError>,
    }
    
    impl ErrorContextStore {
        fn new() -> Self {
            ErrorContextStore {
                errors: std::collections::HashMap::new(),
            }
        }
        
        fn store(&mut self, error: ContextError) -> String {
            let error_id = uuid::Uuid::new_v4().to_string();
            self.errors.insert(error_id.clone(), error);
            error_id
        }
        
        fn retrieve(&self, error_id: &str) -> Option<&ContextError> {
            self.errors.get(error_id)
        }
        
        fn search_by_context(&self, key: &str, value: &str) -> Vec<&ContextError> {
            self.errors.values()
                .filter(|err| {
                    err.additional_context.iter()
                        .any(|item| item.key == key && item.value == value)
                })
                .collect()
        }
    }
    
    let mut store = ErrorContextStore::new();
    
    // 存储几个错误
    for i in 0..3 {
        let error = ContextBuilder::new()
            .error(CoreError::Parse(format!("测试错误 {}", i)))
            .location("test.rs", i as u32 * 10, 5, "test_function", "test")
            .add_context("test_id", &i.to_string(), "number")
            .add_context("category", "test", "string")
            .build()
            .unwrap();
        
        let error_id = store.store(error);
        println!("  存储错误 {}: {}", i, error_id);
    }
    
    // 检索错误
    println!("\n  按上下文搜索:");
    let test_errors = store.search_by_context("category", "test");
    for err in test_errors {
        println!("    找到错误: {}", err);
    }
    
    // 7. 上下文最佳实践
    println!("\n7. 上下文添加最佳实践:");
    
    println!("  ✅ 应该添加上下文的情况:");
    println!("    1. 跨越系统边界时（网络请求、文件IO）");
    println!("    2. 用户相关操作时");
    println!("    3. 需要调试信息时");
    println!("    4. 生产环境错误报告");
    
    println!("\n  📋 推荐的上下文信息:");
    println!("    1. 时间戳");
    println!("    2. 用户/会话ID");
    println!("    3. 请求/操作ID");
    println!("    4. 相关资源标识符");
    println!("    5. 操作参数（敏感信息需脱敏）");
    println!("    6. 环境信息（应用版本、OS等）");
    
    println!("\n  🔒 安全注意事项:");
    println!("    1. 不要记录密码、令牌等敏感信息");
    println!("    2. 对个人身份信息（PII）进行脱敏");
    println!("    3. 遵守数据保护法规（GDPR等）");
    println!("    4. 控制日志中的上下文信息量");
}

// 模拟 UUID
mod uuid {
    #[derive(Debug)]
    pub struct Uuid([u8; 16]);
    
    impl Uuid {
        pub fn new_v4() -> Self {
            Uuid([0; 16]) // 简化实现
        }
        
        pub fn to_string(&self) -> String {
            "uuid-placeholder".to_string()
        }
    }
}

// 模拟 serde
mod serde {
    pub trait Serialize {}
    
    impl Serialize for String {}
    impl<T: Serialize> Serialize for Vec<T> {}
    impl<K: Serialize, V: Serialize> Serialize for std::collections::HashMap<K, V> {}
    
    pub mod json {
        #[derive(Debug)]
        pub enum Value {
            String(String),
        }
    }
}
```

#### 3.3.5 多种错误类型的统一处理

在实际项目中，我们经常需要处理来自不同库的错误类型，统一处理这些错误是关键：

```rust
// 示例 3.3.5: 多种错误类型的统一处理
use std::error::Error;
use std::fmt;
use std::io;
use std::num::ParseIntError;

// 模拟第三方库的错误类型

// 网络库错误
#[derive(Debug)]
pub struct ReqwestError {
    pub url: String,
    pub status: u16,
    pub message: String,
}

impl fmt::Display for ReqwestError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "请求错误: {} (状态: {}) - {}", 
               self.url, self.status, self.message)
    }
}

impl Error for ReqwestError {}

// 数据库库错误
#[derive(Debug)]
pub struct SqlxError {
    pub query: String,
    pub code: String,
    pub detail: String,
}

impl fmt::Display for SqlxError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "SQL错误: {} - {} ({})", 
               self.query, self.detail, self.code)
    }
}

impl Error for SqlxError {}

// 序列化库错误
#[derive(Debug)]
pub struct SerdeJsonError {
    pub input: String,
    pub position: usize,
    pub message: String,
}

impl fmt::Display for SerdeJsonError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "JSON错误: 位置 {} - {} (输入: '{}')", 
               self.position, self.message, self.input)
    }
}

impl Error for SerdeJsonError {}

// 应用程序的统一错误类型
#[derive(Debug)]
pub enum AppError {
    // 标准库错误
    Io(io::Error),
    ParseInt(ParseIntError),
    
    // 第三方库错误
    Reqwest(ReqwestError),
    Sqlx(SqlxError),
    SerdeJson(SerdeJsonError),
    
    // 应用程序错误
    Config(ConfigError),
    Business(BusinessError),
    Validation(ValidationError),
    
    // 动态错误（用于未知的第三方错误）
    Dynamic(Box<dyn Error + Send + Sync + 'static>),
}

// 应用程序特定的错误类型
#[derive(Debug)]
pub struct ConfigError {
    pub path: String,
    pub reason: String,
}

#[derive(Debug)]
pub struct BusinessError {
    pub code: String,
    pub message: String,
    pub details: Vec<String>,
}

#[derive(Debug)]
pub struct ValidationError {
    pub field: String,
    pub value: String,
    pub rules: Vec<String>,
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            AppError::Io(e) => write!(f, "IO错误: {}", e),
            AppError::ParseInt(e) => write!(f, "解析错误: {}", e),
            AppError::Reqwest(e) => write!(f, "网络请求错误: {}", e),
            AppError::Sqlx(e) => write!(f, "数据库错误: {}", e),
            AppError::SerdeJson(e) => write!(f, "JSON解析错误: {}", e),
            AppError::Config(e) => write!(f, "配置错误: {} - {}", e.path, e.reason),
            AppError::Business(e) => {
                write!(f, "业务错误[{}]: {}", e.code, e.message)?;
                if !e.details.is_empty() {
                    write!(f, " (详情: {:?})", e.details)?;
                }
                Ok(())
            }
            AppError::Validation(e) => {
                write!(f, "验证错误: 字段 '{}' 的值 '{}' 违反规则: {:?}", 
                       e.field, e.value, e.rules)
            }
            AppError::Dynamic(e) => write!(f, "动态错误: {}", e),
        }
    }
}

impl Error for AppError {
    fn source(&self) -> Option<&(dyn Error + 'static)> {
        match self {
            AppError::Io(e) => Some(e),
            AppError::ParseInt(e) => Some(e),
            AppError::Reqwest(e) => Some(e),
            AppError::Sqlx(e) => Some(e),
            AppError::SerdeJson(e) => Some(e),
            AppError::Dynamic(e) => Some(e.as_ref()),
            _ => None,
        }
    }
}

// 为所有错误类型实现 From trait
impl From<io::Error> for AppError {
    fn from(error: io::Error) -> Self {
        AppError::Io(error)
    }
}

impl From<ParseIntError> for AppError {
    fn from(error: ParseIntError) -> Self {
        AppError::ParseInt(error)
    }
}

impl From<ReqwestError> for AppError {
    fn from(error: ReqwestError) -> Self {
        AppError::Reqwest(error)
    }
}

impl From<SqlxError> for AppError {
    fn from(error: SqlxError) -> Self {
        AppError::Sqlx(error)
    }
}

impl From<SerdeJsonError> for AppError {
    fn from(error: SerdeJsonError) -> Self {
        AppError::SerdeJson(error)
    }
}

// 为动态错误实现 From
impl From<Box<dyn Error + Send + Sync + 'static>> for AppError {
    fn from(error: Box<dyn Error + Send + Sync + 'static>) -> Self {
        AppError::Dynamic(error)
    }
}

// 统一错误处理函数
pub trait UnifiedErrorHandler {
    fn handle(&self) -> ErrorResponse;
    fn should_retry(&self) -> bool;
    fn severity(&self) -> ErrorSeverity;
    fn to_http_status(&self) -> u16;
}

#[derive(Debug, Clone)]
pub struct ErrorResponse {
    pub code: String,
    pub message: String,
    pub details: Option<Vec<String>>,
    pub request_id: Option<String>,
    pub documentation_url: Option<String>,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ErrorSeverity {
    Low,
    Medium,
    High,
    Critical,
}

impl UnifiedErrorHandler for AppError {
    fn handle(&self) -> ErrorResponse {
        match self {
            AppError::Io(e) => ErrorResponse {
                code: "ERR_IO".to_string(),
                message: format!("输入输出错误: {}", e),
                details: Some(vec![format!("类型: {:?}", e.kind())]),
                request_id: None,
                documentation_url: Some("https://docs.example.com/io-errors".to_string()),
            },
            
            AppError::Reqwest(e) => ErrorResponse {
                code: "ERR_NETWORK".to_string(),
                message: format!("网络请求失败: {}", e),
                details: Some(vec![
                    format!("URL: {}", e.url),
                    format!("状态码: {}", e.status),
                ]),
                request_id: None,
                documentation_url: Some("https://docs.example.com/network-errors".to_string()),
            },
            
            AppError::Validation(e) => ErrorResponse {
                code: "ERR_VALIDATION".to_string(),
                message: format!("验证失败: 字段 '{}'", e.field),
                details: Some(e.rules.clone()),
                request_id: None,
                documentation_url: Some("https://docs.example.com/validation-errors".to_string()),
            },
            
            // 其他错误类型的处理...
            _ => ErrorResponse {
                code: "ERR_UNKNOWN".to_string(),
                message: self.to_string(),
                details: None,
                request_id: None,
                documentation_url: None,
            },
        }
    }
    
    fn should_retry(&self) -> bool {
        match self {
            // 网络错误通常可以重试
            AppError::Reqwest(e) => e.status >= 500 && e.status < 600,
            // IO错误可能可以重试
            AppError::Io(e) => matches!(
                e.kind(),
                io::ErrorKind::TimedOut |
                io::ErrorKind::WouldBlock |
                io::ErrorKind::Interrupted
            ),
            // 验证错误不应该重试
            AppError::Validation(_) => false,
            // 其他情况默认不重试
            _ => false,
        }
    }
    
    fn severity(&self) -> ErrorSeverity {
        match self {
            AppError::Io(e) => match e.kind() {
                io::ErrorKind::NotFound => ErrorSeverity::Low,
                io::ErrorKind::PermissionDenied => ErrorSeverity::High,
                io::ErrorKind::OutOfMemory => ErrorSeverity::Critical,
                _ => ErrorSeverity::Medium,
            },
            AppError::Reqwest(e) => {
                if e.status >= 500 {
                    ErrorSeverity::High
                } else {
                    ErrorSeverity::Medium
                }
            }
            AppError::Validation(_) => ErrorSeverity::Low,
            AppError::Business(_) => ErrorSeverity::Medium,
            AppError::Dynamic(_) => ErrorSeverity::High,
            _ => ErrorSeverity::Medium,
        }
    }
    
    fn to_http_status(&self) -> u16 {
        match self {
            AppError::Validation(_) => 400,  // Bad Request
            AppError::Reqwest(e) => e.status,
            AppError::Io(e) if e.kind() == io::ErrorKind::NotFound => 404,
            AppError::Io(_) => 500,
            AppError::Business(_) => 422,    // Unprocessable Entity
            _ => 500,
        }
    }
}

// 错误聚合器：收集多个错误
#[derive(Debug)]
pub struct ErrorAggregator {
    errors: Vec<AppError>,
    max_errors: usize,
}

impl ErrorAggregator {
    pub fn new(max_errors: usize) -> Self {
        ErrorAggregator {
            errors: Vec::new(),
            max_errors,
        }
    }
    
    pub fn add(&mut self, error: AppError) -> Result<(), AppError> {
        if self.errors.len() >= self.max_errors {
            return Err(error);
        }
        
        self.errors.push(error);
        Ok(())
    }
    
    pub fn is_empty(&self) -> bool {
        self.errors.is_empty()
    }
    
    pub fn into_result<T>(self, value: T) -> Result<T, Vec<AppError>> {
        if self.is_empty() {
            Ok(value)
        } else {
            Err(self.errors)
        }
    }
    
    pub fn combine(self) -> Option<AppError> {
        if self.is_empty() {
            None
        } else if self.errors.len() == 1 {
            Some(self.errors.into_iter().next().unwrap())
        } else {
            Some(AppError::Business(BusinessError {
                code: "ERR_AGGREGATED".to_string(),
                message: format!("多个错误发生 ({} 个)", self.errors.len()),
                details: self.errors.iter()
                    .map(|e| e.to_string())
                    .collect(),
            }))
        }
    }
}

// 模拟使用多种第三方库的函数
fn process_user_request(
    user_id: &str,
    config_path: &str,
    api_url: &str,
    json_data: &str,
) -> Result<String, AppError> {
    // 1. 读取配置文件（可能产生 io::Error）
    let config = std::fs::read_to_string(config_path)?;
    
    // 2. 解析用户ID（可能产生 ParseIntError）
    let user_id_num: i32 = user_id.parse()?;
    
    // 3. 调用外部API（可能产生 ReqwestError）
    let api_response = call_external_api(api_url, user_id_num)?;
    
    // 4. 解析JSON响应（可能产生 SerdeJsonError）
    let parsed_response = parse_json_response(&api_response)?;
    
    // 5. 查询数据库（可能产生 SqlxError）
    let db_result = query_database(&parsed_response)?;
    
    // 6. 验证数据（应用程序错误）
    validate_data(&db_result)?;
    
    Ok(db_result)
}

// 模拟第三方库函数
fn call_external_api(url: &str, user_id: i32) -> Result<String, ReqwestError> {
    if url.contains("error") {
        Err(ReqwestError {
            url: url.to_string(),
            status: 500,
            message: "模拟API错误".to_string(),
        })
    } else {
        Ok(format!(r#"{{"user_id": {}, "status": "active"}}"#, user_id))
    }
}

fn parse_json_response(response: &str) -> Result<String, SerdeJsonError> {
    if response.contains("invalid") {
        Err(SerdeJsonError {
            input: response.to_string(),
            position: 10,
            message: "无效的JSON格式".to_string(),
        })
    } else {
        Ok(response.to_string())
    }
}

fn query_database(data: &str) -> Result<String, SqlxError> {
    if data.contains("error") {
        Err(SqlxError {
            query: "SELECT * FROM users".to_string(),
            code: "23505".to_string(),  // 唯一约束违反
            detail: "重复键值".to_string(),
        })
    } else {
        Ok(format!("数据库结果: {}", data))
    }
}

fn validate_data(data: &str) -> Result<(), ValidationError> {
    if data.len() > 100 {
        Err(ValidationError {
            field: "data".to_string(),
            value: format!("{} 字符", data.len()),
            rules: vec!["最大长度 100 字符".to_string()],
        })
    } else {
        Ok(())
    }
}

// 批处理：处理多个项目，收集所有错误
fn batch_process_items(items: &[&str]) -> Result<Vec<String>, Vec<AppError>> {
    let mut aggregator = ErrorAggregator::new(10);  // 最多收集10个错误
    let mut results = Vec::new();
    
    for (i, item) in items.iter().enumerate() {
        match process_single_item(item) {
            Ok(result) => results.push(result),
            Err(e) => {
                // 添加索引信息
                let context_error = AppError::Business(BusinessError {
                    code: "ERR_ITEM".to_string(),
                    message: format!("处理第 {} 个项目时失败", i + 1),
                    details: vec![
                        format!("项目: {}", item),
                        format!("错误: {}", e),
                    ],
                });
                
                if let Err(fatal_error) = aggregator.add(context_error) {
                    // 错误太多，提前返回
                    let mut all_errors = aggregator.errors;
                    all_errors.push(fatal_error);
                    return Err(all_errors);
                }
            }
        }
    }
    
    aggregator.into_result(results)
}

fn process_single_item(item: &str) -> Result<String, AppError> {
    // 模拟处理，随机失败
    if item.contains("fail") {
        Err(AppError::Business(BusinessError {
            code: "ERR_PROCESS".to_string(),
            message: "处理失败".to_string(),
            details: vec![format!("项目: {}", item)],
        }))
    } else {
        Ok(format!("处理结果: {}", item))
    }
}

// 错误中间件模式（用于Web框架）
struct ErrorMiddleware;

impl ErrorMiddleware {
    fn handle_error<E: Into<AppError>>(error: E) -> ErrorResponse {
        let app_error: AppError = error.into();
        
        // 记录日志
        Self::log_error(&app_error);
        
        // 生成响应
        let response = app_error.handle();
        
        // 根据严重性决定是否告警
        if app_error.severity() >= ErrorSeverity::High {
            Self::send_alert(&app_error);
        }
        
        response
    }
    
    fn log_error(error: &AppError) {
        println!("[ERROR] {}", error);
        
        // 遍历错误链
        let mut source = error.source();
        let mut depth = 1;
        while let Some(s) = source {
            println!("[ERROR]  原因{}: {}", depth, s);
            source = s.source();
            depth += 1;
        }
    }
    
    fn send_alert(error: &AppError) {
        println!("[ALERT] 严重错误需要关注: {}", error);
    }
}

fn main() {
    println!("=== 多种错误类型的统一处理 ===\n");
    
    // 1. 处理来自不同来源的错误
    println!("1. 处理来自不同来源的错误:");
    
    let test_cases = vec![
        ("123", "valid_config.txt", "https://api.example.com", r#"{"data": "test"}"#),
        ("abc", "valid_config.txt", "https://api.example.com", r#"{"data": "test"}"#), // 解析错误
        ("123", "missing_config.txt", "https://api.example.com", r#"{"data": "test"}"#), // IO错误
        ("123", "valid_config.txt", "https://api.error.com", r#"{"data": "test"}"#), // 网络错误
        ("123", "valid_config.txt", "https://api.example.com", r#"invalid json"#), // JSON错误
        ("123", "valid_config.txt", "https://api.example.com", r#"{"data": "error"}"#), // 数据库错误
        ("123", "valid_config.txt", "https://api.example.com", &"x".repeat(200)), // 验证错误
    ];
    
    // 创建测试文件
    let _ = std::fs::write("valid_config.txt", "配置内容");
    
    for (i, (user_id, config_path, api_url, json_data)) in test_cases.iter().enumerate() {
        println!("\n  测试案例 {}:", i + 1);
        println!("    用户ID: {}, 配置: {}, API: {}", user_id, config_path, api_url);
        
        match process_user_request(user_id, config_path, api_url, json_data) {
            Ok(result) => println!("    成功: {}", result),
            Err(e) => {
                println!("    失败: {}", e);
                
                // 使用统一错误处理
                let response = e.handle();
                println!("    错误响应: 代码={}, 消息={}", response.code, response.message);
                println!("    是否重试: {}", e.should_retry());
                println!("    严重性: {:?}", e.severity());
                println!("    HTTP状态码: {}", e.to_http_status());
                
                // 错误中间件处理
                println!("    中间件处理:");
                ErrorMiddleware::handle_error(e);
            }
        }
    }
    
    // 2. 错误聚合
    println!("\n2. 错误聚合示例:");
    
    let items = vec![
        "item1",
        "item2_fail",
        "item3",
        "item4_fail",
        "item5_fail",
        "item6",
        "item7_fail",
        "item8_fail",
        "item9_fail",
        "item10_fail",
        "item11_fail",  // 这会触发提前返回
    ];
    
    match batch_process_items(&items) {
        Ok(results) => {
            println!("  批处理成功，结果: {:?}", results);
        }
        Err(errors) => {
            println!("  批处理失败，错误数: {}", errors.len());
            
            // 分类统计错误
            let mut error_counts = std::collections::HashMap::new();
            for error in &errors {
                let type_name = match error {
                    AppError::Io(_) => "IO错误",
                    AppError::ParseInt(_) => "解析错误",
                    AppError::Reqwest(_) => "网络错误",
                    AppError::Sqlx(_) => "数据库错误",
                    AppError::SerdeJson(_) => "JSON错误",
                    AppError::Config(_) => "配置错误",
                    AppError::Business(_) => "业务错误",
                    AppError::Validation(_) => "验证错误",
                    AppError::Dynamic(_) => "动态错误",
                };
                *error_counts.entry(type_name).or_insert(0) += 1;
            }
            
            println!("  错误分类统计:");
            for (type_name, count) in error_counts {
                println!("    {}: {}", type_name, count);
            }
            
            // 只显示前几个错误的详细信息
            println!("  前3个错误的详细信息:");
            for (i, error) in errors.iter().take(3).enumerate() {
                println!("    {}. {}", i + 1, error);
            }
        }
    }
    
    // 3. 动态错误处理
    println!("\n3. 动态错误处理:");
    
    // 创建各种类型的错误
    let errors: Vec<Box<dyn Error + Send + Sync>> = vec![
        Box::new(io::Error::new(io::ErrorKind::Other, "动态IO错误")),
        Box::new(ReqwestError {
            url: "https://example.com".to_string(),
            status: 404,
            message: "未找到".to_string(),
        }),
        Box::new("字符串错误".to_string()),  // String 也实现了 Error
    ];
    
    for (i, error) in errors.iter().enumerate() {
        println!("  错误 {}:", i + 1);
        
        // 转换为 AppError
        let app_error: AppError = AppError::from(error.clone());
        
        println!("    类型: {}", 
            match &app_error {
                AppError::Dynamic(_) => "动态错误",
                AppError::Reqwest(_) => "网络错误",
                _ => "其他",
            }
        );
        
        println!("    处理: {}", app_error.handle().message);
        
        // 尝试向下转型
        if let AppError::Dynamic(dyn_err) = &app_error {
            if let Some(reqwest_err) = dyn_err.downcast_ref::<ReqwestError>() {
                println!("    检测到 ReqwestError: {}", reqwest_err.url);
            }
        }
    }
    
    // 4. 错误处理策略配置
    println!("\n4. 错误处理策略配置:");
    
    #[derive(Debug, Clone)]
    struct ErrorHandlingConfig {
        max_retries: u32,
        retry_delay_ms: u64,
        log_level: LogLevel,
        notify_on_errors: Vec<ErrorSeverity>,
    }
    
    #[derive(Debug, Clone, PartialEq)]
    enum LogLevel {
        Debug,
        Info,
        Warn,
        Error,
    }
    
    let config = ErrorHandlingConfig {
        max_retries: 3,
        retry_delay_ms: 1000,
        log_level: LogLevel::Error,
        notify_on_errors: vec![ErrorSeverity::Critical, ErrorSeverity::High],
    };
    
    fn handle_with_config<E: Into<AppError>>(error: E, config: &ErrorHandlingConfig) {
        let app_error: AppError = error.into();
        
        // 记录日志
        match config.log_level {
            LogLevel::Debug => println!("[DEBUG] {}", app_error),
            LogLevel::Info => println!("[INFO] {}", app_error),
            LogLevel::Warn => println!("[WARN] {}", app_error),
            LogLevel::Error => println!("[ERROR] {}", app_error),
        }
        
        // 检查是否需要通知
        if config.notify_on_errors.contains(&app_error.severity()) {
            println!("[NOTIFY] 需要人工干预的错误: {}", app_error);
        }
        
        // 重试逻辑
        if app_error.should_retry() {
            println!("[RETRY] 错误可重试，最多重试 {} 次", config.max_retries);
        }
    }
    
    let test_error = AppError::Reqwest(ReqwestError {
        url: "https://api.example.com".to_string(),
        status: 503,
        message: "服务不可用".to_string(),
    });
    
    handle_with_config(test_error, &config);
    
    // 5. 错误处理最佳实践总结
    println!("\n5. 多种错误统一处理的最佳实践:");
    
    println!("  ✅ 推荐做法:");
    println!("    1. 定义统一的应用程序错误枚举");
    println!("    2. 为所有第三方错误实现 From trait");
    println!("    3. 提供错误严重性分类");
    println!("    4. 实现统一的错误处理接口");
    println!("    5. 支持错误聚合和批处理");
    println!("    6. 提供上下文丰富的错误信息");
    
    println!("\n  ⚠️  注意事项:");
    println!("    1. 避免错误信息泄露（敏感数据）");
    println!("    2. 控制错误信息的大小（避免过大）");
    println!("    3. 考虑性能影响（动态错误有开销）");
    println!("    4. 保持向后兼容性（错误类型变化）");
    
    // 清理
    let _ = std::fs::remove_file("valid_config.txt");
}
```

### 3.4 泛型错误处理

#### 3.4.1 Box<dyn Error> 的使用

`Box<dyn Error>` 提供了一种动态处理任意错误类型的方式：

```rust
// 示例 3.4.1: Box<dyn Error> 的使用
use std::error::Error;
use std::fmt;
use std::io;

// 自定义错误类型
#[derive(Debug)]
struct CustomError {
    code: u32,
    message: String,
}

impl fmt::Display for CustomError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "自定义错误[{}]: {}", self.code, self.message)
    }
}

impl Error for CustomError {}

// 另一个自定义错误类型
#[derive(Debug)]
struct AnotherError {
    context: String,
    details: String,
}

impl fmt::Display for AnotherError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "另一个错误[{}]: {}", self.context, self.details)
    }
}

impl Error for AnotherError {}

// 使用 Box<dyn Error> 的函数
fn dynamic_error_handler(use_custom: bool) -> Result<(), Box<dyn Error>> {
    if use_custom {
        // 返回自定义错误
        Err(Box::new(CustomError {
            code: 1001,
            message: "动态错误测试".to_string(),
        }))
    } else {
        // 返回标准库错误
        Err(Box::new(io::Error::new(
            io::ErrorKind::NotFound,
            "文件未找到"
        )))
    }
}

// 接受任何错误的函数
fn accept_any_error(error: Box<dyn Error>) -> String {
    format!("接受的错误: {}, 类型: {}", 
            error, 
            error.type_id())
}

// 错误类型转换器
struct ErrorConverter;

impl ErrorConverter {
    fn to_boxed<E: Error + 'static>(error: E) -> Box<dyn Error> {
        Box::new(error)
    }
    
    fn from_boxed<T: Error + 'static>(error: Box<dyn Error>) -> Option<T> {
        error.downcast::<T>().ok().map(|boxed| *boxed)
    }
    
    fn try_downcast<T: Error + 'static>(error: &dyn Error) -> Option<&T> {
        error.downcast_ref::<T>()
    }
}

// 动态错误集合
struct DynamicErrorCollection {
    errors: Vec<Box<dyn Error>>,
}

impl DynamicErrorCollection {
    fn new() -> Self {
        DynamicErrorCollection {
            errors: Vec::new(),
        }
    }
    
    fn add<E: Error + 'static>(&mut self, error: E) {
        self.errors.push(Box::new(error));
    }
    
    fn add_boxed(&mut self, error: Box<dyn Error>) {
        self.errors.push(error);
    }
    
    fn contains_type<T: Error + 'static>(&self) -> bool {
        self.errors.iter().any(|e| e.is::<T>())
    }
    
    fn extract_type<T: Error + 'static>(&mut self) -> Vec<T> 
    where
        T: Clone,
    {
        let mut extracted = Vec::new();
        let mut remaining = Vec::new();
        
        for error in self.errors.drain(..) {
            if let Ok(typed) = error.downcast::<T>() {
                extracted.push(*typed);
            } else {
                remaining.push(error);
            }
        }
        
        self.errors = remaining;
        extracted
    }
    
    fn to_strings(&self) -> Vec<String> {
        self.errors.iter()
            .map(|e| e.to_string())
            .collect()
    }
}

// 性能对比：静态 vs 动态错误
fn benchmark_static_vs_dynamic() {
    use std::time::Instant;
    
    #[derive(Debug)]
    enum StaticError {
        Io(String),
        Parse(String),
    }
    
    impl fmt::Display for StaticError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            match self {
                StaticError::Io(msg) => write!(f, "IO错误: {}", msg),
                StaticError::Parse(msg) => write!(f, "解析错误: {}", msg),
            }
        }
    }
    
    impl Error for StaticError {}
    
    const ITERATIONS: usize = 100_000;
    
    // 静态错误测试
    let start = Instant::now();
    let mut static_errors = Vec::with_capacity(ITERATIONS);
    for i in 0..ITERATIONS {
        let error = if i % 2 == 0 {
            StaticError::Io(format!("错误 {}", i))
        } else {
            StaticError::Parse(format!("错误 {}", i))
        };
        static_errors.push(error);
    }
    let static_duration = start.elapsed();
    
    // 动态错误测试
    let start = Instant::now();
    let mut dynamic_errors: Vec<Box<dyn Error>> = Vec::with_capacity(ITERATIONS);
    for i in 0..ITERATIONS {
        let error: Box<dyn Error> = if i % 2 == 0 {
            Box::new(StaticError::Io(format!("错误 {}", i)))
        } else {
            Box::new(CustomError {
                code: i as u32,
                message: format!("错误 {}", i),
            })
        };
        dynamic_errors.push(error);
    }
    let dynamic_duration = start.elapsed();
    
    println!("  静态错误集合: {:?}", static_duration);
    println!("  动态错误集合: {:?}", dynamic_duration);
    println!("  动态/静态比例: {:.1}x", 
             dynamic_duration.as_nanos() as f64 / static_duration.as_nanos() as f64);
}

// 实际应用：插件系统错误处理
mod plugin_system {
    use super::*;
    
    pub trait Plugin: Send + Sync {
        fn name(&self) -> &str;
        fn execute(&self) -> Result<(), Box<dyn Error>>;
    }
    
    pub struct PluginManager {
        plugins: Vec<Box<dyn Plugin>>,
    }
    
    impl PluginManager {
        pub fn new() -> Self {
            PluginManager {
                plugins: Vec::new(),
            }
        }
        
        pub fn add_plugin<P: Plugin + 'static>(&mut self, plugin: P) {
            self.plugins.push(Box::new(plugin));
        }
        
        pub fn run_all(&self) -> Result<(), Vec<Box<dyn Error>>> {
            let mut errors = Vec::new();
            
            for plugin in &self.plugins {
                println!("执行插件: {}", plugin.name());
                
                match plugin.execute() {
                    Ok(_) => println!("  插件 {} 执行成功", plugin.name()),
                    Err(e) => {
                        println!("  插件 {} 执行失败: {}", plugin.name(), e);
                        errors.push(e);
                    }
                }
            }
            
            if errors.is_empty() {
                Ok(())
            } else {
                Err(errors)
            }
        }
        
        pub fn analyze_errors(&self, errors: &[Box<dyn Error>]) {
            let mut error_counts = std::collections::HashMap::new();
            
            for error in errors {
                let type_name = if error.is::<io::Error>() {
                    "IO错误"
                } else if error.is::<CustomError>() {
                    "自定义错误"
                } else {
                    "未知错误类型"
                };
                
                *error_counts.entry(type_name).or_insert(0) += 1;
            }
            
            println!("错误分析:");
            for (type_name, count) in error_counts {
                println!("  {}: {} 个", type_name, count);
            }
        }
    }
    
    // 示例插件
    pub struct FileReaderPlugin;
    
    impl Plugin for FileReaderPlugin {
        fn name(&self) -> &str {
            "文件读取插件"
        }
        
        fn execute(&self) -> Result<(), Box<dyn Error>> {
            std::fs::read_to_string("missing.txt")?;
            Ok(())
        }
    }
    
    pub struct DataProcessorPlugin;
    
    impl Plugin for DataProcessorPlugin {
        fn name(&self) -> &str {
            "数据处理插件"
        }
        
        fn execute(&self) -> Result<(), Box<dyn Error>> {
            // 模拟处理错误
            Err(Box::new(CustomError {
                code: 2001,
                message: "数据处理失败".to_string(),
            }))
        }
    }
    
    pub struct NetworkPlugin;
    
    impl Plugin for NetworkPlugin {
        fn name(&self) -> &str {
            "网络插件"
        }
        
        fn execute(&self) -> Result<(), Box<dyn Error>> {
            // 模拟成功
            Ok(())
        }
    }
}

fn main() {
    println!("=== Box<dyn Error> 的使用 ===\n");
    
    // 1. 基本使用
    println!("1. Box<dyn Error> 基本使用:");
    
    match dynamic_error_handler(true) {
        Ok(_) => println!("  成功"),
        Err(e) => {
            println!("  错误: {}", e);
            println!("  错误类型ID: {}", e.type_id());
            
            // 尝试向下转型
            if let Some(custom_error) = e.downcast_ref::<CustomError>() {
                println!("  检测到 CustomError，代码: {}", custom_error.code);
            } else if let Some(io_error) = e.downcast_ref::<io::Error>() {
                println!("  检测到 io::Error，类型: {:?}", io_error.kind());
            }
        }
    }
    
    // 2. 接受任何错误
    println!("\n2. 接受任何错误类型的函数:");
    
    let errors: Vec<Box<dyn Error>> = vec![
        Box::new(CustomError {
            code: 1001,
            message: "测试1".to_string(),
        }),
        Box::new(AnotherError {
            context: "操作".to_string(),
            details: "测试2".to_string(),
        }),
        Box::new(io::Error::new(io::ErrorKind::Other, "测试3")),
        Box::new("字符串错误".to_string()),
    ];
    
    for error in errors {
        println!("  {}", accept_any_error(error));
    }
    
    // 3. 错误类型转换
    println!("\n3. 错误类型转换:");
    
    let converter = ErrorConverter;
    
    // 转换为 Box<dyn Error>
    let custom_error = CustomError {
        code: 3001,
        message: "可转换的错误".to_string(),
    };
    
    let boxed_error = converter.to_boxed(custom_error);
    println!("  转换为 Box<dyn Error>: {}", boxed_error);
    
    // 尝试转换回来
    if let Some(recovered) = converter.from_boxed::<CustomError>(boxed_error) {
        println!("  成功恢复 CustomError: {}", recovered);
    }
    
    // 4. 动态错误集合
    println!("\n4. 动态错误集合:");
    
    let mut collection = DynamicErrorCollection::new();
    
    collection.add(CustomError {
        code: 1,
        message: "第一个错误".to_string(),
    });
    
    collection.add(AnotherError {
        context: "test".to_string(),
        details: "第二个错误".to_string(),
    });
    
    collection.add_boxed(Box::new(io::Error::new(
        io::ErrorKind::Other,
        "第三个错误"
    )));
    
    println!("  集合大小: {}", collection.errors.len());
    println!("  包含 CustomError: {}", collection.contains_type::<CustomError>());
    println!("  包含 AnotherError: {}", collection.contains_type::<AnotherError>());
    println!("  包含 io::Error: {}", collection.contains_type::<io::Error>());
    
    // 提取特定类型的错误
    let custom_errors = collection.extract_type::<CustomError>();
    println!("  提取的 CustomError 数量: {}", custom_errors.len());
    println!("  剩余错误数量: {}", collection.errors.len());
    
    // 5. 性能对比
    println!("\n5. 静态 vs 动态错误性能对比:");
    benchmark_static_vs_dynamic();
    
    // 6. 实际应用：插件系统
    println!("\n6. 实际应用：插件系统错误处理:");
    
    use plugin_system::*;
    
    let mut manager = PluginManager::new();
    
    manager.add_plugin(FileReaderPlugin);
    manager.add_plugin(DataProcessorPlugin);
    manager.add_plugin(NetworkPlugin);
    
    match manager.run_all() {
        Ok(_) => println!("  所有插件执行成功"),
        Err(errors) => {
            println!("  部分插件执行失败，错误数: {}", errors.len());
            manager.analyze_errors(&errors);
        }
    }
    
    // 7. Box<dyn Error> 的限制和解决方案
    println!("\n7. Box<dyn Error> 的限制和解决方案:");
    
    println!("  限制1: 无法克隆 Box<dyn Error>");
    
    // 解决方案：实现克隆trait
    #[derive(Clone)]
    struct CloneableError {
        message: String,
    }
    
    impl fmt::Display for CloneableError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            write!(f, "可克隆错误: {}", self.message)
        }
    }
    
    impl Error for CloneableError {}
    
    let cloneable = CloneableError {
        message: "测试".to_string(),
    };
    
    let boxed_cloneable: Box<dyn Error> = Box::new(cloneable.clone());
    println!("  可克隆错误示例: {}", boxed_cloneable);
    
    println!("\n  限制2: 类型信息有限");
    println!("  解决方案: 使用 type_id() 和 downcast_ref()");
    
    println!("\n  限制3: 性能开销（动态分发和堆分配）");
    println!("  解决方案: 在性能关键路径使用静态错误类型");
    
    // 8. Send + Sync bounds
    println!("\n8. Send + Sync bounds 的重要性:");
    
    // 多线程安全的错误类型
    struct ThreadSafeError {
        message: String,
    }
    
    impl fmt::Display for ThreadSafeError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            write!(f, "线程安全错误: {}", self.message)
        }
    }
    
    impl Error for ThreadSafeError {}
    
    // 自动实现 Send + Sync（因为所有字段都实现了）
    unsafe impl Send for ThreadSafeError {}
    unsafe impl Sync for ThreadSafeError {}
    
    let thread_safe_error: Box<dyn Error + Send + Sync> = 
        Box::new(ThreadSafeError {
            message: "可在线程间传递".to_string(),
        });
    
    println!("  线程安全错误: {}", thread_safe_error);
    
    // 9. 实际场景建议
    println!("\n9. 实际场景使用建议:");
    
    println!("  ✅ 适合使用 Box<dyn Error> 的场景:");
    println!("     1. 应用程序的 main 函数返回值");
    println!("     2. 插件系统或动态加载的模块");
    println!("     3. 快速原型开发");
    println!("     4. 需要处理未知第三方错误时");
    
    println!("\n  ⚠️  需要注意的场景:");
    println!("     1. 性能关键路径（考虑静态类型）");
    println!("     2. 需要频繁克隆错误时");
    println!("     3. 需要精确类型匹配时");
    
    println!("\n  🔧 最佳实践:");
    println!("     1. 使用 Box<dyn Error + Send + Sync> 用于多线程");
    println!("     2. 为常见错误类型实现 From trait");
    println!("     3. 提供错误分析和诊断工具");
    println!("     4. 考虑使用 anyhow 或 eyre 库简化使用");
}

// 为测试添加的额外实现
impl Clone for CustomError {
    fn clone(&self) -> Self {
        CustomError {
            code: self.code,
            message: self.message.clone(),
        }
    }
}

impl Clone for AnotherError {
    fn clone(&self) -> Self {
        AnotherError {
            context: self.context.clone(),
            details: self.details.clone(),
        }
    }
}
```

#### 3.4.2 动态错误类型的优缺点

让我们详细对比动态错误和静态错误的优缺点：

```rust
// 示例 3.4.2: 动态错误类型的优缺点对比
use std::error::Error;
use std::fmt;
use std::time::Instant;

// 静态错误类型（枚举）
#[derive(Debug, Clone)]
enum StaticAppError {
    Io(String),
    Network { url: String, status: u16 },
    Validation { field: String, reason: String },
    Database { query: String, code: String },
    Business(String),
}

impl fmt::Display for StaticAppError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            StaticAppError::Io(msg) => write!(f, "IO错误: {}", msg),
            StaticAppError::Network { url, status } => 
                write!(f, "网络错误: {} (状态: {})", url, status),
            StaticAppError::Validation { field, reason } => 
                write!(f, "验证错误: {} - {}", field, reason),
            StaticAppError::Database { query, code } => 
                write!(f, "数据库错误: {} ({})", query, code),
            StaticAppError::Business(msg) => 
                write!(f, "业务错误: {}", msg),
        }
    }
}

impl Error for StaticAppError {}

// 使用静态错误类型的函数
fn static_error_demo() -> Result<(), StaticAppError> {
    // 明确的错误类型，编译器可以优化
    Err(StaticAppError::Io("文件不存在".to_string()))
}

// 动态错误类型
type DynamicAppError = Box<dyn Error + Send + Sync + 'static>;

// 使用动态错误类型的函数
fn dynamic_error_demo() -> Result<(), DynamicAppError> {
    // 可以返回任何错误类型
    Err(Box::new(std::io::Error::new(
        std::io::ErrorKind::NotFound,
        "文件不存在"
    )))
}

// 性能对比测试
fn performance_comparison() {
    const ITERATIONS: usize = 1_000_000;
    
    println!("性能对比测试 ({} 次迭代):", ITERATIONS);
    
    // 静态错误性能
    let start = Instant::now();
    for i in 0..ITERATIONS {
        let _: Result<(), StaticAppError> = if i % 2 == 0 {
            Ok(())
        } else {
            Err(StaticAppError::Io(format!("错误 {}", i)))
        };
    }
    let static_time = start.elapsed();
    
    // 动态错误性能
    let start = Instant::now();
    for i in 0..ITERATIONS {
        let _: Result<(), DynamicAppError> = if i % 2 == 0 {
            Ok(())
        } else {
            Err(Box::new(StaticAppError::Io(format!("错误 {}", i))))
        };
    }
    let dynamic_time = start.elapsed();
    
    println!("  静态错误: {:?}", static_time);
    println!("  动态错误: {:?}", dynamic_time);
    println!("  动态/静态比例: {:.1}x", 
             dynamic_time.as_nanos() as f64 / static_time.as_nanos() as f64);
}

// 内存使用对比
fn memory_comparison() {
    use std::mem::size_of;
    
    println!("\n内存使用对比:");
    
    println!("  StaticAppError 大小: {} 字节", size_of::<StaticAppError>());
    println!("  DynamicAppError 大小: {} 字节", size_of::<DynamicAppError>());
    println!("  Box<StaticAppError> 大小: {} 字节", size_of::<Box<StaticAppError>>());
    
    // 实际错误实例大小
    let static_error = StaticAppError::Io("测试".to_string());
    let dynamic_error: DynamicAppError = Box::new(static_error.clone());
    
    println!("  实际错误大小对比:");
    println!("    静态实例: 变体大小 + 字符串大小");
    println!("    动态实例: 指针(8) + vtable指针(8) + 错误数据");
}

// 类型安全对比
fn type_safety_comparison() {
    println!("\n类型安全对比:");
    
    // 静态错误：编译器强制处理所有情况
    let static_error = StaticAppError::Validation {
        field: "email".to_string(),
        reason: "无效格式".to_string(),
    };
    
    match static_error {
        StaticAppError::Io(_) => println!("  IO错误"),
        StaticAppError::Network { .. } => println!("  网络错误"),
        StaticAppError::Validation { field, reason } => 
            println!("  验证错误: {} - {}", field, reason),
        StaticAppError::Database { .. } => println!("  数据库错误"),
        StaticAppError::Business(_) => println!("  业务错误"),
        // 编译器会检查是否所有情况都处理了
    }
    
    // 动态错误：运行时类型检查
    let dynamic_error: DynamicAppError = Box::new(StaticAppError::Business("测试".to_string()));
    
    if dynamic_error.is::<StaticAppError>() {
        println!("  动态错误是 StaticAppError 类型");
        
        if let Some(static_err) = dynamic_error.downcast_ref::<StaticAppError>() {
            match static_err {
                StaticAppError::Business(msg) => 
                    println!("  具体是业务错误: {}", msg),
                _ => println!("  其他类型的 StaticAppError"),
            }
        }
    }
}

// 错误处理灵活性对比
fn flexibility_comparison() {
    println!("\n灵活性对比:");
    
    // 静态错误的灵活性：通过 From trait
    #[derive(Debug)]
    struct ThirdPartyError(String);
    
    impl fmt::Display for ThirdPartyError {
        fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
            write!(f, "第三方错误: {}", self.0)
        }
    }
    
    impl Error for ThirdPartyError {}
    
    // 需要为每个第三方错误实现 From trait
    impl From<ThirdPartyError> for StaticAppError {
        fn from(error: ThirdPartyError) -> Self {
            StaticAppError::Business(format!("第三方错误: {}", error.0))
        }
    }
    
    // 动态错误的灵活性：自动兼容
    fn accept_dynamic(error: DynamicAppError) {
        println!("  接受动态错误: {}", error);
    }
    
    // 可以接受任何错误
    accept_dynamic(Box::new(ThirdPartyError("测试1".to_string())));
    accept_dynamic(Box::new(std::io::Error::new(
        std::io::ErrorKind::Other, 
        "测试2"
    )));
    accept_dynamic(Box::new("字符串错误".to_string()));
}

// 错误传播对比
fn error_propagation_comparison() {
    println!("\n错误传播对比:");
    
    // 静态错误传播
    fn static_layer1() -> Result<(), StaticAppError> {
        static_layer2()
    }
    
    fn static_layer2() -> Result<(), StaticAppError> {
        static_layer3()
    }
    
    fn static_layer3() -> Result<(), StaticAppError> {
        Err(StaticAppError::Io("底层错误".to_string()))
    }
    
    // 动态错误传播
    fn dynamic_layer1() -> Result<(), DynamicAppError> {
        dynamic_layer2()
    }
    
    fn dynamic_layer2() -> Result<(), DynamicAppError> {
        dynamic_layer3()
    }
    
    fn dynamic_layer3() -> Result<(), DynamicAppError> {
        Err(Box::new(std::io::Error::new(
            std::io::ErrorKind::Other,
            "底层错误"
        )))
    }
    
    println!("  静态错误传播:");
    match static_layer1() {
        Ok(_) => println!("    成功"),
        Err(e) => println!("    错误: {}", e),
    }
    
    println!("  动态错误传播:");
    match dynamic_layer1() {
        Ok(_) => println!("    成功"),
        Err(e) => println!("    错误: {}", e),
    }
}

// 实际项目中的混合使用
fn hybrid_approach() {
    println!("\n混合使用策略:");
    
    // 库内部使用静态错误
    mod my_library {
        use super::*;
        
        #[derive(Debug)]
        pub enum LibraryError {
            InvalidInput(String),
            ComputationFailed(i32),
            ResourceBusy,
        }
        
        impl fmt::Display for LibraryError {
            fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
                match self {
                    LibraryError::InvalidInput(msg) => 
                        write!(f, "无效输入: {}", msg),
                    LibraryError::ComputationFailed(code) => 
                        write!(f, "计算失败，代码: {}", code),
                    LibraryError::ResourceBusy => 
                        write!(f, "资源忙"),
                }
            }
        }
        
        impl Error for LibraryError {}
        
        pub fn library_function() -> Result<(), LibraryError> {
            // 库内部使用明确的错误类型
            Err(LibraryError::InvalidInput("测试".to_string()))
        }
    }
    
    // 应用程序使用动态错误
    fn application_function() -> Result<(), DynamicAppError> {
        // 调用库函数，转换错误
        my_library::library_function()?;
        
        // 也可以混合其他错误
        std::fs::read_to_string("missing.txt")?;
        
        Ok(())
    }
    
    match application_function() {
        Ok(_) => println!("  应用程序成功"),
        Err(e) => {
            println!("  应用程序失败: {}", e);
            
            // 可以检查错误来源
            if e.is::<my_library::LibraryError>() {
                println!("  错误来自库");
            } else if e.is::<std::io::Error>() {
                println!("  错误来自IO操作");
            }
        }
    }
}

// 选择指南
fn selection_guide() {
    println!("\n=== 错误类型选择指南 ===");
    
    println!("\n选择静态错误（枚举）当:");
    println!("  ✅ 需要最佳性能时");
    println!("  ✅ 错误类型固定且已知时");
    println!("  ✅ 需要完全的类型安全时");
    println!("  ✅ 开发库或框架时");
    println!("  ✅ 需要模式匹配所有错误情况时");
    
    println!("\n选择动态错误（Box<dyn Error>）当:");
    println!("  ✅ 需要最大灵活性时");
    println!("  ✅ 处理未知的第三方错误时");
    println!("  ✅ 快速原型开发时");
    println!("  ✅ 应用程序的 main 函数中");
    println!("  ✅ 插件系统或动态加载时");
    
    println!("\n混合使用策略:");
    println!("  🔄 库内部使用静态错误，对外提供动态错误");
    println!("  🔄 性能关键路径用静态，其他用动态");
    println!("  🔄 使用 anyhow/eyre 简化应用程序错误处理");
}

fn main() {
    println!("=== 动态错误类型的优缺点对比 ===\n");
    
    // 运行所有对比
    performance_comparison();
    memory_comparison();
    type_safety_comparison();
    flexibility_comparison();
    error_propagation_comparison();
    hybrid_approach();
    selection_guide();
    
    // 实际代码示例
    println!("\n=== 实际代码示例 ===");
    
    println!("\n示例1: 静态错误使用");
    match static_error_demo() {
        Ok(_) => println!("  静态示例成功"),
        Err(e) => println!("  静态示例失败: {}", e),
    }
    
    println!("\n示例2: 动态错误使用");
    match dynamic_error_demo() {
        Ok(_) => println!("  动态示例成功"),
        Err(e) => {
            println!("  动态示例失败: {}", e);
            
            // 动态错误的优势：可以轻松处理不同类型
            if let Some(io_err) = e.downcast_ref::<std::io::Error>() {
                println!("  这是IO错误，类型: {:?}", io_err.kind());
            }
        }
    }
}

// 为性能测试添加的实现
impl StaticAppError {
    // 辅助方法
    fn is_io(&self) -> bool {
        matches!(self, StaticAppError::Io(_))
    }
    
    fn is_network(&self) -> bool {
        matches!(self, StaticAppError::Network { .. })
    }
}
```

#### 3.4.3 anyhow 库简介

`anyhow` 是一个流行的错误处理库，专门为应用程序设计，简化了错误处理：

```rust
// 示例 3.4.3: anyhow 库简介
// 注意：这个示例需要添加 anyhow 依赖到 Cargo.toml
// [dependencies]
// anyhow = "1.0"

// 在实际代码中，你需要取消注释下面的 use 语句
// use anyhow::{anyhow, bail, ensure, Context, Result};

// 由于我们不能在示例中实际使用 anyhow（需要依赖），
// 这里模拟 anyhow 的核心功能来演示其用法

// 模拟 anyhow::Error
#[derive(Debug)]
struct AnyhowError {
    message: String,
    source: Option<Box<dyn std::error::Error + Send + Sync>>,
}

impl std::fmt::Display for AnyhowError {
    fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
        write!(f, "{}", self.message)
    }
}

impl std::error::Error for AnyhowError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        self.source.as_ref().map(|e| e.as_ref())
    }
}

// 模拟 anyhow::Result
type AnyhowResult<T> = std::result::Result<T, AnyhowError>;

// 模拟 anyhow! 宏
macro_rules! anyhow {
    ($($arg:tt)*) => {{
        AnyhowResult::Err(AnyhowError {
            message: format!($($arg)*),
            source: None,
        })
    }};
}

// 模拟 bail! 宏
macro_rules! bail {
    ($($arg:tt)*) => {
        return anyhow!($($arg)*)
    };
}

// 模拟 ensure! 宏
macro_rules! ensure {
    ($condition:expr, $($arg:tt)*) => {
        if !$condition {
            bail!($($arg)*);
        }
    };
}

// 模拟 Context trait
trait Context<T, E> {
    fn context<C>(self, context: C) -> AnyhowResult<T>
    where
        C: std::fmt::Display + Send + Sync + 'static;
    
    fn with_context<C, F>(self, f: F) -> AnyhowResult<T>
    where
        C: std::fmt::Display + Send + Sync + 'static,
        F: FnOnce() -> C;
}

impl<T, E> Context<T, E> for std::result::Result<T, E>
where
    E: std::error::Error + Send + Sync + 'static,
{
    fn context<C>(self, context: C) -> AnyhowResult<T>
    where
        C: std::fmt::Display + Send + Sync + 'static,
    {
        self.map_err(|e| AnyhowError {
            message: context.to_string(),
            source: Some(Box::new(e)),
        })
    }
    
    fn with_context<C, F>(self, f: F) -> AnyhowResult<T>
    where
        C: std::fmt::Display + Send + Sync + 'static,
        F: FnOnce() -> C,
    {
        self.map_err(|e| {
            let context = f();
            AnyhowError {
                message: context.to_string(),
                source: Some(Box::new(e)),
            }
        })
    }
}

// 演示 anyhow 的使用
fn demonstrate_anyhow_usage() {
    println!("=== anyhow 库使用演示 ===\n");
    
    // 1. 基本错误创建
    println!("1. 基本错误创建:");
    
    fn create_error() -> AnyhowResult<()> {
        // 使用 anyhow! 宏创建错误
        let _: () = anyhow!("这是一个错误消息")?;
        Ok(())
    }
    
    match create_error() {
        Ok(_) => println!("  成功（不应该发生）"),
        Err(e) => println!("  错误: {}", e),
    }
    
    // 2. 使用 bail! 提前返回
    println!("\n2. 使用 bail! 提前返回:");
    
    fn validate_input(input: &str) -> AnyhowResult<()> {
        if input.is_empty() {
            bail!("输入不能为空");
        }
        
        if input.len() > 100 {
            bail!("输入太长 ({} 字符)，最大 100 字符", input.len());
        }
        
        Ok(())
    }
    
    let test_inputs = ["", "正常输入", &"x".repeat(150)];
    
    for input in test_inputs {
        match validate_input(input) {
            Ok(_) => println!("  输入 '{}' 验证通过", input),
            Err(e) => println!("  输入 '{}' 验证失败: {}", input, e),
        }
    }
    
    // 3. 使用 ensure! 进行条件检查
    println!("\n3. 使用 ensure! 进行条件检查:");
    
    fn process_value(value: i32) -> AnyhowResult<()> {
        ensure!(value >= 0, "值不能为负数，得到: {}", value);
        ensure!(value <= 100, "值不能超过 100，得到: {}", value);
        ensure!(value % 2 == 0, "值必须是偶数，得到: {}", value);
        
        println!("  处理值: {}", value);
        Ok(())
    }
    
    let test_values = [-5, 50, 150, 33];
    
    for value in test_values {
        match process_value(value) {
            Ok(_) => println!("  值 {} 处理成功", value),
            Err(e) => println!("  值 {} 处理失败: {}", value, e),
        }
    }
    
    // 4. 添加上下文信息
    println!("\n4. 添加上下文信息:");
    
    fn read_config_file() -> std::io::Result<String> {
        // 模拟IO错误
        Err(std::io::Error::new(
            std::io::ErrorKind::NotFound,
            "config.toml"
        ))
    }
    
    fn load_application_config() -> AnyhowResult<String> {
        // 使用 .context() 添加上下文
        let config = read_config_file()
            .context("读取配置文件失败")?;
        
        Ok(config)
    }
    
    fn initialize_application() -> AnyhowResult<()> {
        // 使用 .with_context() 延迟计算上下文
        let config = load_application_config()
            .with_context(|| format!("初始化应用程序时，当前目录: {:?}", std::env::current_dir()))?;
        
        println!("  加载配置: {}", config);
        Ok(())
    }
    
    match initialize_application() {
        Ok(_) => println!("  应用程序初始化成功"),
        Err(e) => {
            println!("  应用程序初始化失败: {}", e);
            
            // 显示错误链
            let mut current = &e as &dyn std::error::Error;
            let mut depth = 1;
            
            while let Some(source) = current.source() {
                println!("    ↓ 原因{}: {}", depth, source);
                current = source;
                depth += 1;
            }
        }
    }
    
    // 5. 错误链和根本原因
    println!("\n5. 错误链和根本原因:");
    
    fn complex_operation() -> AnyhowResult<()> {
        // 模拟多层操作
        layer1()?;
        Ok(())
    }
    
    fn layer1() -> AnyhowResult<()> {
        layer2().context("第一层操作失败")?;
        Ok(())
    }
    
    fn layer2() -> AnyhowResult<()> {
        layer3().context("第二层操作失败")?;
        Ok(())
    }
    
    fn layer3() -> AnyhowResult<()> {
        // 底层错误
        let io_error = std::io::Error::new(
            std::io::ErrorKind::PermissionDenied,
            "权限被拒绝"
        );
        
        Err(AnyhowError {
            message: "第三层操作失败".to_string(),
            source: Some(Box::new(io_error)),
        })
    }
    
    match complex_operation() {
        Ok(_) => println!("  复杂操作成功"),
        Err(e) => {
            println!("  复杂操作失败: {}", e);
            
            // anyhow 提供了方便的方法获取根本原因
            let root_cause = e.source()
                .and_then(|s| s.source())
                .unwrap_or(&e);
            
            println!("  根本原因: {}", root_cause);
        }
    }
    
    // 6. 在 main 函数中使用
    println!("\n6. 在 main 函数中使用 anyhow:");
    
    fn application_main() -> AnyhowResult<()> {
        println!("  应用程序启动");
        
        // 各种可能失败的操作
        let config = std::fs::read_to_string("config.toml")
            .context("读取配置文件失败")?;
        
        let port: u16 = std::env::var("PORT")
            .unwrap_or_else(|_| "8080".to_string())
            .parse()
            .context("解析端口号失败")?;
        
        println!("  配置: {} 字节，端口: {}", config.len(), port);
        
        ensure!(port > 1024, "端口号必须大于 1024，得到: {}", port);
        
        Ok(())
    }
    
    // 模拟运行应用程序
    match application_main() {
        Ok(_) => println!("  应用程序执行成功"),
        Err(e) => {
            println!("  应用程序执行失败: {}", e);
            // 在实际的 anyhow 中，main 函数返回错误时会自动打印
        }
    }
    
    // 7. 与标准库错误互操作
    println!("\n7. 与标准库错误互操作:");
    
    fn mixed_error_handling() -> AnyhowResult<()> {
        // 可以混合使用标准库错误和 anyhow 错误
        
        // 标准库错误会自动转换为 anyhow::Error
        let _file = std::fs::File::open("missing.txt")?;
        
        // 也可以手动转换
        let parse_result: std::result::Result<i32, _> = "abc".parse();
        let _number = parse_result
            .map_err(|e| AnyhowError {
                message: format!("解析失败: {}", e),
                source: Some(Box::new(e)),
            })?;
        
        Ok(())
    }
    
    match mixed_error_handling() {
        Ok(_) => println!("  混合错误处理成功"),
        Err(e) => println!("  混合错误处理失败: {}", e),
    }
    
    // 8. anyhow 的优势总结
    println!("\n8. anyhow 的优势总结:");
    
    println!("  ✅ 极简的 API: Result<T> 而不是 Result<T, E>");
    println!("  ✅ 方便的上下文添加: .context() 和 .with_context()");
    println!("  ✅ 实用的宏: anyhow!, bail!, ensure!");
    println!("  ✅ 优秀的错误链支持");
    println!("  ✅ 与标准库完美集成");
    println!("  ✅ 适合应用程序开发（不适合库开发）");
    
    // 9. 实际项目示例
    println!("\n9. 实际项目示例:");
    
    struct AppConfig {
        database_url: String,
        redis_url: String,
        port: u16,
    }
    
    fn load_app_config() -> AnyhowResult<AppConfig> {
        // 从环境变量加载配置
        let database_url = std::env::var("DATABASE_URL")
            .context("DATABASE_URL 环境变量未设置")?;
        
        let redis_url = std::env::var("REDIS_URL")
            .unwrap_or_else(|_| "redis://localhost:6379".to_string());
        
        let port = std::env::var("PORT")
            .unwrap_or_else(|_| "8080".to_string())
            .parse()
            .context("PORT 必须是有效的端口号")?;
        
        ensure!(port > 0 && port < 65536, 
                "端口号必须在 1-65535 范围内，得到: {}", port);
        
        Ok(AppConfig {
            database_url,
            redis_url,
            port,
        })
    }
    
    // 设置测试环境变量
    std::env::set_var("DATABASE_URL", "postgres://localhost/db");
    
    match load_app_config() {
        Ok(config) => {
            println!("  配置加载成功:");
            println!("    数据库: {}", config.database_url);
            println!("    Redis: {}", config.redis_url);
            println!("    端口: {}", config.port);
        }
        Err(e) => {
            println!("  配置加载失败: {}", e);
        }
    }
    
    // 清理环境变量
    std::env::remove_var("DATABASE_URL");
}

// 模拟真实的 anyhow 使用场景
fn real_world_example() -> AnyhowResult<()> {
    // 这个函数模拟了一个真实的应用程序函数
    
    println!("\n=== 真实世界示例 ===");
    
    // 1. 读取和解析配置文件
    let config_content = std::fs::read_to_string("config.json")
        .context("无法读取配置文件")?;
    
    let config: serde_json::Value = serde_json::from_str(&config_content)
        .context("解析配置文件失败")?;
    
    // 2. 验证配置
    let server_port = config["server"]["port"]
        .as_u64()
        .context("配置中缺少 server.port")?;
    
    ensure!(server_port > 1024, 
            "server.port 必须大于 1024，得到: {}", server_port);
    
    // 3. 连接数据库
    let database_url = config["database"]["url"]
        .as_str()
        .context("配置中缺少 database.url")?;
    
    println!("  连接到数据库: {}", database_url);
    
    // 模拟数据库操作
    if database_url.contains("error") {
        bail!("数据库连接失败: {}", database_url);
    }
    
    // 4. 启动服务器
    println!("  启动服务器，端口: {}", server_port);
    
    // 模拟服务器错误
    if server_port == 8080 {
        bail!("端口 8080 已被占用");
    }
    
    Ok(())
}

// 模拟 serde_json
mod serde_json {
    #[derive(Debug)]
    pub enum Value {
        Null,
        Bool(bool),
        Number(Number),
        String(String),
        Array(Vec<Value>),
        Object(std::collections::HashMap<String, Value>),
    }
    
    #[derive(Debug)]
    pub struct Number(u64);
    
    impl Value {
        pub fn as_u64(&self) -> Option<u64> {
            match self {
                Value::Number(n) => Some(n.0),
                _ => None,
            }
        }
        
        pub fn as_str(&self) -> Option<&str> {
            match self {
                Value::String(s) => Some(s),
                _ => None,
            }
        }
    }
    
    pub fn from_str(s: &str) -> Result<Value, String> {
        // 简化实现
        if s.contains("error") {
            Err("无效的JSON".to_string())
        } else {
            let mut map = std::collections::HashMap::new();
            
            let mut server_map = std::collections::HashMap::new();
            server_map.insert("port".to_string(), Value::Number(Number(8080)));
            
            let mut database_map = std::collections::HashMap::new();
            database_map.insert("url".to_string(), 
                               Value::String("postgres://localhost/db".to_string()));
            
            map.insert("server".to_string(), Value::Object(server_map));
            map.insert("database".to_string(), Value::Object(database_map));
            
            Ok(Value::Object(map))
        }
    }
}

fn main() {
    demonstrate_anyhow_usage();
    
    // 运行真实世界示例
    match real_world_example() {
        Ok(_) => println!("\n应用程序执行成功"),
        Err(e) => {
            println!("\n应用程序执行失败: {}", e);
            println!("错误链:");
            
            let mut current = &e as &dyn std::error::Error;
            let mut depth = 1;
            
            while let Some(source) = current.source() {
                println!("  {}. {}", depth, source);
                current = source;
                depth += 1;
            }
        }
    }
    
    // anyhow 使用建议
    println!("\n=== anyhow 使用建议 ===");
    
    println!("  🎯 适用场景:");
    println!("    1. 命令行工具");
    println!("    2. Web 应用程序");
    println!("    3. 后台服务");
    println!("    4. 快速原型");
    
    println!("\n  ⚠️  不适用场景:");
    println!("    1. 公共库/框架开发（使用 thiserror）");
    println!("    2. 需要精确错误类型的场景");
    println!("    3. 性能极其关键的代码路径");
    
    println!("\n  📚 学习资源:");
    println!("    1. anyhow 官方文档: https://docs.rs/anyhow");
    println!("    2. Rust 错误处理指南");
    println!("    3. 实际项目参考: ripgrep, fd 等工具");
}
```

#### 3.4.4 thiserror 库简介

`thiserror` 是另一个流行的错误处理库，专门为库开发设计，可以简化自定义错误类型的实现：

```rust
// 示例 3.4.4: thiserror 库简介
// 注意：这个示例需要添加 thiserror 依赖到 Cargo.toml
// [dependencies]
// thiserror = "1.0"

// 由于我们不能在示例中实际使用 thiserror（需要依赖），
// 这里模拟 thiserror 的核心功能来演示其用法

// 模拟 #[derive(Error)] 宏的功能
macro_rules! derive_error {
    (
        $(#[$meta:meta])*
        $vis:vis enum $name:ident {
            $(
                $(#[$variant_meta:meta])*
                $variant:ident $( ($($field:ident : $ty:ty),*) )? $( { $($field_named:ident : $ty_named:ty),* } )?,
            )*
        }
    ) => {
        $(#[$meta])*
        $vis enum $name {
            $(
                $(#[$variant_meta])*
                $variant $( ($($field : $ty),*) )? $( { $($field_named : $ty_named),* } )?,
            )*
        }
        
        impl std::fmt::Display for $name {
            fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
                match self {
                    $(
                        $name::$variant $(( $($field),* ))? $({ $($field_named),* })? => {
                            write!(f, "{}", stringify!($variant))
                        }
                    )*
                }
            }
        }
        
        impl std::error::Error for $name {
            fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
                match self {
                    $(
                        $name::$variant $(( $($field),* ))? $({ $($field_named),* })? => {
                            None
                        }
                    )*
                }
            }
        }
    };
}

// 模拟 #[error] 属性
macro_rules! error_attr {
    ($msg:literal) => {
        // 简化实现，实际 thiserror 会生成更复杂的代码
    };
}

// 模拟 #[from] 属性
macro_rules! from_attr {
    () => {
        // 简化实现
    };
}

// 演示 thiserror 的使用模式
fn demonstrate_thiserror_usage() {
    println!("=== thiserror 库使用演示 ===\n");
    
    // 1. 基本错误定义
    println!("1. 基本错误定义:");
    
    // 使用模拟的宏定义错误类型
    derive_error! {
        #[derive(Debug)]
        pub enum BasicError {
            Io(std::io::Error),
            Parse(String),
            Validation { field: String, value: String },
            Network(u16),  // 状态码
        }
    }
    
    // 手动实现 Display 以显示更好的错误消息
    impl std::fmt::Display for BasicError {
        fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {
            match self {
                BasicError::Io(e) => write!(f, "IO错误: {}", e),
                BasicError::Parse(msg) => write!(f, "解析错误: {}", msg),
                BasicError::Validation { field, value } => 
                    write!(f, "验证错误: 字段 '{}' 的值 '{}' 无效", field, value),
                BasicError::Network(code) => write!(f, "网络错误: 状态码 {}", code),
            }
        }
    }
    
    let test_errors = vec![
        BasicError::Io(std::io::Error::new(
            std::io::ErrorKind::NotFound, 
            "文件不存在"
        )),
        BasicError::Parse("无效的格式".to_string()),
        BasicError::Validation { 
            field: "email".to_string(), 
            value: "invalid".to_string() 
        },
        BasicError::Network(404),
    ];
    
    for (i, error) in test_errors.iter().enumerate() {
        println!("  错误 {}: {}", i + 1, error);
        println!("    调试信息: {:?}", error);
        
        if let Some(source) = error.source() {
            println!("    来源: {}", source);
        }
    }
    
    // 2. 错误转换（From trait）
    println!("\n2. 错误转换（From trait）:");
    
    // 手动实现 From trait（在实际 thiserror 中可以用 #[from] 属性）
    impl From<std::io::Error> for BasicError {
        fn from(error: std::io::Error) -> Self {
            BasicError::Io(error)
        }
    }
    
    // 使用 From trait 进行错误转换
    fn read_file(path: &str) -> Result<String, BasicError> {
        // ? 运算符会自动转换 std::io::Error 到 BasicError
        let content = std::fs::read_to_string(path)?;
        Ok(content)
    }
    
    // 测试文件读取
    match read_file("missing.txt") {
        Ok(content) => println!("  文件内容: {}", content),
        Err(e) => println!("  读取失败: {}", e),
    }
    
    // 3. 带有格式化消息的错误
    println!("\n3. 带有格式化消息的错误:");
    
    derive_error! {
        #[derive(Debug)]
        pub enum FormattedError {
            #[error("文件 {path} 不存在")]
            FileNotFound { path: String },
            
            #[error("用户 {user_id} 没有权限访问 {resource}")]
            PermissionDenied { user_id: String, resource: String },
            
            #[error("数值 {value} 超出范围 [{min}, {max}]")]
            OutOfRange { value: i32, min: i32, max: i32 },
            
            #[error("配置错误: {0}")]
            Config(String),
        }
    }
    
    // 手动实现 Display（模拟 #[error] 属性的效果）
    impl std::fmt::Display for FormattedError {
        fn fmt(&self, f: &mut std::fmt::Formatter) -> fmt::Result {
            match self {
                FormattedError::FileNotFound { path } => 
                    write!(f, "文件 {} 不存在", path),
                FormattedError::PermissionDenied { user_id, resource } => 
                    write!(f, "用户 {} 没有权限访问 {}", user_id, resource),
                FormattedError::OutOfRange { value, min, max } => 
                    write!(f, "数值 {} 超出范围 [{}, {}]", value, min, max),
                FormattedError::Config(msg) => 
                    write!(f, "配置错误: {}", msg),
            }
        }
    }
    
    let formatted_errors = vec![
        FormattedError::FileNotFound { 
            path: "/etc/config.toml".to_string() 
        },
        FormattedError::PermissionDenied { 
            user_id: "alice".to_string(), 
            resource: "/var/log".to_string() 
        },
        FormattedError::OutOfRange { 
            value: 150, 
            min: 0, 
            max: 100 
        },
        FormattedError::Config("无效的格式".to_string()),
    ];
    
    for error in formatted_errors {
        println!("  {}", error);
    }
    
    // 4. 错误链支持
    println!("\n4. 错误链支持:");
    
    derive_error! {
        #[derive(Debug)]
        pub enum ChainedError {
            #[error("应用程序错误")]
            App {
                #[source]
                source: std::io::Error,
                context: String,
            },
            
            #[error("处理失败")]
            Processing(#[source] BasicError),
            
            #[error("网络请求失败: {url}")]
            Request {
                url: String,
                #[source]
                inner: FormattedError,
            },
        }
    }
    
    // 手动实现 Display 和 source
    impl std::fmt::Display for ChainedError {
        fn fmt(&self, f: &mut std::fmt::Formatter) -> fmt::Result {
            match self {
                ChainedError::App { context, .. } => 
                    write!(f, "应用程序错误: {}", context),
                ChainedError::Processing(_) => 
                    write!(f, "处理失败"),
                ChainedError::Request { url, .. } => 
                    write!(f, "网络请求失败: {}", url),
            }
        }
    }
    
    impl std::error::Error for ChainedError {
        fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
            match self {
                ChainedError::App { source, .. } => Some(source),
                ChainedError::Processing(e) => Some(e),
                ChainedError::Request { inner, .. } => Some(inner),
            }
        }
    }
    
    // 创建错误链
    let io_error = std::io::Error::new(
        std::io::ErrorKind::Other, 
        "底层IO错误"
    );
    
    let basic_error = BasicError::Io(io_error);
    
    let chained_error = ChainedError::Processing(basic_error);
    
    println!("  错误链示例:");
    println!("    顶层: {}", chained_error);
    
    if let Some(source) = chained_error.source() {
        println!("    来源: {}", source);
        
        if let Some(source2) = source.source() {
            println!("    根本原因: {}", source2);
        }
    }
    
    // 5. 实际库开发示例
    println!("\n5. 实际库开发示例:");
    
    // 模拟一个数学库的错误
    mod math_library {
        use super::*;
        
        derive_error! {
            #[derive(Debug)]
            pub enum MathError {
                #[error("除以零")]
                DivisionByZero,
                
                #[error("负数的平方根: {value}")]
                NegativeSquareRoot { value: f64 },
                
                #[error("数值溢出: {operation}")]
                Overflow { operation: String },
                
                #[error("解析错误: {0}")]
                Parse(String),
            }
        }
        
        impl std::fmt::Display for MathError {
            fn fmt(&self, f: &mut std::fmt::Formatter) -> fmt::Result {
                match self {
                    MathError::DivisionByZero => 
                        write!(f, "除以零"),
                    MathError::NegativeSquareRoot { value } => 
                        write!(f, "负数的平方根: {}", value),
                    MathError::Overflow { operation } => 
                        write!(f, "数值溢出: {}", operation),
                    MathError::Parse(msg) => 
                        write!(f, "解析错误: {}", msg),
                }
            }
        }
        
        // 实现 From<ParseFloatError>
        impl From<std::num::ParseFloatError> for MathError {
            fn from(error: std::num::ParseFloatError) -> Self {
                MathError::Parse(error.to_string())
            }
        }
        
        pub fn safe_divide(a: f64, b: f64) -> Result<f64, MathError> {
            if b == 0.0 {
                return Err(MathError::DivisionByZero);
            }
            
            let result = a / b;
            
            if result.is_infinite() {
                return Err(MathError::Overflow { 
                    operation: format!("{} / {}", a, b) 
                });
            }
            
            Ok(result)
        }
        
        pub fn safe_sqrt(x: f64) -> Result<f64, MathError> {
            if x < 0.0 {
                return Err(MathError::NegativeSquareRoot { value: x });
            }
            
            Ok(x.sqrt())
        }
        
        pub fn parse_and_sqrt(s: &str) -> Result<f64, MathError> {
            // 使用 ? 自动转换 ParseFloatError 到 MathError
            let value: f64 = s.parse()?;
            safe_sqrt(value)
        }
    }
    
    // 测试数学库
    println!("  数学库测试:");
    
    let math_tests = vec![
        ("除法", || math_library::safe_divide(10.0, 2.0)),
        ("除以零", || math_library::safe_divide(10.0, 0.0)),
        ("负平方根", || math_library::safe_sqrt(-4.0)),
        ("正常平方根", || math_library::safe_sqrt(4.0)),
        ("解析并计算", || math_library::parse_and_sqrt("16")),
        ("解析错误", || math_library::parse_and_sqrt("abc")),
    ];
    
    for (name, test) in math_tests {
        print!("    {}: ", name);
        match test() {
            Ok(result) => println!("成功 = {}", result),
            Err(e) => println!("失败 = {}", e),
        }
    }
    
    // 6. 错误类型导出
    println!("\n6. 错误类型导出:");
    
    // 在库的根模块中公开错误类型
    mod my_library {
        // 重新导出错误类型
        pub use super::math_library::MathError;
        
        pub fn public_api() -> Result<(), MathError> {
            // 使用库内部的错误类型
            super::math_library::safe_divide(1.0, 0.0)?;
            Ok(())
        }
    }
    
    // 库使用者可以这样使用
    match my_library::public_api() {
        Ok(_) => println!("  库调用成功"),
        Err(e) => println!("  库调用失败: {}", e),
    }
    
    // 7. 与 anyhow 配合使用
    println!("\n7. 与 anyhow 配合使用:");
    
    // thiserror 用于库开发，anyhow 用于应用程序开发
    // 它们可以很好地配合
    
    fn library_function() -> Result<(), math_library::MathError> {
        math_library::safe_divide(1.0, 0.0)?;
        Ok(())
    }
    
    fn application_function() -> anyhow::Result<()> {
        // 在应用程序中，可以将库错误转换为 anyhow::Error
        library_function()?;
        Ok(())
    }
    
    // 模拟 anyhow::Result
    type AnyhowResult<T> = Result<T, String>;
    
    fn simulate_application() -> AnyhowResult<()> {
        match library_function() {
            Ok(_) => Ok(()),
            Err(e) => Err(format!("应用程序错误: {}", e)),
        }
    }
    
    match simulate_application() {
        Ok(_) => println!("  应用程序成功"),
        Err(e) => println!("  应用程序失败: {}", e),
    }
    
    // 8. thiserror 的优势
    println!("\n8. thiserror 的优势:");
    
    println!("  ✅ 简洁的错误定义语法");
    println!("  ✅ 自动实现 Display 和 Error trait");
    println!("  ✅ 支持错误链（#[source] 属性）");
    println!("  ✅ 支持 From trait 自动实现（#[from] 属性）");
    println!("  ✅ 生成高质量的文档");
    println!("  ✅ 适合库和框架开发");
    
    // 9. 实际项目结构示例
    println!("\n9. 实际项目结构示例:");
    
    println!("  典型的库结构:");
    println!("    src/");
    println!("      lib.rs          # 重新导出公开接口");
    println!("      error.rs        # 错误类型定义");
    println!("      module1.rs      # 模块1");
    println!("      module2.rs      # 模块2");
    
    println!("\n  错误模块内容示例:");
    println!("    // error.rs");
    println!("    use thiserror::Error;");
    println!("    ");
    println!("    #[derive(Error, Debug)]");
    println!("    pub enum MyLibError {{");
    println!("        #[error(\"IO错误: {{0}}\")]");
    println!("        Io(#[from] std::io::Error),");
    println!("        ");
    println!("        #[error(\"解析错误: {{0}}\")]");
    println!("        Parse(String),");
    println!("        ");
    println!("        #[error(\"验证失败: {{field}} = {{value}}\")]");
    println!("        Validation {{");
    println!("            field: String,");
    println!("            value: String,");
    println!("        }},");
    println!("    }}");
}

// 复杂的实际示例
fn complex_real_world_example() {
    println!("\n=== 复杂实际示例 ===");
    
    // 模拟一个 Web 框架的错误类型
    derive_error! {
        #[derive(Debug)]
        pub enum WebError {
            #[error("IO错误")]
            Io(#[from] std::io::Error),
            
            #[error("HTTP错误: {status}")]
            Http { status: u16, message: String },
            
            #[error("路由未找到: {path}")]
            RouteNotFound { path: String },
            
            #[error("请求体解析失败")]
            BodyParse {
                #[source]
                source: serde_json::Error,
                content_type: String,
            },
            
            #[error("数据库错误")]
            Database(#[from] DatabaseError),
            
            #[error("认证失败")]
            Authentication {
                user_id: Option<String>,
                reason: String,
            },
            
            #[error("内部服务器错误")]
            Internal(String),
        }
    }
    
    // 模拟数据库错误
    derive_error! {
        #[derive(Debug)]
        pub enum DatabaseError {
            #[error("连接失败")]
            Connection(String),
            
            #[error("查询失败: {query}")]
            Query { query: String, code: String },
            
            #[error("事务失败")]
            Transaction,
        }
    }
    
    // 手动实现 Display
    impl std::fmt::Display for WebError {
        fn fmt(&self, f: &mut std::fmt::Formatter) -> fmt::Result {
            match self {
                WebError::Io(e) => write!(f, "IO错误: {}", e),
                WebError::Http { status, message } => 
                    write!(f, "HTTP错误: {} - {}", status, message),
                WebError::RouteNotFound { path } => 
                    write!(f, "路由未找到: {}", path),
                WebError::BodyParse { content_type, .. } => 
                    write!(f, "请求体解析失败，内容类型: {}", content_type),
                WebError::Database(e) => write!(f, "数据库错误: {}", e),
                WebError::Authentication { user_id, reason } => {
                    if let Some(uid) = user_id {
                        write!(f, "用户 {} 认证失败: {}", uid, reason)
                    } else {
                        write!(f, "认证失败: {}", reason)
                    }
                }
                WebError::Internal(msg) => write!(f, "内部服务器错误: {}", msg),
            }
        }
    }
    
    impl std::fmt::Display for DatabaseError {
        fn fmt(&self, f: &mut std::fmt::Formatter) -> fmt::Result {
            match self {
                DatabaseError::Connection(msg) => 
                    write!(f, "数据库连接失败: {}", msg),
                DatabaseError::Query { query, code } => 
                    write!(f, "查询失败: {} (错误码: {})", query, code),
                DatabaseError::Transaction => 
                    write!(f, "事务失败"),
            }
        }
    }
    
    // 模拟 serde_json 错误
    #[derive(Debug)]
    pub struct SerdeJsonError(String);
    
    impl std::fmt::Display for SerdeJsonError {
        fn fmt(&self, f: &mut std::fmt::Formatter) -> fmt::Result {
            write!(f, "JSON错误: {}", self.0)
        }
    }
    
    impl std::error::Error for SerdeJsonError {}
    
    // 测试 Web 框架错误
    println!("  Web 框架错误示例:");
    
    let web_errors = vec![
        WebError::Io(std::io::Error::new(
            std::io::ErrorKind::Other, 
            "文件读取失败"
        )),
        WebError::Http { 
            status: 404, 
            message: "Not Found".to_string() 
        },
        WebError::RouteNotFound { 
            path: "/api/users".to_string() 
        },
        WebError::BodyParse { 
            source: SerdeJsonError("无效的JSON".to_string()),
            content_type: "application/json".to_string(),
        },
        WebError::Database(DatabaseError::Connection(
            "连接超时".to_string()
        )),
        WebError::Authentication { 
            user_id: Some("alice".to_string()), 
            reason: "令牌过期".to_string() 
        },
    ];
    
    for (i, error) in web_errors.iter().enumerate() {
        println!("    {}. {}", i + 1, error);
        
        // 显示错误链
        if let Some(source) = error.source() {
            println!("      原因: {}", source);
        }
    }
    
    // 错误处理函数
    fn handle_web_error(error: &WebError) {
        match error {
            WebError::Http { status, .. } if *status == 404 => {
                println!("  处理 404 错误: 显示未找到页面");
            }
            WebError::Http { status, .. } if *status >= 500 => {
                println!("  处理 5xx 错误: 记录日志并显示错误页面");
            }
            WebError::Authentication { .. } => {
                println!("  处理认证错误: 重定向到登录页面");
            }
            WebError::Database(_) => {
                println!("  处理数据库错误: 记录日志并重试");
            }
            _ => {
                println!("  处理其他错误: {}", error);
            }
        }
    }
    
    println!("\n  错误处理演示:");
    for error in web_errors {
        handle_web_error(&error);
    }
}

fn main() {
    demonstrate_thiserror_usage();
    complex_real_world_example();
    
    // thiserror 使用建议
    println!("\n=== thiserror 使用建议 ===");
    
    println!("  🎯 适用场景:");
    println!("    1. 公共库和框架开发");
    println!("    2. 需要精确错误类型的应用程序");
    println!("    3. 希望提供良好文档的错误类型");
    println!("    4. 需要错误链支持的项目");
    
    println!("\n  🔧 最佳实践:");
    println!("    1. 为库定义一个主要的错误枚举");
    println!("    2. 使用 #[error] 提供友好的错误消息");
    println!("    3. 使用 #[from] 自动实现 From trait");
    println!("    4. 使用 #[source] 标记错误来源字段");
    println!("    5. 在库的根模块重新导出错误类型");
    
    println!("\n  📚 学习资源:");
    println!("    1. thiserror 官方文档: https://docs.rs/thiserror");
    println!("    2. Rust 库开发指南");
    println!("    3. 参考项目: serde, tokio, reqwest 等");
}

// 为测试添加的实现
impl std::error::Error for BasicError {}
impl std::error::Error for FormattedError {}
```

#### 3.4.5 错误处理库选择指南

根据不同的使用场景选择合适的错误处理库：

```rust
// 示例 3.4.5: 错误处理库选择指南
use std::error::Error;
use std::fmt;

// 模拟不同的错误处理场景
fn demonstrate_selection_guide() {
    println!("=== 错误处理库选择指南 ===\n");
    
    // 1. 场景分析
    println!("1. 使用场景分析:");
    
    let scenarios = vec![
        ("命令行工具", "快速开发，需要友好的错误消息", "anyhow"),
        ("Web应用程序", "统一的错误处理，需要HTTP状态码", "anyhow + 自定义错误"),
        ("公共库", "需要精确的错误类型，良好的文档", "thiserror"),
        ("高性能服务", "最小化开销，需要静态错误类型", "自定义枚举错误"),
        ("插件系统", "处理未知的错误类型", "Box<dyn Error>"),
        ("原型开发", "快速迭代，不需要精细的错误处理", "anyhow 或 unwrap"),
    ];
    
    for (name, description, recommendation) in scenarios {
        println!("  🔹 {}", name);
        println!("     描述: {}", description);
        println!("     推荐: {}", recommendation);
        println!();
    }
    
    // 2. 性能考虑
    println!("2. 性能考虑:");
    
    println!("  性能从高到低排序:");
    println!("    1. 自定义枚举错误（栈分配，静态分发）");
    println!("    2. thiserror 生成的错误（栈分配）");
    println!("    3. Box<dyn Error>（堆分配，动态分发）");
    println!("    4. anyhow::Error（堆分配，额外开销）");
    
    println!("\n  何时选择性能:");
    println!("    ✅ 高频调用的函数");
    println!("    ✅ 实时系统");
    println!("    ✅ 嵌入式环境");
    println!("    ❌ 一次性初始化");
    println!("    ❌ 错误很少发生的情况");
    
    // 3. 开发效率
    println!("\n3. 开发效率:");
    
    println!("  从易到难排序:");
    println!("    1. anyhow（最简单的API，最少的样板代码）");
    println!("    2. thiserror（简洁的语法，自动生成代码）");
    println!("    3. Box<dyn Error>（灵活但需要手动处理）");
    println!("    4. 完全手写错误类型（最多的样板代码）");
    
    // 4. 维护性
    println!("\n4. 维护性:");
    
    println!("  维护性从高到低:");
    println!("    1. thiserror（自动实现，类型安全）");
    println!("    2. 自定义枚举错误（明确，可预测）");
    println!("    3. anyhow（动态类型，需要文档）");
    println!("    4. Box<dyn Error>（运行时类型检查）");
    
    // 5. 生态系统集成
    println!("\n5. 生态系统集成:");
    
    println!("  库兼容性:");
    println!("    ✅ anyhow: 与标准库完美集成，广泛使用");
    println!("    ✅ thiserror: 适合库开发，被许多库使用");
    println!("    ✅ Box<dyn Error>: 标准库特性，普遍支持");
    println!("    ✅ 自定义错误: 完全控制，但需要手动集成");
    
    // 6. 实际示例对比
    println!("\n6. 不同方案的实际示例:");
    
    // 示例：读取并解析配置文件
    
    // 方案1: anyhow（应用程序）
    println!("  方案1: anyhow（应用程序）");
    println!("    优点: 代码简洁，错误消息友好");
    println!("    缺点: 错误类型不明确，难以测试特定错误");
    
    // 方案2: thiserror（库）
    println!("\n  方案2: thiserror（库）");
    println!("    优点: 类型安全，文档友好，易于测试");
    println!("    缺点: 需要定义错误类型，有些样板代码");
    
    // 方案3: 自定义枚举
    println!("\n  方案3: 自定义枚举");
    println!("    优点: 完全控制，最佳性能");
    println!("    缺点: 最多样板代码，容易出错");
    
    // 方案4: Box<dyn Error>
    println!("\n  方案4: Box<dyn Error>");
    println!("    优点: 灵活，处理未知错误");
    println!("    缺点: 性能开销，类型信息有限");
    
    // 7. 混合策略
    println!("\n7. 混合使用策略:");
    
    println!("  策略1: 库用 thiserror，应用用 anyhow");
    println!("    📦 库代码:");
    println!("      #[derive(thiserror::Error)]");
    println!("      enum LibError { ... }");
    println!("    🚀 应用程序代码:");
    println!("      type Result<T> = anyhow::Result<T>;");
    println!("      fn main() -> Result<()> { ... }");
    
    println!("\n  策略2: 核心模块用枚举，边界用动态错误");
    println!("    ⚡ 核心逻辑:");
    println!("      enum CoreError { ... }  // 高性能");
    println!("    🔗 外部交互:");
    println!("      type ExternalResult<T> = Result<T, Box<dyn Error>>;");
    
    println!("\n  策略3: 分层错误处理");
    println!("    📍 数据访问层: 数据库错误");
    println!("    🔧 业务逻辑层: 业务错误");
    println!("    🌐 接口层: HTTP错误");
    println!("    🎯 每层有自己的错误类型，通过 From trait 转换");
    
    // 8. 决策流程图
    println!("\n8. 决策流程图:");
    
    println!("  开始");
    println!("  ↓");
    println!("  开发公共库？ → 是 → 使用 thiserror");
    println!("  ↓ 否");
    println!("  性能关键？ → 是 → 自定义枚举错误");
    println!("  ↓ 否");
    println!("  需要处理未知错误？ → 是 → Box<dyn Error>");
    println!("  ↓ 否");
    println!("  快速开发应用程序？ → 是 → 使用 anyhow");
    println!("  ↓ 否");
    println!("  回退到自定义枚举错误");
    
    // 9. 迁移指南
    println!("\n9. 迁移指南:");
    
    println!("  从 unwrap/expect 迁移:");
    println!("    1. 识别可能失败的操作");
    println!("    2. 添加错误处理（match 或 ?）");
    println!("    3. 选择合适的错误类型");
    
    println!("\n  从 String 错误迁移:");
    println!("    1. 定义结构化的错误类型");
    println!("    2. 实现 Error 和 Display trait");
    println!("    3. 更新函数签名");
    
    println!("\n  从 Box<dyn Error> 迁移到类型化错误:");
    println!("    1. 分析错误使用模式");
    println!("    2. 设计枚举错误类型");
    println!("    3. 逐步替换，利用类型系统");
}

// 实际项目模板
fn project_templates() {
    println!("\n=== 项目模板 ===");
    
    // 模板1: 命令行工具（使用 anyhow）
    println!("\n模板1: 命令行工具（使用 anyhow）");
    println!("  Cargo.toml:");
    println!("    [dependencies]");
    println!("    anyhow = \"1.0\"");
    println!("    ");
    println!("  src/main.rs:");
    println!("    use anyhow::{Context, Result};");
    println!("    ");
    println!("    fn main() -> Result<()> {");
    println!("        // 命令行逻辑");
    println!("        Ok(())");
    println!("    }");
    
    // 模板2: Web API（混合使用）
    println!("\n模板2: Web API（混合使用）");
    println!("  Cargo.toml:");
    println!("    [dependencies]");
    println!("    thiserror = \"1.0\"  # 用于库错误");
    println!("    anyhow = \"1.0\"     # 用于应用程序");
    println!("    ");
    println!("  错误模块 (src/error.rs):");
    println!("    use thiserror::Error;");
    println!("    ");
    println!("    #[derive(Error, Debug)]");
    println!("    pub enum ApiError {");
    println!("        #[error(\"数据库错误\")]");
    println!("        Database(#[from] sqlx::Error),");
    println!("        ");
    println!("        #[error(\"验证失败: {0}\")]");
    println!("        Validation(String),");
    println!("        ");
    println!("        #[error(\"未找到: {resource}\")]");
    println!("        NotFound {{ resource: String }},");
    println!("    }");
    println!("    ");
    println!("    impl ApiError {");
    println!("        pub fn status_code(&self) -> u16 {");
    println!("            match self {");
    println!("                Self::Validation(_) => 400,");
    println!("                Self::NotFound { .. } => 404,");
    println!("                _ => 500,");
    println!("            }");
    println!("        }");
    println!("    }");
    
    // 模板3: 高性能库
    println!("\n模板3: 高性能库");
    println!("  src/lib.rs:");
    println!("    #[derive(Debug, Clone, Copy)]");
    println!("    pub enum MathError {");
    println!("        DivisionByZero,");
    println!("        NegativeSquareRoot,");
    println!("        Overflow,");
    println!("    }");
    println!("    ");
    println!("    impl std::fmt::Display for MathError {");
    println!("        fn fmt(&self, f: &mut std::fmt::Formatter) -> std::fmt::Result {");
    println!("            match self {");
    println!("                Self::DivisionByZero => write!(f, \"除以零\"),");
    println!("                Self::NegativeSquareRoot => write!(f, \"负数的平方根\"),");
    println!("                Self::Overflow => write!(f, \"数值溢出\"),");
    println!("            }");
    println!("        }");
    println!("    }");
    println!("    ");
    println!("    impl std::error::Error for MathError {}");
}

// 常见错误处理模式
fn common_patterns() {
    println!("\n=== 常见错误处理模式 ===");
    
    // 模式1: 错误转换
    println!("\n模式1: 错误转换");
    println!("  使用 From trait 将底层错误转换为高层错误");
    println!("  示例: impl From<std::io::Error> for AppError { ... }");
    
    // 模式2: 错误包装
    println!("\n模式2: 错误包装");
    println!("  保留原始错误，添加上下文信息");
    println!("  示例: AppError::Io { source, context }");
    
    // 模式3: 错误聚合
    println!("\n模式3: 错误聚合");
    println!("  收集多个错误，而不是在第一个错误时失败");
    println!("  适用于验证、批处理等场景");
    
    // 模式4: 错误恢复
    println!("\n模式4: 错误恢复");
    println!("  尝试多种策略，直到成功");
    println!("  使用 Result::or_else 或类似的模式");
    
    // 模式5: 错误分类
    println!("\n模式5: 错误分类");
    println!("  根据错误类型采取不同的行动");
    println!("  示例: match error { Io(_) => ..., Network(_) => ... }");
    
    // 模式6: 错误传播简化
    println!("\n模式6: 错误传播简化");
    println!("  使用 ? 运算符和适当的 From trait 实现");
    println!("  减少样板代码，提高可读性");
}

fn main() {
    demonstrate_selection_guide();
    project_templates();
    common_patterns();
    
    // 最终建议
    println!("\n=== 最终建议 ===");
    
    println!("  🚀 对于初学者:");
    println!("    1. 从 anyhow 开始，快速上手");
    println!("    2. 学习标准库的 Result 和 Error trait");
    println!("    3. 逐步尝试更高级的模式");
    
    println!("\n  🔧 对于中级开发者:");
    println!("    1. 掌握 thiserror 用于库开发");
    println!("    2. 理解错误链和上下文的重要性");
    println!("    3. 学会根据场景选择合适的方法");
    
    println!("\n  🏆 对于高级开发者:");
    println!("    1. 设计良好的错误类型层次结构");
    println!("    2. 考虑性能和可维护性的平衡");
    println!("    3. 建立团队的错误处理规范");
    
    println!("\n  📈 演进路径:");
    println!("    unwrap/expect → Result<String> → Box<dyn Error>");
    println!("    ↓");
    println!("    anyhow（应用程序）或 thiserror（库）");
    println!("    ↓");
    println!("    自定义错误类型 + 设计模式");
    println!("    ↓");
    println!("    错误处理框架/规范");
    
    println!("\n记住: 没有一种方案适合所有场景。");
    println!("根据项目需求、团队技能和性能要求做出选择。");
    println!("最重要的是保持一致性！");
}
```

## 四、Option<T>类型

> 本章目标：掌握 Option<T> 的使用，理解其在 Rust 空值处理中的核心地位，学会与 Result 的互转和组合使用。

### 4.1 Option基础

#### 4.1.1 Option枚举的定义和设计哲学

`Option<T>` 是 Rust 中处理可能缺失的值的核心类型，它强制开发者显式处理空值情况：

```rust
// 示例 4.1.1: Option的基础概念和设计哲学
use std::fmt;

// Option 在标准库中的定义（简化）
// enum Option<T> {
//     Some(T),  // 有值的情况
//     None,     // 无值的情况
// }

// 自定义示例：用户查找
#[derive(Debug, Clone)]
struct User {
    id: u32,
    name: String,
    email: String,
}

impl fmt::Display for User {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        write!(f, "{} ({})", self.name, self.email)
    }
}

// 用户数据库（简化）
struct UserDatabase {
    users: Vec<User>,
}

impl UserDatabase {
    fn new() -> Self {
        UserDatabase { users: Vec::new() }
    }
    
    fn add_user(&mut self, user: User) {
        self.users.push(user);
    }
    
    // 返回 Option<User> 而不是 User，因为用户可能不存在
    fn find_by_id(&self, id: u32) -> Option<&User> {
        self.users.iter().find(|user| user.id == id)
    }
    
    fn find_by_name(&self, name: &str) -> Option<&User> {
        self.users.iter().find(|user| user.name == name)
    }
    
    // 传统语言的 null 方式（Rust 中没有）
    // fn find_by_id_unsafe(&self, id: u32) -> &User {
    //     // 可能返回 null/None，但调用者不知道
    // }
}

// Option 与空指针的对比
fn demonstrate_option_vs_null() {
    println!("=== Option 与空指针的对比 ===\n");
    
    let mut db = UserDatabase::new();
    
    // 添加一些用户
    db.add_user(User {
        id: 1,
        name: "Alice".to_string(),
        email: "alice@example.com".to_string(),
    });
    
    db.add_user(User {
        id: 2,
        name: "Bob".to_string(),
        email: "bob@example.com".to_string(),
    });
    
    // 1. 安全的查找 - 编译器强制处理所有情况
    println!("1. 安全查找示例:");
    
    let test_ids = [1, 2, 3];
    
    for id in test_ids {
        match db.find_by_id(id) {
            Some(user) => println!("  找到用户 {}: {}", id, user),
            None => println!("  用户 {} 不存在", id),
        }
    }
    
    // 2. Option 的方法链
    println!("\n2. Option 方法链:");
    
    let name = "Alice";
    if let Some(user) = db.find_by_name(name) {
        println!("  {} 的邮箱: {}", name, user.email);
    } else {
        println!("  {} 不存在", name);
    }
    
    // 3. Option 的设计优势
    println!("\n3. Option 的设计优势:");
    
    // ✅ 编译期安全：不能意外使用 None 值
    let maybe_user = db.find_by_id(999);  // 返回 None
    
    // 下面的代码无法编译，因为我们不能直接使用 Option 中的值
    // println!("用户: {}", maybe_user);  // ❌ 编译错误
    
    // 必须先解包或检查
    match maybe_user {
        Some(user) => println!("  用户存在: {}", user),
        None => println!("  用户不存在"),
    }
    
    // 4. Option 的内存布局
    println!("\n4. Option 的内存布局:");
    
    // Option<T> 通常是零成本的
    use std::mem::size_of;
    
    println!("  size_of::<Option<&User>>() = {} 字节", size_of::<Option<&User>>());
    println!("  size_of::<&User>() = {} 字节", size_of::<&User>());
    println!("  size_of::<Option<i32>>() = {} 字节", size_of::<Option<i32>>());
    println!("  size_of::<i32>() = {} 字节", size_of::<i32>());
    
    // 对于某些类型，Option 有优化（如 Option<&T> 与 &T 大小相同）
}

// unwrap() 和 expect() 的使用与风险
fn demonstrate_unwrap_and_expect() {
    println!("\n=== unwrap() 和 expect() ===");
    
    // 创建一些 Option 值
    let some_value: Option<i32> = Some(42);
    let none_value: Option<i32> = None;
    
    // 1. unwrap() - 快速解包，None 时 panic
    println!("1. unwrap() 示例:");
    
    let value = some_value.unwrap();
    println!("  some_value.unwrap() = {}", value);  // 输出: 42
    
    // 危险：这会 panic!
    // let crash = none_value.unwrap();  // ❌ panic!
    // println!("这行不会执行");
    
    // 2. expect() - 带自定义消息的 unwrap
    println!("\n2. expect() 示例:");
    
    let value = some_value.expect("应该有一个值");
    println!("  some_value.expect(...) = {}", value);
    
    // 这也会 panic，但有更好的错误消息
    // none_value.expect("这里应该有一个值，但没有找到");  // ❌ panic!
    
    // 3. 安全的使用场景
    println!("\n3. 安全使用 unwrap/expect 的场景:");
    
    // ✅ 测试代码中
    #[cfg(test)]
    {
        let test_value = Some(100);
        assert_eq!(test_value.unwrap(), 100);
    }
    
    // ✅ 100% 确定不会为 None 的情况
    let always_some = Some("definitely not none");
    println!("  确定有值: {}", always_some.unwrap());
    
    // ✅ 已经检查过的情况
    let checked = Some(42);
    if checked.is_some() {
        println!("  已检查的值: {}", checked.unwrap());  // 安全
    }
    
    // ❌ 不应该使用的情况
    println!("\n4. 不应该使用 unwrap/expect 的情况:");
    println!("  - 用户输入");
    println!("  - 文件/网络操作");
    println!("  - 数据库查询");
    println!("  - 生产环境代码（除非有很好的理由）");
    
    // 4. 更好的替代方案
    println!("\n5. unwrap/expect 的更好替代:");
    
    let maybe_number: Option<i32> = None;
    
    // 使用 unwrap_or 提供默认值
    let safe_value = maybe_number.unwrap_or(0);
    println!("  unwrap_or(0): {}", safe_value);  // 输出: 0
    
    // 使用 unwrap_or_else 延迟计算默认值
    let safe_value = maybe_number.unwrap_or_else(|| {
        println!("  计算默认值...");
        100
    });
    println!("  unwrap_or_else: {}", safe_value);  // 输出: 100
    
    // 使用 unwrap_or_default 使用类型的默认值
    let safe_value: i32 = maybe_number.unwrap_or_default();
    println!("  unwrap_or_default: {}", safe_value);  // 输出: 0
}

// Option 的实际应用示例
fn practical_option_examples() {
    println!("\n=== Option 的实际应用 ===");
    
    // 1. 配置处理
    println!("1. 配置处理:");
    
    struct AppConfig {
        api_key: Option<String>,
        timeout: Option<u32>,
        retries: Option<u8>,
    }
    
    impl AppConfig {
        fn new() -> Self {
            AppConfig {
                api_key: None,
                timeout: None,
                retries: None,
            }
        }
        
        fn with_api_key(mut self, key: &str) -> Self {
            self.api_key = Some(key.to_string());
            self
        }
        
        fn with_timeout(mut self, seconds: u32) -> Self {
            self.timeout = Some(seconds);
            self
        }
        
        fn get_api_key(&self) -> &str {
            // 使用 unwrap_or 提供默认值或环境变量
            self.api_key
                .as_deref()
                .unwrap_or("default-key")
        }
        
        fn get_timeout(&self) -> u32 {
            self.timeout.unwrap_or(30)  // 默认30秒
        }
        
        fn should_retry(&self) -> bool {
            match self.retries {
                Some(0) => false,
                Some(_) => true,
                None => true,  // 默认重试
            }
        }
    }
    
    let config = AppConfig::new()
        .with_api_key("secret123")
        .with_timeout(60);
    
    println!("  API Key: {}", config.get_api_key());
    println!("  Timeout: {}秒", config.get_timeout());
    println!("  是否重试: {}", config.should_retry());
    
    // 2. 链式查找
    println!("\n2. 链式查找:");
    
    struct Order {
        id: u32,
        customer: Option<Customer>,
    }
    
    struct Customer {
        id: u32,
        address: Option<Address>,
    }
    
    struct Address {
        city: String,
        zip_code: String,
    }
    
    let order = Order {
        id: 1,
        customer: Some(Customer {
            id: 100,
            address: Some(Address {
                city: "北京".to_string(),
                zip_code: "100000".to_string(),
            }),
        }),
    };
    
    // 传统方式（嵌套 match）
    let city_traditional = match &order.customer {
        Some(customer) => match &customer.address {
            Some(address) => Some(&address.city),
            None => None,
        },
        None => None,
    };
    
    // 使用 Option 的方法链
    let city_modern = order.customer
        .as_ref()
        .and_then(|c| c.address.as_ref())
        .map(|a| &a.city);
    
    println!("  传统方式: {:?}", city_traditional);
    println!("  现代方式: {:?}", city_modern);
    
    // 3. 函数式编程风格
    println!("\n3. 函数式编程风格:");
    
    let numbers = vec![Some(1), None, Some(3), Some(4), None];
    
    // 过滤掉 None，提取 Some 中的值
    let valid_numbers: Vec<i32> = numbers
        .iter()
        .filter_map(|opt| *opt)  // 等价于 .filter(|opt| opt.is_some()).map(|opt| opt.unwrap())
        .collect();
    
    println!("  有效数字: {:?}", valid_numbers);
    
    // 计算有效数字的和
    let sum: i32 = numbers
        .iter()
        .map(|opt| opt.unwrap_or(0))
        .sum();
    
    println!("  数字总和（None 视为0）: {}", sum);
}

// Option 与空值的区别
fn option_vs_null_differences() {
    println!("\n=== Option 与空值的区别 ===");
    
    // 在传统语言（如Java）中：
    // String str = null;  // 可能为null
    // System.out.println(str.length());  // 运行时 NullPointerException!
    
    // 在 Rust 中：
    let maybe_str: Option<String> = None;
    
    // 下面的代码无法编译，因为我们不能直接使用 Option 中的值
    // println!("长度: {}", maybe_str.len());  // ❌ 编译错误
    
    // 必须先检查
    match maybe_str {
        Some(s) => println!("  字符串长度: {}", s.len()),
        None => println!("  字符串不存在"),
    }
    
    println!("\n主要区别:");
    println!("  1. 编译期安全 vs 运行期错误");
    println!("  2. 显式处理 vs 隐式崩溃");
    println!("  3. 类型系统强制 vs 开发者自觉");
    println!("  4. 无运行时开销（优化后）vs 运行时检查");
    
    // Option 的零成本抽象验证
    println!("\n零成本抽象验证:");
    
    #[repr(C)]
    struct RawData {
        value: i32,
        is_present: bool,  // 类似 Option 的标记
    }
    
    let option_data = Some(42i32);
    let raw_data = RawData {
        value: 42,
        is_present: true,
    };
    
    use std::mem::size_of;
    println!("  Option<i32> 大小: {} 字节", size_of::<Option<i32>>());
    println!("  RawData 大小: {} 字节", size_of::<RawData>());
    println!("  i32 大小: {} 字节", size_of::<i32>());
    
    // Option<i32> 在优化后通常与 i32 大小相同（利用非法值表示 None）
}

fn main() {
    println!("=== Option<T> 类型基础 ===\n");
    
    demonstrate_option_vs_null();
    demonstrate_unwrap_and_expect();
    practical_option_examples();
    option_vs_null_differences();
    
    // 总结
    println!("\n=== Option 基础总结 ===");
    
    println!("🎯 Option<T> 的核心概念:");
    println!("  • 表示一个可能存在的值");
    println!("  • 有两个变体: Some(T) 和 None");
    println!("  • 编译期强制处理所有情况");
    println!("  • 零成本抽象（经过编译器优化）");
    
    println!("\n🔧 常用方法:");
    println!("  • unwrap() - 快速解包，None 时 panic");
    println!("  • expect(msg) - 带消息的解包");
    println!("  • unwrap_or(default) - 提供默认值");
    println!("  • unwrap_or_else(f) - 计算默认值");
    println!("  • is_some() / is_none() - 检查状态");
    println!("  • map(f) - 转换 Some 中的值");
    println!("  • and_then(f) - 链式操作");
    
    println!("\n⚠️  安全警告:");
    println!("  • 避免在生产代码中使用 unwrap()/expect()");
    println!("  • 除非你 100% 确定不会为 None");
    println!("  • 优先使用安全的方法（unwrap_or 等）");
    
    println!("\n✅ 最佳实践:");
    println!("  1. 使用 match 或 if let 显式处理 Option");
    println!("  2. 使用方法链简化代码");
    println!("  3. 提供合理的默认值");
    println!("  4. 在 API 边界使用 Option 表示可选值");
}
```

#### 4.1.2 Option的使用场景

`Option<T>` 在 Rust 中有多种使用场景，让我们通过实际例子来看：

```rust
// 示例 4.1.2: Option的使用场景
use std::collections::HashMap;

// 场景1: 查找操作（可能找不到）
fn demonstrate_lookup_scenarios() {
    println!("=== 场景1: 查找操作 ===");
    
    // 1.1 在集合中查找
    let numbers = vec![10, 20, 30, 40, 50];
    
    // find 返回 Option<&T>
    let found = numbers.iter().find(|&&x| x == 30);
    match found {
        Some(&value) => println!("  找到数字: {}", value),
        None => println!("  未找到数字"),
    }
    
    // 1.2 在 HashMap 中查找
    let mut scores = HashMap::new();
    scores.insert("Alice", 100);
    scores.insert("Bob", 85);
    
    // get 返回 Option<&V>
    let alice_score = scores.get("Alice");
    let charlie_score = scores.get("Charlie");
    
    println!("  Alice的分数: {:?}", alice_score);  // Some(100)
    println!("  Charlie的分数: {:?}", charlie_score);  // None
    
    // 1.3 字符串查找
    let text = "Hello, Rust!";
    
    // find 返回 Option<usize>
    let rust_position = text.find("Rust");
    let python_position = text.find("Python");
    
    match rust_position {
        Some(pos) => println!("  'Rust' 在位置: {}", pos),
        None => println!("  未找到 'Rust'"),
    }
    
    println!("  'Python' 的位置: {:?}", python_position);  // None
}

// 场景2: 配置和可选参数
fn demonstrate_configuration_scenarios() {
    println!("\n=== 场景2: 配置和可选参数 ===");
    
    // 2.1 命令行参数
    struct CliArgs {
        input_file: Option<String>,
        output_file: Option<String>,
        verbose: bool,
        timeout: Option<u32>,
    }
    
    impl CliArgs {
        fn parse(args: &[String]) -> Self {
            let mut input_file = None;
            let mut output_file = None;
            let mut verbose = false;
            let mut timeout = None;
            
            let mut i = 0;
            while i < args.len() {
                match args[i].as_str() {
                    "-i" | "--input" => {
                        i += 1;
                        if i < args.len() {
                            input_file = Some(args[i].clone());
                        }
                    }
                    "-o" | "--output" => {
                        i += 1;
                        if i < args.len() {
                            output_file = Some(args[i].clone());
                        }
                    }
                    "-v" | "--verbose" => {
                        verbose = true;
                    }
                    "-t" | "--timeout" => {
                        i += 1;
                        if i < args.len() {
                            if let Ok(t) = args[i].parse() {
                                timeout = Some(t);
                            }
                        }
                    }
                    _ => {
                        // 忽略未知参数
                    }
                }
                i += 1;
            }
            
            CliArgs {
                input_file,
                output_file,
                verbose,
                timeout,
            }
        }
        
        fn validate(&self) -> Result<(), String> {
            // 必需参数检查
            if self.input_file.is_none() {
                return Err("必须指定输入文件".to_string());
            }
            
            // 可选参数使用默认值
            let timeout = self.timeout.unwrap_or(30);
            if timeout == 0 {
                return Err("超时时间必须大于0".to_string());
            }
            
            Ok(())
        }
    }
    
    // 模拟命令行参数
    let args = vec![
        "program".to_string(),
        "-i".to_string(),
        "input.txt".to_string(),
        "-t".to_string(),
        "60".to_string(),
        "-v".to_string(),
    ];
    
    let cli_args = CliArgs::parse(&args);
    
    println!("  输入文件: {:?}", cli_args.input_file);
    println!("  输出文件: {:?}", cli_args.output_file);
    println!("  详细模式: {}", cli_args.verbose);
    println!("  超时时间: {:?}", cli_args.timeout);
    
    match cli_args.validate() {
        Ok(_) => println!("  参数验证通过"),
        Err(e) => println!("  参数验证失败: {}", e),
    }
    
    // 2.2 配置文件
    #[derive(Debug)]
    struct DatabaseConfig {
        host: String,
        port: u16,
        username: String,
        password: Option<String>,  // 可选密码
        ssl: Option<bool>,         // 可选SSL配置
        pool_size: Option<u32>,    // 可选连接池大小
    }
    
    impl DatabaseConfig {
        fn new(host: &str, port: u16, username: &str) -> Self {
            DatabaseConfig {
                host: host.to_string(),
                port,
                username: username.to_string(),
                password: None,
                ssl: None,
                pool_size: None,
            }
        }
        
        fn with_password(mut self, password: &str) -> Self {
            self.password = Some(password.to_string());
            self
        }
        
        fn with_ssl(mut self, enabled: bool) -> Self {
            self.ssl = Some(enabled);
            self
        }
        
        fn with_pool_size(mut self, size: u32) -> Self {
            self.pool_size = Some(size);
            self
        }
        
        fn connection_string(&self) -> String {
            let password_part = match &self.password {
                Some(pwd) => format!(":{}", pwd),
                None => "".to_string(),
            };
            
            let ssl_part = match self.ssl {
                Some(true) => "?ssl=true",
                Some(false) => "?ssl=false",
                None => "",
            };
            
            format!("postgres://{}{}@{}:{}{}", 
                   self.username, password_part, self.host, self.port, ssl_part)
        }
        
        fn get_pool_size(&self) -> u32 {
            self.pool_size.unwrap_or(10)  // 默认10个连接
        }
    }
    
    let config = DatabaseConfig::new("localhost", 5432, "admin")
        .with_password("secret123")
        .with_ssl(true)
        .with_pool_size(20);
    
    println!("\n  数据库配置:");
    println!("    连接字符串: {}", config.connection_string());
    println!("    连接池大小: {}", config.get_pool_size());
}

// 场景3: 可能失败的计算
fn demonstrate_computation_scenarios() {
    println!("\n=== 场景3: 可能失败的计算 ===");
    
    // 3.1 安全数学运算
    fn safe_divide(a: f64, b: f64) -> Option<f64> {
        if b == 0.0 {
            None
        } else {
            Some(a / b)
        }
    }
    
    fn safe_sqrt(x: f64) -> Option<f64> {
        if x < 0.0 {
            None
        } else {
            Some(x.sqrt())
        }
    }
    
    let division_results = [
        (10.0, 2.0),
        (10.0, 0.0),
        (0.0, 5.0),
    ];
    
    println!("  除法运算:");
    for (a, b) in division_results {
        match safe_divide(a, b) {
            Some(result) => println!("    {} / {} = {}", a, b, result),
            None => println!("    {} / {} = 未定义", a, b),
        }
    }
    
    let sqrt_results = [4.0, 9.0, -1.0, 0.0];
    
    println!("  平方根运算:");
    for x in sqrt_results {
        match safe_sqrt(x) {
            Some(result) => println!("    sqrt({}) = {}", x, result),
            None => println!("    sqrt({}) = 未定义（负数）", x),
        }
    }
    
    // 3.2 链式计算
    fn calculate_complex(a: f64, b: f64) -> Option<f64> {
        // 链式操作：任何一个失败则整个失败
        safe_divide(a, b)
            .and_then(|result| safe_sqrt(result))
    }
    
    println!("\n  链式计算:");
    let test_cases = [(16.0, 4.0), (16.0, 0.0), (-16.0, 4.0)];
    
    for (a, b) in test_cases {
        match calculate_complex(a, b) {
            Some(result) => println!("    sqrt({} / {}) = {}", a, b, result),
            None => println!("    sqrt({} / {}) = 无法计算", a, b),
        }
    }
    
    // 3.3 解析和转换
    fn parse_integer(s: &str) -> Option<i32> {
        s.parse().ok()  // Result 转换为 Option
    }
    
    fn parse_positive_integer(s: &str) -> Option<i32> {
        parse_integer(s)
            .and_then(|n| if n > 0 { Some(n) } else { None })
    }
    
    let test_strings = ["42", "-10", "0", "abc", "100"];
    
    println!("\n  解析正整数:");
    for s in test_strings {
        match parse_positive_integer(s) {
            Some(n) => println!("    '{}' -> {}", s, n),
            None => println!("    '{}' -> 不是正整数", s),
        }
    }
}

// 场景4: 可选的结构字段
fn demonstrate_optional_fields() {
    println!("\n=== 场景4: 可选的结构字段 ===");
    
    // 4.1 用户资料（某些信息可选）
    #[derive(Debug)]
    struct UserProfile {
        username: String,
        email: String,
        bio: Option<String>,           // 可选
        avatar_url: Option<String>,    // 可选
        location: Option<String>,      // 可选
        website: Option<String>,       // 可选
    }
    
    impl UserProfile {
        fn new(username: &str, email: &str) -> Self {
            UserProfile {
                username: username.to_string(),
                email: email.to_string(),
                bio: None,
                avatar_url: None,
                location: None,
                website: None,
            }
        }
        
        fn with_bio(mut self, bio: &str) -> Self {
            self.bio = Some(bio.to_string());
            self
        }
        
        fn with_avatar(mut self, url: &str) -> Self {
            self.avatar_url = Some(url.to_string());
            self
        }
        
        fn display_summary(&self) -> String {
            let mut summary = format!("用户: {} ({})", self.username, self.email);
            
            if let Some(bio) = &self.bio {
                if bio.len() > 50 {
                    summary.push_str(&format!("\n简介: {}...", &bio[..50]));
                } else {
                    summary.push_str(&format!("\n简介: {}", bio));
                }
            }
            
            if let Some(location) = &self.location {
                summary.push_str(&format!("\n位置: {}", location));
            }
            
            summary
        }
        
        fn has_avatar(&self) -> bool {
            self.avatar_url.is_some()
        }
        
        fn get_avatar_or_default(&self) -> &str {
            self.avatar_url
                .as_deref()
                .unwrap_or("https://example.com/default-avatar.png")
        }
    }
    
    // 创建用户资料
    let alice = UserProfile::new("alice", "alice@example.com")
        .with_bio("Rust 开发者，热爱开源软件")
        .with_avatar("https://example.com/alice-avatar.jpg");
    
    let bob = UserProfile::new("bob", "bob@example.com");
    
    println!("  Alice的资料:");
    println!("{}", alice.display_summary());
    println!("  有头像: {}", alice.has_avatar());
    println!("  头像URL: {}", alice.get_avatar_or_default());
    
    println!("\n  Bob的资料:");
    println!("{}", bob.display_summary());
    println!("  有头像: {}", bob.has_avatar());
    println!("  头像URL: {}", bob.get_avatar_or_default());
    
    // 4.2 嵌套可选字段
    #[derive(Debug)]
    struct Order {
        id: u32,
        shipping_address: Option<Address>,
        billing_address: Option<Address>,
    }
    
    #[derive(Debug)]
    struct Address {
        street: String,
        city: String,
        country: String,
        postal_code: Option<String>,  // 某些国家可能没有邮政编码
    }
    
    impl Order {
        fn get_shipping_city(&self) -> Option<&String> {
            self.shipping_address.as_ref().map(|addr| &addr.city)
        }
        
        fn has_postal_code(&self) -> bool {
            self.shipping_address
                .as_ref()
                .and_then(|addr| addr.postal_code.as_ref())
                .is_some()
        }
    }
    
    let order = Order {
        id: 1,
        shipping_address: Some(Address {
            street: "123 Main St".to_string(),
            city: "Beijing".to_string(),
            country: "China".to_string(),
            postal_code: Some("100000".to_string()),
        }),
        billing_address: None,  // 同 shipping address
    };
    
    println!("\n  订单信息:");
    println!("    订单ID: {}", order.id);
    println!("    发货城市: {:?}", order.get_shipping_city());
    println!("    有邮政编码: {}", order.has_postal_code());
}

// 场景5: 缓存和惰性计算
fn demonstrate_caching_scenarios() {
    println!("\n=== 场景5: 缓存和惰性计算 ===");
    
    // 5.1 简单缓存
    struct ExpensiveComputation {
        cache: Option<i32>,  // 缓存计算结果
    }
    
    impl ExpensiveComputation {
        fn new() -> Self {
            ExpensiveComputation { cache: None }
        }
        
        fn compute(&mut self) -> i32 {
            // 如果缓存中有值，直接返回
            if let Some(cached) = self.cache {
                println!("  使用缓存值");
                return cached;
            }
            
            // 否则进行计算
            println!("  执行昂贵计算...");
            
            // 模拟昂贵计算
            let result = (1..=1000000).sum::<i32>();
            
            // 缓存结果
            self.cache = Some(result);
            
            result
        }
        
        fn clear_cache(&mut self) {
            self.cache = None;
            println!("  缓存已清除");
        }
    }
    
    let mut computation = ExpensiveComputation::new();
    
    println!("  第一次计算:");
    let result1 = computation.compute();
    println!("  结果: {}", result1);
    
    println!("\n  第二次计算（应该使用缓存）:");
    let result2 = computation.compute();
    println!("  结果: {}", result2);
    
    println!("\n  清除缓存后:");
    computation.clear_cache();
    let result3 = computation.compute();
    println!("  结果: {}", result3);
    
    // 5.2 惰性初始化
    struct LazyResource {
        data: Option<Vec<u8>>,
    }
    
    impl LazyResource {
        fn new() -> Self {
            LazyResource { data: None }
        }
        
        fn get_data(&mut self) -> &[u8] {
            // 如果还没初始化，先初始化
            if self.data.is_none() {
                println!("  初始化资源...");
                // 模拟昂贵的初始化
                let data = vec![1, 2, 3, 4, 5];
                self.data = Some(data);
            }
            
            // 现在一定有了数据
            self.data.as_ref().unwrap()
        }
        
        fn is_initialized(&self) -> bool {
            self.data.is_some()
        }
    }
    
    let mut resource = LazyResource::new();
    
    println!("\n  惰性资源:");
    println!("    已初始化: {}", resource.is_initialized());
    
    println!("  第一次获取数据:");
    let data1 = resource.get_data();
    println!("    数据: {:?}", data1);
    println!("    已初始化: {}", resource.is_initialized());
    
    println!("\n  第二次获取数据:");
    let data2 = resource.get_data();
    println!("    数据: {:?}", data2);
}

// 场景6: 错误处理和默认值
fn demonstrate_error_handling_scenarios() {
    println!("\n=== 场景6: 错误处理和默认值 ===");
    
    // 6.1 提供合理的默认值
    fn get_user_preference(key: &str) -> Option<String> {
        // 模拟从配置读取
        match key {
            "theme" => Some("dark".to_string()),
            "language" => Some("zh-CN".to_string()),
            "timezone" => None,  // 用户没有设置
            _ => None,
        }
    }
    
    println!("  用户偏好:");
    
    let preferences = ["theme", "language", "timezone", "font_size"];
    
    for key in preferences {
        let value = get_user_preference(key)
            .unwrap_or_else(|| {
                match key {
                    "theme" => "light".to_string(),
                    "language" => "en-US".to_string(),
                    "timezone" => "UTC".to_string(),
                    _ => "default".to_string(),
                }
            });
        
        println!("    {}: {}", key, value);
    }
    
    // 6.2 链式错误处理
    struct DataProcessor {
        data: Option<Vec<i32>>,
    }
    
    impl DataProcessor {
        fn new() -> Self {
            DataProcessor { data: None }
        }
        
        fn load_data(&mut self, source: &str) -> Option<()> {
            // 模拟加载数据
            if source == "valid" {
                self.data = Some(vec![1, 2, 3, 4, 5]);
                Some(())
            } else {
                None
            }
        }
        
        fn process_data(&self) -> Option<i32> {
            // 链式操作：只有 data 存在时才处理
            self.data.as_ref()
                .map(|data| data.iter().sum())
        }
        
        fn save_result(&self, result: i32) -> Option<String> {
            // 模拟保存
            Some(format!("保存结果: {}", result))
        }
        
        fn full_pipeline(&mut self, source: &str) -> Option<String> {
            // 完整的处理管道
            self.load_data(source)
                .and_then(|_| self.process_data())
                .and_then(|result| self.save_result(result))
        }
    }
    
    let mut processor = DataProcessor::new();
    
    println!("\n  数据处理管道:");
    
    println!("  有效数据源:");
    match processor.full_pipeline("valid") {
        Some(message) => println!("    {}", message),
        None => println!("    处理失败"),
    }
    
    println!("\n  无效数据源:");
    match processor.full_pipeline("invalid") {
        Some(message) => println!("    {}", message),
        None => println!("    处理失败（预期行为）"),
    }
}

fn main() {
    println!("=== Option<T> 的使用场景 ===\n");
    
    demonstrate_lookup_scenarios();
    demonstrate_configuration_scenarios();
    demonstrate_computation_scenarios();
    demonstrate_optional_fields();
    demonstrate_caching_scenarios();
    demonstrate_error_handling_scenarios();
    
    // 总结
    println!("\n=== Option 使用场景总结 ===");
    
    println!("🎯 主要使用场景:");
    println!("  1. 查找操作（集合、映射、字符串）");
    println!("  2. 配置和可选参数");
    println!("  3. 可能失败的计算");
    println!("  4. 可选的结构字段");
    println!("  5. 缓存和惰性计算");
    println!("  6. 错误处理和默认值");
    
    println!("\n🔧 设计模式:");
    println!("  • Builder 模式中的可选参数");
    println!("  • 链式计算（and_then、map）");
    println!("  • 惰性初始化");
    println!("  • 提供合理的默认值");
    
    println!("\n💡 最佳实践:");
    println!("  1. 使用 Option 而不是特殊值（如 -1、空字符串）");
    println!("  2. 提供用户友好的默认值");
    println!("  3. 使用方法链简化代码");
    println!("  4. 在 API 文档中明确说明何时返回 None");
    println!("  5. 考虑使用 unwrap_or、unwrap_or_else 等安全方法");
    
    println!("\n⚠️  注意事项:");
    println!("  • 避免深层嵌套的 Option（如 Option<Option<T>>）");
    println!("  • 注意 Option 与 Result 的选择（失败 vs 缺失）");
    println!("  • 考虑性能影响（虽然通常很小）");
}
```

#### 4.1.3 Option与空值的区别

深入理解 `Option<T>` 与传统语言中 `null` 或 `nil` 的根本区别：

```rust
// 示例 4.1.3: Option与空值的区别
use std::ptr;

// 传统语言的空值问题模拟
fn demonstrate_null_problems() {
    println!("=== 传统语言的空值问题 ===");
    
    // 在 Java/C#/JavaScript 等语言中：
    // Object obj = null;
    // obj.toString(); // NullPointerException/TypeError 运行时错误!
    
    // 模拟传统语言的 null 安全问题
    struct TraditionalUser {
        name: String,
        address: *const TraditionalAddress,  // 原始指针，可能为 null
    }
    
    struct TraditionalAddress {
        city: String,
        street: String,
    }
    
    impl TraditionalUser {
        // 不安全的方法：可能返回 null
        fn get_address(&self) -> Option<&TraditionalAddress> {
            if self.address.is_null() {
                None
            } else {
                unsafe { Some(&*self.address) }
            }
        }
        
        // 危险的方法：直接返回指针，调用者可能忘记检查
        fn get_address_unsafe(&self) -> *const TraditionalAddress {
            self.address
        }
    }
    
    let address = TraditionalAddress {
        city: "Beijing".to_string(),
        street: "Main St".to_string(),
    };
    
    let user_with_address = TraditionalUser {
        name: "Alice".to_string(),
        address: &address as *const TraditionalAddress,
    };
    
    let user_without_address = TraditionalUser {
        name: "Bob".to_string(),
        address: ptr::null(),
    };
    
    println!("1. 安全访问（使用 Option）:");
    
    // 安全的方式：返回 Option，强制调用者处理
    match user_with_address.get_address() {
        Some(addr) => println!("  Alice 的地址: {}, {}", addr.city, addr.street),
        None => println!("  Alice 没有地址"),
    }
    
    match user_without_address.get_address() {
        Some(addr) => println!("  Bob 的地址: {}, {}", addr.city, addr.street),
        None => println!("  Bob 没有地址"),
    }
    
    println!("\n2. 不安全访问（传统方式）:");
    
    // 不安全的方式：可能忘记检查 null
    let bob_address_ptr = user_without_address.get_address_unsafe();
    
    // 忘记检查 null - 运行时崩溃！
    // unsafe {
    //     println!("  街道: {}", (*bob_address_ptr).street); // ❌ 段错误！
    // }
    
    // 必须手动检查
    if bob_address_ptr.is_null() {
        println!("  Bob 没有地址（手动检查）");
    } else {
        unsafe {
            println!("  Bob 的街道: {}", (*bob_address_ptr).street);
        }
    }
    
    println!("\n传统空值的主要问题:");
    println!("  • 运行时错误，而不是编译时错误");
    println!("  • 依赖开发者自觉检查 null");
    println!("  • 错误难以调试和复现");
    println!("  • '十亿美元的错误' (Tony Hoare)");
}

// Option 的类型安全优势
fn demonstrate_option_safety() {
    println!("\n=== Option 的类型安全优势 ===");
    
    // Option 的类型系统保证
    struct SafeUser {
        name: String,
        address: Option<SafeAddress>,  // 明确的可能缺失
    }
    
    #[derive(Clone)]
    struct SafeAddress {
        city: String,
        street: String,
    }
    
    impl SafeUser {
        // 安全的方法：类型系统保证调用者必须处理 None
        fn get_city(&self) -> Option<&String> {
            self.address.as_ref().map(|addr| &addr.city)
        }
        
        // 提供默认值的方法
        fn get_city_or_default(&self) -> &str {
            self.get_city().unwrap_or("未知城市")
        }
    }
    
    let alice = SafeUser {
        name: "Alice".to_string(),
        address: Some(SafeAddress {
            city: "Beijing".to_string(),
            street: "Main St".to_string(),
        }),
    };
    
    let bob = SafeUser {
        name: "Bob".to_string(),
        address: None,
    };
    
    println!("1. 编译期安全检查:");
    
    // ✅ 安全：编译器强制处理 Option
    println!("  Alice 的城市: {:?}", alice.get_city());
    println!("  Bob 的城市: {:?}", bob.get_city());
    
    // ❌ 下面的代码无法编译：
    // println!("城市: {}", alice.address.city);  // 编译错误！
    // println!("城市: {}", bob.address.city);    // 编译错误！
    
    println!("\n2. 提供默认值:");
    println!("  Alice 的城市: {}", alice.get_city_or_default());
    println!("  Bob 的城市: {}", bob.get_city_or_default());
    
    println!("\nOption 的主要优势:");
    println!("  • 编译期类型安全");
    println!("  • 明确的意图表达（值可能缺失）");
    println!("  • 强制错误处理");
    println!("  • 丰富的组合方法");
}

// 内存布局对比
fn demonstrate_memory_layout() {
    println!("\n=== 内存布局对比 ===");
    
    use std::mem::{size_of, align_of};
    
    // 对比不同类型的大小
    println!("1. 基本类型对比:");
    println!("  size_of::<i32>() = {} 字节", size_of::<i32>());
    println!("  size_of::<Option<i32>>() = {} 字节", size_of::<Option<i32>>());
    println!("  size_of::<*const i32>() = {} 字节", size_of::<*const i32>());
    
    println!("\n2. 引用类型对比:");
    println!("  size_of::<&i32>() = {} 字节", size_of::<&i32>());
    println!("  size_of::<Option<&i32>>() = {} 字节", size_of::<Option<&i32>>());
    
    println!("\n3. 对齐要求:");
    println!("  align_of::<i32>() = {}", align_of::<i32>());
    println!("  align_of::<Option<i32>>() = {}", align_of::<Option<i32>>());
    
    // 展示 Option 的优化（niche optimization）
    println!("\n4. Option 的空位优化（Niche Optimization）:");
    
    // 对于引用和指针，Option 通常没有额外开销
    let raw_ptr: *const i32 = ptr::null();
    let opt_ptr: Option<*const i32> = None;
    
    println!("  原始指针: {:p}", raw_ptr);
    println!("  Option指针: {:?}", opt_ptr);
    
    // 展示 Option 如何利用非法值表示 None
    #[repr(u8)]
    #[derive(Debug, Clone, Copy)]
    enum SmallEnum {
        A = 0,
        B = 1,
        C = 2,
        // 值 3 是非法值，可用于表示 None
    }
    
    // Option<SmallEnum> 大小与 SmallEnum 相同
    println!("\n5. 枚举优化:");
    println!("  size_of::<SmallEnum>() = {} 字节", size_of::<SmallEnum>());
    println!("  size_of::<Option<SmallEnum>>() = {} 字节", size_of::<Option<SmallEnum>>());
    
    // 展示实际的内存表示
    println!("\n6. 实际内存表示:");
    
    let some_int: Option<i32> = Some(42);
    let none_int: Option<i32> = None;
    
    // 注意：这是未定义行为，仅用于演示
    println!("  Some(42) 的位模式: {:?}", unsafe {
        std::mem::transmute::<Option<i32>, [u8; 8]>(some_int)
    });
    
    println!("  None::<i32> 的位模式: {:?}", unsafe {
        std::mem::transmute::<Option<i32>, [u8; 8]>(none_int)
    });
}

// 性能对比
fn demonstrate_performance_comparison() {
    println!("\n=== 性能对比 ===");
    
    use std::time::Instant;
    
    const ITERATIONS: usize = 10_000_000;
    
    // 测试 1: Option 与特殊值对比
    println!("1. Option 与特殊值（如 -1）对比:");
    
    // 使用特殊值表示缺失
    fn find_special_value(data: &[i32], target: i32) -> i32 {
        for &value in data {
            if value == target {
                return value;
            }
        }
        -1  // 特殊值表示未找到
    }
    
    // 使用 Option 表示缺失
    fn find_option_value(data: &[i32], target: i32) -> Option<i32> {
        data.iter().find(|&&x| x == target).copied()
    }
    
    let data: Vec<i32> = (0..100).collect();
    
    // 测试特殊值版本
    let start = Instant::now();
    let mut sum_special = 0;
    for i in 0..ITERATIONS {
        let result = find_special_value(&data, i as i32 % 150);
        if result != -1 {  // 必须检查特殊值
            sum_special += result;
        }
    }
    let special_duration = start.elapsed();
    
    // 测试 Option 版本
    let start = Instant::now();
    let mut sum_option = 0;
    for i in 0..ITERATIONS {
        if let Some(result) = find_option_value(&data, i as i32 % 150) {
            sum_option += result;
        }
    }
    let option_duration = start.elapsed();
    
    println!("  特殊值版本: {:?} (总和: {})", special_duration, sum_special);
    println!("  Option 版本: {:?} (总和: {})", option_duration, sum_option);
    println!("  性能差异: {:.1}%", 
        (option_duration.as_nanos() as f64 / special_duration.as_nanos() as f64 - 1.0) * 100.0);
    
    // 测试 2: Option 组合操作性能
    println!("\n2. Option 组合操作性能:");
    
    fn process_chain_special(a: i32, b: i32) -> i32 {
        let step1 = if a > 0 { a * 2 } else { -1 };
        if step1 == -1 { return -1; }
        
        let step2 = if b != 0 { step1 / b } else { -1 };
        if step2 == -1 { return -1; }
        
        let step3 = if step2 > 10 { step2 - 10 } else { -1 };
        step3
    }
    
    fn process_chain_option(a: i32, b: i32) -> Option<i32> {
        Some(a)
            .filter(|&x| x > 0)
            .map(|x| x * 2)
            .and_then(|x| if b != 0 { Some(x / b) } else { None })
            .filter(|&x| x > 10)
            .map(|x| x - 10)
    }
    
    let test_cases = [(5, 2), (-5, 2), (5, 0), (3, 1)];
    
    println!("  测试用例:");
    for (a, b) in test_cases {
        let special = process_chain_special(a, b);
        let option = process_chain_option(a, b);
        println!("    ({}, {}) -> 特殊值: {}, Option: {:?}", 
                a, b, special, option);
    }
    
    // 性能测试
    let start = Instant::now();
    let mut special_results = 0;
    for i in 0..ITERATIONS / 100 {
        let a = (i % 10) as i32;
        let b = (i % 5) as i32 + 1;
        let result = process_chain_special(a, b);
        if result != -1 {
            special_results += result;
        }
    }
    let special_chain_duration = start.elapsed();
    
    let start = Instant::now();
    let mut option_results = 0;
    for i in 0..ITERATIONS / 100 {
        let a = (i % 10) as i32;
        let b = (i % 5) as i32 + 1;
        if let Some(result) = process_chain_option(a, b) {
            option_results += result;
        }
    }
    let option_chain_duration = start.elapsed();
    
    println!("\n  链式操作性能:");
    println!("    特殊值版本: {:?}", special_chain_duration);
    println!("    Option 版本: {:?}", option_chain_duration);
}

// 语言集成对比
fn demonstrate_language_integration() {
    println!("\n=== 语言集成对比 ===");
    
    // 展示不同语言处理空值的方式
    println!("1. 不同语言的空值处理:");
    
    println!("  Java/C#:");
    println!("    String str = null;  // 可能为 null");
    println!("    int length = str.length();  // 可能 NullPointerException");
    println!("    解决方案: 手动检查 null");
    
    println!("\n  Swift:");
    println!("    var str: String? = nil  // 可选类型");
    println!("    let length = str?.count  // 安全调用");
    println!("    强制解包: str!.count (可能崩溃)");
    
    println!("\n  Kotlin:");
    println!("    var str: String? = null");
    println!("    val length = str?.length  // 安全调用");
    println!("    非空断言: str!!.length (可能崩溃)");
    
    println!("\n  Rust:");
    println!("    let str: Option<String> = None;");
    println!("    let length = str.as_ref().map(|s| s.len());  // 安全");
    println!("    解包: str.unwrap().len() (可能 panic)");
    
    // Option 的模式匹配优势
    println!("\n2. Rust 模式匹配的优势:");
    
    struct Person {
        name: String,
        age: Option<u8>,
        email: Option<String>,
        phone: Option<String>,
    }
    
    let people = vec![
        Person {
            name: "Alice".to_string(),
            age: Some(30),
            email: Some("alice@example.com".to_string()),
            phone: None,
        },
        Person {
            name: "Bob".to_string(),
            age: None,
            email: None,
            phone: Some("123-456-7890".to_string()),
        },
        Person {
            name: "Charlie".to_string(),
            age: Some(25),
            email: Some("charlie@example.com".to_string()),
            phone: Some("987-654-3210".to_string()),
        },
    ];
    
    println!("  人员信息分析:");
    for person in people {
        match (person.age, &person.email, &person.phone) {
            (Some(age), Some(email), Some(phone)) => {
                println!("    {}: {}岁，邮箱: {}，电话: {}", 
                        person.name, age, email, phone);
            }
            (Some(age), Some(email), None) => {
                println!("    {}: {}岁，邮箱: {}，无电话", 
                        person.name, age, email);
            }
            (Some(age), None, Some(phone)) => {
                println!("    {}: {}岁，无邮箱，电话: {}", 
                        person.name, age, phone);
            }
            (None, Some(email), Some(phone)) => {
                println!("    {}: 年龄未知，邮箱: {}，电话: {}", 
                        person.name, email, phone);
            }
            _ => {
                println!("    {}: 信息不完整", person.name);
            }
        }
    }
    
    // Option 与其他 Rust 特性的集成
    println!("\n3. Option 与其他 Rust 特性的集成:");
    
    // 与迭代器集成
    let data = vec![Some(1), None, Some(3), Some(4), None];
    
    println!("  迭代器操作:");
    
    // flatten: 移除嵌套的 Option
    let flattened: Vec<i32> = data.clone().into_iter().flatten().collect();
    println!("    flatten(): {:?}", flattened);
    
    // filter_map: 过滤和转换结合
    let filtered: Vec<i32> = data.iter()
        .filter_map(|opt| {
            opt.filter(|&x| x % 2 == 0)  // 只保留偶数
        })
        .collect();
    println!("    filter_map(): {:?}", filtered);
    
    // 与 ? 运算符集成
    fn process_data(data: &[Option<i32>]) -> Option<i32> {
        let mut sum = 0;
        
        for item in data {
            // 如果遇到 None，整个函数返回 None
            sum += item?;
        }
        
        Some(sum)
    }
    
    println!("    使用 ? 运算符: process_data(&[Some(1), Some(2)]) = {:?}", 
            process_data(&[Some(1), Some(2)]));
    println!("    使用 ? 运算符: process_data(&[Some(1), None, Some(2)]) = {:?}", 
            process_data(&[Some(1), None, Some(2)]));
}

// 实际工程实践
fn demonstrate_engineering_practices() {
    println!("\n=== 实际工程实践 ===");
    
    // 1. API 设计中的 Option
    println!("1. API 设计中的 Option:");
    
    struct ApiClient {
        base_url: String,
        timeout: Option<u32>,
        retries: Option<u8>,
        api_key: Option<String>,
    }
    
    impl ApiClient {
        fn new(base_url: &str) -> Self {
            ApiClient {
                base_url: base_url.to_string(),
                timeout: None,
                retries: None,
                api_key: None,
            }
        }
        
        // Builder 模式设置可选参数
        fn with_timeout(mut self, seconds: u32) -> Self {
            self.timeout = Some(seconds);
            self
        }
        
        fn with_retries(mut self, count: u8) -> Self {
            self.retries = Some(count);
            self
        }
        
        fn with_api_key(mut self, key: &str) -> Self {
            self.api_key = Some(key.to_string());
            self
        }
        
        // 执行请求
        fn make_request(&self, endpoint: &str) -> Result<String, String> {
            // 使用 Option 的 map_or 提供默认值
            let timeout = self.timeout.unwrap_or(30);
            let retries = self.retries.unwrap_or(3);
            
            if timeout == 0 {
                return Err("超时时间必须大于0".to_string());
            }
            
            // 检查必需参数
            let api_key = self.api_key.as_ref()
                .ok_or("API密钥未设置")?;
            
            // 模拟请求
            println!("  请求 {} 使用密钥: {}...", endpoint, api_key);
            println!("  超时: {}秒，重试: {}次", timeout, retries);
            
            Ok("响应数据".to_string())
        }
    }
    
    let client = ApiClient::new("https://api.example.com")
        .with_timeout(60)
        .with_api_key("secret-key");
    
    println!("  API客户端配置:");
    match client.make_request("/users") {
        Ok(response) => println!("    成功: {}", response),
        Err(e) => println!("    失败: {}", e),
    }
    
    // 2. 数据库操作中的 Option
    println!("\n2. 数据库操作中的 Option:");
    
    #[derive(Debug)]
    struct UserRecord {
        id: i32,
        username: String,
        email: String,
        deleted_at: Option<String>,      // 软删除时间戳
        last_login: Option<String>,      // 可能从未登录
        bio: Option<String>,             // 可选个人简介
    }
    
    impl UserRecord {
        fn is_active(&self) -> bool {
            self.deleted_at.is_none()
        }
        
        fn days_since_last_login(&self) -> Option<u32> {
            // 模拟计算天数
            self.last_login.as_ref().map(|_| 7)  // 简化
        }
        
        fn display_info(&self) -> String {
            let mut info = format!("用户: {} ({})", self.username, self.email);
            
            if let Some(bio) = &self.bio {
                info.push_str(&format!("\n简介: {}", bio));
            }
            
            match self.days_since_last_login() {
                Some(0) => info.push_str("\n最近登录: 今天"),
                Some(1) => info.push_str("\n最近登录: 昨天"),
                Some(days) => info.push_str(&format!("\n最近登录: {}天前", days)),
                None => info.push_str("\n最近登录: 从未登录"),
            }
            
            if !self.is_active() {
                info.push_str("\n状态: 已删除");
            }
            
            info
        }
    }
    
    let active_user = UserRecord {
        id: 1,
        username: "alice".to_string(),
        email: "alice@example.com".to_string(),
        deleted_at: None,
        last_login: Some("2024-01-15".to_string()),
        bio: Some("Rust 开发者".to_string()),
    };
    
    let deleted_user = UserRecord {
        id: 2,
        username: "bob".to_string(),
        email: "bob@example.com".to_string(),
        deleted_at: Some("2024-01-10".to_string()),
        last_login: None,
        bio: None,
    };
    
    println!("  用户记录:");
    println!("{}", active_user.display_info());
    println!("\n{}", deleted_user.display_info());
    
    // 3. 错误处理最佳实践
    println!("\n3. 错误处理最佳实践:");
    
    fn parse_user_input(input: &str) -> Option<f64> {
        // 尝试解析为数字
        let value: f64 = input.parse().ok()?;
        
        // 验证范围
        if !value.is_finite() {
            return None;
        }
        
        Some(value)
    }
    
    fn calculate_discount(price: f64, discount_code: Option<&str>) -> Option<f64> {
        let base_discount = 0.1;  // 10% 基础折扣
        
        let extra_discount = discount_code
            .and_then(|code| {
                // 验证折扣码
                if code.starts_with("SAVE") {
                    Some(0.05)  // 额外5%折扣
                } else {
                    None
                }
            })
            .unwrap_or(0.0);
        
        let total_discount = base_discount + extra_discount;
        
        if total_discount > 0.5 {
            // 折扣不能超过50%
            None
        } else {
            Some(price * (1.0 - total_discount))
        }
    }
    
    let test_cases = [
        ("100", Some("SAVE20")),
        ("200", None),
        ("invalid", Some("SAVE20")),
        ("1000", Some("SUPERSAVE")),  // 无效折扣码
    ];
    
    println!("  折扣计算:");
    for (input, discount_code) in test_cases {
        match parse_user_input(input) {
            Some(price) => {
                match calculate_discount(price, discount_code) {
                    Some(discounted) => {
                        println!("    原价: {}，折扣后: {:.2}", price, discounted);
                    }
                    None => {
                        println!("    原价: {}，无法应用折扣", price);
                    }
                }
            }
            None => {
                println!("    无效价格输入: {}", input);
            }
        }
    }
}

fn main() {
    println!("=== Option 与空值的根本区别 ===\n");
    
    demonstrate_null_problems();
    demonstrate_option_safety();
    demonstrate_memory_layout();
    demonstrate_performance_comparison();
    demonstrate_language_integration();
    demonstrate_engineering_practices();
    
    // 总结
    println!("\n=== 核心区别总结 ===");
    
    println!("🎯 根本区别:");
    println!("  Option<T>                    vs      null/nil");
    println!("  ---------------------------------------------");
    println!("  编译期类型安全                运行期可能崩溃");
    println!("  显式处理缺失值                隐式错误传播");
    println!("  类型系统强制检查              开发者自觉检查");
    println!("  零成本抽象（优化后）          运行时检查开销");
    println!("  丰富的组合方法                有限的工具");
    
    println!("\n🔧 Rust 的独特优势:");
    println!("  1. 模式匹配的完美支持");
    println!("  2. 与迭代器的深度集成");
    println!("  3. ? 运算符的简洁错误传播");
    println!("  4. 编译器的空位优化");
    println!("  5. 类型系统的完全保障");
    
    println!("\n💡 迁移建议（从其他语言到 Rust）:");
    println!("  1. 将 null 替换为 Option<T>");
    println!("  2. 使用 match 或 if let 处理 Option");
    println!("  3. 优先使用 unwrap_or、map 等方法");
    println!("  4. 避免 unwrap() 除非确定有值");
    println!("  5. 利用类型系统防止空指针错误");
    
    println!("\n⚠️  注意事项:");
    println!("  • Option<Option<T>> 可能表示双重缺失");
    println!("  • 过度使用 Option 可能导致代码复杂");
    println!("  • 考虑使用 Result 表示错误而非缺失");
    println!("  • 为新类型考虑是否需要 Option 包装");
    
    println!("\n✅ 最佳实践:");
    println!("  1. 在 API 中使用 Option 表示可选参数");
    println!("  2. 为 Option 字段提供合理的默认值");
    println!("  3. 使用方法链简化 Option 处理");
    println!("  4. 在文档中明确说明何时返回 None");
    println!("  5. 考虑使用 Option 而非特殊值");
}
```

