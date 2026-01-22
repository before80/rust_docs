+++
title = "代码测试"
date = 2026-01-22T14:10:20+08:00
weight = 60
type = "docs"
description = ""
isCJKLanguage = true
draft = false

+++

# Rust代码测试

## 前言

欢迎来到Rust代码测试的世界！作为一名Rust初学者，您可能已经开始编写一些代码，但如何确保这些代码的正确性呢？答案就是**测试**。

测试不仅仅是验证代码是否工作，它还是：
- 📝 **活文档**：测试展示了如何使用您的代码
- 🛡️ **安全网**：重构时不怕破坏现有功能
- 🎯 **设计工具**：通过测试驱动开发（TDD）改进设计
- 🤝 **信心来源**：让您和团队对代码质量有信心

Rust提供了业界一流的测试支持，从内置测试框架到丰富的第三方工具，从简单的单元测试到复杂的模糊测试，应有尽有。本教程将手把手带您掌握Rust测试的方方面面。

---

## 一、测试基础概念

### 1.1 什么是软件测试

**软件测试的定义和目的**

软件测试是通过执行程序来检验软件是否符合预期行为的过程。简单来说，测试就是回答一个问题："我的代码做了它应该做的事情吗？"

测试的核心目的包括：

| 目的 | 说明 | 价值 |
|------|------|------|
| 发现缺陷 | 在用户发现之前找到bug | 降低维护成本 |
| 验证功能 | 确认代码按预期工作 | 保证质量 |
| 防止回归 | 确保新改动不破坏旧功能 | 持续稳定 |
| 文档作用 | 展示代码的正确用法 | 降低学习成本 |
| 设计反馈 | 难以测试的代码往往设计不佳 | 改进架构 |

**测试在开发流程中的作用**

测试贯穿整个软件开发生命周期：

```txt
需求分析 → 设计 → 编码 → 测试 → 部署 → 维护
   ↓        ↓      ↓      ↓      ↓      ↓
 测试计划  测试设计  单元测试  集成测试  回归测试  持续测试
```

在现代开发中，测试已经前移到编码阶段，甚至在编码之前（测试驱动开发）。

**测试驱动开发（TDD）简介**

TDD是一种开发方法论，遵循"红-绿-重构"循环：

```txt
1. 红（Red）：编写一个失败的测试
2. 绿（Green）：编写最少的代码让测试通过
3. 重构（Refactor）：优化代码但保持测试通过
```

TDD的优势：
- ✅ 确保代码可测试
- ✅ 更好的代码设计
- ✅ 更高的测试覆盖率
- ✅ 更少的bug

**行为驱动开发（BDD）简介**

BDD是TDD的扩展，强调用业务语言描述测试：

```gherkin
Given 用户已经登录
When 用户点击"退出"按钮
Then 用户应该被重定向到登录页面
```

BDD使得非技术人员也能理解测试，促进团队协作。

### 1.2 测试的分类

**单元测试（Unit Test）**

单元测试是最小粒度的测试，针对单个函数或模块。

特点：
- 快速执行（毫秒级）
- 完全隔离（不依赖外部资源）
- 数量最多（占测试总数的70-80%）

示例：测试一个加法函数

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add_positive_numbers() {
        assert_eq!(add(2, 3), 5);
        // 测试通过
    }

    #[test]
    fn test_add_negative_numbers() {
        assert_eq!(add(-2, -3), -5);
        // 测试通过
    }

    #[test]
    fn test_add_zero() {
        assert_eq!(add(0, 5), 5);
        // 测试通过
    }
}
```

**集成测试（Integration Test）**

集成测试验证多个模块协同工作的情况。

特点：
- 测试模块间的交互
- 可能涉及外部资源（文件、数据库）
- 执行速度较慢

示例：测试一个简单的用户管理系统

```rust
// src/lib.rs
pub struct User {
    pub name: String,
    pub age: u8,
}

pub struct UserManager {
    users: Vec<User>,
}

impl UserManager {
    pub fn new() -> Self {
        UserManager { users: Vec::new() }
    }

    pub fn add_user(&mut self, user: User) {
        self.users.push(user);
    }

    pub fn find_user(&self, name: &str) -> Option<&User> {
        self.users.iter().find(|u| u.name == name)
    }

    pub fn user_count(&self) -> usize {
        self.users.len()
    }
}

// tests/integration_test.rs
use my_crate::{User, UserManager};

#[test]
fn test_user_management_workflow() {
    let mut manager = UserManager::new();
    
    // 添加用户
    manager.add_user(User {
        name: "Alice".to_string(),
        age: 30,
    });
    manager.add_user(User {
        name: "Bob".to_string(),
        age: 25,
    });
    
    // 验证用户数量
    assert_eq!(manager.user_count(), 2);
    // 测试通过
    
    // 查找用户
    let alice = manager.find_user("Alice");
    assert!(alice.is_some());
    assert_eq!(alice.unwrap().age, 30);
    // 测试通过
    
    // 查找不存在的用户
    let charlie = manager.find_user("Charlie");
    assert!(charlie.is_none());
    // 测试通过
}
```

**端到端测试（End-to-End Test）**

端到端测试从用户角度验证整个系统。

特点：
- 模拟真实用户场景
- 最慢但最接近实际使用
- 数量最少（占测试总数的5-10%）

**性能测试（Benchmark）**

性能测试衡量代码的执行速度和资源消耗。

示例：对比不同算法的性能

```rust
// 需要在Cargo.toml中添加：[dev-dependencies] criterion = "0.5"

use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn fibonacci_recursive(n: u32) -> u32 {
    match n {
        0 => 0,
        1 => 1,
        n => fibonacci_recursive(n - 1) + fibonacci_recursive(n - 2),
    }
}

fn fibonacci_iterative(n: u32) -> u32 {
    let mut a = 0;
    let mut b = 1;
    for _ in 0..n {
        let temp = a;
        a = b;
        b = temp + b;
    }
    a
}

fn criterion_benchmark(c: &mut Criterion) {
    c.bench_function("fib recursive 20", |b| {
        b.iter(|| fibonacci_recursive(black_box(20)))
    });

    c.bench_function("fib iterative 20", |b| {
        b.iter(|| fibonacci_iterative(black_box(20)))
    });
}

criterion_group!(benches, criterion_benchmark);
criterion_main!(benches);
```

**各类测试的应用场景**

| 测试类型 | 测试对象 | 执行速度 | 反馈周期 | 数量占比 | 适用场景 |
|---------|---------|---------|---------|---------|----------|
| 单元测试 | 函数/模块 | 快 | 秒级 | 70-80% | 算法、工具函数、业务逻辑 |
| 集成测试 | 多模块交互 | 中 | 分钟级 | 15-25% | API、数据流、模块协作 |
| 端到端测试 | 完整系统 | 慢 | 小时级 | 5-10% | 用户场景、关键流程 |
| 性能测试 | 执行性能 | 慢 | 需要时 | 按需 | 性能敏感代码、优化验证 |

### 1.3 测试的基本原则

**测试的独立性**

每个测试应该独立运行，不依赖其他测试的执行顺序或状态。

❌ **错误示例**：测试之间有依赖

```rust
static mut COUNTER: i32 = 0;

#[test]
fn test_increment() {
    unsafe {
        COUNTER += 1;
        assert_eq!(COUNTER, 1);
        // 如果其他测试先运行，这里会失败
    }
}

#[test]
fn test_double_increment() {
    unsafe {
        COUNTER += 2;
        assert_eq!(COUNTER, 3);
        // 依赖test_increment先运行
    }
}
```

✅ **正确示例**：每个测试独立

```rust
#[test]
fn test_increment() {
    let mut counter = 0;
    counter += 1;
    assert_eq!(counter, 1);
    // 总是通过
}

#[test]
fn test_double_increment() {
    let mut counter = 0;
    counter += 2;
    assert_eq!(counter, 2);
    // 总是通过，不依赖其他测试
}
```

**测试的可重复性**

相同的测试在相同的环境下应该产生相同的结果。

避免在测试中使用：
- 随机数（除非是随机数生成器的测试）
- 当前时间（使用固定时间或mock）
- 外部API（使用mock或本地服务）
- 共享状态

**测试的完整性**

测试应该覆盖：
- ✅ 正常路径（Happy Path）
- ✅ 边界条件（Boundary Conditions）
- ✅ 错误路径（Error Path）
- ✅ 异常情况（Edge Cases）

示例：完整的测试覆盖

```rust
fn divide(a: i32, b: i32) -> Result<i32, String> {
    if b == 0 {
        Err("Division by zero".to_string())
    } else {
        Ok(a / b)
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_divide_normal() {
        // 正常路径
        assert_eq!(divide(10, 2).unwrap(), 5);
        // 输出：5
    }

    #[test]
    fn test_divide_negative() {
        // 负数场景
        assert_eq!(divide(-10, 2).unwrap(), -5);
        // 输出：-5
    }

    #[test]
    fn test_divide_by_zero() {
        // 错误路径
        let result = divide(10, 0);
        assert!(result.is_err());
        assert_eq!(result.unwrap_err(), "Division by zero");
        // 测试通过
    }

    #[test]
    fn test_divide_zero_by_number() {
        // 边界条件
        assert_eq!(divide(0, 5).unwrap(), 0);
        // 输出：0
    }
}
```

**测试的可维护性**

好的测试代码应该：
- 清晰表达测试意图
- 使用描述性的测试名称
- 遵循AAA模式（Arrange-Act-Assert）
- 避免重复代码

**FIRST原则**

| 原则 | 英文 | 说明 | 实践建议 |
|------|------|------|----------|
| F | Fast | 测试应该快速运行 | 避免I/O操作，使用mock |
| I | Independent | 测试应该相互独立 | 每个测试有独立的数据 |
| R | Repeatable | 测试应该可重复 | 避免随机性和时间依赖 |
| S | Self-Validating | 测试应该自我验证 | 使用assert，不需要人工检查 |
| T | Timely | 测试应该及时编写 | 采用TDD，测试先行 |

### 1.4 Rust测试生态概览

**Rust内置测试框架**

Rust标准库自带测试框架，无需额外依赖：

```rust
#[test]  // 标记测试函数
fn it_works() {
    assert_eq!(2 + 2, 4);
    // 测试通过
}
```

运行测试：
```bash
cargo test
# 输出：
#    Compiling my_project v0.1.0
#     Finished test [unoptimized + debuginfo] target(s) in 0.50s
#      Running unittests src/lib.rs
# 
# running 1 test
# test it_works ... ok
# 
# test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out
```

**常用第三方测试库**

| 库名 | 用途 | 使用场景 |
|------|------|----------|
| `pretty_assertions` | 更友好的断言输出 | 复杂数据结构对比 |
| `mockall` | 自动生成mock对象 | 测试接口依赖 |
| `mockito` | HTTP mock服务器 | 测试网络请求 |
| `proptest` | 属性测试 | 测试通用属性 |
| `criterion` | 性能基准测试 | 性能优化验证 |
| `tokio-test` | 异步测试 | 异步代码测试 |
| `insta` | 快照测试 | 测试输出稳定性 |
| `rstest` | 参数化测试 | 多组输入测试 |

**测试工具链**

```
开发工具链：
├── cargo test        # 运行测试
├── cargo tarpaulin   # 代码覆盖率
├── cargo mutants     # 突变测试
├── cargo fuzz        # 模糊测试
├── cargo-nextest     # 更快的测试运行器
└── cargo-watch       # 监视文件变化自动测试
```

**社区最佳实践**

Rust社区推荐的测试实践：

1. **测试位置**
   - 单元测试：与被测代码在同一文件
   - 集成测试：放在`tests/`目录

2. **测试命名**
   - 使用描述性名称：`test_add_positive_numbers`
   - 不要使用`test1`、`test2`这样的名称

3. **测试组织**
   ```rust
   #[cfg(test)]
   mod tests {
       use super::*;
       
       mod addition {
           use super::*;
           
           #[test]
           fn test_positive() { }
           
           #[test]
           fn test_negative() { }
       }
       
       mod subtraction {
           use super::*;
           
           #[test]
           fn test_positive() { }
       }
   }
   ```

---

## 二、Rust单元测试基础

### 2.1 第一个测试用例

**使用`#[test]`属性**

在Rust中，通过`#[test]`属性标记一个函数为测试函数。测试函数有以下特点：

- 无参数
- 无返回值（或返回`Result<(), E>`）
- 标记了`#[test]`属性
- 通常放在`tests`模块中

让我们创建第一个测试：

```rust
// src/lib.rs
pub fn greet(name: &str) -> String {
    format!("Hello, {}!", name)
}

#[cfg(test)]
mod tests {
    use super::*;  // 导入父模块的所有项

    #[test]
    fn test_greet() {
        let result = greet("Rust");
        assert_eq!(result, "Hello, Rust!");
        // 测试通过
    }
}
```

**测试函数的基本结构**

一个好的测试遵循AAA模式：

```rust
#[test]
fn test_example() {
    // Arrange（准备）：设置测试数据
    let input = 42;
    let expected = 84;
    
    // Act（执行）：调用被测函数
    let actual = double(input);
    
    // Assert（断言）：验证结果
    assert_eq!(actual, expected);
    // 测试通过
}

fn double(x: i32) -> i32 {
    x * 2
}
```

**运行测试：`cargo test`**

基本命令：

```bash
# 运行所有测试
cargo test

# 运行特定测试
cargo test test_greet

# 运行包含特定字符串的测试
cargo test greet

# 显示println!输出（默认被捕获）
cargo test -- --show-output

# 串行运行测试（默认并行）
cargo test -- --test-threads=1
```

**测试输出解读**

完整的测试输出示例：

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn subtract(a: i32, b: i32) -> i32 {
    a - b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add() {
        assert_eq!(add(2, 3), 5);
        println!("Add test passed!");
        // Add test passed!（需要--show-output才能看到）
    }

    #[test]
    fn test_subtract() {
        assert_eq!(subtract(5, 3), 2);
        // 测试通过
    }

    #[test]
    fn test_failing() {
        assert_eq!(add(2, 2), 5);
        // 这个测试会失败
    }
}
```

运行`cargo test`的输出：

```
   Compiling my_project v0.1.0 (/path/to/my_project)
    Finished test [unoptimized + debuginfo] target(s) in 0.45s
     Running unittests src/lib.rs

running 3 tests
test tests::test_add ... ok
test tests::test_subtract ... ok
test tests::test_failing ... FAILED

failures:

---- tests::test_failing stdout ----
thread 'tests::test_failing' panicked at 'assertion failed: `(left == right)`
  left: `4`,
 right: `5`', src/lib.rs:21:9

failures:
    tests::test_failing

test result: FAILED. 2 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out
```

输出解读：

| 部分 | 说明 |
|------|------|
| `running 3 tests` | 发现了3个测试 |
| `test ... ok` | 测试通过 |
| `test ... FAILED` | 测试失败 |
| `left: 4, right: 5` | 显示期望值和实际值 |
| `2 passed; 1 failed` | 测试统计 |

### 2.2 断言（Assertions）

断言是测试的核心，用于验证代码行为是否符合预期。Rust提供了三个基本断言宏。

**`assert!`宏：布尔断言**

`assert!`接受一个布尔表达式，如果为`false`则测试失败。

```rust
fn is_even(n: i32) -> bool {
    n % 2 == 0
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_is_even() {
        assert!(is_even(4));
        // 测试通过：4是偶数
        
        assert!(is_even(0));
        // 测试通过：0是偶数
        
        assert!(!is_even(3));
        // 测试通过：3不是偶数
    }

    #[test]
    fn test_string_contains() {
        let text = "Hello, Rust!";
        assert!(text.contains("Rust"));
        // 测试通过
        
        assert!(text.len() > 5);
        // 测试通过
    }
}
```

**`assert_eq!`宏：相等性断言**

`assert_eq!`比较两个值是否相等，失败时会显示两个值。

```rust
fn calculate_area(width: u32, height: u32) -> u32 {
    width * height
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_calculate_area() {
        assert_eq!(calculate_area(5, 10), 50);
        // 测试通过：5 * 10 = 50
        
        assert_eq!(calculate_area(0, 10), 0);
        // 测试通过：0 * 10 = 0
        
        assert_eq!(calculate_area(3, 3), 9);
        // 测试通过：3 * 3 = 9
    }

    #[test]
    fn test_string_equality() {
        let s1 = String::from("hello");
        let s2 = "hello".to_string();
        assert_eq!(s1, s2);
        // 测试通过：两个字符串内容相同
    }

    #[test]
    fn test_vector_equality() {
        let v1 = vec![1, 2, 3];
        let v2 = vec![1, 2, 3];
        assert_eq!(v1, v2);
        // 测试通过：两个向量内容相同
    }
}
```

**`assert_ne!`宏：不等性断言**

`assert_ne!`验证两个值不相等。

```rust
use std::collections::HashMap;

#[test]
fn test_inequality() {
    let x = 5;
    let y = 10;
    assert_ne!(x, y);
    // 测试通过：5 != 10
    
    let s1 = "hello";
    let s2 = "world";
    assert_ne!(s1, s2);
    // 测试通过：字符串不同
}

#[test]
fn test_hashmap_inequality() {
    let mut map1 = HashMap::new();
    map1.insert("key", 1);
    
    let mut map2 = HashMap::new();
    map2.insert("key", 2);
    
    assert_ne!(map1, map2);
    // 测试通过：值不同
}
```

**自定义断言失败消息**

所有断言宏都支持自定义错误消息：

```rust
fn divide(a: i32, b: i32) -> i32 {
    a / b
}

#[test]
fn test_divide_with_messages() {
    let result = divide(10, 2);
    assert_eq!(
        result, 5,
        "Division failed: expected {} but got {}",
        5, result
    );
    // 测试通过
    
    let x = 100;
    assert!(
        x > 50,
        "Expected x to be greater than 50, but got {}",
        x
    );
    // 测试通过：100 > 50
}

#[test]
fn test_custom_error_context() {
    let numbers = vec![1, 2, 3, 4, 5];
    let sum: i32 = numbers.iter().sum();
    
    assert_eq!(
        sum, 15,
        "Sum calculation error! Numbers: {:?}, Expected: {}, Got: {}",
        numbers, 15, sum
    );
    // 测试通过：1+2+3+4+5 = 15
}
```

**断言的最佳实践**

| 原则 | 说明 | 示例 |
|------|------|------|
| 一个测试一个断言 | 便于定位问题 | 每个test函数只验证一个行为 |
| 使用最具体的断言 | 失败信息更清晰 | 优先用`assert_eq!`而不是`assert!` |
| 添加有意义的消息 | 帮助理解失败原因 | 说明预期行为和上下文 |
| 断言顺序 | 先写期望值 | `assert_eq!(expected, actual)` |

**断言宏对比表**

| 宏 | 用途 | 失败时显示 | 类型要求 |
|-----|------|-----------|----------|
| `assert!` | 验证布尔条件 | 表达式为false | 任意布尔表达式 |
| `assert_eq!` | 验证相等 | 左值和右值 | 必须实现`PartialEq`和`Debug` |
| `assert_ne!` | 验证不等 | 左值和右值 | 必须实现`PartialEq`和`Debug` |
| `debug_assert!` | Debug模式断言 | 同`assert!` | Release模式会被移除 |

### 2.3 测试失败处理

**使用`panic!`触发测试失败**

当断言失败时，Rust会触发panic，测试框架会捕获这个panic并标记测试失败。

```rust
fn validate_age(age: u8) -> Result<(), String> {
    if age < 18 {
        Err("Too young".to_string())
    } else if age > 120 {
        Err("Invalid age".to_string())
    } else {
        Ok(())
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_valid_age() {
        assert!(validate_age(25).is_ok());
        // 测试通过
    }

    #[test]
    fn test_invalid_age_too_young() {
        let result = validate_age(10);
        assert!(result.is_err());
        assert_eq!(result.unwrap_err(), "Too young");
        // 测试通过
    }

    #[test]
    fn test_invalid_age_too_old() {
        let result = validate_age(150);
        assert!(result.is_err());
        // 测试通过
    }
}
```

**`should_panic`属性**

有时我们期望代码会panic，可以使用`#[should_panic]`属性：

```rust
fn divide_panic(a: i32, b: i32) -> i32 {
    if b == 0 {
        panic!("Cannot divide by zero!");
    }
    a / b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_normal_division() {
        assert_eq!(divide_panic(10, 2), 5);
        // 测试通过
    }

    #[test]
    #[should_panic]
    fn test_divide_by_zero() {
        divide_panic(10, 0);
        // 测试通过：预期会panic
    }

    #[test]
    #[should_panic]
    fn test_another_panic_case() {
        let v = vec![1, 2, 3];
        let _ = v[10];  // 索引越界会panic
        // 测试通过：预期会panic
    }
}
```

**期望特定的panic消息**

使用`expected`参数验证panic消息：

```rust
fn process_positive(n: i32) -> i32 {
    if n <= 0 {
        panic!("Number must be positive, got: {}", n);
    }
    n * 2
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    #[should_panic(expected = "must be positive")]
    fn test_panic_message() {
        process_positive(-5);
        // 测试通过：panic消息包含"must be positive"
    }

    #[test]
    #[should_panic(expected = "got: -10")]
    fn test_panic_with_value() {
        process_positive(-10);
        // 测试通过：panic消息包含"got: -10"
    }

    #[test]
    fn test_positive_input() {
        assert_eq!(process_positive(5), 10);
        // 测试通过：正常执行
    }
}
```

**`Result<T, E>`类型在测试中的应用**

测试函数可以返回`Result`，这样可以使用`?`操作符简化错误处理：

```rust
use std::fs::File;
use std::io::Read;

fn read_config() -> Result<String, std::io::Error> {
    let mut file = File::open("config.txt")?;
    let mut contents = String::new();
    file.read_to_string(&mut contents)?;
    Ok(contents)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_result_ok() -> Result<(), String> {
        let value = 42;
        if value == 42 {
            Ok(())
        } else {
            Err("Value is not 42".to_string())
        }
        // 测试通过：返回Ok
    }

    #[test]
    fn test_with_question_mark() -> Result<(), Box<dyn std::error::Error>> {
        let numbers = vec![1, 2, 3];
        let first = numbers.get(0).ok_or("Empty vector")?;
        assert_eq!(*first, 1);
        Ok(())
        // 测试通过
    }

    #[test]
    fn test_multiple_operations() -> Result<(), String> {
        let s = "42".parse::<i32>().map_err(|e| e.to_string())?;
        assert_eq!(s, 42);
        
        let doubled = s.checked_mul(2).ok_or("Overflow")?;
        assert_eq!(doubled, 84);
        
        Ok(())
        // 测试通过
    }
}
```

**错误处理对比**

| 方法 | 优点 | 缺点 | 适用场景 |
|------|------|------|----------|
| `assert!` | 简单直接 | 错误信息少 | 简单条件验证 |
| `Result<T, E>` | 错误信息丰富，可使用`?` | 需要返回类型 | 复杂错误处理 |
| `#[should_panic]` | 验证panic行为 | 只能验证是否panic | 预期panic的场景 |

### 2.4 测试组织结构

**在同一文件中编写测试**

Rust推荐将单元测试放在被测代码的同一文件中：

```rust
// src/calculator.rs
pub fn add(a: i32, b: i32) -> i32 {
    a + b
}

pub fn multiply(a: i32, b: i32) -> i32 {
    a * b
}

fn helper_function(x: i32) -> i32 {
    x * 2
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_add() {
        assert_eq!(add(2, 3), 5);
        // 测试通过
    }

    #[test]
    fn test_multiply() {
        assert_eq!(multiply(3, 4), 12);
        // 测试通过
    }

    #[test]
    fn test_helper() {
        // 可以测试私有函数
        assert_eq!(helper_function(5), 10);
        // 测试通过
    }
}
```

**使用`#[cfg(test)]`模块**

`#[cfg(test)]`告诉Rust只在测试时编译这个模块：

```rust
pub struct User {
    name: String,
    age: u8,
}

impl User {
    pub fn new(name: String, age: u8) -> Self {
        User { name, age }
    }

    pub fn is_adult(&self) -> bool {
        self.age >= 18
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    // 测试辅助函数，只在测试时存在
    fn create_test_user(age: u8) -> User {
        User::new("Test User".to_string(), age)
    }

    #[test]
    fn test_adult() {
        let user = create_test_user(20);
        assert!(user.is_adult());
        // 测试通过
    }

    #[test]
    fn test_minor() {
        let user = create_test_user(15);
        assert!(!user.is_adult());
        // 测试通过
    }
}
```

**测试模块的命名规范**

| 命名方式 | 说明 | 示例 |
|---------|------|------|
| `tests` | 最常用 | `mod tests { ... }` |
| 按功能分组 | 大型模块 | `mod user_tests { ... }` |
| 嵌套模块 | 组织复杂测试 | `mod tests { mod auth { ... } }` |

```rust
pub fn validate_email(email: &str) -> bool {
    email.contains('@')
}

pub fn validate_password(password: &str) -> bool {
    password.len() >= 8
}

#[cfg(test)]
mod tests {
    use super::*;

    mod email_validation {
        use super::*;

        #[test]
        fn test_valid_email() {
            assert!(validate_email("user@example.com"));
            // 测试通过
        }

        #[test]
        fn test_invalid_email() {
            assert!(!validate_email("userexample.com"));
            // 测试通过
        }
    }

    mod password_validation {
        use super::*;

        #[test]
        fn test_valid_password() {
            assert!(validate_password("password123"));
            // 测试通过
        }

        #[test]
        fn test_short_password() {
            assert!(!validate_password("pass"));
            // 测试通过
        }
    }
}
```

**私有函数的测试策略**

测试私有函数的三种方法：

```rust
// 方法1：在同一模块中测试（推荐）
fn private_helper(x: i32) -> i32 {
    x * 2
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_private_helper() {
        assert_eq!(private_helper(5), 10);
        // 测试通过：可以直接访问私有函数
    }
}

// 方法2：通过公有函数间接测试
pub fn public_function(x: i32) -> i32 {
    private_calculation(x) + 1
}

fn private_calculation(x: i32) -> i32 {
    x * x
}

#[cfg(test)]
mod tests2 {
    use super::*;

    #[test]
    fn test_via_public() {
        // 通过public_function测试private_calculation
        assert_eq!(public_function(3), 10);
        // 测试通过：3*3+1=10
    }
}

// 方法3：使用pub(crate)使其在crate内可见
pub(crate) fn internal_function(x: i32) -> i32 {
    x + 10
}
```

### 2.5 测试运行控制

**运行所有测试**

```bash
# 基本命令
cargo test

# 详细输出
cargo test -- --nocapture

# 显示所有输出（包括成功测试）
cargo test -- --show-output
```

**运行单个测试**

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn test_feature_a() {
        assert_eq!(2 + 2, 4);
        // 测试通过
    }

    #[test]
    fn test_feature_b() {
        assert_eq!(3 * 3, 9);
        // 测试通过
    }

    #[test]
    fn test_feature_c() {
        assert!(true);
        // 测试通过
    }
}
```

运行命令：
```bash
# 运行特定测试
cargo test test_feature_a

# 运行包含"feature"的所有测试
cargo test feature

# 运行tests模块中的所有测试
cargo test tests::
```

**按名称过滤测试**

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn add_positive_numbers() {
        assert_eq!(2 + 3, 5);
        // 测试通过
    }

    #[test]
    fn add_negative_numbers() {
        assert_eq!(-2 + (-3), -5);
        // 测试通过
    }

    #[test]
    fn multiply_numbers() {
        assert_eq!(3 * 4, 12);
        // 测试通过
    }
}
```

过滤命令：
```bash
# 运行所有包含"add"的测试
cargo test add
# 运行：add_positive_numbers, add_negative_numbers

# 运行所有包含"positive"的测试
cargo test positive
# 运行：add_positive_numbers
```

**并行与串行测试**

```bash
# 默认并行运行（使用所有CPU核心）
cargo test

# 串行运行（一个接一个）
cargo test -- --test-threads=1

# 使用指定数量的线程
cargo test -- --test-threads=4
```

何时使用串行测试：
- 测试共享全局状态
- 测试使用相同的文件或数据库
- 测试有资源竞争

**控制测试输出**

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn test_with_output() {
        println!("Starting test...");
        let result = 2 + 2;
        println!("Result: {}", result);
        assert_eq!(result, 4);
        println!("Test completed!");
        // 测试通过（默认看不到println输出）
    }
}
```

查看输出：
```bash
# 显示失败测试的输出（默认行为）
cargo test

# 显示所有测试的输出
cargo test -- --show-output

# 不捕获输出（实时显示）
cargo test -- --nocapture
```

**测试运行命令对比**

| 命令 | 作用 | 适用场景 |
|------|------|----------|
| `cargo test` | 运行所有测试 | 常规测试 |
| `cargo test <name>` | 运行特定测试 | 调试单个测试 |
| `cargo test -- --nocapture` | 显示所有输出 | 调试输出 |
| `cargo test -- --test-threads=1` | 串行运行 | 避免资源冲突 |
| `cargo test -- --ignored` | 运行被忽略的测试 | 运行慢速测试 |

---

## 三、高级单元测试技术

### 3.1 测试辅助函数

**创建测试辅助函数**

测试辅助函数用于减少重复代码，提高测试可读性：

```rust
pub struct Database {
    connection_string: String,
    max_connections: u32,
}

impl Database {
    pub fn new(conn_str: String, max_conn: u32) -> Self {
        Database {
            connection_string: conn_str,
            max_connections: max_conn,
        }
    }

    pub fn is_valid(&self) -> bool {
        !self.connection_string.is_empty() && self.max_connections > 0
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    // 测试辅助函数：创建默认测试数据库
    fn create_test_db() -> Database {
        Database::new("test://localhost".to_string(), 10)
    }

    // 测试辅助函数：创建自定义数据库
    fn create_custom_db(max_conn: u32) -> Database {
        Database::new("test://localhost".to_string(), max_conn)
    }

    #[test]
    fn test_valid_database() {
        let db = create_test_db();
        assert!(db.is_valid());
        // 测试通过
    }

    #[test]
    fn test_custom_connections() {
        let db = create_custom_db(50);
        assert_eq!(db.max_connections, 50);
        // 测试通过
    }

    #[test]
    fn test_zero_connections() {
        let db = Database::new("test://localhost".to_string(), 0);
        assert!(!db.is_valid());
        // 测试通过
    }
}
```

**Setup和Teardown模式**

Rust不有内置setup/teardown，但可以通过RAII模式实现：

```rust
use std::fs::{File, remove_file};
use std::io::Write;

struct TestFile {
    path: String,
}

impl TestFile {
    fn new(path: &str, content: &str) -> Self {
        let mut file = File::create(path).unwrap();
        file.write_all(content.as_bytes()).unwrap();
        TestFile {
            path: path.to_string(),
        }
    }
}

impl Drop for TestFile {
    fn drop(&mut self) {
        // Teardown：自动清理
        let _ = remove_file(&self.path);
        println!("Cleaned up: {}", self.path);
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::fs::read_to_string;

    #[test]
    fn test_file_operations() {
        // Setup：创建测试文件
        let test_file = TestFile::new("test.txt", "Hello, Test!");

        // 测试
        let content = read_to_string(&test_file.path).unwrap();
        assert_eq!(content, "Hello, Test!");
        // 测试通过

        // Teardown自动执行（Drop trait）
    }
}
```

**测试固件（Test Fixtures）**

```rust
pub struct User {
    pub id: u32,
    pub name: String,
    pub email: String,
    pub is_active: bool,
}

#[cfg(test)]
mod tests {
    use super::*;

    // Fixture：创建测试用户
    fn fixture_user() -> User {
        User {
            id: 1,
            name: "Alice".to_string(),
            email: "alice@example.com".to_string(),
            is_active: true,
        }
    }

    // Fixture：创建非活跃用户
    fn fixture_inactive_user() -> User {
        User {
            id: 2,
            name: "Bob".to_string(),
            email: "bob@example.com".to_string(),
            is_active: false,
        }
    }

    #[test]
    fn test_active_user() {
        let user = fixture_user();
        assert!(user.is_active);
        assert_eq!(user.name, "Alice");
        // 测试通过
    }

    #[test]
    fn test_inactive_user() {
        let user = fixture_inactive_user();
        assert!(!user.is_active);
        // 测试通过
    }
}
```

### 3.2 忽略和条件测试

**`#[ignore]`属性：忽略测试**

对于执行缓慢或需要特殊环境的测试，可以使用`#[ignore]`：

```rust
use std::thread;
use std::time::Duration;

#[test]
fn fast_test() {
    assert_eq!(2 + 2, 4);
    // 测试通过：快速执行
}

#[test]
#[ignore]
fn slow_test() {
    // 模拟耗时操作
    thread::sleep(Duration::from_secs(10));
    assert_eq!(1 + 1, 2);
    // 默认被忽略
}

#[test]
#[ignore = "需要数据库连接"]
fn database_integration_test() {
    // 需要外部数据库
    assert!(true);
    // 默认被忽略
}
```

**运行被忽略的测试**

```bash
# 正常运行（跳过ignored测试）
cargo test
# 输出：1 passed; 0 failed; 2 ignored

# 只运行被忽略的测试
cargo test -- --ignored

# 运行所有测试（包括被忽略的）
cargo test -- --include-ignored
```

**条件编译测试**

根据特定条件编译测试：

```rust
#[cfg(test)]
mod tests {
    #[test]
    fn always_run() {
        assert_eq!(1 + 1, 2);
        // 测试通过
    }

    #[test]
    #[cfg(target_os = "windows")]
    fn windows_only_test() {
        // 只在Windows上运行
        assert!(cfg!(windows));
        // Windows上测试通过
    }

    #[test]
    #[cfg(target_os = "linux")]
    fn linux_only_test() {
        // 只在Linux上运行
        assert!(cfg!(unix));
        // Linux上测试通过
    }

    #[test]
    #[cfg(target_pointer_width = "64")]
    fn test_64bit_only() {
        // 只在64位系统上运行
        assert_eq!(std::mem::size_of::<usize>(), 8);
        // 测试通过
    }
}
```

**平台特定测试**

```rust
#[cfg(test)]
mod tests {
    #[test]
    #[cfg(unix)]
    fn test_unix_path() {
        let path = "/home/user/file.txt";
        assert!(path.starts_with('/'));
        // Unix系统上测试通过
    }

    #[test]
    #[cfg(windows)]
    fn test_windows_path() {
        let path = r"C:\Users\user\file.txt";
        assert!(path.contains("\\"));
        // Windows上测试通过
    }

    #[test]
    #[cfg(not(target_os = "macos"))]
    fn test_non_macos() {
        // 在非macOS系统上运行
        assert!(!cfg!(target_os = "macos"));
        // 测试通过
    }
}
```

**条件测试对比**

| 方法 | 用途 | 示例 |
|------|------|------|
| `#[ignore]` | 临时跳过测试 | 慢速测试、外部依赖 |
| `#[cfg(test)]` | 测试专用代码 | 测试模块 |
| `#[cfg(target_os)]` | 平台特定测试 | Windows/Linux/macOS |
| `#[cfg(feature)]` | 特性门控测试 | 可选功能测试 |

### 3.5 测试覆盖率

**什么是代码覆盖率**

代码覆盖率衡量测试执行了多少代码。

| 覆盖类型 | 说明 | 示例 |
|---------|------|------|
| 行覆盖 | 执行了多少行代码 | 80%的代码行被执行 |
| 分支覆盖 | 执行了多少分支 | if/else两个分支都测试 |
| 函数覆盖 | 测试了多少函数 | 90%的函数被调用 |

**使用tarpaulin测量覆盖率**

安装tarpaulin：
```bash
cargo install cargo-tarpaulin
```

运行覆盖率测试：
```bash
# 生成覆盖率报告
cargo tarpaulin --out Html

# 生成多种格式
cargo tarpaulin --out Html --out Lcov

# 排除测试文件
cargo tarpaulin --exclude-files 'tests/*'
```

示例代码和覆盖率：

```rust
// src/lib.rs
pub fn calculate_discount(price: f64, customer_type: &str) -> f64 {
    if customer_type == "vip" {
        price * 0.8  // 20% off
    } else if customer_type == "regular" {
        price * 0.9  // 10% off
    } else {
        price  // no discount
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_vip_discount() {
        assert_eq!(calculate_discount(100.0, "vip"), 80.0);
        // 测试通过
    }

    #[test]
    fn test_regular_discount() {
        assert_eq!(calculate_discount(100.0, "regular"), 90.0);
        // 测试通过
    }

    #[test]
    fn test_no_discount() {
        assert_eq!(calculate_discount(100.0, "guest"), 100.0);
        // 测试通过
    }
}
```

运行`cargo tarpaulin`后：
```
Coverage: 100.00%
```

**提高覆盖率的策略**

```rust
pub fn process_number(n: i32) -> String {
    if n > 0 {
        if n % 2 == 0 {
            "positive even".to_string()
        } else {
            "positive odd".to_string()
        }
    } else if n < 0 {
        "negative".to_string()
    } else {
        "zero".to_string()
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_positive_even() {
        assert_eq!(process_number(4), "positive even");
        // 测试通过
    }

    #[test]
    fn test_positive_odd() {
        assert_eq!(process_number(3), "positive odd");
        // 测试通过
    }

    #[test]
    fn test_negative() {
        assert_eq!(process_number(-5), "negative");
        // 测试通过
    }

    #[test]
    fn test_zero() {
        assert_eq!(process_number(0), "zero");
        // 测试通过
    }
    // 覆盖率：100%，所有分支都测试了
}
```

---

## 四、集成测试

### 4.1 集成测试基础

**集成测试与单元测试的区别**

| 特性 | 单元测试 | 集成测试 |
|------|--------|--------|
| 位置 | src/文件中 | tests/目录 |
| 访问权限 | 可访问私有函数 | 只能访问公开API |
| 依赖 | 无需导入crate | 需要`use my_crate::*` |
| 粒度 | 函数/模块 | 多模块协作 |
| 编译 | 与代码一起编译 | 独立编译 |

**tests目录结构**

```
my_project/
├── Cargo.toml
├── src/
│   ├── lib.rs          # 库代码
│   └── main.rs         # 二进制代码
└── tests/
    ├── integration_test.rs    # 集成测试
    ├── api_test.rs            # API测试
    └── common/
        └── mod.rs              # 共享测试代码
```

**集成测试文件命名**

```rust
// tests/integration_test.rs
use my_crate::{add, multiply};

#[test]
fn test_combined_operations() {
    let result = add(2, 3);
    assert_eq!(result, 5);
    // 测试通过
    
    let result = multiply(result, 2);
    assert_eq!(result, 10);
    // 测试通过
}

#[test]
fn test_workflow() {
    let x = add(10, 20);
    let y = multiply(x, 2);
    assert_eq!(y, 60);
    // 测试通过：(10+20)*2=60
}
```

**运行集成测试**

```bash
# 运行所有测试（包括单元和集成）
cargo test

# 只运行集成测试
cargo test --test integration_test

# 运行tests目录下所有测试
cargo test --tests
```

### 4.2 测试二进制crate

**测试main.rs中的逻辑**

问题：二进制crate不能被import，难以测试。

解决方案：将逻辑拆分到lib.rs。

**拆分逻辑到lib.rs**

```rust
// src/lib.rs
pub fn run_app(args: &[String]) -> Result<String, String> {
    if args.is_empty() {
        return Err("No arguments provided".to_string());
    }
    
    let command = &args[0];
    match command.as_str() {
        "hello" => Ok("Hello, World!".to_string()),
        "goodbye" => Ok("Goodbye!".to_string()),
        _ => Err(format!("Unknown command: {}", command)),
    }
}

// src/main.rs
use my_app::run_app;
use std::env;

fn main() {
    let args: Vec<String> = env::args().skip(1).collect();
    
    match run_app(&args) {
        Ok(message) => println!("{}", message),
        Err(error) => eprintln!("Error: {}", error),
    }
}

// tests/cli_test.rs
use my_app::run_app;

#[test]
fn test_hello_command() {
    let args = vec!["hello".to_string()];
    let result = run_app(&args);
    assert_eq!(result.unwrap(), "Hello, World!");
    // 测试通过
}

#[test]
fn test_goodbye_command() {
    let args = vec!["goodbye".to_string()];
    let result = run_app(&args);
    assert_eq!(result.unwrap(), "Goodbye!");
    // 测试通过
}

#[test]
fn test_unknown_command() {
    let args = vec!["unknown".to_string()];
    let result = run_app(&args);
    assert!(result.is_err());
    assert_eq!(result.unwrap_err(), "Unknown command: unknown");
    // 测试通过
}

#[test]
fn test_no_arguments() {
    let args = vec![];
    let result = run_app(&args);
    assert!(result.is_err());
    // 测试通过
}
```

---

## 七、异步代码测试

### 7.1 异步测试基础

**异步代码的测试挑战**

异步代码需要特殊的运行时环境，不能直接在常规测试中运行。

**`#[tokio::test]`属性**

首先在Cargo.toml中添加依赖：
```toml
[dev-dependencies]
tokio = { version = "1.0", features = ["full", "test-util"] }
```

使用tokio测试异步函数：

```rust
use tokio::time::{sleep, Duration};

async fn fetch_data() -> Result<String, String> {
    sleep(Duration::from_millis(100)).await;
    Ok("Data fetched".to_string())
}

async fn process_async(value: i32) -> i32 {
    sleep(Duration::from_millis(10)).await;
    value * 2
}

#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_fetch_data() {
        let result = fetch_data().await;
        assert!(result.is_ok());
        assert_eq!(result.unwrap(), "Data fetched");
        // 测试通过
    }

    #[tokio::test]
    async fn test_process_async() {
        let result = process_async(5).await;
        assert_eq!(result, 10);
        // 测试通过
    }
}
```

**`#[async_std::test]`属性**

使用async-std代替：

```toml
[dev-dependencies]
async-std = { version = "1.0", features = ["attributes"] }
use async_std::task;
use std::time::Duration;

async fn calculate_async(x: i32, y: i32) -> i32 {
    task::sleep(Duration::from_millis(50)).await;
    x + y
}

#[cfg(test)]
mod tests {
    use super::*;

    #[async_std::test]
    async fn test_calculate() {
        let result = calculate_async(10, 20).await;
        assert_eq!(result, 30);
        // 测试通过
    }
}
```

**选择异步运行时**

| 运行时 | 特点 | 适用场景 |
|--------|------|----------|
| Tokio | 功能丰富，生态庞大 | 网络应用、高并发 |
| async-std | API类似标准库 | 通用异步应用 |
| smol | 轻量级 | 嵌入式、小型项目 |

### 7.2 测试Future

**等待Future完成**

```rust
use tokio::time::{sleep, Duration};

async fn delayed_value(value: i32, delay_ms: u64) -> i32 {
    sleep(Duration::from_millis(delay_ms)).await;
    value
}

#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_delayed_value() {
        let result = delayed_value(42, 100).await;
        assert_eq!(result, 42);
        // 测试通过
    }

    #[tokio::test]
    async fn test_multiple_futures() {
        let fut1 = delayed_value(10, 50);
        let fut2 = delayed_value(20, 50);
        
        let (r1, r2) = tokio::join!(fut1, fut2);
        assert_eq!(r1 + r2, 30);
        // 测试通过：10+20=30
    }
}
```

**超时控制**

```rust
use tokio::time::{timeout, Duration, sleep};

async fn slow_operation() -> String {
    sleep(Duration::from_secs(5)).await;
    "Done".to_string()
}

#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_timeout() {
        let result = timeout(
            Duration::from_millis(100),
            slow_operation()
        ).await;
        
        assert!(result.is_err());
        // 测试通过：操作超时
    }

    #[tokio::test]
    async fn test_fast_operation() {
        async fn fast_op() -> i32 {
            sleep(Duration::from_millis(10)).await;
            42
        }
        
        let result = timeout(
            Duration::from_secs(1),
            fast_op()
        ).await;
        
        assert!(result.is_ok());
        assert_eq!(result.unwrap(), 42);
        // 测试通过
    }
}
```

**错误处理**

```rust
async fn fetch_user(id: u32) -> Result<String, String> {
    if id == 0 {
        Err("Invalid user ID".to_string())
    } else {
        Ok(format!("User_{}", id))
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[tokio::test]
    async fn test_valid_user() {
        let result = fetch_user(123).await;
        assert!(result.is_ok());
        assert_eq!(result.unwrap(), "User_123");
        // 测试通过
    }

    #[tokio::test]
    async fn test_invalid_user() {
        let result = fetch_user(0).await;
        assert!(result.is_err());
        // 测试通过
    }
}
```

---

## 九、性能测试（Benchmark）

### 9.1 性能测试基础

**什么是性能测试**

性能测试衡量代码的执行时间和资源消耗，帮助识别性能瓶颈和验证优化效果。

**性能测试的目标**

| 目标 | 说明 |
|------|------|
| 性能基线 | 建立当前性能水平 |
| 性能退化检测 | 发现性能降低 |
| 优化验证 | 确认优化效果 |
| 算法对比 | 选择最优实现 |

### 9.2 使用Criterion.rs

**Criterion库简介**

首先在Cargo.toml中添加：

```toml
[dev-dependencies]
criterion = "0.5"

[[bench]]
name = "my_benchmark"
harness = false
```

**编写第一个性能测试**

```rust
// benches/my_benchmark.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion};

fn fibonacci(n: u32) -> u32 {
    match n {
        0 => 0,
        1 => 1,
        n => fibonacci(n - 1) + fibonacci(n - 2),
    }
}

fn criterion_benchmark(c: &mut Criterion) {
    c.bench_function("fib 20", |b| b.iter(|| fibonacci(black_box(20))));
}

criterion_group!(benches, criterion_benchmark);
criterion_main!(benches);
```

运行性能测试：
```bash
cargo bench
# 输出：
# fib 20                 time:   [26.317 µs 26.436 µs 26.571 µs]
```

**性能测试配置**

```rust
use criterion::{black_box, criterion_group, criterion_main, Criterion, BenchmarkId};

fn vector_push(size: usize) -> Vec<i32> {
    let mut v = Vec::new();
    for i in 0..size {
        v.push(i as i32);
    }
    v
}

fn vector_with_capacity(size: usize) -> Vec<i32> {
    let mut v = Vec::with_capacity(size);
    for i in 0..size {
        v.push(i as i32);
    }
    v
}

fn benchmark_vectors(c: &mut Criterion) {
    let mut group = c.benchmark_group("vector_creation");
    
    for size in [100, 1000, 10000].iter() {
        group.bench_with_input(
            BenchmarkId::new("no_capacity", size),
            size,
            |b, &size| b.iter(|| vector_push(black_box(size)))
        );
        
        group.bench_with_input(
            BenchmarkId::new("with_capacity", size),
            size,
            |b, &size| b.iter(|| vector_with_capacity(black_box(size)))
        );
    }
    
    group.finish();
}

criterion_group!(benches, benchmark_vectors);
criterion_main!(benches);
```

### 9.3 高级性能测试

**对比多个实现**

```rust
use criterion::{black_box, criterion_group, criterion_main, Criterion};

// 实现1：迭代
fn sum_iterative(n: u32) -> u32 {
    (0..=n).sum()
}

// 实现2：公式
fn sum_formula(n: u32) -> u32 {
    n * (n + 1) / 2
}

// 实现3：fold
fn sum_fold(n: u32) -> u32 {
    (0..=n).fold(0, |acc, x| acc + x)
}

fn benchmark_sum_methods(c: &mut Criterion) {
    let mut group = c.benchmark_group("sum_comparison");
    
    let n = 10000;
    
    group.bench_function("iterative", |b| {
        b.iter(|| sum_iterative(black_box(n)))
    });
    
    group.bench_function("formula", |b| {
        b.iter(|| sum_formula(black_box(n)))
    });
    
    group.bench_function("fold", |b| {
        b.iter(|| sum_fold(black_box(n)))
    });
    
    group.finish();
}

criterion_group!(benches, benchmark_sum_methods);
criterion_main!(benches);
```

**测试不同输入规模**

```rust
use criterion::{black_box, criterion_group, criterion_main, Criterion, BenchmarkId};

fn search_linear(haystack: &[i32], needle: i32) -> Option<usize> {
    haystack.iter().position(|&x| x == needle)
}

fn benchmark_search(c: &mut Criterion) {
    let mut group = c.benchmark_group("search");
    
    for size in [10, 100, 1000, 10000].iter() {
        let data: Vec<i32> = (0..*size).collect();
        let needle = size - 1;  // 最坏情况
        
        group.bench_with_input(
            BenchmarkId::from_parameter(size),
            &data,
            |b, data| {
                b.iter(|| search_linear(black_box(data), black_box(needle)))
            }
        );
    }
    
    group.finish();
}

criterion_group!(benches, benchmark_search);
criterion_main!(benches);
```

**性能基线对比表**

| 算法 | 输入规模 | 执行时间 | 内存分配 |
|------|--------|--------|----------|
| 迭代求和 | 10000 | 15.2 µs | 0 bytes |
| 公式求和 | 10000 | 2.1 ns | 0 bytes |
| fold求和 | 10000 | 16.8 µs | 0 bytes |

---

## 十、属性测试（Property Testing）

### 10.1 属性测试概念

**什么是属性测试**

属性测试不是测试具体的输入和输出，而是验证代码的通用属性。

**与示例测试的区别**

```rust
// 示例测试：测试具体值
#[test]
fn test_reverse_example() {
    let v = vec![1, 2, 3];
    let reversed = v.into_iter().rev().collect::<Vec<_>>();
    assert_eq!(reversed, vec![3, 2, 1]);
    // 测试通过
}

// 属性测试：测试通用属性
// 属性：两次反转等于原始值
use proptest::prelude::*;

proptest! {
    #[test]
    fn test_double_reverse(v in prop::collection::vec(any::<i32>(), 0..100)) {
        let reversed: Vec<_> = v.iter().cloned().rev().collect();
        let double_reversed: Vec<_> = reversed.into_iter().rev().collect();
        prop_assert_eq!(v, double_reversed);
        // 对任意向量都成立
    }
}
```

### 10.2 使用proptest库

**proptest库简介**

在Cargo.toml中添加：
```toml
[dev-dependencies]
proptest = "1.0"
```

**定义属性**

```rust
use proptest::prelude::*;

fn add(a: i32, b: i32) -> i32 {
    a + b
}

proptest! {
    #[test]
    fn test_add_commutative(a in any::<i32>(), b in any::<i32>()) {
        // 属性：交换律
        prop_assert_eq!(add(a, b), add(b, a));
    }

    #[test]
    fn test_add_identity(a in any::<i32>()) {
        // 属性：单位元
        prop_assert_eq!(add(a, 0), a);
    }

    #[test]
    fn test_add_associative(a in any::<i32>(), b in any::<i32>(), c in any::<i32>()) {
        // 属性：结合律
        prop_assume!(a.checked_add(b).and_then(|x| x.checked_add(c)).is_some());
        prop_assert_eq!(add(add(a, b), c), add(a, add(b, c)));
    }
}
```

**生成测试数据**

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn test_string_operations(s in "[a-z]{1,10}") {
        // 生成长度1-10的小写字符串
        prop_assert!(s.len() >= 1 && s.len() <= 10);
        prop_assert!(s.chars().all(|c| c.is_ascii_lowercase()));
    }

    #[test]
    fn test_vec_length(v in prop::collection::vec(any::<i32>(), 0..100)) {
        // 生成长度0-99的向量
        prop_assert!(v.len() < 100);
    }

    #[test]
    fn test_positive_numbers(n in 1..=1000i32) {
        // 生成1-1000的正整数
        prop_assert!(n > 0);
        prop_assert!(n <= 1000);
    }
}
```

**收缩（Shrinking）机制**

当测试失败时，proptest会自动尝试找到最小的失败案例：

```rust
use proptest::prelude::*;

fn buggy_function(n: i32) -> i32 {
    if n > 1000 {
        panic!("Input too large: {}", n);
    }
    n * 2
}

proptest! {
    #[test]
    fn test_buggy(n in any::<i32>()) {
        let _ = buggy_function(n);
    }
}
// 失败时，proptest会收缩到最小失败值：1001
```

---

## 附录A：测试工具速查表

### A.1 内置测试命令

**cargo test基本用法**

| 命令 | 作用 |
|------|------|
| `cargo test` | 运行所有测试 |
| `cargo test <name>` | 运行包含<name>的测试 |
| `cargo test --lib` | 只运行库测试 |
| `cargo test --test <name>` | 运行指定集成测试 |
| `cargo test --tests` | 运行所有集成测试 |
| `cargo test --doc` | 运行文档测试 |
| `cargo bench` | 运行性能测试 |

**常用参数**

| 参数 | 作用 |
|------|------|
| `-- --nocapture` | 显示所有输出 |
| `-- --show-output` | 显示成功测试的输出 |
| `-- --test-threads=N` | 设置线程数 |
| `-- --ignored` | 运行被忽略的测试 |
| `-- --include-ignored` | 运行所有测试 |

### A.2 第三方测试库

**断言库**

| 库名 | 用途 | 使用示例 |
|------|------|----------|
| `pretty_assertions` | 友好的diff输出 | `assert_eq!(a, b)` |
| `assert_matches` | 模式匹配断言 | `assert_matches!(x, Ok(_))` |

**Mock库**

| 库名 | 用途 | 适用场景 |
|------|------|----------|
| `mockall` | 自动生成mock | Trait mock |
| `mockito` | HTTP mock服务器 | API测试 |

**异步测试**

| 库名 | 特点 |
|------|------|
| `tokio-test` | Tokio测试工具 |
| `async-std::test` | async-std测试 |

---

## 总结

恭喜您完成Rust测试的学习！本教程涵盖了：

✅ **基础知识**：测试类型、原则、生态  
✅ **单元测试**：断言、组织、运行控制  
✅ **高级技术**：辅助函数、覆盖率、条件测试  
✅ **集成测试**：tests目录、二进制crate测试  
✅ **异步测试**：Tokio/async-std、Future测试  
✅ **性能测试**：Criterion、基线对比  
✅ **属性测试**：proptest、通用属性验证  

**下一步**：

1. **实践**：为现有项目编写测试
2. **TDD**：尝试测试驱动开发
3. **CI集成**：将测试集成到CI/CD管道
4. **进阶主题**：学习Mock、模糊测试等

**学习资源**：
- Rust Book 测试章节：https://doc.rust-lang.org/book/ch11-00-testing.html
- Criterion.rs文档：https://bheisler.github.io/criterion.rs/
- proptest指南：https://altsysrq.github.io/proptest-book/

记住：**好的测试是高质量软件的基石**。从现在开始养成编写测试的习惯，您的代码质量将显著提升！