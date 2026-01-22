+++
title = "数据类型"
date = 2026-01-21T16:49:57+08:00
weight = 20
type = "docs"
description = ""
isCJKLanguage = true
draft = false
+++

# Rust 数据类型

## 一、数据类型概述

### 1.1 Rust类型系统简介

#### 1.1.1 静态类型语言的特点

Rust 是一种**静态类型语言**，这意味着在编译时，编译器必须知道所有变量的类型。与动态类型语言（如 Python、JavaScript）不同，Rust 在编译阶段就会检查类型错误，而不是在运行时才发现问题。

```txt
┌─────────────────────────────────────────────────────────────────┐
│                   静态类型 vs 动态类型                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   静态类型（Rust、C、Java）        动态类型（Python、JS）        │
│   ┌─────────────────────┐         ┌─────────────────────┐      │
│   │ 编译时检查类型      │         │ 运行时检查类型       │      │
│   │ 性能更高            │         │ 灵活性更高          │      │
│   │ 早期发现错误        │         │ 开发速度快          │      │
│   │ 代码更安全          │         │ 类型错误延迟发现    │      │
│   └─────────────────────┘         └─────────────────────┘      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```rust
fn main() {
    // Rust 在编译时确定类型
    let x: i32 = 5;      // 显式类型注解
    let y = 10;          // 类型推断为 i32
    let z = x + y;       // z 的类型也是 i32
    
    println!("x = {}, y = {}, z = {}", x, y, z);
    // x = 5, y = 10, z = 15
    
    // 编译时类型检查示例
    let name = "Rust";   // &str 类型
    let age = 30;        // i32 类型
    
    // 下面的代码会在编译时报错（类型不匹配）：
    // let result = name + age;  // 错误：不能将 &str 和 i32 相加
    
    println!("Language: {}, Years: {}", name, age);
    // Language: Rust, Years: 30
}
```

#### 1.1.2 强类型与类型安全

Rust 是**强类型语言**，不允许隐式类型转换。这意味着不同类型之间的操作必须显式转换，从而避免了许多潜在的bug。

```rust
fn main() {
    let a: i32 = 10;
    let b: i64 = 20;
    
    // 错误：不能直接将 i32 和 i64 相加
    // let sum = a + b;
    
    // 正确：显式转换
    let sum = a as i64 + b;
    println!("sum = {}", sum);  // sum = 30
    
    // 或者
    let sum2 = a + b as i32;
    println!("sum2 = {}", sum2);  // sum2 = 30
    
    // 布尔值不能隐式转换为整数
    let flag = true;
    // let num = flag + 1;  // 错误
    let num = flag as i32 + 1;  // 正确
    println!("num = {}", num);  // num = 2
}
```

#### 1.1.3 类型推断机制

Rust 编译器非常智能，可以根据值和使用方式自动推断变量的类型。但在某些情况下，需要显式标注类型。

```rust
fn main() {
    // 编译器自动推断类型
    let x = 5;           // 推断为 i32（整数默认类型）
    let y = 3.14;        // 推断为 f64（浮点数默认类型）
    let z = true;        // 推断为 bool
    let s = "hello";     // 推断为 &str
    
    println!("x: {}, y: {}, z: {}, s: {}", x, y, z, s);
    // x: 5, y: 3.14, z: true, s: hello
    
    // 从使用方式推断
    let mut vec = Vec::new();  // 此时类型未知
    vec.push(1);               // 现在推断为 Vec<i32>
    vec.push(2);
    println!("vec: {:?}", vec);  // vec: [1, 2]
    
    // 需要类型注解的情况
    let parsed: i32 = "42".parse().unwrap();  // 必须指定类型
    println!("parsed: {}", parsed);  // parsed: 42
    
    // 使用 turbofish 语法
    let parsed2 = "42".parse::<i32>().unwrap();
    println!("parsed2: {}", parsed2);  // parsed2: 42
}
```

#### 1.1.4 类型在编译时确定

所有类型信息在编译时就已确定，运行时不需要类型检查，这使得 Rust 程序运行效率极高。

```rust
fn main() {
    // 编译时就知道每个变量的类型和大小
    let a: i32 = 100;           // 4 字节
    let b: i64 = 100;           // 8 字节
    let c: f32 = 3.14;          // 4 字节
    let d: f64 = 3.14;          // 8 字节
    
    // 使用 std::mem::size_of_val 查看大小
    println!("a 的大小: {} 字节", std::mem::size_of_val(&a));  // a 的大小: 4 字节
    println!("b 的大小: {} 字节", std::mem::size_of_val(&b));  // b 的大小: 8 字节
    println!("c 的大小: {} 字节", std::mem::size_of_val(&c));  // c 的大小: 4 字节
    println!("d 的大小: {} 字节", std::mem::size_of_val(&d));  // d 的大小: 8 字节
}
```

### 1.2 数据类型的分类

Rust 的数据类型可以分为以下几类：

```txt
┌─────────────────────────────────────────────────────────────────────────┐
│                        Rust 数据类型分类                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │
│  │   标量类型      │  │   复合类型       │  │   自定义类型    │         │
│  │  (Scalar)       │  │  (Compound)      │  │                 │         │
│  ├─────────────────┤  ├─────────────────┤  ├─────────────────┤         │
│  │ • 整数 (i32..)  │  │ • 元组 (tuple)   │  │ • 结构体 struct │         │
│  │ • 浮点数 (f64)  │  │ • 数组 [T; N]    │  │ • 枚举 enum     │         │
│  │ • 布尔 (bool)   │  │ • 切片 &[T]      │  │ • 类型别名      │         │
│  │ • 字符 (char)   │  │ • 字符串         │  │ • Newtype       │         │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘         │
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐         │
│  │   集合类型      │  │   引用类型       │  │   特殊类型      │         │
│  ├─────────────────┤  ├─────────────────┤  ├─────────────────┤         │
│  │ • Vec<T>        │  │ • &T 引用        │  │ • () 单元类型   │         │
│  │ • HashMap       │  │ • &mut T 可变引用│  │ • ! Never类型   │         │
│  │ • HashSet       │  │ • Box<T>         │  │ • 裸指针        │         │
│  │ • String        │  │ • Rc<T>, Arc<T>  │  │ • PhantomData   │         │
│  └─────────────────┘  └─────────────────┘  └─────────────────┘         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### 1.2.1 标量类型（Scalar Types）

标量类型代表单个值，Rust 有四种基本的标量类型：

```rust
fn main() {
    // 1. 整数类型
    let integer: i32 = 42;
    
    // 2. 浮点类型
    let float: f64 = 3.14159;
    
    // 3. 布尔类型
    let boolean: bool = true;
    
    // 4. 字符类型
    let character: char = '中';
    
    println!("整数: {}", integer);      // 整数: 42
    println!("浮点: {}", float);        // 浮点: 3.14159
    println!("布尔: {}", boolean);      // 布尔: true
    println!("字符: {}", character);    // 字符: 中
}
```

#### 1.2.2 复合类型（Compound Types）

复合类型可以将多个值组合成一个类型：

```rust
fn main() {
    // 元组：可以包含不同类型
    let tuple: (i32, f64, char) = (500, 6.4, '是');
    println!("元组: {:?}", tuple);  // 元组: (500, 6.4, '是')
    
    // 数组：相同类型，固定长度
    let array: [i32; 5] = [1, 2, 3, 4, 5];
    println!("数组: {:?}", array);  // 数组: [1, 2, 3, 4, 5]
    
    // 切片：数组的动态视图
    let slice: &[i32] = &array[1..4];
    println!("切片: {:?}", slice);  // 切片: [2, 3, 4]
}
```

#### 1.2.3 自定义类型

```rust
// 结构体
struct Point {
    x: f64,
    y: f64,
}

// 枚举
enum Color {
    Red,
    Green,
    Blue,
}

fn main() {
    let point = Point { x: 3.0, y: 4.0 };
    println!("Point: ({}, {})", point.x, point.y);  // Point: (3, 4)
    
    let color = Color::Red;
    match color {
        Color::Red => println!("红色"),    // 红色
        Color::Green => println!("绿色"),
        Color::Blue => println!("蓝色"),
    }
}
```

#### 1.2.4 特殊类型

```rust
fn main() {
    // 单元类型 ()
    let unit: () = ();
    println!("单元类型: {:?}", unit);  // 单元类型: ()
    
    // 函数返回单元类型
    fn do_nothing() {
        // 隐式返回 ()
    }
    
    let result = do_nothing();
    println!("函数返回: {:?}", result);  // 函数返回: ()
}

// Never 类型示例（发散函数）
fn _diverging() -> ! {
    panic!("This function never returns!");
}
```

### 1.3 类型大小与内存布局

#### 1.3.1 固定大小类型（Sized）

大多数 Rust 类型在编译时就知道确切的大小：

```rust
fn main() {
    // 使用 std::mem::size_of 获取类型大小
    println!("i8:    {} 字节", std::mem::size_of::<i8>());    // i8:    1 字节
    println!("i16:   {} 字节", std::mem::size_of::<i16>());   // i16:   2 字节
    println!("i32:   {} 字节", std::mem::size_of::<i32>());   // i32:   4 字节
    println!("i64:   {} 字节", std::mem::size_of::<i64>());   // i64:   8 字节
    println!("i128:  {} 字节", std::mem::size_of::<i128>());  // i128:  16 字节
    println!("f32:   {} 字节", std::mem::size_of::<f32>());   // f32:   4 字节
    println!("f64:   {} 字节", std::mem::size_of::<f64>());   // f64:   8 字节
    println!("bool:  {} 字节", std::mem::size_of::<bool>());  // bool:  1 字节
    println!("char:  {} 字节", std::mem::size_of::<char>());  // char:  4 字节
    println!("():    {} 字节", std::mem::size_of::<()>());    // ():    0 字节
}
```

| 类型        | 大小（字节） | 说明                  |
| ----------- | ------------ | --------------------- |
| i8/u8       | 1            | 8位整数               |
| i16/u16     | 2            | 16位整数              |
| i32/u32     | 4            | 32位整数              |
| i64/u64     | 8            | 64位整数              |
| i128/u128   | 16           | 128位整数             |
| isize/usize | 4或8         | 取决于平台（32/64位） |
| f32         | 4            | 单精度浮点            |
| f64         | 8            | 双精度浮点            |
| bool        | 1            | 布尔值                |
| char        | 4            | Unicode字符           |
| ()          | 0            | 单元类型              |

#### 1.3.2 动态大小类型（DST）

某些类型的大小在编译时无法确定：

```rust
fn main() {
    // str 是动态大小类型，必须通过引用使用
    let s: &str = "Hello";
    println!("字符串切片: {}", s);  // 字符串切片: Hello
    
    // [T] 是动态大小类型
    let arr = [1, 2, 3, 4, 5];
    let slice: &[i32] = &arr[..];
    println!("切片: {:?}", slice);  // 切片: [1, 2, 3, 4, 5]
    
    // 引用的大小
    println!("&str 大小: {} 字节", std::mem::size_of::<&str>());
    // &str 大小: 16 字节 (指针 + 长度)
    
    println!("&[i32] 大小: {} 字节", std::mem::size_of::<&[i32]>());
    // &[i32] 大小: 16 字节 (指针 + 长度)
}
```

#### 1.3.3 零大小类型（ZST）

零大小类型不占用任何内存：

```rust
// 单元结构体是零大小类型
struct Empty;

// 空元组也是零大小类型
struct AlsoEmpty(());

fn main() {
    println!("() 大小: {}", std::mem::size_of::<()>());           // () 大小: 0
    println!("Empty 大小: {}", std::mem::size_of::<Empty>());     // Empty 大小: 0
    println!("AlsoEmpty 大小: {}", std::mem::size_of::<AlsoEmpty>()); // AlsoEmpty 大小: 0
    
    // ZST 数组不占内存
    let arr: [Empty; 1000] = [Empty; 1000];
    println!("[Empty; 1000] 大小: {}", std::mem::size_of_val(&arr)); // [Empty; 1000] 大小: 0
}
```

#### 1.3.4 内存对齐

Rust 会自动对齐数据以提高访问效率：

```rust
#[repr(C)]
struct Aligned {
    a: u8,   // 1 字节
    b: u32,  // 4 字节
    c: u8,   // 1 字节
}

#[repr(C)]
struct Reordered {
    b: u32,  // 4 字节
    a: u8,   // 1 字节
    c: u8,   // 1 字节
}

fn main() {
    println!("Aligned 大小: {}", std::mem::size_of::<Aligned>());
    // Aligned 大小: 12 (有填充)
    
    println!("Reordered 大小: {}", std::mem::size_of::<Reordered>());
    // Reordered 大小: 8 (优化后)
    
    println!("Aligned 对齐: {}", std::mem::align_of::<Aligned>());
    // Aligned 对齐: 4
}
```

```txt
┌─────────────────────────────────────────────────────────────────┐
│                    内存对齐示意图                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  Aligned 结构体布局（有填充）：                                  │
│  ┌────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┐ │
│  │ a  │pad │pad │pad │ b  │ b  │ b  │ b  │ c  │pad │pad │pad │ │
│  └────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┘ │
│  偏移: 0    1    2    3    4    5    6    7    8    9    10   11│
│                                                                 │
│  Reordered 结构体布局（优化后）：                                │
│  ┌────┬────┬────┬────┬────┬────┬────┬────┐                     │
│  │ b  │ b  │ b  │ b  │ a  │ c  │pad │pad │                     │
│  └────┴────┴────┴────┴────┴────┴────┴────┘                     │
│  偏移: 0    1    2    3    4    5    6    7                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 二、整数类型

### 2.1 有符号整数

有符号整数可以表示正数、负数和零。Rust 提供了多种位宽的有符号整数类型。

```txt
┌─────────────────────────────────────────────────────────────────┐
│                     有符号整数类型                               │
├──────────┬──────────┬────────────────────────────────────────────┤
│  类型    │ 大小     │ 范围                                       │
├──────────┼──────────┼────────────────────────────────────────────┤
│  i8      │ 1 字节   │ -128 到 127                               │
│  i16     │ 2 字节   │ -32,768 到 32,767                         │
│  i32     │ 4 字节   │ -2,147,483,648 到 2,147,483,647           │
│  i64     │ 8 字节   │ -9,223,372,036,854,775,808 到 ...807      │
│  i128    │ 16 字节  │ -170,141,183,460,469,231,731,687,303,      │
│          │          │  715,884,105,728 到 ...727                 │
│  isize   │ 4/8 字节 │ 取决于平台架构                            │
└──────────┴──────────┴────────────────────────────────────────────┘
```

#### 2.1.1 - 2.1.6 各种有符号整数类型

```rust
fn main() {
    // i8: 8位有符号整数
    let a: i8 = 127;        // 最大值
    let b: i8 = -128;       // 最小值
    println!("i8: {} 到 {}", b, a);  // i8: -128 到 127
    
    // i16: 16位有符号整数
    let c: i16 = 32767;
    let d: i16 = -32768;
    println!("i16: {} 到 {}", d, c);  // i16: -32768 到 32767
    
    // i32: 32位有符号整数（默认整数类型）
    let e: i32 = 2_147_483_647;
    let f: i32 = -2_147_483_648;
    println!("i32: {} 到 {}", f, e);  // i32: -2147483648 到 2147483647
    
    // i64: 64位有符号整数
    let g: i64 = 9_223_372_036_854_775_807;
    let h: i64 = -9_223_372_036_854_775_808;
    println!("i64: {} 到 {}", h, g);
    
    // i128: 128位有符号整数
    let i: i128 = 170_141_183_460_469_231_731_687_303_715_884_105_727;
    println!("i128 最大值: {}", i);
    
    // isize: 取决于平台的有符号整数
    let j: isize = 100;
    println!("isize: {}, 大小: {} 字节", j, std::mem::size_of::<isize>());
    // isize: 100, 大小: 8 字节 (在64位系统上)
}
```

### 2.2 无符号整数

无符号整数只能表示非负数（0和正数）。

```rust
fn main() {
    // u8: 8位无符号整数
    let a: u8 = 255;        // 最大值
    let b: u8 = 0;          // 最小值
    println!("u8: {} 到 {}", b, a);  // u8: 0 到 255
    
    // u16: 16位无符号整数
    let c: u16 = 65535;
    println!("u16 最大值: {}", c);  // u16 最大值: 65535
    
    // u32: 32位无符号整数
    let d: u32 = 4_294_967_295;
    println!("u32 最大值: {}", d);  // u32 最大值: 4294967295
    
    // u64: 64位无符号整数
    let e: u64 = 18_446_744_073_709_551_615;
    println!("u64 最大值: {}", e);
    
    // u128: 128位无符号整数
    let f: u128 = 340_282_366_920_938_463_463_374_607_431_768_211_455;
    println!("u128 最大值: {}", f);
    
    // usize: 常用于索引和长度
    let vec = vec![1, 2, 3, 4, 5];
    let len: usize = vec.len();
    println!("向量长度: {}", len);  // 向量长度: 5
    
    // 数组索引必须是 usize
    let index: usize = 2;
    println!("vec[{}] = {}", index, vec[index]);  // vec[2] = 3
}
```

| 类型  | 大小    | 最小值 | 最大值                                              |
| ----- | ------- | ------ | --------------------------------------------------- |
| u8    | 1字节   | 0      | 255                                                 |
| u16   | 2字节   | 0      | 65,535                                              |
| u32   | 4字节   | 0      | 4,294,967,295                                       |
| u64   | 8字节   | 0      | 18,446,744,073,709,551,615                          |
| u128  | 16字节  | 0      | 340,282,366,920,938,463,463,374,607,431,768,211,455 |
| usize | 4/8字节 | 0      | 取决于平台                                          |

### 2.3 整数字面量

Rust 支持多种整数字面量表示方式：

```rust
fn main() {
    // 2.3.1 十进制表示
    let decimal = 98_222;
    println!("十进制: {}", decimal);  // 十进制: 98222
    
    // 2.3.2 十六进制表示 (0x 前缀)
    let hex = 0xff;
    println!("十六进制 0xff = {}", hex);  // 十六进制 0xff = 255
    
    let hex2 = 0xFF_AB_CD;
    println!("十六进制 0xFFABCD = {}", hex2);  // 十六进制 0xFFABCD = 16755661
    
    // 2.3.3 八进制表示 (0o 前缀)
    let octal = 0o77;
    println!("八进制 0o77 = {}", octal);  // 八进制 0o77 = 63
    
    // 2.3.4 二进制表示 (0b 前缀)
    let binary = 0b1111_0000;
    println!("二进制 0b11110000 = {}", binary);  // 二进制 0b11110000 = 240
    
    // 2.3.5 字节表示 (仅限 u8)
    let byte = b'A';
    println!("字节 b'A' = {}", byte);  // 字节 b'A' = 65
    
    // 2.3.6 数字分隔符 (下划线)
    let million = 1_000_000;
    let binary_clear = 0b1010_1010_1010;
    println!("百万: {}", million);  // 百万: 1000000
    println!("二进制: {}", binary_clear);  // 二进制: 2730
    
    // 2.3.7 类型后缀
    let explicit_i8 = 42i8;
    let explicit_u64 = 100u64;
    let explicit_isize = 50isize;
    println!("i8: {}, u64: {}, isize: {}", explicit_i8, explicit_u64, explicit_isize);
    // i8: 42, u64: 100, isize: 50
}
```

| 字面量类型 | 示例          | 说明                 |
| ---------- | ------------- | -------------------- |
| 十进制     | `98_222`      | 默认，可用下划线分隔 |
| 十六进制   | `0xff`        | 0x或0X前缀           |
| 八进制     | `0o77`        | 0o或0O前缀           |
| 二进制     | `0b1111_0000` | 0b或0B前缀           |
| 字节       | `b'A'`        | 仅限u8，ASCII字符    |

### 2.4 整数的取值范围

```rust
fn main() {
    // 使用 MIN 和 MAX 常量获取范围
    println!("i8  范围: {} 到 {}", i8::MIN, i8::MAX);
    // i8  范围: -128 到 127
    
    println!("i16 范围: {} 到 {}", i16::MIN, i16::MAX);
    // i16 范围: -32768 到 32767
    
    println!("i32 范围: {} 到 {}", i32::MIN, i32::MAX);
    // i32 范围: -2147483648 到 2147483647
    
    println!("i64 范围: {} 到 {}", i64::MIN, i64::MAX);
    // i64 范围: -9223372036854775808 到 9223372036854775807
    
    println!("u8  范围: {} 到 {}", u8::MIN, u8::MAX);
    // u8  范围: 0 到 255
    
    println!("u16 范围: {} 到 {}", u16::MIN, u16::MAX);
    // u16 范围: 0 到 65535
    
    println!("u32 范围: {} 到 {}", u32::MIN, u32::MAX);
    // u32 范围: 0 到 4294967295
    
    println!("u64 范围: {} 到 {}", u64::MIN, u64::MAX);
    // u64 范围: 0 到 18446744073709551615
    
    // 位数与范围的关系
    // 有符号: -(2^(n-1)) 到 2^(n-1) - 1
    // 无符号: 0 到 2^n - 1
    println!("\n位数与范围关系:");
    println!("8位有符号:  -{} 到 {}", 1i32 << 7, (1i32 << 7) - 1);
    // 8位有符号:  -128 到 127
    println!("8位无符号:  0 到 {}", (1u32 << 8) - 1);
    // 8位无符号:  0 到 255
}
```

### 2.5 整数溢出处理

整数溢出是指运算结果超出了类型能表示的范围。Rust 提供了多种处理方式：

```rust
fn main() {
    // 2.5.3 wrapping_* 方法（回绕运算）- 溢出时回绕到另一端
    let a: u8 = 255;
    let b = a.wrapping_add(1);
    println!("255u8.wrapping_add(1) = {}", b);  // 255u8.wrapping_add(1) = 0
    
    let c: u8 = 0;
    let d = c.wrapping_sub(1);
    println!("0u8.wrapping_sub(1) = {}", d);  // 0u8.wrapping_sub(1) = 255
    
    // 2.5.4 checked_* 方法（检查运算）- 溢出时返回 None
    let e: u8 = 255;
    let f = e.checked_add(1);
    println!("255u8.checked_add(1) = {:?}", f);  // 255u8.checked_add(1) = None
    
    let g: u8 = 100;
    let h = g.checked_add(50);
    println!("100u8.checked_add(50) = {:?}", h);  // 100u8.checked_add(50) = Some(150)
    
    // 2.5.5 overflowing_* 方法（溢出标志）- 返回结果和是否溢出的标志
    let i: u8 = 255;
    let (result, overflowed) = i.overflowing_add(1);
    println!("255u8.overflowing_add(1) = ({}, {})", result, overflowed);
    // 255u8.overflowing_add(1) = (0, true)
    
    let j: u8 = 100;
    let (result2, overflowed2) = j.overflowing_add(50);
    println!("100u8.overflowing_add(50) = ({}, {})", result2, overflowed2);
    // 100u8.overflowing_add(50) = (150, false)
    
    // 2.5.6 saturating_* 方法（饱和运算）- 溢出时停在边界值
    let k: u8 = 255;
    let l = k.saturating_add(10);
    println!("255u8.saturating_add(10) = {}", l);  // 255u8.saturating_add(10) = 255
    
    let m: u8 = 0;
    let n = m.saturating_sub(10);
    println!("0u8.saturating_sub(10) = {}", n);  // 0u8.saturating_sub(10) = 0
    
    let o: i8 = 100;
    let p = o.saturating_add(100);
    println!("100i8.saturating_add(100) = {}", p);  // 100i8.saturating_add(100) = 127
}
```

| 方法            | 溢出行为     | 返回类型    | 使用场景           |
| --------------- | ------------ | ----------- | ------------------ |
| `wrapping_*`    | 回绕         | `T`         | 需要模运算         |
| `checked_*`     | 返回None     | `Option<T>` | 需要检测溢出       |
| `overflowing_*` | 返回溢出标志 | `(T, bool)` | 需要结果和溢出信息 |
| `saturating_*`  | 停在边界     | `T`         | 不想溢出但要有值   |

### 2.6 整数的常用方法

```rust
fn main() {
    // 2.6.1 数学运算方法
    let x: i32 = -42;
    println!("abs(-42) = {}", x.abs());           // abs(-42) = 42
    println!("signum(-42) = {}", x.signum());     // signum(-42) = -1
    
    let y: u32 = 16;
    println!("pow(2, 4) = {}", 2u32.pow(4));      // pow(2, 4) = 16
    println!("isqrt(16) = {}", y.isqrt());        // isqrt(16) = 4
    
    // 2.6.2 位操作方法
    let n: u8 = 0b1010_1100;
    println!("count_ones = {}", n.count_ones());   // count_ones = 4
    println!("count_zeros = {}", n.count_zeros()); // count_zeros = 4
    println!("leading_zeros = {}", n.leading_zeros()); // leading_zeros = 0
    println!("trailing_zeros = {}", n.trailing_zeros()); // trailing_zeros = 2
    println!("rotate_left(2) = {:08b}", n.rotate_left(2)); // rotate_left(2) = 10110010
    println!("reverse_bits = {:08b}", n.reverse_bits()); // reverse_bits = 00110101
    
    // 2.6.3 转换方法
    let a: i32 = 1000;
    let b: i64 = a.into();  // 无损转换
    println!("i32 {} -> i64 {}", a, b);  // i32 1000 -> i64 1000
    
    let c: i32 = 100;
    let d: u8 = c.try_into().unwrap_or(0);  // 可能失败的转换
    println!("i32 {} -> u8 {}", c, d);  // i32 100 -> u8 100
    
    // 2.6.4 比较方法
    let m: i32 = 10;
    let n: i32 = 20;
    println!("max(10, 20) = {}", m.max(n));  // max(10, 20) = 20
    println!("min(10, 20) = {}", m.min(n));  // min(10, 20) = 10
    println!("clamp(10, 15, 25) = {}", m.clamp(15, 25));  // clamp(10, 15, 25) = 15
}
```

---

## 三、浮点数类型

### 3.1 浮点数基础

Rust 提供两种浮点数类型，都遵循 IEEE 754 标准：

```txt
┌─────────────────────────────────────────────────────────────────┐
│                    IEEE 754 浮点数格式                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  f32 (单精度): 32位                                             │
│  ┌─────┬──────────┬───────────────────────────┐                │
│  │ 1位 │   8位    │          23位             │                │
│  │符号 │  指数    │          尾数             │                │
│  └─────┴──────────┴───────────────────────────┘                │
│                                                                 │
│  f64 (双精度): 64位                                             │
│  ┌─────┬───────────┬──────────────────────────────────────────┐│
│  │ 1位 │   11位    │                 52位                     ││
│  │符号 │   指数    │                 尾数                     ││
│  └─────┴───────────┴──────────────────────────────────────────┘│
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```rust
fn main() {
    // 3.1.1 f32 - 32位单精度浮点数
    let f32_val: f32 = 3.14159;
    println!("f32: {}", f32_val);  // f32: 3.14159
    println!("f32 精度: 约6-7位有效数字");
    
    // 3.1.2 f64 - 64位双精度浮点数（默认）
    let f64_val: f64 = 3.141592653589793;
    println!("f64: {}", f64_val);  // f64: 3.141592653589793
    println!("f64 精度: 约15-16位有效数字");
    
    // 默认类型是 f64
    let default_float = 2.5;  // 推断为 f64
    println!("默认浮点: {}, 大小: {} 字节", 
             default_float, 
             std::mem::size_of_val(&default_float));
    // 默认浮点: 2.5, 大小: 8 字节
    
    // 大小
    println!("f32 大小: {} 字节", std::mem::size_of::<f32>());  // f32 大小: 4 字节
    println!("f64 大小: {} 字节", std::mem::size_of::<f64>());  // f64 大小: 8 字节
}
```

| 类型 | 大小  | 精度     | 范围        |
| ---- | ----- | -------- | ----------- |
| f32  | 4字节 | ~6-7位   | ±3.4×10^38  |
| f64  | 8字节 | ~15-16位 | ±1.8×10^308 |

### 3.2 浮点数字面量

```rust
fn main() {
    // 3.2.1 小数表示
    let a = 3.14159;
    let b = 0.001;
    let c = 100.0;  // 即使是整数值也需要小数点
    println!("小数: {}, {}, {}", a, b, c);  // 小数: 3.14159, 0.001, 100
    
    // 3.2.2 科学计数法
    let d = 1.5e10;    // 1.5 × 10^10
    let e = 2.5e-3;    // 2.5 × 10^-3
    let f = 1E6;       // 1 × 10^6
    println!("科学计数: {}, {}, {}", d, e, f);
    // 科学计数: 15000000000, 0.0025, 1000000
    
    // 3.2.3 类型后缀
    let g = 3.14f32;   // 明确指定 f32
    let h = 3.14f64;   // 明确指定 f64
    let i = 1e10f32;   // 科学计数法 + f32
    println!("f32: {}, f64: {}, f32科学: {}", g, h, i);
    // f32: 3.14, f64: 3.14, f32科学: 10000000000
    
    // 3.2.4 必须有小数部分
    let j = 10.0;  // 正确
    // let k = 10.;  // 正确但不推荐
    // let l: f64 = 10;  // 错误：整数不能自动转浮点
    let l: f64 = 10.0;  // 正确
    println!("整数形式的浮点: {}, {}", j, l);
    // 整数形式的浮点: 10, 10
}
```

### 3.3 特殊浮点值

```rust
fn main() {
    // 3.3.1 正无穷
    let pos_inf = f64::INFINITY;
    let also_pos_inf = 1.0 / 0.0;
    println!("正无穷: {}, {}", pos_inf, also_pos_inf);
    // 正无穷: inf, inf
    
    // 3.3.2 负无穷
    let neg_inf = f64::NEG_INFINITY;
    let also_neg_inf = -1.0 / 0.0;
    println!("负无穷: {}, {}", neg_inf, also_neg_inf);
    // 负无穷: -inf, -inf
    
    // 3.3.3 非数字 (NaN)
    let nan = f64::NAN;
    let also_nan = 0.0 / 0.0;
    let sqrt_neg = (-1.0_f64).sqrt();
    println!("NaN: {}, {}, {}", nan, also_nan, sqrt_neg);
    // NaN: NaN, NaN, NaN
    
    // 3.3.4 正零与负零
    let pos_zero = 0.0_f64;
    let neg_zero = -0.0_f64;
    println!("正零 == 负零: {}", pos_zero == neg_zero);  // 正零 == 负零: true
    println!("1/正零 = {}", 1.0 / pos_zero);  // 1/正零 = inf
    println!("1/负零 = {}", 1.0 / neg_zero);  // 1/负零 = -inf
    
    // 3.3.5 最小正数与最大值
    println!("f64 最小正数: {}", f64::MIN_POSITIVE);
    // f64 最小正数: 2.2250738585072014e-308
    println!("f64 最大值: {}", f64::MAX);
    // f64 最大值: 1.7976931348623157e308
    println!("f32 最小正数: {}", f32::MIN_POSITIVE);
    // f32 最小正数: 1.1754944e-38
    println!("f32 最大值: {}", f32::MAX);
    // f32 最大值: 340282350000000000000000000000000000000
}
```

### 3.4 浮点数精度问题

```rust
fn main() {
    // 3.4.1 & 3.4.2 精度限制和舍入误差
    let a = 0.1 + 0.2;
    println!("0.1 + 0.2 = {}", a);  // 0.1 + 0.2 = 0.30000000000000004
    println!("0.1 + 0.2 == 0.3? {}", a == 0.3);  // 0.1 + 0.2 == 0.3? false
    
    // 3.4.3 比较浮点数的正确方式
    let b = 0.1 + 0.2;
    let c = 0.3;
    
    // 错误方式
    if b == c {
        println!("相等");
    } else {
        println!("不相等（直接比较）");  // 不相等（直接比较）
    }
    
    // 正确方式：使用 epsilon
    let epsilon = f64::EPSILON;
    if (b - c).abs() < epsilon {
        println!("近似相等（使用epsilon）");
    } else {
        println!("不相等");
    }
    
    // 更好的方式：使用相对误差
    fn approx_equal(a: f64, b: f64, tolerance: f64) -> bool {
        (a - b).abs() <= tolerance * a.abs().max(b.abs()).max(1.0)
    }
    
    println!("近似相等? {}", approx_equal(b, c, 1e-10));
    // 近似相等? true
    
    // 3.4.4 EPSILON 常量
    println!("f32::EPSILON = {}", f32::EPSILON);
    // f32::EPSILON = 0.00000011920929
    println!("f64::EPSILON = {}", f64::EPSILON);
    // f64::EPSILON = 0.00000000000000022204460492503131
}
```

### 3.5 浮点数的常用方法

```rust
fn main() {
    // 3.5.1 数学运算
    let x: f64 = 2.0;
    println!("sqrt(2) = {}", x.sqrt());        // sqrt(2) = 1.4142135623730951
    println!("2^3 = {}", x.powi(3));           // 2^3 = 8
    println!("2^1.5 = {}", x.powf(1.5));       // 2^1.5 = 2.8284271247461903
    
    let angle = std::f64::consts::PI / 4.0;    // 45度
    println!("sin(45°) = {}", angle.sin());    // sin(45°) = 0.7071067811865476
    println!("cos(45°) = {}", angle.cos());    // cos(45°) = 0.7071067811865476
    println!("tan(45°) = {}", angle.tan());    // tan(45°) = 0.9999999999999999
    
    println!("ln(e) = {}", std::f64::consts::E.ln());  // ln(e) = 1
    println!("log10(100) = {}", 100.0_f64.log10());    // log10(100) = 2
    println!("log2(8) = {}", 8.0_f64.log2());          // log2(8) = 3
    println!("exp(1) = {}", 1.0_f64.exp());            // exp(1) = 2.718281828459045
    
    // 3.5.2 取整方法
    let y = 3.7;
    println!("floor(3.7) = {}", y.floor());    // floor(3.7) = 3
    println!("ceil(3.7) = {}", y.ceil());      // ceil(3.7) = 4
    println!("round(3.7) = {}", y.round());    // round(3.7) = 4
    println!("trunc(3.7) = {}", y.trunc());    // trunc(3.7) = 3
    
    let z = -3.7;
    println!("floor(-3.7) = {}", z.floor());   // floor(-3.7) = -4
    println!("ceil(-3.7) = {}", z.ceil());     // ceil(-3.7) = -3
    println!("round(-3.7) = {}", z.round());   // round(-3.7) = -4
    println!("trunc(-3.7) = {}", z.trunc());   // trunc(-3.7) = -3
    
    // 3.5.3 & 3.5.4 分类方法
    let values = [1.0, f64::INFINITY, f64::NAN, 0.0];
    for v in values {
        println!("{}: is_nan={}, is_infinite={}, is_finite={}, is_normal={}",
                 v, v.is_nan(), v.is_infinite(), v.is_finite(), v.is_normal());
    }
    // 1: is_nan=false, is_infinite=false, is_finite=true, is_normal=true
    // inf: is_nan=false, is_infinite=true, is_finite=false, is_normal=false
    // NaN: is_nan=true, is_infinite=false, is_finite=false, is_normal=false
    // 0: is_nan=false, is_infinite=false, is_finite=true, is_normal=false
    
    // 3.5.5 转换方法
    let a: f64 = 3.14;
    let b: f32 = a as f32;
    println!("f64 {} -> f32 {}", a, b);  // f64 3.14 -> f32 3.14
    
    let c: f64 = 42.9;
    let d: i32 = c as i32;  // 截断
    println!("f64 {} -> i32 {}", c, d);  // f64 42.9 -> i32 42
}
```

| 方法            | 功能     | 示例                       |
| --------------- | -------- | -------------------------- |
| `sqrt()`        | 平方根   | `4.0.sqrt() = 2.0`         |
| `powi(n)`       | 整数次幂 | `2.0.powi(3) = 8.0`        |
| `powf(n)`       | 浮点次幂 | `2.0.powf(0.5) = 1.414...` |
| `sin/cos/tan`   | 三角函数 | `PI.sin() = 0.0`           |
| `ln/log10/log2` | 对数     | `E.ln() = 1.0`             |
| `floor()`       | 向下取整 | `3.7.floor() = 3.0`        |
| `ceil()`        | 向上取整 | `3.7.ceil() = 4.0`         |
| `round()`       | 四舍五入 | `3.5.round() = 4.0`        |
| `trunc()`       | 截断小数 | `3.7.trunc() = 3.0`        |
| `abs()`         | 绝对值   | `(-3.5).abs() = 3.5`       |

### 3.6 浮点数与NaN

```rust
fn main() {
    // 3.6.1 NaN的产生
    let nan1 = 0.0_f64 / 0.0;           // 0/0
    let nan2 = f64::INFINITY - f64::INFINITY;  // ∞ - ∞
    let nan3 = (-1.0_f64).sqrt();        // 负数开方
    let nan4 = f64::INFINITY * 0.0;      // ∞ × 0
    
    println!("0/0 = {}", nan1);       // 0/0 = NaN
    println!("∞-∞ = {}", nan2);       // ∞-∞ = NaN
    println!("√(-1) = {}", nan3);     // √(-1) = NaN
    println!("∞×0 = {}", nan4);       // ∞×0 = NaN
    
    // 3.6.2 NaN的比较特性
    let nan = f64::NAN;
    println!("NaN == NaN: {}", nan == nan);  // NaN == NaN: false
    println!("NaN != NaN: {}", nan != nan);  // NaN != NaN: true
    println!("NaN < 0: {}", nan < 0.0);      // NaN < 0: false
    println!("NaN > 0: {}", nan > 0.0);      // NaN > 0: false
    
    // 3.6.3 处理NaN的策略
    fn safe_divide(a: f64, b: f64) -> Option<f64> {
        let result = a / b;
        if result.is_nan() || result.is_infinite() {
            None
        } else {
            Some(result)
        }
    }
    
    println!("10/2 = {:?}", safe_divide(10.0, 2.0));   // 10/2 = Some(5.0)
    println!("0/0 = {:?}", safe_divide(0.0, 0.0));     // 0/0 = None
    println!("1/0 = {:?}", safe_divide(1.0, 0.0));     // 1/0 = None
}
```

---

## 四、布尔类型

### 4.1 布尔基础

布尔类型是 Rust 中最简单的类型之一，只有两个可能的值：`true` 和 `false`。

```rust
fn main() {
    // 4.1.1 & 4.1.2 bool 类型定义和字面量
    let is_active: bool = true;
    let is_greater = 10 > 5;  // 类型推断为 bool
    
    println!("is_active: {}", is_active);  // is_active: true
    println!("is_greater: {}", is_greater);  // is_greater: true
    
    // 4.1.3 布尔值的大小
    println!("bool 大小: {} 字节", std::mem::size_of::<bool>());
    // bool 大小: 1 字节
    
    // 布尔字面量
    let t = true;
    let f = false;
    println!("true: {}, false: {}", t, f);  // true: true, false: false
}
```

### 4.2 布尔运算

```rust
fn main() {
    let a = true;
    let b = false;
    
    // 4.2.1 逻辑与 (&&)
    println!("true && true = {}", true && true);    // true && true = true
    println!("true && false = {}", true && false);  // true && false = false
    println!("false && true = {}", false && true);  // false && true = false
    println!("false && false = {}", false && false);// false && false = false
    
    // 4.2.2 逻辑或 (||)
    println!("true || true = {}", true || true);    // true || true = true
    println!("true || false = {}", true || false);  // true || false = true
    println!("false || true = {}", false || true);  // false || true = true
    println!("false || false = {}", false || false);// false || false = false
    
    // 4.2.3 逻辑非 (!)
    println!("!true = {}", !true);   // !true = false
    println!("!false = {}", !false); // !false = true
    
    // 4.2.4 短路求值
    fn check_true() -> bool {
        println!("check_true 被调用");
        true
    }
    
    fn check_false() -> bool {
        println!("check_false 被调用");
        false
    }
    
    println!("\n短路求值演示:");
    println!("false && check_true() = {}", false && check_true());
    // 不会调用 check_true，直接返回 false
    // false && check_true() = false
    
    println!("true || check_false() = {}", true || check_false());
    // 不会调用 check_false，直接返回 true
    // true || check_false() = true
}
```

| 运算符 | 名称   | 描述                   | 短路行为                |
| ------ | ------ | ---------------------- | ----------------------- |
| `&&`   | 逻辑与 | 两边都为true才返回true | 左边为false时不计算右边 |
| `\|\|` | 逻辑或 | 至少一边为true返回true | 左边为true时不计算右边  |
| `!`    | 逻辑非 | 取反                   | 无                      |

### 4.3 布尔类型的使用场景

```rust
fn main() {
    // 4.3.1 条件判断
    let temperature = 25;
    let is_comfortable = temperature >= 20 && temperature <= 26;
    
    if is_comfortable {
        println!("温度舒适");  // 温度舒适
    } else {
        println!("温度不适");
    }
    
    // 4.3.2 循环控制
    let mut count = 0;
    let mut running = true;
    
    while running {
        count += 1;
        if count >= 5 {
            running = false;
        }
    }
    println!("循环了 {} 次", count);  // 循环了 5 次
    
    // 4.3.3 断言
    let value = 10;
    assert!(value > 0, "值必须大于0");
    println!("断言通过，value = {}", value);  // 断言通过，value = 10
    
    // debug_assert! 仅在debug模式下检查
    debug_assert!(value < 100);
    
    // 4.3.4 过滤与筛选
    let numbers = vec![1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    let even: Vec<i32> = numbers.into_iter().filter(|x| x % 2 == 0).collect();
    println!("偶数: {:?}", even);  // 偶数: [2, 4, 6, 8, 10]
}
```

### 4.4 布尔类型与其他类型的转换

```rust
fn main() {
    // 4.4.1 布尔转整数
    let t = true;
    let f = false;
    
    let t_int = t as i32;
    let f_int = f as i32;
    println!("true as i32 = {}", t_int);   // true as i32 = 1
    println!("false as i32 = {}", f_int);  // false as i32 = 0
    
    // 4.4.2 整数不能隐式转换为布尔
    // let b: bool = 1;  // 错误：类型不匹配
    
    // 4.4.3 使用比较运算获取布尔值
    let num = 42;
    let is_positive = num > 0;
    let is_zero = num == 0;
    let is_even = num % 2 == 0;
    
    println!("is_positive: {}", is_positive);  // is_positive: true
    println!("is_zero: {}", is_zero);          // is_zero: false
    println!("is_even: {}", is_even);          // is_even: true
    
    // 将非零值转换为布尔值的惯用方式
    let value = 5;
    let as_bool = value != 0;
    println!("{} != 0 -> {}", value, as_bool);  // 5 != 0 -> true
}
```

---

## 五、字符类型

### 5.1 字符基础

Rust 的 `char` 类型代表一个 Unicode 标量值，与其他语言中的字符类型有很大不同。

```txt
┌─────────────────────────────────────────────────────────────────┐
│                    Rust 字符类型特点                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  • 大小：4 字节（32位）                                          │
│  • 表示：Unicode 标量值（U+0000 到 U+D7FF，U+E000 到 U+10FFFF）  │
│  • 字面量：单引号 'a', '中', '😀'                                │
│  • 不同于：字节(u8)、字符串切片(&str)、String                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```rust
fn main() {
    // 5.1.1 char 类型定义
    let c: char = 'A';
    println!("字符: {}", c);  // 字符: A
    
    // 5.1.2 Unicode标量值
    let chinese = '中';
    let emoji = '😀';
    let heart = '❤';
    println!("中文: {}, 表情: {}, 符号: {}", chinese, emoji, heart);
    // 中文: 中, 表情: 😀, 符号: ❤
    
    // 5.1.3 字符大小（4字节）
    println!("char 大小: {} 字节", std::mem::size_of::<char>());
    // char 大小: 4 字节
    
    // 5.1.4 字符字面量（单引号）
    let single = 'x';   // 正确：单引号
    // let wrong = "x";  // 这是 &str，不是 char
    println!("单个字符: {}", single);  // 单个字符: x
}
```

### 5.2 字符字面量

```rust
fn main() {
    // 5.2.1 普通字符
    let ascii = 'a';
    let chinese = '中';
    let japanese = 'あ';
    let korean = '한';
    println!("{} {} {} {}", ascii, chinese, japanese, korean);
    // a 中 あ 한
    
    // 5.2.2 转义字符
    let newline = '\n';      // 换行
    let tab = '\t';          // 制表符
    let backslash = '\\';   // 反斜杠
    let single_quote = '\''; // 单引号
    let double_quote = '"';  // 双引号（不需要转义）
    let carriage_return = '\r'; // 回车
    let null_char = '\0';    // 空字符
    
    println!("转义字符示例:");
    println!("Hello{}World", newline);  // Hello\nWorld
    println!("Col1{}Col2", tab);        // Col1\tCol2
    
    // 5.2.3 Unicode转义
    let smiley = '\u{1F600}';  // 😀
    let chinese_char = '\u{4E2D}';  // 中
    let heart = '\u{2764}';    // ❤
    println!("Unicode: {} {} {}", smiley, chinese_char, heart);
    // Unicode: 😀 中 ❤
    
    // 5.2.4 ASCII转义（\x后跟两位十六进制）
    let a = '\x41';  // 'A' (0x41 = 65)
    let z = '\x5A';  // 'Z' (0x5A = 90)
    println!("ASCII转义: {} {}", a, z);  // ASCII转义: A Z
}
```

| 转义序列   | 含义        | Unicode     |
| ---------- | ----------- | ----------- |
| `\n`       | 换行        | U+000A      |
| `\r`       | 回车        | U+000D      |
| `\t`       | 水平制表符  | U+0009      |
| `\\`       | 反斜杠      | U+005C      |
| `\'`       | 单引号      | U+0027      |
| `\"`       | 双引号      | U+0022      |
| `\0`       | 空字符      | U+0000      |
| `\xNN`     | ASCII转义   | 0-0x7F      |
| `\u{NNNN}` | Unicode转义 | 任意Unicode |

### 5.3 字符的分类与判断

```rust
fn main() {
    // 5.3.1 is_alphabetic - 字母判断
    println!("'a'.is_alphabetic() = {}", 'a'.is_alphabetic());  // true
    println!("'中'.is_alphabetic() = {}", '中'.is_alphabetic()); // true
    println!("'1'.is_alphabetic() = {}", '1'.is_alphabetic());  // false
    
    // 5.3.2 is_numeric - 数字判断
    println!("'5'.is_numeric() = {}", '5'.is_numeric());  // true
    println!("'a'.is_numeric() = {}", 'a'.is_numeric());  // false
    println!("'٣'.is_numeric() = {}", '٣'.is_numeric());  // true (阿拉伯数字3)
    
    // 5.3.3 is_alphanumeric - 字母数字判断
    println!("'a'.is_alphanumeric() = {}", 'a'.is_alphanumeric()); // true
    println!("'5'.is_alphanumeric() = {}", '5'.is_alphanumeric()); // true
    println!("'_'.is_alphanumeric() = {}", '_'.is_alphanumeric()); // false
    
    // 5.3.4 is_whitespace - 空白字符判断
    println!("' '.is_whitespace() = {}", ' '.is_whitespace());   // true
    println!("'\t'.is_whitespace() = {}", '\t'.is_whitespace()); // true
    println!("'\n'.is_whitespace() = {}", '\n'.is_whitespace()); // true
    
    // 5.3.5 is_ascii - ASCII字符判断
    println!("'A'.is_ascii() = {}", 'A'.is_ascii());   // true
    println!("'中'.is_ascii() = {}", '中'.is_ascii()); // false
    
    // 5.3.6 is_control - 控制字符判断
    println!("'\n'.is_control() = {}", '\n'.is_control()); // true
    println!("'a'.is_control() = {}", 'a'.is_control());   // false
    
    // 更多判断方法
    println!("'A'.is_uppercase() = {}", 'A'.is_uppercase()); // true
    println!("'a'.is_lowercase() = {}", 'a'.is_lowercase()); // true
    println!("'5'.is_ascii_digit() = {}", '5'.is_ascii_digit()); // true
}
```

### 5.4 字符的转换

```rust
fn main() {
    // 5.4.1 大小写转换
    let lower = 'a';
    let upper = 'A';
    
    // to_uppercase/to_lowercase 返回迭代器（因为有些字符转换后可能是多个字符）
    for c in lower.to_uppercase() {
        println!("'a' 转大写: {}", c);  // 'a' 转大写: A
    }
    
    for c in upper.to_lowercase() {
        println!("'A' 转小写: {}", c);  // 'A' 转小写: a
    }
    
    // 特殊情况：德语 ß 转大写变成 SS
    for c in 'ß'.to_uppercase() {
        print!("{}", c);  // SS
    }
    println!();
    
    // 5.4.2 字符与数字转换
    let digit = '5';
    if let Some(num) = digit.to_digit(10) {
        println!("'5' 的数值: {}", num);  // '5' 的数值: 5
    }
    
    let hex = 'F';
    if let Some(num) = hex.to_digit(16) {
        println!("'F' 的十六进制值: {}", num);  // 'F' 的十六进制值: 15
    }
    
    // 数字转字符
    let num = 7u32;
    if let Some(c) = char::from_digit(num, 10) {
        println!("数字 {} 转字符: {}", num, c);  // 数字 7 转字符: 7
    }
    
    // 5.4.3 字符与Unicode码点转换
    let c = '中';
    let code_point = c as u32;
    println!("'中' 的Unicode码点: U+{:04X}", code_point);  // '中' 的Unicode码点: U+4E2D
    
    // 码点转字符
    let code = 0x4E2Du32;
    if let Some(ch) = char::from_u32(code) {
        println!("U+4E2D 对应字符: {}", ch);  // U+4E2D 对应字符: 中
    }
    
    // 5.4.4 字符与字节转换
    let ascii_char = 'A';
    let byte = ascii_char as u8;  // 仅对ASCII字符安全
    println!("'A' as u8 = {}", byte);  // 'A' as u8 = 65
    
    let byte = 66u8;
    let ch = byte as char;
    println!("66u8 as char = {}", ch);  // 66u8 as char = B
}
```

### 5.5 字符与字符串的关系

```rust
fn main() {
    // 5.5.1 char 与 &str 的区别
    let c: char = 'A';        // 单个字符，4字节
    let s: &str = "A";        // 字符串切片，包含1字节数据
    
    println!("char 大小: {} 字节", std::mem::size_of_val(&c));  // char 大小: 4 字节
    println!("&str 数据长度: {} 字节", s.len());  // &str 数据长度: 1 字节
    
    // 中文字符
    let c2: char = '中';
    let s2: &str = "中";
    println!("char '中' 大小: {} 字节", std::mem::size_of_val(&c2));  // 4 字节
    println!("&str \"中\" 长度: {} 字节", s2.len());  // 3 字节（UTF-8编码）
    
    // 5.5.2 字符迭代
    let text = "Hello中文";
    
    // 字符迭代
    print!("字符: ");
    for ch in text.chars() {
        print!("{} ", ch);
    }
    println!();  // 字符: H e l l o 中 文
    
    // 字符数量
    println!("字符数: {}", text.chars().count());  // 字符数: 7
    
    // 5.5.3 字符与字节的区别
    let s = "中国";
    println!("字节长度: {}", s.len());       // 字节长度: 6
    println!("字符数量: {}", s.chars().count());  // 字符数量: 2
    
    // 字节迭代
    print!("字节: ");
    for b in s.bytes() {
        print!("{:02X} ", b);
    }
    println!();  // 字节: E4 B8 AD E5 9B BD
}
```

```txt
┌─────────────────────────────────────────────────────────────────┐
│                 char 与 &str 的区别                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   char: 单个Unicode字符                                          │
│   ┌────────────────────────────────┐                            │
│   │        4 字节 (固定)            │                            │
│   │     存储一个Unicode码点         │                            │
│   └────────────────────────────────┘                            │
│                                                                 │
│   &str: UTF-8编码的字符串切片                                    │
│   ┌────┬────┬────┬────┬────┬────┐                              │
│   │ H  │ e  │ l  │ l  │ o  │...│  每个ASCII字符1字节            │
│   └────┴────┴────┴────┴────┴────┘                              │
│   ┌──────────┬──────────┐                                       │
│   │   中     │    国    │  每个中文字符3字节                     │
│   │ E4 B8 AD │ E5 9B BD │                                       │
│   └──────────┴──────────┘                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 六、元组类型（Tuple）

### 6.1 元组基础

元组是将多个不同类型的值组合成一个复合值的方式。元组有固定的长度，一旦声明就不能改变大小。

```rust
fn main() {
    // 6.1.1 元组的定义与声明
    let tuple: (i32, f64, char) = (500, 6.4, 'y');
    println!("元组: {:?}", tuple);  // 元组: (500, 6.4, 'y')
    
    // 6.1.2 元组的类型表示
    let point: (f64, f64) = (3.0, 4.0);
    let mixed: (i32, &str, bool) = (42, "hello", true);
    println!("点: {:?}", point);   // 点: (3.0, 4.0)
    println!("混合: {:?}", mixed); // 混合: (42, "hello", true)
    
    // 6.1.3 元组的大小
    println!("(i32, f64) 大小: {} 字节", std::mem::size_of::<(i32, f64)>());
    // (i32, f64) 大小: 16 字节 (4 + 4填充 + 8)
    
    println!("(u8, u8, u8) 大小: {} 字节", std::mem::size_of::<(u8, u8, u8)>());
    // (u8, u8, u8) 大小: 3 字节
    
    // 6.1.4 空元组（单元类型）
    let unit: () = ();
    println!("单元类型: {:?}", unit);  // 单元类型: ()
    println!("() 大小: {} 字节", std::mem::size_of::<()>());  // () 大小: 0 字节
}
```

### 6.2 元组的创建

```rust
fn main() {
    // 6.2.1 字面量创建
    let tuple1 = (1, 2, 3);
    let tuple2 = ("hello", 42, true);
    println!("{:?}, {:?}", tuple1, tuple2);  // (1, 2, 3), ("hello", 42, true)
    
    // 6.2.2 不同类型元素的组合
    let person = ("Alice", 30, 165.5, true);
    println!("人员信息: {:?}", person);  // 人员信息: ("Alice", 30, 165.5, true)
    
    // 6.2.3 嵌套元组
    let nested = ((1, 2), (3, 4));
    let complex = ("point", (10.0, 20.0), [1, 2, 3]);
    println!("嵌套: {:?}", nested);   // 嵌套: ((1, 2), (3, 4))
    println!("复杂: {:?}", complex);  // 复杂: ("point", (10.0, 20.0), [1, 2, 3])
    
    // 6.2.4 单元素元组的表示
    let single = (42,);  // 注意逗号！
    let not_tuple = (42);  // 这只是一个i32，不是元组
    println!("单元素元组: {:?}", single);  // 单元素元组: (42,)
    println!("不是元组: {}", not_tuple);   // 不是元组: 42
    
    println!("(42,) 类型大小: {}", std::mem::size_of_val(&single));  // 4
    println!("(42) 类型大小: {}", std::mem::size_of_val(&not_tuple)); // 4
}
```

### 6.3 元组元素的访问

```rust
fn main() {
    let tuple = (500, 6.4, "hello");
    
    // 6.3.1 点号索引访问
    let first = tuple.0;
    let second = tuple.1;
    let third = tuple.2;
    println!("第一个: {}, 第二个: {}, 第三个: {}", first, second, third);
    // 第一个: 500, 第二个: 6.4, 第三个: hello
    
    // 6.3.2 模式匹配解构
    let (x, y, z) = tuple;
    println!("x={}, y={}, z={}", x, y, z);  // x=500, y=6.4, z=hello
    
    // 解构时可以改变变量名
    let (a, b, c) = tuple;
    println!("a={}, b={}, c={}", a, b, c);  // a=500, b=6.4, c=hello
    
    // 6.3.3 部分解构
    let (first, ..) = tuple;  // 只取第一个
    println!("只取第一个: {}", first);  // 只取第一个: 500
    
    let (.., last) = tuple;  // 只取最后一个
    println!("只取最后一个: {}", last);  // 只取最后一个: hello
    
    let (_, middle, _) = tuple;  // 只取中间的
    println!("只取中间: {}", middle);  // 只取中间: 6.4
    
    // 嵌套解构
    let nested = ((1, 2), (3, 4));
    let ((a, b), (c, d)) = nested;
    println!("嵌套解构: a={}, b={}, c={}, d={}", a, b, c, d);
    // 嵌套解构: a=1, b=2, c=3, d=4
}
```

### 6.4 元组的特性

```rust
fn main() {
    // 6.4.1 固定长度 - 元组长度在编译时确定，不能动态改变
    let tuple = (1, 2, 3);
    // tuple.push(4);  // 错误：元组没有 push 方法
    
    // 6.4.2 异构元素 - 元组可以包含不同类型
    let mixed: (i32, f64, char, &str, bool) = (42, 3.14, 'x', "hello", true);
    println!("混合类型: {:?}", mixed);
    // 混合类型: (42, 3.14, 'x', "hello", true)
    
    // 6.4.3 元组的比较（最多12个元素）
    // 这里的 “最多 12 个元素”，指的是 Rust 标准库为元组（tuple）自动实现比较 trait 的数量上限，而不是语法层面的限制。
    // Rust 只为“长度不超过 12 的元组”实现了 PartialEq / Eq / PartialOrd / Ord 等 trait，
    // 因此 只有 1～12 个元素的元组才能直接使用 ==、<、> 等比较运算符。
    let t1 = (1, 2, 3);
    let t2 = (1, 2, 3);
    let t3 = (1, 2, 4);
    println!("t1 == t2: {}", t1 == t2);  // t1 == t2: true
    println!("t1 == t3: {}", t1 == t3);  // t1 == t3: false
    println!("t1 < t3: {}", t1 < t3);    // t1 < t3: true (按字典序比较)
    
    // 6.4.4 元组的打印（最多12个元素）
    let printable = (1, 2.0, 'a', "hello");
    println!("{:?}", printable);  // (1, 2.0, 'a', "hello")
    println!("{:#?}", printable); // 美化打印
    // (
    //     1,
    //     2.0,
    //     'a',
    //     "hello",
    // )
}
```

### 6.5 元组的应用场景

```rust
fn main() {
    // 6.5.1 函数返回多个值
    fn min_max(numbers: &[i32]) -> (i32, i32) {
        let min = *numbers.iter().min().unwrap();
        let max = *numbers.iter().max().unwrap();
        (min, max)
    }
    
    let nums = [3, 1, 4, 1, 5, 9, 2, 6];
    let (min, max) = min_max(&nums);
    println!("最小值: {}, 最大值: {}", min, max);  // 最小值: 1, 最大值: 9
    
    // 6.5.2 临时数据组合
    fn get_user_info() -> (&'static str, u32, &'static str) {
        ("Alice", 25, "alice@example.com")
    }
    
    let (name, age, email) = get_user_info();
    println!("姓名: {}, 年龄: {}, 邮箱: {}", name, age, email);
    // 姓名: Alice, 年龄: 25, 邮箱: alice@example.com
    
    // 6.5.3 模式匹配
    let point = (3, 4);
    match point {
        (0, 0) => println!("原点"),
        (x, 0) => println!("在x轴上, x={}", x),
        (0, y) => println!("在y轴上, y={}", y),
        (x, y) => println!("点 ({}, {})", x, y),  // 点 (3, 4)
    }
    
    // 6.5.4 交换变量
    let mut a = 1;
    let mut b = 2;
    println!("交换前: a={}, b={}", a, b);  // 交换前: a=1, b=2
    
    (a, b) = (b, a);  // 使用元组交换
    println!("交换后: a={}, b={}", a, b);  // 交换后: a=2, b=1
}
```

---

## 七、数组类型（Array）

### 7.1 数组基础

数组是相同类型元素的固定长度集合，存储在栈上。

```txt
┌─────────────────────────────────────────────────────────────────┐
│                      数组内存布局                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   let arr: [i32; 5] = [1, 2, 3, 4, 5];                         │
│                                                                 │
│   栈内存:                                                       │
│   ┌─────┬─────┬─────┬─────┬─────┐                              │
│   │  1  │  2  │  3  │  4  │  5  │  连续内存，每个元素4字节     │
│   └─────┴─────┴─────┴─────┴─────┘                              │
│   索引:  0     1     2     3     4                              │
│   总大小: 5 × 4 = 20 字节                                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```rust
fn main() {
    // 7.1.1 数组的定义
    let numbers = [1, 2, 3, 4, 5];
    println!("数组: {:?}", numbers);  // 数组: [1, 2, 3, 4, 5]
    
    // 7.1.2 数组的类型表示 [T; N]
    let arr: [i32; 5] = [1, 2, 3, 4, 5];
    let chars: [char; 3] = ['a', 'b', 'c'];
    println!("i32数组: {:?}", arr);   // i32数组: [1, 2, 3, 4, 5]
    println!("char数组: {:?}", chars); // char数组: ['a', 'b', 'c']
    
    // 7.1.3 数组的固定长度
    // 数组长度是类型的一部分
    let a: [i32; 3] = [1, 2, 3];
    let b: [i32; 4] = [1, 2, 3, 4];
    // a = b;  // 错误：[i32; 3] 和 [i32; 4] 是不同的类型
    
    // 7.1.4 栈上分配
    let stack_arr = [0; 1000];  // 在栈上分配
    println!("栈数组长度: {}", stack_arr.len());  // 栈数组长度: 1000
    println!("栈数组大小: {} 字节", std::mem::size_of_val(&stack_arr));
    // 栈数组大小: 4000 字节
}
```

### 7.2 数组的创建

```rust
fn main() {
    // 7.2.1 字面量创建
    let arr1 = [1, 2, 3, 4, 5];
    println!("字面量: {:?}", arr1);  // 字面量: [1, 2, 3, 4, 5]
    
    // 7.2.2 重复值创建 [value; length]
    let zeros = [0; 5];           // 5个0
    let ones = [1; 10];           // 10个1
    let hello = ["hello"; 3];    // 3个"hello"
    println!("零数组: {:?}", zeros);  // 零数组: [0, 0, 0, 0, 0]
    println!("1数组: {:?}", ones);    // 1数组: [1, 1, 1, 1, 1, 1, 1, 1, 1, 1]
    println!("字符串数组: {:?}", hello); // 字符串数组: ["hello", "hello", "hello"]
    
    // 7.2.3 明确类型注解
    let arr2: [f64; 3] = [1.0, 2.0, 3.0];
    let arr3: [u8; 4] = [255, 128, 64, 32];
    println!("f64数组: {:?}", arr2);  // f64数组: [1.0, 2.0, 3.0]
    println!("u8数组: {:?}", arr3);   // u8数组: [255, 128, 64, 32]
    
    // 7.2.4 从其他数据创建
    // 从切片创建（需要固定长度）
    let slice = &[1, 2, 3][..];
    let arr4: [i32; 3] = slice.try_into().unwrap();
    println!("从切片创建: {:?}", arr4);  // 从切片创建: [1, 2, 3]
    
    // 使用 std::array::from_fn
    let arr5 = std::array::from_fn::<i32, 5, _>(|i| (i * i) as i32);
    println!("平方数组: {:?}", arr5);  // 平方数组: [0, 1, 4, 9, 16]
}
```

### 7.3 数组元素的访问

```rust
fn main() {
    let arr = [10, 20, 30, 40, 50];
    
    // 7.3.1 索引访问
    println!("第一个元素: {}", arr[0]);  // 第一个元素: 10
    println!("第三个元素: {}", arr[2]);  // 第三个元素: 30
    println!("最后一个: {}", arr[arr.len() - 1]);  // 最后一个: 50
    
    // 7.3.2 安全访问（get方法）
    println!("arr.get(2) = {:?}", arr.get(2));   // arr.get(2) = Some(30)
    println!("arr.get(10) = {:?}", arr.get(10)); // arr.get(10) = None
    
    // 使用 get 方法避免 panic
    if let Some(value) = arr.get(2) {
        println!("安全获取: {}", value);  // 安全获取: 30
    }
    
    // 7.3.3 越界访问（会引起panic）
    // let value = arr[10];  // 运行时 panic!
    
    // 7.3.4 修改元素
    let mut arr = [1, 2, 3, 4, 5];
    arr[0] = 100;
    arr[4] = 500;
    println!("修改后: {:?}", arr);  // 修改后: [100, 2, 3, 4, 500]
}
```

### 7.4 数组的遍历

```rust
fn main() {
    let arr = ["apple", "banana", "cherry"];
    
    // 7.4.1 for循环遍历
    println!("for循环遍历:");
    for item in arr {
        println!("  {}", item);
    }
    // apple
    // banana
    // cherry
    
    // 7.4.2 带索引遍历
    println!("\n带索引遍历:");
    for (index, item) in arr.iter().enumerate() {
        println!("  [{}] = {}", index, item);
    }
    // [0] = apple
    // [1] = banana
    // [2] = cherry
    
    // 7.4.3 迭代器方法
    let numbers = [1, 2, 3, 4, 5];
    
    // iter() - 不可变引用
    let sum: i32 = numbers.iter().sum();
    println!("数组和: {}", sum);  // 数组和: 15
    
    // iter_mut() - 可变引用
    let mut numbers = [1, 2, 3, 4, 5];
    for num in numbers.iter_mut() {
        *num *= 2;
    }
    println!("翻倍后: {:?}", numbers);  // 翻倍后: [2, 4, 6, 8, 10]
    
    // into_iter() - 消耗数组
    let arr = [1, 2, 3];
    let doubled: Vec<i32> = arr.into_iter().map(|x| x * 2).collect();
    println!("map结果: {:?}", doubled);  // map结果: [2, 4, 6]
    
    // 7.4.4 其他遍历方式
    let arr = [1, 2, 3, 4, 5];
    
    // while循环
    let mut i = 0;
    while i < arr.len() {
        // println!("{}", arr[i]);
        i += 1;
    }
    
    // 范围遍历
    for i in 0..arr.len() {
        // println!("{}", arr[i]);
    }
}
```

### 7.5 数组的常用方法

```rust
fn main() {
    let arr = [3, 1, 4, 1, 5, 9, 2, 6];
    
    // 7.5.1 len() - 获取长度
    println!("长度: {}", arr.len());  // 长度: 8
    
    // 7.5.2 is_empty() - 判断是否为空
    let empty: [i32; 0] = [];
    println!("arr为空: {}", arr.is_empty());    // arr为空: false
    println!("empty为空: {}", empty.is_empty()); // empty为空: true
    
    // 7.5.3 contains() - 包含判断
    println!("包含5: {}", arr.contains(&5));  // 包含5: true
    println!("包含10: {}", arr.contains(&10)); // 包含10: false
    
    // 7.5.4 first()/last() - 获取首尾元素
    println!("第一个: {:?}", arr.first());  // 第一个: Some(3)
    println!("最后一个: {:?}", arr.last());   // 最后一个: Some(6)
    
    // 7.5.5 排序方法
    let mut arr = [3, 1, 4, 1, 5, 9, 2, 6];
    arr.sort();
    println!("排序后: {:?}", arr);  // 排序后: [1, 1, 2, 3, 4, 5, 6, 9]
    
    arr.reverse();
    println!("反转后: {:?}", arr);  // 反转后: [9, 6, 5, 4, 3, 2, 1, 1]
    
    // 7.5.6 搜索方法
    let arr = [1, 2, 3, 4, 5];
    println!("二分查找3: {:?}", arr.binary_search(&3));  // Ok(2)
    println!("二分查找10: {:?}", arr.binary_search(&10)); // Err(5)
    
    // 7.5.7 切片操作
    let arr = [1, 2, 3, 4, 5];
    let slice = &arr[1..4];
    println!("切片: {:?}", slice);  // 切片: [2, 3, 4]
}
```

| 方法                | 功能             | 返回类型               |
| ------------------- | ---------------- | ---------------------- |
| `len()`             | 获取长度         | `usize`                |
| `is_empty()`        | 判断是否为空     | `bool`                 |
| `contains(&x)`      | 是否包含x        | `bool`                 |
| `first()`           | 获取第一个元素   | `Option<&T>`           |
| `last()`            | 获取最后一个元素 | `Option<&T>`           |
| `get(i)`            | 安全索引访问     | `Option<&T>`           |
| `sort()`            | 排序             | `()`                   |
| `reverse()`         | 反转             | `()`                   |
| `binary_search(&x)` | 二分查找         | `Result<usize, usize>` |

### 7.6 多维数组

```rust
fn main() {
    // 7.6.1 二维数组
    let matrix: [[i32; 3]; 2] = [
        [1, 2, 3],
        [4, 5, 6],
    ];
    
    println!("矩阵:");
    for row in &matrix {
        println!("  {:?}", row);
    }
    // [1, 2, 3]
    // [4, 5, 6]
    
    // 访问元素
    println!("matrix[0][1] = {}", matrix[0][1]);  // matrix[0][1] = 2
    println!("matrix[1][2] = {}", matrix[1][2]);  // matrix[1][2] = 6
    
    // 7.6.2 三维数组
    let cube: [[[i32; 2]; 2]; 2] = [
        [[1, 2], [3, 4]],
        [[5, 6], [7, 8]],
    ];
    println!("立方体: {:?}", cube);
    println!("cube[1][0][1] = {}", cube[1][0][1]);  // cube[1][0][1] = 6
    
    // 7.6.3 遍历多维数组
    let grid = [
        [1, 2, 3],
        [4, 5, 6],
        [7, 8, 9],
    ];
    
    println!("\n遍历二维数组:");
    for (i, row) in grid.iter().enumerate() {
        for (j, val) in row.iter().enumerate() {
            print!("grid[{}][{}]={} ", i, j, val);
        }
        println!();
    }
}
```

```txt
┌─────────────────────────────────────────────────────────────────┐
│                  二维数组内存布局                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   let matrix: [[i32; 3]; 2] = [[1,2,3], [4,5,6]];              │
│                                                                 │
│   连续内存布局（行主序）:                                         │
│   ┌───┬───┬───┬───┬───┬───┐                                    │
│   │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │                                    │
│   └───┴───┴───┴───┴───┴───┘                                    │
│   │───第0行────│───第1行────│                                  │
│                                                                 │
│   matrix[i][j] 的地址 = 基址 + (i * 3 + j) * 4                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 八、切片类型（Slice）

### 8.1 切片基础

切片是对连续序列的一个引用，它不拥有数据，只是借用数据。切片是动态大小类型（DST）。

```txt
┌─────────────────────────────────────────────────────────────────┐
│                      切片结构示意图                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   原始数组: [10, 20, 30, 40, 50]                                 │
│            ┌────┬────┬────┬────┬────┐                          │
│            │ 10 │ 20 │ 30 │ 40 │ 50 │                          │
│            └────┴────┴────┴────┴────┘                          │
│   索引:       0    1    2    3    4                             │
│                                                                 │
│   切片 &arr[1..4]:                                               │
│   ┌───────────────┐                                             │
│   │ ptr: 指向 20 │─────→┌────┬────┬────┐                       │
│   │ len: 3      │     │ 20 │ 30 │ 40 │  (不包含50)             │
│   └───────────────┘     └────┴────┴────┘                       │
│     (胖指针: 16字节)                                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```rust
fn main() {
    // 8.1.1 切片的定义
    let arr = [10, 20, 30, 40, 50];
    let slice: &[i32] = &arr[1..4];  // 不可变切片
    println!("切片: {:?}", slice);  // 切片: [20, 30, 40]
    
    // 8.1.2 切片类型 [T] 和 引用类型 &[T]
    // [T] 是动态大小类型，不能直接使用
    // &[T] 是切片引用，包含指针和长度
    println!("&[i32] 大小: {} 字节", std::mem::size_of::<&[i32]>());
    // &[i32] 大小: 16 字节 (指针 + 长度)
    
    // 8.1.3 可变切片
    let mut arr = [1, 2, 3, 4, 5];
    let slice_mut: &mut [i32] = &mut arr[1..4];
    slice_mut[0] = 200;
    println!("修改后的数组: {:?}", arr);  // 修改后的数组: [1, 200, 3, 4, 5]
    
    // 8.1.4 切片的大小（胖指针）
    let arr = [1, 2, 3, 4, 5];
    let full_slice = &arr[..];
    println!("切片引用大小: {} 字节", std::mem::size_of_val(&full_slice));
    // 切片引用大小: 8 字节 (指向切片的指针)
}
```

### 8.2 切片的创建

```rust
fn main() {
    let arr = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9];
    
    // 8.2.1 范围切片 (Range)
    let slice1 = &arr[2..5];    // 索引 2, 3, 4
    println!("[2..5]: {:?}", slice1);  // [2..5]: [2, 3, 4]
    
    // 8.2.2 从开头切片
    let slice2 = &arr[..3];     // 索引 0, 1, 2
    println!("[..3]: {:?}", slice2);  // [..3]: [0, 1, 2]
    
    // 8.2.3 到结尾切片
    let slice3 = &arr[7..];     // 索引 7, 8, 9
    println!("[7..]: {:?}", slice3);  // [7..]: [7, 8, 9]
    
    // 8.2.4 全部切片
    let slice4 = &arr[..];      // 所有元素
    println!("[..]: {:?}", slice4);  // [..]: [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
    
    // 8.2.5 包含范围 (RangeInclusive)
    let slice5 = &arr[2..=5];   // 索引 2, 3, 4, 5
    println!("[2..=5]: {:?}", slice5);  // [2..=5]: [2, 3, 4, 5]
    
    // 8.2.6 从 Vec 创建切片
    let vec = vec![1, 2, 3, 4, 5];
    let slice_from_vec: &[i32] = &vec[1..4];
    println!("从Vec创建: {:?}", slice_from_vec);  // 从Vec创建: [2, 3, 4]
    
    // 8.2.7 从 String 创建字符串切片
    let s = String::from("Hello, World!");
    let hello: &str = &s[0..5];
    let world: &str = &s[7..12];
    println!("字符串切片: {}, {}", hello, world);  // 字符串切片: Hello, World
}
```

### 8.3 切片的操作

```rust
fn main() {
    let arr = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
    let slice = &arr[..];
    
    // 8.3.1 访问元素
    println!("第一个: {}", slice[0]);  // 第一个: 1
    println!("安全访问: {:?}", slice.get(5));  // 安全访问: Some(6)
    println!("越界访问: {:?}", slice.get(100)); // 越界访问: None
    
    // 8.3.2 切片长度
    println!("长度: {}", slice.len());  // 长度: 10
    println!("为空: {}", slice.is_empty());  // 为空: false
    
    // 8.3.3 切片遍历
    let slice = &["a", "b", "c"];
    for item in slice {
        print!("{} ", item);
    }
    println!();  // a b c
    
    // 8.3.4 切片分割
    let slice = &[1, 2, 3, 4, 5, 6];
    let (left, right) = slice.split_at(3);
    println!("左: {:?}, 右: {:?}", left, right);  // 左: [1, 2, 3], 右: [4, 5, 6]
    
    // 8.3.5 切片拆分
    let slice = &[1, 2, 3, 4, 5];
    if let [first, rest @ ..] = slice {
        println!("第一个: {}, 其余: {:?}", first, rest);
        // 第一个: 1, 其余: [2, 3, 4, 5]
    }
    
    if let [first, second, ..] = slice {
        println!("前两个: {}, {}", first, second);  // 前两个: 1, 2
    }
    
    // 8.3.6 切片排序和搜索
    let mut slice = [3, 1, 4, 1, 5, 9, 2, 6];
    slice.sort();
    println!("排序后: {:?}", slice);  // 排序后: [1, 1, 2, 3, 4, 5, 6, 9]
    
    println!("二分查找4: {:?}", slice.binary_search(&4));  // Ok(4)
}
```

### 8.4 切片的常用方法

```rust
fn main() {
    // 8.4.1 first/last
    let slice = &[1, 2, 3, 4, 5];
    println!("first: {:?}", slice.first());  // first: Some(1)
    println!("last: {:?}", slice.last());    // last: Some(5)
    
    // 8.4.2 contains
    println!("contains 3: {}", slice.contains(&3));  // contains 3: true
    println!("contains 10: {}", slice.contains(&10)); // contains 10: false
    
    // 8.4.3 starts_with/ends_with
    println!("starts_with [1,2]: {}", slice.starts_with(&[1, 2]));  // true
    println!("ends_with [4,5]: {}", slice.ends_with(&[4, 5]));      // true
    
    // 8.4.4 iter/iter_mut
    let sum: i32 = slice.iter().sum();
    println!("和: {}", sum);  // 和: 15
    
    // 8.4.5 chunks/windows
    let slice = &[1, 2, 3, 4, 5, 6, 7];
    
    println!("chunks(3):");
    for chunk in slice.chunks(3) {
        println!("  {:?}", chunk);
    }
    // [1, 2, 3]
    // [4, 5, 6]
    // [7]
    
    println!("windows(3):");
    for window in slice.windows(3) {
        println!("  {:?}", window);
    }
    // [1, 2, 3]
    // [2, 3, 4]
    // [3, 4, 5]
    // [4, 5, 6]
    // [5, 6, 7]
    
    // 8.4.6 join/concat
    let slices: &[&[i32]] = &[&[1, 2], &[3, 4], &[5, 6]];
    let joined: Vec<i32> = slices.concat();
    println!("concat: {:?}", joined);  // concat: [1, 2, 3, 4, 5, 6]
}
```

| 方法           | 功能             | 返回类型       |
| -------------- | ---------------- | -------------- |
| `first()`      | 获取第一个元素   | `Option<&T>`   |
| `last()`       | 获取最后一个元素 | `Option<&T>`   |
| `get(i)`       | 安全获取索引i    | `Option<&T>`   |
| `len()`        | 获取长度         | `usize`        |
| `is_empty()`   | 判断是否为空     | `bool`         |
| `contains(&x)` | 是否包含x        | `bool`         |
| `split_at(i)`  | 在索引i处分割    | `(&[T], &[T])` |
| `chunks(n)`    | 按n分块          | 迭代器         |
| `windows(n)`   | 滑动窗口         | 迭代器         |

---

## 九、字符串类型

### 9.1 字符串概述

Rust 有两种主要的字符串类型：

```txt
┌─────────────────────────────────────────────────────────────────┐
│                    Rust 字符串类型对比                           │
├────────────────┬───────────────┬───────────────────────────────┤
│    特性        │    String     │              &str             │
├────────────────┼───────────────┼───────────────────────────────┤
│    所有权      │    拥有         │          借用                  │
│    存储位置    │    堆           │  堆/栈/静态区(字面量)      │
│    可变性      │    可增长/修改  │          不可变              │
│    大小        │    24字节       │          16字节              │
│    创建        │ String::from() │          字面量 "..."        │
└────────────────┴───────────────┴───────────────────────────────┘
```

```rust
fn main() {
    // 9.1.1 String 和 &str 的区别
    let s1: &str = "hello";                    // 字符串切片，不可变
    let s2: String = String::from("hello");   // 拥有所有权，可增长
    
    println!("&str: {}", s1);    // &str: hello
    println!("String: {}", s2); // String: hello
    
    // 9.1.2 UTF-8 编码
    let chinese = "你好";
    println!("字节长度: {}", chinese.len());        // 字节长度: 6
    println!("字符数量: {}", chinese.chars().count()); // 字符数量: 2
    
    // 9.1.3 内存结构
    println!("&str 大小: {} 字节", std::mem::size_of::<&str>());     // 16
    println!("String 大小: {} 字节", std::mem::size_of::<String>()); // 24
}
```

### 9.2 字符串切片 &str

```rust
fn main() {
    // 9.2.1 字符串字面量
    let s1 = "Hello, World!";  // &'static str
    println!("s1: {}", s1);  // s1: Hello, World!
    
    // 9.2.2 多行字符串
    let multiline = "line 1
    line 2
    line 3";
    println!("多行:\n{}", multiline);
    
    // 9.2.3 原始字符串（r#"..."#）
    let raw = r#"This is a "raw" string with \backslash\"#;
    println!("原始字符串: {}", raw);
    // 原始字符串: This is a "raw" string with \backslash\
    
    // 多层嵌套
    let nested = r##"Contains r#"nested"# syntax"##;
    println!("嵌套原始: {}", nested);
    
    // 9.2.4 字节字符串
    let bytes = b"Hello";  // &[u8; 5]
    println!("字节字符串: {:?}", bytes);  // 字节字符串: [72, 101, 108, 108, 111]
    
    // 9.2.5 从Literal切片
    let full = "Hello, World!";
    let hello: &str = &full[0..5];
    let world: &str = &full[7..12];
    println!("切片: '{}' '{}'", hello, world);  // 切片: 'Hello' 'World'
}
```

### 9.3 String 类型

```rust
fn main() {
    // 9.3.1 创建 String
    let s1 = String::new();                    // 空字符串
    let s2 = String::from("hello");           // 从 &str 创建
    let s3 = "world".to_string();             // 使用 to_string()
    let s4 = String::with_capacity(100);      // 预分配容量
    
    println!("s1: '{}', s2: '{}', s3: '{}'", s1, s2, s3);
    // s1: '', s2: 'hello', s3: 'world'
    println!("s4 容量: {}, 长度: {}", s4.capacity(), s4.len());
    // s4 容量: 100, 长度: 0
    
    // 9.3.2 追加内容
    let mut s = String::from("Hello");
    s.push(' ');           // 追加单个字符
    s.push_str("World");   // 追加字符串
    println!("追加后: {}", s);  // 追加后: Hello World
    
    // 9.3.3 拼接字符串
    let s1 = String::from("Hello, ");
    let s2 = String::from("World!");
    
    // 使用 + 运算符（消耗 s1）
    let s3 = s1 + &s2;
    println!("拼接: {}", s3);  // 拼接: Hello, World!
    // println!("{}", s1);  // 错误：s1 已被移动
    
    // 使用 format! 宏（不消耗任何值）
    let a = String::from("tic");
    let b = String::from("tac");
    let c = String::from("toe");
    let s = format!("{}-{}-{}", a, b, c);
    println!("format: {}", s);  // format: tic-tac-toe
    
    // 9.3.4 String 的容量管理
    let mut s = String::new();
    println!("初始容量: {}", s.capacity());  // 初始容量: 0
    
    s.push_str("hello");
    println!("添加后容量: {}", s.capacity());  // 添加后容量: 8 (自动增长)
    
    s.shrink_to_fit();
    println!("收缩后容量: {}", s.capacity());  // 收缩后容量: 5
}
```

### 9.4 字符串操作

```rust
fn main() {
    // 9.4.1 索引与切片
    let s = String::from("Hello, 世界!");
    
    // 注意：不能用单个索引访问
    // let c = s[0];  // 错误！
    
    // 使用切片（必须在字符边界）
    let hello = &s[0..7];
    println!("切片: {}", hello);  // 切片: Hello, 
    
    // 9.4.2 遍历字符
    print!("字符: ");
    for c in s.chars() {
        print!("{} ", c);
    }
    println!();  // 字符: H e l l o ,   世 界 !
    
    // 9.4.3 遍历字节
    print!("字节: ");
    for b in s.bytes() {
        print!("{} ", b);
    }
    println!();
    
    // 9.4.4 获取第n个字符
    let s = "你好Rust";
    if let Some(c) = s.chars().nth(2) {
        println!("第3个字符: {}", c);  // 第3个字符: R
    }
    
    // 9.4.5 字符串搜索
    let s = "Hello, World!";
    println!("contains 'World': {}", s.contains("World"));  // true
    println!("starts_with 'Hello': {}", s.starts_with("Hello")); // true
    println!("ends_with '!': {}", s.ends_with("!"));          // true
    println!("find 'o': {:?}", s.find('o'));                  // Some(4)
    
    // 9.4.6 字符串替换
    let s = "Hello, World!";
    let new_s = s.replace("World", "Rust");
    println!("替换: {}", new_s);  // 替换: Hello, Rust!
    
    // 9.4.7 分割字符串
    let s = "one,two,three";
    let parts: Vec<&str> = s.split(',').collect();
    println!("分割: {:?}", parts);  // 分割: ["one", "two", "three"]
    
    // 9.4.8 去除空白
    let s = "  hello world  ";
    println!("trim: '{}'", s.trim());        // trim: 'hello world'
    println!("trim_start: '{}'", s.trim_start()); // trim_start: 'hello world  '
    println!("trim_end: '{}'", s.trim_end());   // trim_end: '  hello world'
}
```

### 9.5 String 与 &str 的转换

```rust
fn main() {
    // 9.5.1 &str 转 String
    let str_slice: &str = "hello";
    let string1: String = str_slice.to_string();
    let string2: String = String::from(str_slice);
    let string3: String = str_slice.to_owned();
    let string4: String = str_slice.into();
    
    println!("{}, {}, {}, {}", string1, string2, string3, string4);
    
    // 9.5.2 String 转 &str
    let string = String::from("world");
    let str_slice1: &str = &string;
    let str_slice2: &str = string.as_str();
    let str_slice3: &str = &string[..];
    
    println!("{}, {}, {}", str_slice1, str_slice2, str_slice3);
    
    // 9.5.3 函数参数的最佳实践
    fn print_str(s: &str) {
        println!("打印: {}", s);
    }
    
    let string = String::from("Hello");
    let literal = "World";
    
    print_str(&string);  // String 自动解引用为 &str
    print_str(literal);   // &str 直接使用
}
```

---

## 十、Vec 动态数组

### 10.1 Vec 基础

`Vec<T>` 是 Rust 中最常用的集合类型，它是一个可增长的数组，存储在堆上。

```txt
┌─────────────────────────────────────────────────────────────────┐
│                       Vec<T> 内存结构                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   栈上 (Vec 结构体, 24字节):                                    │
│   ┌───────────────────────┐                                    │
│   │ ptr: 指向堆数据     │───────┐                              │
│   │ len: 5 (当前长度)  │       │                              │
│   │ cap: 8 (总容量)    │       │                              │
│   └───────────────────────┘       │                              │
│                                │                              │
│   堆上 (实际数据):              │                              │
│                                ▼                              │
│   ┌───┬───┬───┬───┬───┬───┬───┬───┐                            │
│   │ 1 │ 2 │ 3 │ 4 │ 5 │   │   │   │  cap=8, len=5          │
│   └───┴───┴───┴───┴───┴───┴───┴───┘                            │
│   │───已使用─────────│─未使用─│                            │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

```rust
fn main() {
    // 10.1.1 创建 Vec
    let v1: Vec<i32> = Vec::new();           // 空 Vec
    let v2 = vec![1, 2, 3, 4, 5];            // 使用宏创建
    let v3 = Vec::from([1, 2, 3]);           // 从数组创建
    let v4: Vec<i32> = (0..5).collect();    // 从迭代器创建
    let v5 = vec![0; 10];                    // 10个0
    
    println!("v2: {:?}", v2);  // v2: [1, 2, 3, 4, 5]
    println!("v4: {:?}", v4);  // v4: [0, 1, 2, 3, 4]
    println!("v5: {:?}", v5);  // v5: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
    
    // 10.1.2 Vec 的大小
    println!("Vec<i32> 大小: {} 字节", std::mem::size_of::<Vec<i32>>());
    // Vec<i32> 大小: 24 字节 (ptr + len + cap)
    
    // 10.1.3 容量与长度
    let v = vec![1, 2, 3, 4, 5];
    println!("长度: {}, 容量: {}", v.len(), v.capacity());
    // 长度: 5, 容量: 5
    
    // 10.1.4 预分配容量
    let mut v = Vec::with_capacity(100);
    println!("预分配 - 长度: {}, 容量: {}", v.len(), v.capacity());
    // 预分配 - 长度: 0, 容量: 100
    
    for i in 0..50 {
        v.push(i);
    }
    println!("添加50个后 - 长度: {}, 容量: {}", v.len(), v.capacity());
    // 添加50个后 - 长度: 50, 容量: 100 (容量不变)
}
```

### 10.2 Vec 的操作

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    
    // 10.2.1 添加元素
    v.push(4);                    // 末尾添加
    v.insert(0, 0);               // 指定位置插入
    println!("添加后: {:?}", v);  // 添加后: [0, 1, 2, 3, 4]
    
    // 10.2.2 删除元素
    let last = v.pop();           // 删除并返回最后一个
    let first = v.remove(0);      // 删除指定位置
    println!("删除的: {:?}, {}", last, first);  // 删除的: Some(4), 0
    println!("删除后: {:?}", v);  // 删除后: [1, 2, 3]
    
    // 10.2.3 访问元素
    let v = vec![10, 20, 30, 40, 50];
    
    // 索引访问
    println!("第一个: {}", v[0]);     // 第一个: 10
    println!("最后: {}", v[v.len()-1]); // 最后: 50
    
    // 安全访问
    println!("get(2): {:?}", v.get(2));    // get(2): Some(30)
    println!("get(100): {:?}", v.get(100)); // get(100): None
    
    // first/last
    println!("first: {:?}", v.first());  // first: Some(10)
    println!("last: {:?}", v.last());    // last: Some(50)
    
    // 10.2.4 修改元素
    let mut v = vec![1, 2, 3, 4, 5];
    v[0] = 100;
    if let Some(elem) = v.get_mut(2) {
        *elem = 300;
    }
    println!("修改后: {:?}", v);  // 修改后: [100, 2, 300, 4, 5]
    
    // 10.2.5 遍历
    let v = vec![1, 2, 3];
    
    // for 循环
    for x in &v {
        print!("{} ", x);  // 1 2 3
    }
    println!();
    
    // 可变遍历
    let mut v = vec![1, 2, 3];
    for x in &mut v {
        *x *= 2;
    }
    println!("翻倍: {:?}", v);  // 翻倍: [2, 4, 6]
}
```

### 10.3 Vec 的常用方法

```rust
fn main() {
    // 10.3.1 排序与搜索
    let mut v = vec![3, 1, 4, 1, 5, 9, 2, 6];
    
    v.sort();
    println!("排序: {:?}", v);  // 排序: [1, 1, 2, 3, 4, 5, 6, 9]
    
    v.reverse();
    println!("反转: {:?}", v);  // 反转: [9, 6, 5, 4, 3, 2, 1, 1]
    
    v.sort();
    println!("二分查找5: {:?}", v.binary_search(&5));  // Ok(5)
    
    // 10.3.2 过滤与映射
    let v = vec![1, 2, 3, 4, 5, 6];
    
    let even: Vec<i32> = v.iter().filter(|x| *x % 2 == 0).copied().collect();
    println!("偶数: {:?}", even);  // 偶数: [2, 4, 6]
    
    let squared: Vec<i32> = v.iter().map(|x| x * x).collect();
    println!("平方: {:?}", squared);  // 平方: [1, 4, 9, 16, 25, 36]
    
    // 10.3.3 聚合
    let v = vec![1, 2, 3, 4, 5];
    println!("和: {}", v.iter().sum::<i32>());      // 和: 15
    println!("积: {}", v.iter().product::<i32>());  // 积: 120
    println!("最大: {:?}", v.iter().max());         // 最大: Some(5)
    println!("最小: {:?}", v.iter().min());         // 最小: Some(1)
    
    // 10.3.4 去重
    let mut v = vec![1, 2, 2, 3, 3, 3, 4];
    v.dedup();
    println!("相邻去重: {:?}", v);  // 相邻去重: [1, 2, 3, 4]
    
    let mut v = vec![1, 3, 2, 3, 1, 2];
    v.sort();
    v.dedup();
    println!("完全去重: {:?}", v);  // 完全去重: [1, 2, 3]
    
    // 10.3.5 合并与拆分
    let v1 = vec![1, 2, 3];
    let v2 = vec![4, 5, 6];
    
    let mut merged = v1.clone();
    merged.extend(v2.clone());
    println!("合并: {:?}", merged);  // 合并: [1, 2, 3, 4, 5, 6]
    
    let (left, right) = merged.split_at(3);
    println!("拆分: {:?} {:?}", left, right);  // 拆分: [1, 2, 3] [4, 5, 6]
}
```

| 方法                | 功能         | 时间复杂度 |
| ------------------- | ------------ | ---------- |
| `push(x)`           | 末尾添加     | O(1) 平均  |
| `pop()`             | 末尾删除     | O(1)       |
| `insert(i, x)`      | 指定位置插入 | O(n)       |
| `remove(i)`         | 指定位置删除 | O(n)       |
| `get(i)`            | 安全访问     | O(1)       |
| `sort()`            | 排序         | O(n log n) |
| `binary_search(&x)` | 二分查找     | O(log n)   |
| `contains(&x)`      | 线性查找     | O(n)       |

---

## 十一、HashMap 与 HashSet

### 11.1 HashMap 基础

`HashMap<K, V>` 是一个键值对集合，基于哈希表实现，提供 O(1) 的平均查找和插入时间。

```rust
use std::collections::HashMap;

fn main() {
    // 11.1.1 创建 HashMap
    let mut map: HashMap<String, i32> = HashMap::new();
    
    // 使用 collect 从元组创建
    let map2: HashMap<&str, i32> = vec![("one", 1), ("two", 2)]
        .into_iter()
        .collect();
    
    // 使用 from 创建
    let map3 = HashMap::from([("a", 1), ("b", 2), ("c", 3)]);
    
    println!("map2: {:?}", map2);  // map2: {"one": 1, "two": 2}
    println!("map3: {:?}", map3);  // map3: {"a": 1, "b": 2, "c": 3}
    
    // 11.1.2 插入元素
    map.insert(String::from("blue"), 10);
    map.insert(String::from("red"), 25);
    println!("插入后: {:?}", map);  // 插入后: {"blue": 10, "red": 25}
    
    // 11.1.3 访问元素
    if let Some(value) = map.get("blue") {
        println!("blue: {}", value);  // blue: 10
    }
    
    // 使用索引访问（键不存在会 panic）
    // let v = map["green"];  // panic!
    
    // 11.1.4 检查键是否存在
    println!("contains blue: {}", map.contains_key("blue"));  // true
    println!("contains green: {}", map.contains_key("green")); // false
    
    // 11.1.5 更新元素
    map.insert(String::from("blue"), 50);  // 覆盖原值
    println!("更新后: {:?}", map);  // blue: 50
    
    // 只在键不存在时插入
    map.entry(String::from("yellow")).or_insert(30);
    map.entry(String::from("blue")).or_insert(100);  // 不会更新
    println!("entry后: {:?}", map);
}
```

### 11.2 HashMap 的操作

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::from([
        (String::from("Blue"), 10),
        (String::from("Red"), 50),
    ]);
    
    // 11.2.1 遍历
    println!("遍历 HashMap:");
    for (key, value) in &scores {
        println!("  {}: {}", key, value);
    }
    
    // 11.2.2 删除元素
    let removed = scores.remove("Blue");
    println!("删除 Blue: {:?}", removed);  // 删除 Blue: Some(10)
    
    // 11.2.3 基于旧值更新
    let text = "hello world wonderful world";
    let mut word_count: HashMap<&str, i32> = HashMap::new();
    
    for word in text.split_whitespace() {
        let count = word_count.entry(word).or_insert(0);
        *count += 1;
    }
    println!("词频: {:?}", word_count);
    // 词频: {"hello": 1, "world": 2, "wonderful": 1}
    
    // 11.2.4 获取所有键/值
    let map = HashMap::from([("a", 1), ("b", 2), ("c", 3)]);
    
    let keys: Vec<&&str> = map.keys().collect();
    let values: Vec<&i32> = map.values().collect();
    println!("键: {:?}", keys);   // 键: ["a", "b", "c"]
    println!("值: {:?}", values); // 值: [1, 2, 3]
    
    // 11.2.5 大小和空检查
    println!("大小: {}", map.len());       // 大小: 3
    println!("为空: {}", map.is_empty());  // 为空: false
}
```

### 11.3 HashSet 基础

`HashSet<T>` 是一个不包含重复元素的集合。

```rust
use std::collections::HashSet;

fn main() {
    // 11.3.1 创建 HashSet
    let mut set: HashSet<i32> = HashSet::new();
    
    // 从迭代器创建
    let set2: HashSet<i32> = vec![1, 2, 3, 2, 1].into_iter().collect();
    println!("set2: {:?}", set2);  // set2: {1, 2, 3} (自动去重)
    
    // 11.3.2 添加元素
    set.insert(1);
    set.insert(2);
    set.insert(3);
    set.insert(2);  // 重复，不会添加
    println!("set: {:?}", set);  // set: {1, 2, 3}
    
    // 11.3.3 查询元素
    println!("contains 2: {}", set.contains(&2));  // true
    println!("contains 5: {}", set.contains(&5));  // false
    
    // 11.3.4 删除元素
    set.remove(&2);
    println!("删除后: {:?}", set);  // 删除后: {1, 3}
    
    // 11.3.5 遍历
    for item in &set {
        print!("{} ", item);
    }
    println!();
}
```

### 11.4 集合运算

```rust
use std::collections::HashSet;

fn main() {
    let set1: HashSet<i32> = vec![1, 2, 3, 4, 5].into_iter().collect();
    let set2: HashSet<i32> = vec![4, 5, 6, 7, 8].into_iter().collect();
    
    // 11.4.1 并集
    let union: HashSet<_> = set1.union(&set2).collect();
    println!("并集: {:?}", union);  // {1, 2, 3, 4, 5, 6, 7, 8}
    
    // 11.4.2 交集
    let intersection: HashSet<_> = set1.intersection(&set2).collect();
    println!("交集: {:?}", intersection);  // {4, 5}
    
    // 11.4.3 差集
    let difference: HashSet<_> = set1.difference(&set2).collect();
    println!("差集 (set1 - set2): {:?}", difference);  // {1, 2, 3}
    
    // 11.4.4 对称差集
    let symmetric_diff: HashSet<_> = set1.symmetric_difference(&set2).collect();
    println!("对称差集: {:?}", symmetric_diff);  // {1, 2, 3, 6, 7, 8}
    
    // 11.4.5 子集判断
    let set3: HashSet<i32> = vec![1, 2].into_iter().collect();
    println!("set3 是 set1 的子集: {}", set3.is_subset(&set1));  // true
    println!("set1 是 set3 的超集: {}", set1.is_superset(&set3)); // true
}
```

| HashMap 方法       | 功能           | 时间复杂度 |
| ------------------ | -------------- | ---------- |
| `insert(k, v)`     | 插入键值对     | O(1) 平均  |
| `get(&k)`          | 获取值         | O(1) 平均  |
| `remove(&k)`       | 删除键值对     | O(1) 平均  |
| `contains_key(&k)` | 检查键是否存在 | O(1) 平均  |
| `entry(k)`         | 获取条目API    | O(1) 平均  |

---

## 十二、结构体（Struct）

### 12.1 结构体基础

结构体是将多个相关的值组合在一起的自定义数据类型。

```rust
// 12.1.1 命名字段结构体
struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}

// 12.1.2 元组结构体
struct Point(f64, f64, f64);
struct Color(u8, u8, u8);

// 12.1.3 单元结构体
struct AlwaysEqual;

fn main() {
    // 创建命名字段结构体实例
    let user1 = User {
        username: String::from("alice"),
        email: String::from("alice@example.com"),
        age: 25,
        active: true,
    };
    
    println!("用户名: {}", user1.username);  // 用户名: alice
    println!("邮箱: {}", user1.email);      // 邮箱: alice@example.com
    
    // 创建元组结构体实例
    let point = Point(1.0, 2.0, 3.0);
    println!("点: ({}, {}, {})", point.0, point.1, point.2);
    // 点: (1, 2, 3)
    
    let color = Color(255, 128, 64);
    println!("RGB: ({}, {}, {})", color.0, color.1, color.2);
    
    // 创建单元结构体实例
    let _marker = AlwaysEqual;
}
```

### 12.2 结构体的语法特性

```rust
#[derive(Debug, Clone)]
struct User {
    username: String,
    email: String,
    age: u32,
    active: bool,
}

fn main() {
    // 12.2.1 可变结构体
    let mut user = User {
        username: String::from("bob"),
        email: String::from("bob@example.com"),
        age: 30,
        active: false,
    };
    
    user.email = String::from("bob.new@example.com");
    user.active = true;
    println!("更新后: {:?}", user);
    
    // 12.2.2 字段初始化简写
    fn create_user(username: String, email: String) -> User {
        User {
            username,  // 简写，等同于 username: username
            email,     // 简写
            age: 18,
            active: true,
        }
    }
    
    let user2 = create_user(String::from("charlie"), String::from("c@test.com"));
    println!("新用户: {:?}", user2);
    
    // 12.2.3 结构体更新语法 (..)
    let user3 = User {
        username: String::from("david"),
        ..user2.clone()  // 其他字段从user2复制
    };
    println!("基于更新: {:?}", user3);
    
    // 12.2.4 解构结构体
    let User { username, email, age, active } = user;
    println!("解构: {}, {}, {}, {}", username, email, age, active);
    
    // 部分解构
    let user4 = User {
        username: String::from("eve"),
        email: String::from("eve@test.com"),
        age: 22,
        active: true,
    };
    let User { username: name, age: user_age, .. } = user4;
    println!("部分解构: name={}, age={}", name, user_age);
}
```

### 12.3 结构体的方法

```rust
#[derive(Debug)]
struct Rectangle {
    width: u32,
    height: u32,
}

impl Rectangle {
    // 12.3.1 关联函数（构造函数）
    fn new(width: u32, height: u32) -> Self {
        Rectangle { width, height }
    }
    
    fn square(size: u32) -> Self {
        Rectangle { width: size, height: size }
    }
    
    // 12.3.2 方法（有 &self 参数）
    fn area(&self) -> u32 {
        self.width * self.height
    }
    
    fn perimeter(&self) -> u32 {
        2 * (self.width + self.height)
    }
    
    fn can_hold(&self, other: &Rectangle) -> bool {
        self.width > other.width && self.height > other.height
    }
    
    // 12.3.3 可变方法（有 &mut self 参数）
    fn scale(&mut self, factor: u32) {
        self.width *= factor;
        self.height *= factor;
    }
    
    // 12.3.4 消耗方法（有 self 参数）
    fn into_square(self) -> Rectangle {
        let side = self.width.max(self.height);
        Rectangle::square(side)
    }
}

fn main() {
    // 使用关联函数创建
    let rect1 = Rectangle::new(30, 50);
    let rect2 = Rectangle::square(20);
    
    println!("rect1: {:?}", rect1);  // rect1: Rectangle { width: 30, height: 50 }
    println!("面积: {}", rect1.area());      // 面积: 1500
    println!("周长: {}", rect1.perimeter()); // 周长: 160
    println!("rect1能包含rect2: {}", rect1.can_hold(&rect2)); // true
    
    // 调用可变方法
    let mut rect3 = Rectangle::new(10, 20);
    rect3.scale(2);
    println!("缩放后: {:?}", rect3);  // 缩放后: Rectangle { width: 20, height: 40 }
    
    // 调用消耗方法
    let rect4 = Rectangle::new(15, 25);
    let square = rect4.into_square();
    println!("转正方形: {:?}", square);  // 转正方形: Rectangle { width: 25, height: 25 }
}
```

### 12.4 结构体的 derive 属性

```rust
// 12.4.1 常用 derive 宏
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Default)]
struct Point {
    x: i32,
    y: i32,
}

#[derive(Debug, Clone, PartialEq, PartialOrd)]
struct Person {
    name: String,
    age: u32,
}

fn main() {
    // Debug - 调试打印
    let p1 = Point { x: 1, y: 2 };
    println!("{:?}", p1);   // Point { x: 1, y: 2 }
    println!("{:#?}", p1);  // 美化打印
    
    // Clone/Copy - 复制
    let p2 = p1;  // Copy
    let p3 = p1.clone();  // Clone
    println!("p1={:?}, p2={:?}, p3={:?}", p1, p2, p3);
    
    // PartialEq - 比较
    println!("p1 == p2: {}", p1 == p2);  // true
    
    // Default - 默认值
    let p4 = Point::default();
    println!("默认点: {:?}", p4);  // 默认点: Point { x: 0, y: 0 }
    
    // Hash - 用于 HashMap的键
    use std::collections::HashMap;
    let mut map = HashMap::new();
    map.insert(p1, "origin");
    println!("map: {:?}", map);
}
```

---

## 十三、枚举（Enum）

### 13.1 枚举基础

枚举允许定义一个类型，它可以是几个不同变体中的任一个。

```rust
// 13.1.1 简单枚举
enum Direction {
    North,
    South,
    East,
    West,
}

// 13.1.2 带数据的枚举
enum Message {
    Quit,                       // 无数据
    Move { x: i32, y: i32 },    // 匿名结构体
    Write(String),              // 包含String
    ChangeColor(i32, i32, i32), // 包含三个i32
}

fn main() {
    // 创建枚举实例
    let dir = Direction::North;
    
    let msg1 = Message::Quit;
    let msg2 = Message::Move { x: 10, y: 20 };
    let msg3 = Message::Write(String::from("hello"));
    let msg4 = Message::ChangeColor(255, 128, 64);
    
    // 模式匹配
    match dir {
        Direction::North => println!("向北"),
        Direction::South => println!("向南"),
        Direction::East => println!("向东"),
        Direction::West => println!("向西"),
    }
    // 向北
    
    // 匹配带数据的枚举
    match msg2 {
        Message::Quit => println!("退出"),
        Message::Move { x, y } => println!("移动到 ({}, {})", x, y),
        Message::Write(text) => println!("写入: {}", text),
        Message::ChangeColor(r, g, b) => println!("RGB({}, {}, {})", r, g, b),
    }
    // 移动到 (10, 20)
}
```

### 13.2 Option 枚举

`Option<T>` 是 Rust 最重要的枚举之一，用于处理可能为空的值。

```rust
fn main() {
    // 13.2.1 Option 的定义
    // enum Option<T> {
    //     Some(T),
    //     None,
    // }
    
    let some_number: Option<i32> = Some(5);
    let some_string: Option<&str> = Some("hello");
    let absent_number: Option<i32> = None;
    
    println!("{:?}, {:?}, {:?}", some_number, some_string, absent_number);
    // Some(5), Some("hello"), None
    
    // 13.2.2 Option 的方法
    let x = Some(5);
    
    // is_some / is_none
    println!("is_some: {}", x.is_some());  // true
    println!("is_none: {}", x.is_none());  // false
    
    // unwrap / expect
    println!("unwrap: {}", x.unwrap());    // 5
    println!("expect: {}", x.expect("应该有值"));  // 5
    
    // unwrap_or / unwrap_or_default
    let y: Option<i32> = None;
    println!("unwrap_or: {}", y.unwrap_or(0));      // 0
    println!("unwrap_or_default: {}", y.unwrap_or_default()); // 0
    
    // 13.2.3 Option 的转换
    let x = Some(5);
    
    // map - 转换内部值
    let doubled = x.map(|n| n * 2);
    println!("map: {:?}", doubled);  // Some(10)
    
    // and_then - 链式操作
    let result = x.and_then(|n| {
        if n > 0 { Some(n * 10) } else { None }
    });
    println!("and_then: {:?}", result);  // Some(50)
    
    // 13.2.4 if let 和 while let
    let config_max = Some(100);
    
    if let Some(max) = config_max {
        println!("最大值: {}", max);  // 最大值: 100
    }
    
    // 带 else
    let value: Option<i32> = None;
    if let Some(v) = value {
        println!("有值: {}", v);
    } else {
        println!("无值");  // 无值
    }
}
```

### 13.3 Result 枚举

`Result<T, E>` 用于处理可能失败的操作。

```rust
use std::fs::File;
use std::io::Read;

fn main() {
    // 13.3.1 Result 的定义
    // enum Result<T, E> {
    //     Ok(T),
    //     Err(E),
    // }
    
    let success: Result<i32, &str> = Ok(42);
    let failure: Result<i32, &str> = Err("出错了");
    
    println!("{:?}, {:?}", success, failure);  // Ok(42), Err("出错了")
    
    // 13.3.2 处理 Result
    fn divide(a: i32, b: i32) -> Result<i32, String> {
        if b == 0 {
            Err(String::from("除数不能为零"))
        } else {
            Ok(a / b)
        }
    }
    
    // match 处理
    match divide(10, 2) {
        Ok(result) => println!("结果: {}", result),  // 结果: 5
        Err(e) => println!("错误: {}", e),
    }
    
    // unwrap 和 expect
    let result = divide(10, 2).unwrap();
    println!("unwrap: {}", result);  // unwrap: 5
    
    // unwrap_or
    let result = divide(10, 0).unwrap_or(-1);
    println!("unwrap_or: {}", result);  // unwrap_or: -1
    
    // 13.3.3 ? 操作符
    fn read_username() -> Result<String, std::io::Error> {
        let mut file = File::open("username.txt")?;
        let mut username = String::new();
        file.read_to_string(&mut username)?;
        Ok(username)
    }
    
    match read_username() {
        Ok(name) => println!("用户名: {}", name),
        Err(e) => println!("读取失败: {}", e),
    }
}
```

### 13.4 枚举的方法

```rust
#[derive(Debug)]
enum Status {
    Active,
    Inactive,
    Pending(String),
}

impl Status {
    // 关联函数
    fn new() -> Self {
        Status::Pending(String::from("初始化中"))
    }
    
    // 方法
    fn is_active(&self) -> bool {
        matches!(self, Status::Active)
    }
    
    fn description(&self) -> &str {
        match self {
            Status::Active => "活跃",
            Status::Inactive => "不活跃",
            Status::Pending(msg) => msg,
        }
    }
    
    fn activate(&mut self) {
        *self = Status::Active;
    }
}

fn main() {
    let mut status = Status::new();
    println!("初始状态: {:?}", status);  // Pending("初始化中")
    println!("描述: {}", status.description());  // 初始化中
    
    status.activate();
    println!("激活后: {:?}", status);  // Active
    println!("是否活跃: {}", status.is_active());  // true
}
```

---

## 十四、类型别名

### 14.1 type 关键字

类型别名为现有类型创建新名称，不创建新类型。

```rust
// 14.1.1 简化复杂类型名
type Kilometers = i32;
type Thunk = Box<dyn Fn() + Send + 'static>;
type Result<T> = std::result::Result<T, std::io::Error>;

fn main() {
    let distance: Kilometers = 100;
    println!("距离: {} km", distance);  // 距离: 100 km
    
    // 类型别名与原类型完全兼容
    let x: i32 = 5;
    let y: Kilometers = 10;
    let sum = x + y;  // 可以直接运算
    println!("和: {}", sum);  // 和: 15
}

// 14.1.2 简化泛型类型
type StringVec = Vec<String>;
type IntMap = std::collections::HashMap<String, i32>;

fn process_strings(strings: StringVec) {
    for s in strings {
        println!("{}", s);
    }
}
```

### 14.2 Newtype 模式

与类型别名不同，Newtype 创建了真正的新类型。

```rust
// 14.2.1 创建新类型
struct Meters(f64);
struct Feet(f64);

impl Meters {
    fn to_feet(&self) -> Feet {
        Feet(self.0 * 3.28084)
    }
}

impl Feet {
    fn to_meters(&self) -> Meters {
        Meters(self.0 / 3.28084)
    }
}

fn main() {
    let m = Meters(100.0);
    let f = m.to_feet();
    println!("100米 = {:.2}英尺", f.0);  // 100米 = 328.08英尺
    
    // 类型安全：不能混用
    // let sum = m.0 + f.0;  // 逻辑错误，但编译器不会报错
    // 使用Newtype后，这种错误不会发生
}
```

---

## 十五、引用类型

### 15.1 引用基础

```txt
┌─────────────────────────────────────────────────────────────────┐
│                      引用类型对比                                │
├────────────────┬──────────────────────┬───────────────────────┤
│    特性        │        &T           │       &mut T          │
├────────────────┼──────────────────────┼───────────────────────┤
│    名称        │    不可变引用        │     可变引用          │
│    读取        │    ✔                │     ✔                 │
│    修改        │    ✖                │     ✔                 │
│    多个同时存在  │    ✔                │     ✖ (独占)          │
└────────────────┴──────────────────────┴───────────────────────┘
```

```rust
fn main() {
    // 15.1.1 不可变引用 &T
    let x = 5;
    let r = &x;  // r 是 x 的不可变引用
    println!("x = {}, *r = {}", x, *r);  // x = 5, *r = 5
    
    // 可以有多个不可变引用
    let r1 = &x;
    let r2 = &x;
    println!("r1={}, r2={}", r1, r2);  // r1=5, r2=5
    
    // 15.1.2 可变引用 &mut T
    let mut y = 10;
    let m = &mut y;
    *m += 5;
    println!("y = {}", y);  // y = 15
    
    // 15.1.3 引用规则
    let mut s = String::from("hello");
    
    // 规则：同一时间只能有一个可变引用，或多个不可变引用
    {
        let r1 = &s;
        let r2 = &s;
        println!("多个不可变引用: {}, {}", r1, r2);
    }  // r1 和 r2 在这里结束
    
    let r3 = &mut s;
    r3.push_str(" world");
    println!("可变引用: {}", r3);  // 可变引用: hello world
}
```

### 15.2 生命周期基础

```rust
fn main() {
    // 15.2.1 生命周期注解
    let s1 = String::from("long");
    let s2 = String::from("short");
    
    let result = longest(&s1, &s2);
    println!("最长: {}", result);  // 最长: long
}

// 生命周期注解 'a 表示参数和返回值的生命周期关系
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}

// 15.2.2 结构体中的生命周期
struct ImportantExcerpt<'a> {
    part: &'a str,
}

impl<'a> ImportantExcerpt<'a> {
    fn level(&self) -> i32 { 3 }
    fn announce_and_return_part(&self, announcement: &str) -> &str {
        println!("公告: {}", announcement);
        self.part
    }
}
```

---

## 十六、智能指针

### 16.1 Box<T> - 堆分配

```rust
fn main() {
    // 16.1.1 基本用法
    let b = Box::new(5);
    println!("Box: {}", b);  // Box: 5
    
    // 16.1.2 递归类型（链表）
    #[derive(Debug)]
    enum List {
        Cons(i32, Box<List>),
        Nil,
    }
    
    use List::{Cons, Nil};
    
    let list = Cons(1, Box::new(Cons(2, Box::new(Cons(3, Box::new(Nil))))));
    println!("链表: {:?}", list);
    // 链表: Cons(1, Cons(2, Cons(3, Nil)))
    
    // 16.1.3 大数据堆分配
    let big_array = Box::new([0u8; 1_000_000]);
    println!("大数组长度: {}", big_array.len());  // 1000000
}
```

### 16.2 Rc<T> - 引用计数

```rust
use std::rc::Rc;

fn main() {
    // 16.2.1 多个所有者
    let a = Rc::new(String::from("hello"));
    println!("引用计数: {}", Rc::strong_count(&a));  // 1
    
    let b = Rc::clone(&a);
    println!("克隆后计数: {}", Rc::strong_count(&a));  // 2
    
    {
        let c = Rc::clone(&a);
        println!("内部计数: {}", Rc::strong_count(&a));  // 3
    }
    
    println!("离开作用域后: {}", Rc::strong_count(&a));  // 2
    
    println!("a={}, b={}", a, b);  // a=hello, b=hello
}
```

### 16.3 RefCell<T> - 内部可变性

```rust
use std::cell::RefCell;

fn main() {
    // 16.3.1 运行时借用检查
    let data = RefCell::new(5);
    
    // 获取不可变借用
    println!("data: {}", *data.borrow());  // data: 5
    
    // 获取可变借用
    *data.borrow_mut() += 10;
    println!("修改后: {}", *data.borrow());  // 修改后: 15
    
    // 16.3.2 Rc<RefCell<T>> 组合
    use std::rc::Rc;
    
    let shared = Rc::new(RefCell::new(vec![1, 2, 3]));
    
    let a = Rc::clone(&shared);
    let b = Rc::clone(&shared);
    
    a.borrow_mut().push(4);
    b.borrow_mut().push(5);
    
    println!("共享数据: {:?}", shared.borrow());
    // 共享数据: [1, 2, 3, 4, 5]
}
```

### 16.4 Arc<T> - 线程安全引用计数

```rust
use std::sync::Arc;
use std::thread;

fn main() {
    let data = Arc::new(vec![1, 2, 3, 4, 5]);
    let mut handles = vec![];
    
    for i in 0..3 {
        let data = Arc::clone(&data);
        let handle = thread::spawn(move || {
            println!("线程{}: {:?}", i, data);
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
}
```

| 智能指针     | 用途             | 线程安全 |
| ------------ | ---------------- | -------- |
| `Box<T>`     | 堆分配、递归类型 | 否       |
| `Rc<T>`      | 单线程多所有权   | 否       |
| `Arc<T>`     | 多线程多所有权   | 是       |
| `RefCell<T>` | 内部可变性       | 否       |
| `Mutex<T>`   | 线程安全内部可变 | 是       |

---

## 十七、函数类型与闭包

### 17.1 函数指针

```rust
fn add(a: i32, b: i32) -> i32 {
    a + b
}

fn subtract(a: i32, b: i32) -> i32 {
    a - b
}

fn main() {
    // 17.1.1 函数指针类型 fn
    let op: fn(i32, i32) -> i32 = add;
    println!("add(2, 3) = {}", op(2, 3));  // add(2, 3) = 5
    
    // 17.1.2 函数作为参数
    fn apply(f: fn(i32, i32) -> i32, a: i32, b: i32) -> i32 {
        f(a, b)
    }
    
    println!("apply(add, 5, 3) = {}", apply(add, 5, 3));       // 8
    println!("apply(subtract, 5, 3) = {}", apply(subtract, 5, 3)); // 2
    
    // 17.1.3 函数数组
    let operations: [fn(i32, i32) -> i32; 2] = [add, subtract];
    for op in operations {
        println!("结果: {}", op(10, 5));
    }
    // 结果: 15
    // 结果: 5
}
```

### 17.2 闭包

```rust
fn main() {
    // 17.2.1 闭包语法
    let add_one = |x: i32| x + 1;
    let add_two = |x| x + 2;  // 类型推断
    let square = |x: i32| -> i32 { x * x };
    
    println!("add_one(5) = {}", add_one(5));  // 6
    println!("add_two(5) = {}", add_two(5));  // 7
    println!("square(5) = {}", square(5));    // 25
    
    // 17.2.2 捕获环境变量
    let x = 10;
    let add_x = |y| y + x;  // 捕获 x
    println!("add_x(5) = {}", add_x(5));  // 15
    
    // 17.2.3 移动捕获
    let s = String::from("hello");
    let consume = move || println!("消耗: {}", s);
    consume();
    // println!("{}", s);  // 错误：s 已被移动
    
    // 17.2.4 闭包 trait
    // Fn - 不可变借用
    // FnMut - 可变借用  
    // FnOnce - 获取所有权
    
    fn call_fn<F: Fn(i32) -> i32>(f: F, x: i32) -> i32 {
        f(x)
    }
    
    let double = |x| x * 2;
    println!("call_fn(double, 5) = {}", call_fn(double, 5));  // 10
}
```

### 17.3 闭包作为返回值

```rust
fn main() {
    // 返回闭包
    fn make_adder(x: i32) -> impl Fn(i32) -> i32 {
        move |y| x + y
    }
    
    let add_5 = make_adder(5);
    let add_10 = make_adder(10);
    
    println!("add_5(3) = {}", add_5(3));    // add_5(3) = 8
    println!("add_10(3) = {}", add_10(3));  // add_10(3) = 13
    
    // 使用 Box 返回闭包
    fn make_multiplier(x: i32) -> Box<dyn Fn(i32) -> i32> {
        Box::new(move |y| x * y)
    }
    
    let mul_3 = make_multiplier(3);
    println!("mul_3(7) = {}", mul_3(7));  // mul_3(7) = 21
}
```

---

## 十八、特殊类型

### 18.1 单元类型 ()

```rust
fn main() {
    // 18.1.1 单元类型定义
    let unit: () = ();
    println!("单元类型: {:?}", unit);  // 单元类型: ()
    println!("大小: {} 字节", std::mem::size_of::<()>());  // 大小: 0 字节
    
    // 18.1.2 函数默认返回单元类型
    fn do_nothing() {
        // 没有返回值，实际返回 ()
    }
    
    fn explicit_unit() -> () {
        // 显式返回单元类型
    }
    
    let result = do_nothing();
    println!("返回值: {:?}", result);  // 返回值: ()
    
    // 18.1.3 在泛型中使用
    let result: Result<(), String> = Ok(());
    println!("Result: {:?}", result);  // Result: Ok(())
}
```

### 18.2 Never 类型 (!)

```rust
// 18.2.1 发散函数
fn diverging() -> ! {
    panic!("这个函数永不返回");
}

fn infinite_loop() -> ! {
    loop {
        // 无限循环
    }
}

fn main() {
    // 18.2.2 在 match 中使用
    let x: i32 = match Some(5) {
        Some(n) => n,
        None => panic!("无值"),  // ! 可以转换为任何类型
    };
    println!("x = {}", x);  // x = 5
    
    // 18.2.3 loop 表达式的类型
    let result: i32 = loop {
        break 42;
    };
    println!("result = {}", result);  // result = 42
}
```

### 18.3 裸指针

```rust
fn main() {
    // 18.3.1 *const T - 不可变裸指针
    let x = 42;
    let ptr: *const i32 = &x;
    println!("地址: {:p}", ptr);  // 地址: 0x...
    
    // 18.3.2 *mut T - 可变裸指针
    let mut y = 100;
    let ptr_mut: *mut i32 = &mut y;
    
    // 18.3.3 解引用裸指针需要 unsafe
    unsafe {
        println!("*ptr = {}", *ptr);      // *ptr = 42
        *ptr_mut = 200;
        println!("y = {}", y);            // y = 200
    }
    
    // 18.3.4 从地址创建指针
    let address = 0x012345usize;
    let _ptr = address as *const i32;
}
```

### 18.4 PhantomData

```rust
use std::marker::PhantomData;

// 18.4.1 标记类型参数
struct Identifier<T> {
    id: u64,
    _marker: PhantomData<T>,
}

struct User;
struct Post;

fn main() {
    let user_id: Identifier<User> = Identifier { id: 1, _marker: PhantomData };
    let post_id: Identifier<Post> = Identifier { id: 1, _marker: PhantomData };
    
    // 虽然 id 都是 1，但类型不同
    // user_id 和 post_id 不能混用
    
    println!("PhantomData 大小: {}", std::mem::size_of::<PhantomData<User>>());
    // PhantomData 大小: 0
}
```

---

## 十九、类型转换

### 19.1 as 转换

```rust
fn main() {
    // 19.1.1 数值类型转换
    let a: i32 = 100;
    let b: i64 = a as i64;    // 扩展
    let c: i16 = a as i16;    // 截断
    let d: f64 = a as f64;    // 整数转浮点
    println!("i32->i64: {}, i32->i16: {}, i32->f64: {}", b, c, d);
    
    // 19.1.2 浮点转整数（截断）
    let f: f64 = 3.99;
    let i: i32 = f as i32;
    println!("f64->i32: {} -> {}", f, i);  // 3.99 -> 3
    
    // 19.1.3 字符与数值
    let ch = 'A';
    let num = ch as u32;
    println!("'A' -> {}", num);  // 'A' -> 65
    
    let num: u8 = 66;
    let ch = num as char;
    println!("66 -> '{}'", ch);  // 66 -> 'B'
    
    // 19.1.4 指针转换
    let ptr: *const i32 = &a;
    let addr = ptr as usize;
    println!("地址: 0x{:x}", addr);
}
```

### 19.2 From 和 Into trait

```rust
fn main() {
    // 19.2.1 From trait
    let s = String::from("hello");  // &str -> String
    let n = i64::from(42i32);       // i32 -> i64
    println!("String: {}, i64: {}", s, n);
    
    // 19.2.2 Into trait (由 From 自动实现)
    let s: String = "world".into();
    let n: i64 = 42i32.into();
    println!("String: {}, i64: {}", s, n);
    
    // 19.2.3 自定义 From
    #[derive(Debug)]
    struct Point { x: i32, y: i32 }
    
    impl From<(i32, i32)> for Point {
        fn from(tuple: (i32, i32)) -> Self {
            Point { x: tuple.0, y: tuple.1 }
        }
    }
    
    let p: Point = (10, 20).into();
    println!("Point: {:?}", p);  // Point: Point { x: 10, y: 20 }
}
```

### 19.3 TryFrom 和 TryInto

```rust
use std::convert::TryFrom;

fn main() {
    // 19.3.1 TryFrom - 可能失败的转换
    let big: i64 = 1000;
    let result: Result<i8, _> = i8::try_from(big);
    println!("1000 -> i8: {:?}", result);  // Err(...)
    
    let small: i64 = 42;
    let result: Result<i8, _> = i8::try_from(small);
    println!("42 -> i8: {:?}", result);  // Ok(42)
    
    // 19.3.2 TryInto
    let big: i64 = 1000;
    let result: Result<i8, _> = big.try_into();
    match result {
        Ok(n) => println!("转换成功: {}", n),
        Err(e) => println!("转换失败: {}", e),  // 转换失败
    }
}
```

### 19.4 字符串转换

```rust
fn main() {
    // 19.4.1 ToString trait
    let n = 42;
    let s = n.to_string();
    println!("数字转字符串: {}", s);  // 数字转字符串: 42
    
    // 19.4.2 FromStr trait (parse)
    let s = "42";
    let n: i32 = s.parse().unwrap();
    let f: f64 = "3.14".parse().unwrap();
    let b: bool = "true".parse().unwrap();
    println!("i32: {}, f64: {}, bool: {}", n, f, b);
    // i32: 42, f64: 3.14, bool: true
    
    // 19.4.3 处理解析错误
    let result: Result<i32, _> = "not_a_number".parse();
    match result {
        Ok(n) => println!("解析成功: {}", n),
        Err(e) => println!("解析失败: {}", e),  // 解析失败
    }
}
```

---

## 二十、泛型基础

### 20.1 泛型函数

```rust
fn main() {
    // 20.1.1 泛型函数定义
    fn largest<T: PartialOrd>(list: &[T]) -> &T {
        let mut largest = &list[0];
        for item in list {
            if item > largest {
                largest = item;
            }
        }
        largest
    }
    
    let numbers = vec![34, 50, 25, 100, 65];
    println!("最大数: {}", largest(&numbers));  // 最大数: 100
    
    let chars = vec!['y', 'm', 'a', 'q'];
    println!("最大字符: {}", largest(&chars));  // 最大字符: y
}
```

### 20.2 泛型结构体

```rust
#[derive(Debug)]
struct Point<T> {
    x: T,
    y: T,
}

impl<T> Point<T> {
    fn new(x: T, y: T) -> Self {
        Point { x, y }
    }
    
    fn x(&self) -> &T {
        &self.x
    }
}

// 为特定类型实现方法
impl Point<f64> {
    fn distance_from_origin(&self) -> f64 {
        (self.x.powi(2) + self.y.powi(2)).sqrt()
    }
}

fn main() {
    let int_point = Point::new(5, 10);
    let float_point = Point::new(1.0, 4.0);
    
    println!("整数点: {:?}", int_point);    // 整数点: Point { x: 5, y: 10 }
    println!("浮点点: {:?}", float_point);  // 浮点点: Point { x: 1.0, y: 4.0 }
    println!("距离原点: {}", float_point.distance_from_origin());
    // 距离原点: 4.123...
}
```

### 20.3 泛型枚举

```rust
#[derive(Debug)]
enum Option<T> {
    Some(T),
    None,
}

#[derive(Debug)]
enum Result<T, E> {
    Ok(T),
    Err(E),
}

fn main() {
    let some_number: Option<i32> = Option::Some(42);
    let no_number: Option<i32> = Option::None;
    
    println!("{:?}, {:?}", some_number, no_number);
    // Some(42), None
    
    let success: Result<i32, &str> = Result::Ok(100);
    let failure: Result<i32, &str> = Result::Err("出错了");
    
    println!("{:?}, {:?}", success, failure);
    // Ok(100), Err("出错了")
}
```

### 20.4 Trait Bounds

```rust
use std::fmt::Display;

// 20.4.1 基本语法
fn print_info<T: Display>(item: T) {
    println!("信息: {}", item);
}

// 20.4.2 多个 trait 约束
fn print_and_compare<T: Display + PartialOrd>(a: T, b: T) {
    println!("{} vs {}", a, b);
}

// 20.4.3 where 语法
fn complex_function<T, U>(t: T, u: U) -> String
where
    T: Display + Clone,
    U: Display,
{
    format!("{} - {}", t, u)
}

fn main() {
    print_info("Hello");  // 信息: Hello
    print_info(42);       // 信息: 42
    
    print_and_compare(10, 20);  // 10 vs 20
    
    let result = complex_function("Rust", 2024);
    println!("{}", result);  // Rust - 2024
}
```

---

## 附录A：数据类型大小参考表

| 类型            | 大小(字节) | 说明                   |
| --------------- | ---------- | ---------------------- |
| `i8`/`u8`       | 1          | 8位整数                |
| `i16`/`u16`     | 2          | 16位整数               |
| `i32`/`u32`     | 4          | 32位整数               |
| `i64`/`u64`     | 8          | 64位整数               |
| `i128`/`u128`   | 16         | 128位整数              |
| `isize`/`usize` | 4/8        | 平台相关               |
| `f32`           | 4          | 单精度浮点             |
| `f64`           | 8          | 双精度浮点             |
| `bool`          | 1          | 布尔值                 |
| `char`          | 4          | Unicode字符            |
| `()`            | 0          | 单元类型               |
| `&T`            | 8          | 引用(64位)             |
| `&[T]`          | 16         | 切片(指针+长度)        |
| `&str`          | 16         | 字符串切片             |
| `String`        | 24         | 字符串(指针+长度+容量) |
| `Vec<T>`        | 24         | 动态数组               |
| `Box<T>`        | 8          | 堆指针                 |
| `Rc<T>`         | 8          | 引用计数指针           |
| `Option<T>`     | 取决于T    | 可选值                 |

---

## 附录B：常用类型转换速查

```rust
// 数值类型之间
let i: i32 = 42;
let f: f64 = i as f64;           // i32 -> f64
let u: u8 = i as u8;             // i32 -> u8 (截断)
let big: i64 = i as i64;         // i32 -> i64 (扩展)
let result: Result<u8, _> = u8::try_from(i);  // 安全转换

// 字符串类型之间
let s: &str = "hello";
let string: String = s.to_string();      // &str -> String
let string2: String = String::from(s);   // &str -> String
let string3: String = s.into();          // &str -> String
let slice: &str = &string;               // String -> &str
let slice2: &str = string.as_str();      // String -> &str

// 字符串与数值
let n: i32 = "42".parse().unwrap();      // &str -> i32
let s: String = 42.to_string();          // i32 -> String

// Vec 与切片
let v: Vec<i32> = vec![1, 2, 3];
let slice: &[i32] = &v;                  // Vec -> &[T]
let vec2: Vec<i32> = slice.to_vec();     // &[T] -> Vec

// 字符与数值
let c: char = 'A';
let n: u32 = c as u32;                   // char -> u32
let c2: char = 65u8 as char;             // u8 -> char
```

---

## 附录C：类型选择指南

```txt
┌─────────────────────────────────────────────────────────────────┐
│                    如何选择数据类型                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  整数类型:                                                        │
│  • 默认使用 i32                                                 │
│  • 需要大范围用 i64/i128                                        │
│  • 确定非负用 u32/u64                                           │
│  • 字节操作用 u8                                                │
│  • 索引/长度用 usize                                            │
│                                                                 │
│  浮点类型:                                                        │
│  • 默认使用 f64 (更高精度)                                    │
│  • 内存敏感/GPU计算用 f32                                      │
│                                                                 │
│  字符串类型:                                                      │
│  • 拥有所有权/修改用 String                                     │
│  • 只读/借用用 &str                                             │
│                                                                 │
│  集合类型:                                                        │
│  • 固定长度用 [T; N]                                            │
│  • 动态长度用 Vec<T>                                            │
│  • 键值对用 HashMap<K, V>                                        │
│  • 去重集合用 HashSet<T>                                         │
│                                                                 │
│  智能指针:                                                        │
│  • 堆分配用 Box<T>                                              │
│  • 单线程共享用 Rc<T>                                           │
│  • 多线程共享用 Arc<T>                                          │
│  • 内部可变用 RefCell<T>                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 附录D：常用方法速查表

### 数值类型

| 方法              | 说明      | 示例                 |
| ----------------- | --------- | -------------------- |
| `abs()`           | 绝对值    | `(-5i32).abs() = 5`  |
| `pow(n)`          | n次方     | `2i32.pow(3) = 8`    |
| `min/max`         | 最小/最大 | `5.max(3) = 5`       |
| `clamp(min, max)` | 限制范围  | `10.clamp(0, 5) = 5` |

### 字符串类型

| 方法              | 说明     | 示例                            |
| ----------------- | -------- | ------------------------------- |
| `len()`           | 字节长度 | `"中文".len() = 6`              |
| `chars().count()` | 字符数   | `"中文".chars().count() = 2`    |
| `contains()`      | 包含     | `"hello".contains("ll") = true` |
| `split()`         | 分割     | `"a,b".split(',')`              |
| `trim()`          | 去除空白 | `" hi ".trim() = "hi"`          |
| `replace()`       | 替换     | `"ab".replace("a", "x") = "xb"` |

### Vec类型

| 方法      | 说明     | 示例                  |
| --------- | -------- | --------------------- |
| `push(x)` | 添加     | `v.push(1)`           |
| `pop()`   | 删除末尾 | `v.pop() = Some(1)`   |
| `get(i)`  | 安全访问 | `v.get(0) = Some(&1)` |
| `iter()`  | 迭代器   | `v.iter().sum()`      |
| `sort()`  | 排序     | `v.sort()`            |

---

## 附录E：学习路线图

```txt
┌─────────────────────────────────────────────────────────────────┐
│                   Rust 数据类型学习路线                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│   第一阶段：基础类型                                            │
│   ┌────────┐   ┌────────┐   ┌────────┐   ┌────────┐      │
│   │ 整数   │───│ 浮点数 │───│ 布尔   │───│ 字符   │      │
│   └────────┘   └────────┘   └────────┘   └────────┘      │
│                        │                                       │
│                        ▼                                       │
│   第二阶段：复合类型                                            │
│   ┌────────┐   ┌────────┐   ┌────────┐                  │
│   │ 元组   │───│ 数组   │───│ 切片   │                  │
│   └────────┘   └────────┘   └────────┘                  │
│                        │                                       │
│                        ▼                                       │
│   第三阶段：字符串与集合                                        │
│   ┌────────┐   ┌────────┐   ┌────────┐                  │
│   │String  │───│ Vec    │───│HashMap │                  │
│   └────────┘   └────────┘   └────────┘                  │
│                        │                                       │
│                        ▼                                       │
│   第四阶段：自定义类型                                          │
│   ┌────────┐   ┌────────┐   ┌────────┐                  │
│   │ 结构体 │───│ 枚举   │───│类型别名 │                  │
│   └────────┘   └────────┘   └────────┘                  │
│                        │                                       │
│                        ▼                                       │
│   第五阶段：高级类型                                            │
│   ┌────────┐   ┌────────┐   ┌────────┐   ┌────────┐      │
│   │ 引用   │───│智能指针│───│ 闭包   │───│ 泛型   │      │
│   └────────┘   └────────┘   └────────┘   └────────┘      │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

**文档结束**

本文档全面介绍了 Rust 的所有数据类型，从基础的标量类型到高级的泛型和智能指针。建议初学者按照章节顺序学习，多练习代码示例，在实践中加深理解。