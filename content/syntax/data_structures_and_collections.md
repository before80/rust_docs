+++
title = "数据结构与集合"
date = 2026-01-21T22:36:02+08:00
weight = 70
type = "docs"
description = ""
isCJKLanguage = true
draft = false

+++

# Rust数据结构与集合详细教程

## 前言

​	本教程旨在帮助Rust初学者全面系统地掌握Rust中的数据结构与集合。我们将从最基础的概念开始，通过大量完整的代码示例和详细的说明，逐步深入到高级主题。每个示例都可以直接运行，每个概念都配有对比表格，帮助您快速理解和实践。

​	学习数据结构与集合是掌握Rust的关键一步，因为它们是构建高效程序的基础。通过本教程，您将不仅学会如何使用标准库提供的各种集合类型，还能理解它们的底层原理、性能特点，以及如何根据不同场景选择合适的数据结构。

---

## 一、数据结构基础

### 1.1 什么是数据结构

**数据结构的定义与作用**

​	数据结构是计算机中组织和存储数据的特定方式。它不仅决定了数据的存储方式，还影响了数据的访问效率和操作方式。选择合适的数据结构对程序性能至关重要。

​	在Rust中，数据结构不仅要考虑存储效率，还要特别关注所有权、借用和生命周期这些Rust独有的概念。

**数据结构的分类**

| 分类     | 特点                         | Rust中的例子               | 使用场景           |
| -------- | ---------------------------- | -------------------------- | ------------------ |
| 线性结构 | 元素按顺序排列，有前驱和后继 | Vec, VecDeque, LinkedList  | 顺序访问、队列、栈 |
| 映射结构 | 键值对存储，通过键访问值     | HashMap, BTreeMap          | 快速查找、索引     |
| 集合结构 | 存储唯一元素，无重复         | HashSet, BTreeSet          | 去重、成员判断     |
| 树形结构 | 层次关系，一对多             | BinaryHeap（堆是特殊的树） | 优先级队列、排序   |

```rust
fn main() {
    // 线性结构示例：Vec
    let linear = vec![1, 2, 3, 4, 5];
    println!("线性结构Vec: {:?}", linear);  // 线性结构Vec: [1, 2, 3, 4, 5]
    
    // 映射结构示例：HashMap
    use std::collections::HashMap;
    let mut mapping = HashMap::new();
    mapping.insert("name", "Rust");
    mapping.insert("type", "Language");
    println!("映射结构HashMap: {:?}", mapping);  // 映射结构HashMap: {"name": "Rust", "type": "Language"}
    
    // 集合结构示例：HashSet
    use std::collections::HashSet;
    let mut set_structure = HashSet::new();
    set_structure.insert(1);
    set_structure.insert(2);
    set_structure.insert(2);  // 重复元素不会被添加
    println!("集合结构HashSet: {:?}", set_structure);  // 集合结构HashSet: {1, 2}
    
    // 树形结构示例：BinaryHeap
    use std::collections::BinaryHeap;
    let mut heap = BinaryHeap::new();
    heap.push(3);
    heap.push(1);
    heap.push(5);
    println!("树形结构BinaryHeap: {:?}", heap);  // 树形结构BinaryHeap: [5, 1, 3]
}
```

**Rust中数据结构的特点**

​	Rust的数据结构具有以下独特特点：

1. **类型安全**：集合必须指定元素类型，编译时检查
2. **所有权管理**：集合拥有其元素的所有权
3. **泛型支持**：所有集合都是泛型的，可存储任意类型
4. **内存安全**：编译器保证没有悬垂指针和数据竞争

```rust
fn main() {
    // 1. 类型安全
    let numbers: Vec<i32> = vec![1, 2, 3];
    // let mixed = vec![1, "two"];  // 编译错误！类型不匹配
    println!("类型安全的Vec: {:?}", numbers);  // 类型安全的Vec: [1, 2, 3]
    
    // 2. 所有权管理
    let v1 = vec![String::from("hello")];
    let v2 = v1;  // v1的所有权转移给v2
    // println!("{:?}", v1);  // 编译错误！v1已失效
    println!("v2拥有所有权: {:?}", v2);  // v2拥有所有权: ["hello"]
    
    // 3. 泛型支持
    let int_vec: Vec<i32> = vec![1, 2, 3];
    let str_vec: Vec<&str> = vec!["a", "b", "c"];
    let bool_vec: Vec<bool> = vec![true, false];
    println!("泛型Vec<i32>: {:?}", int_vec);  // 泛型Vec<i32>: [1, 2, 3]
    println!("泛型Vec<&str>: {:?}", str_vec);  // 泛型Vec<&str>: ["a", "b", "c"]
    println!("泛型Vec<bool>: {:?}", bool_vec);  // 泛型Vec<bool>: [true, false]
}
```

**所有权对数据结构的影响**

​	所有权是Rust最核心的特性，它深刻影响着数据结构的使用方式。

```rust
fn main() {
    // 集合拥有其元素
    let v = vec![String::from("hello"), String::from("world")];
    println!("集合拥有元素: {:?}", v);  // 集合拥有元素: ["hello", "world"]
    // v离开作用域时，所有String都会被自动清理
    
    // 元素被移入集合
    let s1 = String::from("first");
    let s2 = String::from("second");
    let mut collection = Vec::new();
    collection.push(s1);  // s1的所有权移动到collection
    collection.push(s2);  // s2的所有权移动到collection
    // println!("{}", s1);  // 编译错误！s1已被移动
    println!("集合包含: {:?}", collection);  // 集合包含: ["first", "second"]
    
    // 使用引用避免所有权转移
    let data1 = String::from("借用");
    let data2 = String::from("示例");
    let ref_vec = vec![&data1, &data2];
    println!("借用引用Vec: {:?}", ref_vec);  // 借用引用Vec: ["借用", "示例"]
    println!("原始数据仍可用: {} {}", data1, data2);  // 原始数据仍可用: 借用 示例
}
```

### 1.2 时间复杂度与空间复杂度

**大O表示法**

​	大O表示法是描述算法性能的数学符号，它表示算法执行时间或空间需求与输入规模的关系。理解复杂度对选择合适的数据结构至关重要。

**常见复杂度分级**：

| 复杂度     | 名称     | 示例操作     | 性能评价 | n=1000时的操作次数 |
| ---------- | -------- | ------------ | -------- | ------------------ |
| O(1)       | 常数时间 | 数组索引访问 | 最优     | 1                  |
| O(log n)   | 对数时间 | 二分查找     | 很好     | ~10                |
| O(n)       | 线性时间 | 遍历数组     | 良好     | 1000               |
| O(n log n) | 线性对数 | 快速排序     | 可接受   | ~10000             |
| O(n²)      | 平方时间 | 冒泡排序     | 较差     | 1000000            |
| O(2ⁿ)      | 指数时间 | 递归斐波那契 | 很差     | 天文数字           |

```rust
use std::time::Instant;

fn main() {
    let numbers: Vec<i32> = (0..100000).collect();
    
    // O(1) - 常数时间：Vec索引访问
    let start = Instant::now();
    let element = numbers[50000];  // 直接计算地址，不管Vec多大都是O(1)
    println!("O(1)索引访问: {}，耗时: {:?}", element, start.elapsed());
    // O(1)索引访问: 50000，耗时: ~几纳秒
    
    // O(n) - 线性时间：Vec查找元素
    let start = Instant::now();
    let found = numbers.contains(&99999);  // 需要遍历，最坏O(n)
    println!("O(n)查找: {}，耗时: {:?}", found, start.elapsed());
    // O(n)查找: true，耗时: ~几十微秒
    
    // O(log n) - 对数时间：二分查找（需要有序）
    let start = Instant::now();
    let result = numbers.binary_search(&50000);  // 二分查找
    println!("O(log n)二分查找: {:?}，耗时: {:?}", result, start.elapsed());
    // O(log n)二分查找: Ok(50000)，耗时: ~几百纳秒
}
```

**常见操作的时间复杂度**

```rust
fn main() {
    let mut v = vec![1, 2, 3, 4, 5];
    
    // O(1) 操作
    v.push(6);  // 在末尾添加
    let last = v.pop();  // 删除末尾元素
    let elem = v[2];  // 索引访问
    println!("O(1)操作完成，last={:?}, elem={}", last, elem);
    // O(1)操作完成，last=Some(6), elem=3
    
    // O(n) 操作
    v.insert(0, 0);  // 在开头插入，需要移动所有元素
    v.remove(0);  // 删除开头元素，需要移动所有元素
    let found = v.contains(&3);  // 查找元素，需要遍历
    println!("O(n)操作完成，found={}", found);
    // O(n)操作完成，found=true
    
    // O(n log n) 操作
    let mut to_sort = vec![5, 2, 8, 1, 9];
    to_sort.sort();  // 排序
    println!("O(n log n)排序: {:?}", to_sort);
    // O(n log n)排序: [1, 2, 5, 8, 9]
}
```

**空间复杂度分析**

​	空间复杂度描述算法执行时所需的额外内存空间。

```rust
fn main() {
    let n = 1000;
    
    // O(1) 空间：只使用固定的额外空间
    fn sum_array(arr: &[i32]) -> i32 {
        let mut sum = 0;  // O(1)额外空间
        for &num in arr {
            sum += num;
        }
        sum
    }
    
    let numbers: Vec<i32> = (1..=n).collect();
    let total = sum_array(&numbers);
    println!("O(1)空间求和: {}", total);  // O(1)空间求和: 500500
    
    // O(n) 空间：创建与输入同样大小的额外空间
    let doubled: Vec<i32> = numbers.iter().map(|x| x * 2).collect();
    println!("O(n)空间创建新Vec，大小: {}", doubled.len());
    // O(n)空间创建新Vec，大小: 1000
}
```

**如何选择合适的数据结构**

```rust
fn main() {
    // 场景1：需要频繁按索引访问 -> 使用Vec
    let mut scores = vec![95, 87, 92, 78, 88];
    scores[2] = 90;  // O(1)索引修改
    println!("场景1 - Vec索引访问: {:?}", scores);
    // 场景1 - Vec索引访问: [95, 87, 90, 78, 88]
    
    // 场景2：需要快速查找元素是否存在 -> 使用HashSet
    use std::collections::HashSet;
    let mut unique_ids = HashSet::new();
    unique_ids.insert(101);
    unique_ids.insert(102);
    println!("\n场景2 - HashSet快速查找:");
    println!("  包含101: {}", unique_ids.contains(&101));  // 包含101: true
    println!("  包含999: {}", unique_ids.contains(&999));  // 包含999: false
    
    // 场景3：需要键值对映射 -> 使用HashMap
    use std::collections::HashMap;
    let mut student_scores = HashMap::new();
    student_scores.insert("Alice", 95);
    student_scores.insert("Bob", 87);
    println!("\n场景3 - HashMap键值映射:");
    println!("  Alice的分数: {:?}", student_scores.get("Alice"));
    // Alice的分数: Some(95)
    
    // 场景4：需要有序数据 -> 使用BTreeMap/BTreeSet
    use std::collections::BTreeSet;
    let mut ordered = BTreeSet::new();
    ordered.insert(5);
    ordered.insert(2);
    ordered.insert(8);
    println!("\n场景4 - BTreeSet自动排序: {:?}", ordered);
    // 场景4 - BTreeSet自动排序: {2, 5, 8}
}
```

### 1.3 数据结构与集合的区别

**集合的概念**

​	在Rust中，集合（Collections）是指标准库提供的一组常用数据结构，而数据结构是更广义的概念，包括任何组织数据的方式。

**Rust标准库中的集合**

| 类型          | 分类       | 特点       | 使用场景         |
| ------------- | ---------- | ---------- | ---------------- |
| Vec<T>        | 序列集合   | 可增长数组 | 最常用，顺序存储 |
| VecDeque<T>   | 序列集合   | 双端队列   | 双端操作         |
| LinkedList<T> | 序列集合   | 双向链表   | 很少使用         |
| HashMap<K,V>  | 映射集合   | 哈希表     | 键值对，快速查找 |
| BTreeMap<K,V> | 映射集合   | 有序B树    | 有序键值对       |
| HashSet<T>    | 集合       | 哈希集合   | 去重，快速查找   |
| BTreeSet<T>   | 集合       | 有序集合   | 有序去重         |
| BinaryHeap<T> | 优先级队列 | 最大堆     | 优先级任务       |

```rust
fn main() {
    // 标准集合示例
    use std::collections::*;
    
    let vec_example = vec![1, 2, 3];  // Vec - 最常用
    let mut deque = VecDeque::new();  // VecDeque - 双端队列
    deque.push_back(1);
    deque.push_front(0);
    
    let mut map = HashMap::new();  // HashMap - 键值对
    map.insert("key", "value");
    
    let mut set = HashSet::new();  // HashSet - 集合
    set.insert(1);
    set.insert(1);  // 重复值不会被添加
    
    println!("Vec: {:?}", vec_example);  // Vec: [1, 2, 3]
    println!("VecDeque: {:?}", deque);  // VecDeque: [0, 1]
    println!("HashMap: {:?}", map);  // HashMap: {"key": "value"}
    println!("HashSet: {:?}", set);  // HashSet: {1}
}
```

**自定义数据结构vs标准集合**

```rust
fn main() {
    // 标准集合：直接使用，功能完善
    let mut standard_stack = Vec::new();
    standard_stack.push(1);
    standard_stack.push(2);
    let top = standard_stack.pop();
    println!("标准Vec实现的栈: pop = {:?}", top);  // pop = Some(2)
    
    // 自定义数据结构：可以封装特殊逻辑
    struct Stack<T> {
        items: Vec<T>,
    }
    
    impl<T> Stack<T> {
        fn new() -> Self {
            Stack { items: Vec::new() }
        }
        
        fn push(&mut self, item: T) {
            self.items.push(item);
        }
        
        fn pop(&mut self) -> Option<T> {
            self.items.pop()
        }
        
        fn is_empty(&self) -> bool {
            self.items.is_empty()
        }
    }
    
    let mut custom_stack = Stack::new();
    custom_stack.push(10);
    custom_stack.push(20);
    println!("自定义Stack: pop = {:?}, is_empty = {}", 
             custom_stack.pop(), custom_stack.is_empty());
    // 自定义Stack: pop = Some(20), is_empty = false
}
```

**何时使用何种方式**

| 选择       | 使用场景                   | 优点                 | 缺点               |
| ---------- | -------------------------- | -------------------- | ------------------ |
| 标准集合   | 90%的常规需求              | 开箱即用，性能优化好 | 灵活性较低         |
| 自定义结构 | 特殊业务逻辑，特殊性能需求 | 完全控制，可优化     | 需要自己实现和维护 |

### 1.4 Rust集合的所有权特性

**集合与所有权**

​	集合拥有其元素的所有权，这意味着当集合被销毁时，其元素也会被销毁。

```rust
fn main() {
    // 集合拥有元素
    {
        let v = vec![String::from("hello"), String::from("world")];
        println!("集合内容: {:?}", v);  // 集合内容: ["hello", "world"]
    }  // v离开作用域，所有String被自动清理
    
    // 元素被移入集合
    let s1 = String::from("first");
    let s2 = String::from("second");
    let v = vec![s1, s2];  // s1和s2的所有权移动到v
    // println!("{}", s1);  // 编译错误！s1已被移动
    println!("集合拥有: {:?}", v);  // 集合拥有: ["first", "second"]
    
    // 使用Copy类型不会转移所有权
    let n1 = 10;
    let n2 = 20;
    let nums = vec![n1, n2];  // i32实现了Copy，值被复制
    println!("n1仍可用: {}", n1);  // n1仍可用: 10
    println!("nums: {:?}", nums);  // nums: [10, 20]
}
```

**集合与借用**

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    // 不可变借用
    fn sum(data: &Vec<i32>) -> i32 {
        data.iter().sum()
    }
    
    let total = sum(&v);  // 借用v
    println!("总和: {}", total);  // 总和: 15
    println!("v仍可用: {:?}", v);  // v仍可用: [1, 2, 3, 4, 5]
    
    // 可变借用
    fn double_all(data: &mut Vec<i32>) {
        for item in data.iter_mut() {
            *item *= 2;
        }
    }
    
    let mut v2 = vec![1, 2, 3];
    double_all(&mut v2);  // 可变借用
    println!("修改后: {:?}", v2);  // 修改后: [2, 4, 6]
}
```

**集合的生命周期**

```rust
fn main() {
    // 集合中的引用需要明确生命周期
    let s1 = String::from("hello");
    let s2 = String::from("world");
    
    // 存储引用的Vec
    let ref_vec = vec![&s1, &s2];
    println!("引用Vec: {:?}", ref_vec);  // 引用Vec: ["hello", "world"]
    
    // ref_vec的生命周期不能超过s1和s2
    println!("s1: {}, s2: {}", s1, s2);  // s1: hello, s2: world
    
    // 示例：生命周期问题
    // let r;
    // {
    //     let temp = String::from("temp");
    //     r = vec![&temp];  // 错误！temp的生命周期太短
    // }  // temp在这里被销毁
    // println!("{:?}", r);  // r引用了无效数据
}
```

**集合的移动语义**

```rust
fn main() {
    // 集合的移动
    let v1 = vec![1, 2, 3];
    let v2 = v1;  // v1移动到v2
    // println!("{:?}", v1);  // 错误！v1已移动
    println!("v2: {:?}", v2);  // v2: [1, 2, 3]
    
    // 克隆以保留原集合
    let v3 = vec![4, 5, 6];
    let v4 = v3.clone();  // 克隆v3
    println!("v3: {:?}", v3);  // v3: [4, 5, 6]
    println!("v4: {:?}", v4);  // v4: [4, 5, 6]
    
    // 函数返回移动所有权
    fn create_vec() -> Vec<i32> {
        vec![7, 8, 9]
    }
    
    let v5 = create_vec();  // 所有权从函数移动到v5
    println!("v5: {:?}", v5);  // v5: [7, 8, 9]
}
```

---

## 二、动态数组（Vec<T>）

### 2.1 Vec基础概念

**Vec的定义与创建**

​	Vec<T>（vector）是Rust中最常用的集合类型，它是一个可增长的动态数组。Vec在堆上分配内存，可以在运行时动态调整大小。

```rust
fn main() {
    // 创建Vec的多种方式
    
    // 1. 使用new()创建空向量
    let v1: Vec<i32> = Vec::new();
    println!("1. 空Vec: {:?}, 长度: {}", v1, v1.len());
    // 1. 空Vec: [], 长度: 0
    
    // 2. 使用vec!宏创建并初始化
    let v2 = vec![1, 2, 3, 4, 5];
    println!("2. vec!宏: {:?}, 长度: {}", v2, v2.len());
    // 2. vec!宏: [1, 2, 3, 4, 5], 长度: 5
    
    // 3. 创建指定初始值的Vec
    let v3 = vec![0; 5];  // 5个0
    println!("3. 重复值: {:?}", v3);
    // 3. 重复值: [0, 0, 0, 0, 0]
    
    // 4. 从ter收集
    let v4: Vec<i32> = (1..=5).collect();
    println!("4. 从迭代器收集: {:?}", v4);
    // 4. 从迭代器收集: [1, 2, 3, 4, 5]
}
```

**Vec的内存布局**

Vec由三部分组成：指向堆上数据的指针、容量（capacity）和长度（length）。

```rust
fn main() {
    let mut v = Vec::with_capacity(10);
    println!("=== Vec的内存结构 ===");
    println!("初始状态: len={}, capacity={}", v.len(), v.capacity());
    // 初始状态: len=0, capacity=10
    
    // 添加元素
    for i in 1..=5 {
        v.push(i);
    }
    println!("添加5个元素后: len={}, capacity={}", v.len(), v.capacity());
    // 添加5个元素后: len=5, capacity=10
    
    // 继续添加超过容量
    for i in 6..=15 {
        v.push(i);
    }
    println!("添加15个元素后: len={}, capacity={}", v.len(), v.capacity());
    // 添加15个元素后: len=15, capacity=20
    
    println!("\n内存布局说明：");
    println!("- 栈上存储：指针(8字节) + len(8字节) + capacity(8字节) = 24字节");
    println!("- 堆上存储：实际元素数据");
}
```

**Vec与数组的区别**

| 特性     | Vec<T>           | 数组[T; N]        |
| -------- | ---------------- | ----------------- |
| 大小     | 运行时可变       | 编译时固定        |
| 存储位置 | 堆               | 栈（小数组）/静态 |
| 性能     | 稍慢（间接访问） | 更快（直接访问）  |
| 灵活性   | 可增长/缩小      | 固定大小          |
| 使用场景 | 大多数情况       | 大小确定且较小    |

```rust
fn main() {
    // Vec - 动态数组
    let mut vec = Vec::new();
    vec.push(1);
    vec.push(2);
    vec.push(3);
    println!("Vec: {:?}, 可动态增长", vec);
    // Vec: [1, 2, 3], 可动态增长
    
    // 数组 - 静态数组
    let arr = [1, 2, 3, 4, 5];
    // arr.push(6);  // 错误！数组不能添加元素
    println!("数组: {:?}, 大小固定", arr);
    // 数组: [1, 2, 3, 4, 5], 大小固定
    
    // Vec与数组的转换
    let from_arr = arr.to_vec();  // 数组转Vec
    println!("数组转Vec: {:?}", from_arr);
    // 数组转Vec: [1, 2, 3, 4, 5]
}
```

**Vec的容量与长度**

```rust
fn main() {
    let mut v = Vec::new();
    
    println!("=== 容量 vs 长度 ===");
    println!("初始: len={}, capacity={}", v.len(), v.capacity());
    // 初始: len=0, capacity=0
    
    v.push(1);
    println!("添加1个: len={}, capacity={}", v.len(), v.capacity());
    // 添加1个: len=1, capacity=4
    
    v.push(2);
    v.push(3);
    v.push(4);
    println!("添加4个: len={}, capacity={}", v.len(), v.capacity());
    // 添加4个: len=4, capacity=4
    
    v.push(5);  // 超出容量，会重新分配
    println!("添加5个: len={}, capacity={}", v.len(), v.capacity());
    // 添加5个: len=5, capacity=8
    
    println!("\n说明：");
    println!("- len: 实际元素数量");
    println!("- capacity: 已分配的存储空间，通常按两倍增长");
}
```

### 2.2 Vec的创建方式

**使用new创建**

```rust
fn main() {
    // 1. Vec::new() - 创建空Vec
    let mut v1: Vec<i32> = Vec::new();  // 需要类型注释
    v1.push(1);
    v1.push(2);
    println!("Vec::new(): {:?}", v1);  // Vec::new(): [1, 2]
    
    // 2. 也可以让编译器推导类型
    let mut v2 = Vec::new();
    v2.push("hello");  // 编译器推导出Vec<&str>
    v2.push("world");
    println!("类型推导: {:?}", v2);  // 类型推导: ["hello", "world"]
}
```

**使用宏vec!创建**

```rust
fn main() {
    // 1. 直接列举元素
    let v1 = vec![1, 2, 3, 4, 5];
    println!("vec![1,2,3...]: {:?}", v1);  // vec![1,2,3...]: [1, 2, 3, 4, 5]
    
    // 2. 重复的元素
    let v2 = vec![0; 10];  // 10个0
    println!("vec![0; 10]: {:?}", v2);
    // vec![0; 10]: [0, 0, 0, 0, 0, 0, 0, 0, 0, 0]
    
    let v3 = vec!["hello"; 3];  // 3个"hello"
    println!("vec![\"hello\"; 3]: {:?}", v3);
    // vec!["hello"; 3]: ["hello", "hello", "hello"]
}
```

**使用with_capacity预分配**

​	预分配能避免多次内存重新分配，提高性能。

```rust
fn main() {
    // 不预分配 - 会多次重新分配
    let mut v1 = Vec::new();
    println!("初始 capacity: {}", v1.capacity());  // 初始 capacity: 0
    for i in 0..10 {
        v1.push(i);
    }
    println!("添加10个后 capacity: {}", v1.capacity());
    // 添加10个后 capacity: 16
    
    // 预分配 - 一次分配足够空间
    let mut v2 = Vec::with_capacity(10);
    println!("\nwith_capacity(10): {}", v2.capacity());
    // with_capacity(10): 10
    for i in 0..10 {
        v2.push(i);
    }
    println!("添加10个后 capacity: {}", v2.capacity());
    // 添加10个后 capacity: 10
}
```

**从其他集合转换**

```rust
fn main() {
    // 1. 从数组转换
    let arr = [1, 2, 3, 4, 5];
    let v1 = arr.to_vec();
    println!("从数组转换: {:?}", v1);  // 从数组转换: [1, 2, 3, 4, 5]
    
    // 2. 从迭代器收集
    let v2: Vec<i32> = (1..=5).collect();
    println!("从迭代器: {:?}", v2);  // 从迭代器: [1, 2, 3, 4, 5]
    
    // 3. 从字符串分割
    let words: Vec<&str> = "hello world rust".split_whitespace().collect();
    println!("分割字符串: {:?}", words);
    // 分割字符串: ["hello", "world", "rust"]
    
    // 4. 从另一个Vec克隆
    let v3 = vec![10, 20, 30];
    let v4 = v3.clone();
    println!("克隆Vec: v3={:?}, v4={:?}", v3, v4);
    // 克隆Vec: v3=[10, 20, 30], v4=[10, 20, 30]
}
```

### 2.3 Vec的基本操作

**添加元素（push、insert）**

```rust
fn main() {
    let mut v = vec![1, 2, 3];
    
    // push - 在末尾添加，O(1)
    v.push(4);
    v.push(5);
    println!("push后: {:?}", v);  // push后: [1, 2, 3, 4, 5]
    
    // insert - 在指定位置插入，O(n)
    v.insert(0, 0);  // 在索引0处插入0
    println!("insert(0, 0)后: {:?}", v);  // insert(0, 0)后: [0, 1, 2, 3, 4, 5]
    
    v.insert(3, 99);  // 在索引3处插入99
    println!("insert(3, 99)后: {:?}", v);
    // insert(3, 99)后: [0, 1, 2, 99, 3, 4, 5]
}
```

**删除元素（pop、remove、clear）**

```rust
fn main() {
    let mut v = vec![1, 2, 3, 4, 5];
    
    // pop - 删除并返回末尾元素，O(1)
    let last = v.pop();
    println!("pop返回: {:?}, v={:?}", last, v);
    // pop返回: Some(5), v=[1, 2, 3, 4]
    
    // remove - 删除指定位置的元素，O(n)
    let removed = v.remove(1);  // 删除索引1处的元素
    println!("remove(1)返回: {}, v={:?}", removed, v);
    // remove(1)返回: 2, v=[1, 3, 4]
    
    // clear - 清空所有元素
    v.clear();
    println!("clear后: {:?}, len={}", v, v.len());
    // clear后: [], len=0
    
    // 空Vec pop返回None
    let empty_pop = v.pop();
    println!("空Vec pop: {:?}", empty_pop);  // 空Vec pop: None
}
```

**访问元素（索引、get）**

```rust
fn main() {
    let v = vec![10, 20, 30, 40, 50];
    
    // 索引访问 - 直接访问，越界会panic
    let third = v[2];
    println!("索引访问 v[2]: {}", third);  // 索引访问 v[2]: 30
    
    // let invalid = v[10];  // panic! index out of bounds
    
    // get方法 - 返回Option，更安全
    match v.get(2) {
        Some(value) => println!("get(2): {}", value),  // get(2): 30
        None => println!("get(2): 索引越界"),
    }
    
    match v.get(10) {
        Some(value) => println!("get(10): {}", value),
        None => println!("get(10): 索引越界"),  // get(10): 索引越界
    }
    
    // first和last方法
    println!("first: {:?}", v.first());  // first: Some(10)
    println!("last: {:?}", v.last());  // last: Some(50)
}
```

**修改元素**

```rust
fn main() {
    let mut v = vec![1, 2, 3, 4, 5];
    
    // 通过索引修改
    v[0] = 10;
    println!("修改v[0]: {:?}", v);  // 修改v[0]: [10, 2, 3, 4, 5]
    
    // 通过get_mut修改
    if let Some(elem) = v.get_mut(2) {
        *elem = 30;
    }
    println!("get_mut修改v[2]: {:?}", v);
    // get_mut修改v[2]: [10, 2, 30, 4, 5]
    
    // 批量修改
    for item in &mut v {
        *item *= 2;
    }
    println!("批量*2: {:?}", v);  // 批量*2: [20, 4, 60, 8, 10]
}
```

### 2.4 Vec的遍历

**for循环遍历**

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    // 1. 不可变借用遍历
    println!("不可变遍历：");
    for item in &v {
        print!("{} ", item);
    }
    println!();  // 1 2 3 4 5
    
    // 2. 可变借用遍历
    let mut v2 = vec![1, 2, 3];
    println!("\n可变遍历：");
    for item in &mut v2 {
        *item *= 2;
    }
    println!("{:?}", v2);  // [2, 4, 6]
    
    // 3. 获取所有权的遍历
    let v3 = vec![String::from("hello"), String::from("world")];
    println!("\n所有权遍历：");
    for item in v3 {
        println!("{}", item);  // hello  world
    }
    // println!("{:?}", v3);  // 错误！v3已被移动
}
```

**迭代器遍历**

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    // iter() - 不可变引用迭代器
    println!("iter():");
    for item in v.iter() {
        print!("{} ", item);
    }
    println!();  // 1 2 3 4 5
    
    // iter_mut() - 可变引用迭代器
    let mut v2 = vec![1, 2, 3];
    println!("\niter_mut():");
    for item in v2.iter_mut() {
        *item += 10;
    }
    println!("{:?}", v2);  // [11, 12, 13]
    
    // into_iter() - 消耗所有权的迭代器
    let v3 = vec![1, 2, 3];
    println!("\ninto_iter():");
    for item in v3.into_iter() {
        print!("{} ", item);
    }
    println!();  // 1 2 3
    // println!("{:?}", v3);  // 错误！v3已被消耗
}
```

**带索引遍历**

```rust
fn main() {
    let v = vec!["a", "b", "c", "d"];
    
    // enumerate - 同时获取索引和值
    println!("带索引遍历：");
    for (index, value) in v.iter().enumerate() {
        println!("  v[{}] = {}", index, value);
    }
    // v[0] = a
    // v[1] = b
    // v[2] = c
    // v[3] = d
}
```

### 2.5 Vec的切片操作

**切片的创建**

切片（slice）是Vec的一个视图，类型为`&[T]`。

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5, 6, 7, 8];
    
    // 完整切片
    let all: &[i32] = &v[..];
    println!("完整切片: {:?}", all);  // 完整切片: [1, 2, 3, 4, 5, 6, 7, 8]
    
    // 部分切片
    let slice1 = &v[1..4];  // 索引1到3（不含4）
    println!("&v[1..4]: {:?}", slice1);  // &v[1..4]: [2, 3, 4]
    
    let slice2 = &v[..3];  // 从开头到2
    println!("&v[..3]: {:?}", slice2);  // &v[..3]: [1, 2, 3]
    
    let slice3 = &v[5..];  // 从5到末尾
    println!("&v[5..]: {:?}", slice3);  // &v[5..]: [6, 7, 8]
    
    let slice4 = &v[2..=5];  // 索引2到5（含5）
    println!("&v[2..=5]: {:?}", slice4);  // &v[2..=5]: [3, 4, 5, 6]
}
```

**切片的借用**

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    // 不可变借用切片
    fn print_slice(slice: &[i32]) {
        println!("slice: {:?}", slice);
    }
    
    print_slice(&v);  // slice: [1, 2, 3, 4, 5]
    print_slice(&v[1..3]);  // slice: [2, 3]
    
    // 可变借用切片
    fn double_slice(slice: &mut [i32]) {
        for item in slice {
            *item *= 2;
        }
    }
    
    let mut v2 = vec![1, 2, 3, 4];
    double_slice(&mut v2[1..3]);  // 只修改中间部分
    println!("double_slice后: {:?}", v2);  // double_slice后: [1, 4, 6, 4]
}
```

**切片与Vec的转换**

```rust
fn main() {
    // 切片转Vec
    let slice = &[1, 2, 3, 4, 5];
    let v = slice.to_vec();  // 复制数据
    println!("slice.to_vec(): {:?}", v);  // slice.to_vec(): [1, 2, 3, 4, 5]
    
    // Vec转切片（借用）
    let v2 = vec![10, 20, 30];
    let slice2: &[i32] = &v2;  // 自动解引用
    println!("Vec转切片: {:?}", slice2);  // Vec转切片: [10, 20, 30]
    
    // Vec的as_slice方法
    let v3 = vec![100, 200, 300];
    let slice3 = v3.as_slice();
    println!("as_slice(): {:?}", slice3);  // as_slice(): [100, 200, 300]
}
```

### 2.6 Vec的高级操作

**排序（sort、sort_by）**

```rust
fn main() {
    // sort - 默认升序
    let mut v1 = vec![5, 2, 8, 1, 9, 3];
    v1.sort();
    println!("sort升序: {:?}", v1);  // sort升序: [1, 2, 3, 5, 8, 9]
    
    // sort_by - 自定义排序
    let mut v2 = vec![5, 2, 8, 1, 9, 3];
    v2.sort_by(|a, b| b.cmp(a));  // 降序
    println!("sort_by降序: {:?}", v2);  // sort_by降序: [9, 8, 5, 3, 2, 1]
    
    // sort_by_key - 按键排序
    let mut v3 = vec!["apple", "zoo", "cat", "dog"];
    v3.sort_by_key(|s| s.len());  // 按长度排序
    println!("sort_by_key(长度): {:?}", v3);
    // sort_by_key(长度): ["zoo", "cat", "dog", "apple"]
}
```

**去重（dedup）、反转（reverse）**

```rust
fn main() {
    // dedup - 去除连续重复元素
    let mut v1 = vec![1, 1, 2, 2, 2, 3, 3, 4];
    v1.dedup();
    println!("dedup: {:?}", v1);  // dedup: [1, 2, 3, 4]
    
    // 完整去重（需要先排序）
    let mut v2 = vec![3, 1, 2, 1, 3, 2];
    v2.sort();
    v2.dedup();
    println!("完整去重: {:?}", v2);  // 完整去重: [1, 2, 3]
    
    // reverse - 反转
    let mut v3 = vec![1, 2, 3, 4, 5];
    v3.reverse();
    println!("reverse: {:?}", v3);  // reverse: [5, 4, 3, 2, 1]
}
```

**连接（append、extend）**

```rust
fn main() {
    // append - 移动另一个Vec的所有元素
    let mut v1 = vec![1, 2, 3];
    let mut v2 = vec![4, 5, 6];
    v1.append(&mut v2);
    println!("append后 v1: {:?}", v1);  // append后 v1: [1, 2, 3, 4, 5, 6]
    println!("append后 v2: {:?}", v2);  // append后 v2: []
    
    // extend - 从迭代器添加元素
    let mut v3 = vec![1, 2, 3];
    v3.extend(vec![4, 5, 6]);
    println!("extend: {:?}", v3);  // extend: [1, 2, 3, 4, 5, 6]
    
    let mut v4 = vec![10];
    v4.extend([20, 30, 40]);
    println!("extend数组: {:?}", v4);  // extend数组: [10, 20, 30, 40]
}
```

**分割（split、split_at）**

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5, 6];
    
    // split - 按条件分割
    let parts: Vec<&[i32]> = v.split(|x| x % 2 == 0).collect();
    println!("split(偶数): {:?}", parts);
    // split(偶数): [[1], [3], [5], []]
    
    // split_at - 在指定位置分割
    let (left, right) = v.split_at(3);
    println!("split_at(3): left={:?}, right={:?}", left, right);
    // split_at(3): left=[1, 2, 3], right=[4, 5, 6]
    
    // split_off - 分离后半部分
    let mut v2 = vec![1, 2, 3, 4, 5];
    let v3 = v2.split_off(3);
    println!("split_off(3): v2={:?}, v3={:?}", v2, v3);
    // split_off(3): v2=[1, 2, 3], v3=[4, 5]
}
```

### 2.7 Vec的性能特点

**时间复杂度分析**

| 操作      | 时间复杂度 | 说明                 |
| --------- | ---------- | -------------------- |
| push      | O(1)*      | 平均常数，扩容时O(n) |
| pop       | O(1)       | 直接删除末尾         |
| insert(0) | O(n)       | 需移动所有元素       |
| remove(0) | O(n)       | 需移动所有元素       |
| v[i]      | O(1)       | 直接索引             |
| get(i)    | O(1)       | 直接索引             |
| contains  | O(n)       | 需遍历               |
| sort      | O(n log n) | 快速排序             |

```rust
use std::time::Instant;

fn main() {
    let n = 100_000;
    
    // O(1) - push操作
    let mut v1 = Vec::with_capacity(n);
    let start = Instant::now();
    for i in 0..n {
        v1.push(i);
    }
    println!("push {} 次: {:?}", n, start.elapsed());
    // push 100000 次: ~1-2ms
    
    // O(n) - insert(0)操作
    let mut v2 = vec![];
    let start = Instant::now();
    for i in 0..1000 {
        v2.insert(0, i);  // 每次都要移动所有元素
    }
    println!("insert(0) 1000 次: {:?}", start.elapsed());
    // insert(0) 1000 次: ~几百微秒
}
```

**内存分配策略**

Vec的容量增长通常按两倍增长，以减少重新分配次数。

```rust
fn main() {
    let mut v = Vec::new();
    
    println!("=== 容量增长过程 ===");
    for i in 1..=20 {
        v.push(i);
        if i <= 10 || i % 5 == 0 {
            println!("push {} 个: cap={}", i, v.capacity());
        }
    }
    // push 1 个: cap=4
    // push 2 个: cap=4
    // ...
    // push 5 个: cap=8
    // push 10 个: cap=16
    // push 15 个: cap=16
    // push 20 个: cap=32
}
```

**性能优化技巧**

```rust
use std::time::Instant;

fn main() {
    let n = 10_000;
    
    // 1. 预分配容量
    let start = Instant::now();
    let mut v1 = Vec::new();
    for i in 0..n {
        v1.push(i);
    }
    let time1 = start.elapsed();
    
    let start = Instant::now();
    let mut v2 = Vec::with_capacity(n);
    for i in 0..n {
        v2.push(i);
    }
    let time2 = start.elapsed();
    
    println!("\u4e0d预分配: {:?}", time1);
    println!("预分配:   {:?}", time2);
    println!("性能提升: {:.2}x", time1.as_nanos() as f64 / time2.as_nanos() as f64);
    
    // 2. 避免不必要的克隆
    let data = vec![1, 2, 3, 4, 5];
    
    // 不好：克隆
    fn process_bad(v: Vec<i32>) -> i32 {
        v.iter().sum()
    }
    let result1 = process_bad(data.clone());  // 需要克隆
    
    // 好：借用
    fn process_good(v: &[i32]) -> i32 {
        v.iter().sum()
    }
    let result2 = process_good(&data);  // 不需要克隆
    
    println!("\n结果: {} == {}", result1, result2);  // 结果: 15 == 15
}
```

---

## 三、字符串（String）

### 3.1 String基础

**String的定义**

String是Rust中的可增长、拥有所有权的UTF-8编码字符串。它存储在堆上，类似Vec<u8>，但保证内容是合法的UTF-8。

```rust
fn main() {
    // 创建String
    let s1 = String::new();  // 空字符串
    let s2 = String::from("hello");  // 从字面量创建
    let s3 = "world".to_string();  // 从&str转换
    
    println!("s1: '{}' (空: {})", s1, s1.is_empty());  // s1: '' (空: true)
    println!("s2: '{}'", s2);  // s2: 'hello'
    println!("s3: '{}'", s3);  // s3: 'world'
}
```

**String与&str的区别**

| 特性     | String              | &str           |
| -------- | ------------------- | -------------- |
| 所有权   | 拥有                | 借用/引用      |
| 可变性   | 可变                | 不可变         |
| 存储位置 | 堆                  | 任意位置       |
| 大小     | 可增长              | 固定           |
| 用途     | 需要修改/拥有字符串 | 只读访问字符串 |

```rust
fn main() {
    // String - 拥有所有权，可变
    let mut s1 = String::from("hello");
    s1.push_str(" world");  // 可以修改
    println!("String: {}", s1);  // String: hello world
    
    // &str - 字符串切片，不可变
    let s2: &str = "hello";
    // s2.push_str(" world");  // 错误！&str不可变
    println!("&str: {}", s2);  // &str: hello
    
    // String可以借用为&str
    let s3 = String::from("中文");
    let s3_str: &str = &s3;  // String借用为&str
    println!("String借用为&str: {}", s3_str);  // String借用为&str: 中文
    
    // 函数参数通常使用&str，更灵活
    fn print_str(s: &str) {
        println!("  {}", s);
    }
    
    print_str("literal");  // 字面量
    print_str(&s1);  // String引用
    print_str(s2);  // &str
}
```

**UTF-8编码**

Rust的String是UTF-8编码，一个字符可能占用1-4个字节。

```rust
fn main() {
    let s1 = String::from("hello");  // 英文，每个字符字节
    let s2 = String::from("你好");  // 中文，每个字符3字节
    let s3 = String::from("🚀");  // emoji，4字节
    
    println!("=== UTF-8编码 ===");
    println!("'{}': {} 个字符, {} 个字节", s1, s1.chars().count(), s1.len());
    // 'hello': 5 个字符, 5 个字节
    
    println!("'{}': {} 个字符, {} 个字节", s2, s2.chars().count(), s2.len());
    // '你好': 2 个字符, 6 个字节
    
    println!("'{}': {} 个字符, {} 个字节", s3, s3.chars().count(), s3.len());
    // '🚀': 1 个字符, 4 个字节
}
```

**String的内存表示**

String内部实际上Vec<u8>，包含指针、长度和容量。

```rust
fn main() {
    let mut s = String::with_capacity(10);
    println!("=== String内存结构 ===");
    println!("初始: len={}, capacity={}", s.len(), s.capacity());
    // 初始: len=0, capacity=10
    
    s.push_str("hello");
    println!("'hello': len={}, capacity={}", s.len(), s.capacity());
    // 'hello': len=5, capacity=10
    
    s.push_str("中文");  // 中文字笖码字节
    println!("'hello中文': len={}, capacity={}", s.len(), s.capacity());
    // 'hello中文': len=11, capacity=20
}
```

### 3.2 String的创建

```rust
fn main() {
    // 1. String::new() - 空字符串
    let s1 = String::new();
    println!("1. String::new(): '{}'", s1);  // 1. String::new(): ''
    
    // 2. String::from() - 从字面量
    let s2 = String::from("hello world");
    println!("2. String::from(): '{}'", s2);  // 2. String::from(): 'hello world'
    
    // 3. to_string() - 从&str转换
    let s3 = "rust language".to_string();
    println!("3. to_string(): '{}'", s3);  // 3. to_string(): 'rust language'
    
    // 4. String::with_capacity() - 预分配
    let s4 = String::with_capacity(20);
    println!("4. with_capacity(20): len={}, cap={}", s4.len(), s4.capacity());
    // 4. with_capacity(20): len=0, cap=20
    
    // 5. format!宏 - 格式化创建
    let name = "Alice";
    let age = 25;
    let s5 = format!("{} is {} years old", name, age);
    println!("5. format!: '{}'", s5);  // 5. format!: 'Alice is 25 years old'
}
```

### 3.3 String的基本操作

**追加（push、push_str）**

```rust
fn main() {
    let mut s = String::from("hello");
    
    // push - 添加单个字符
    s.push(' ');
    s.push('w');
    println!("push后: '{}'", s);  // push后: 'hello w'
    
    // push_str - 添加字符串切片
    s.push_str("orld");
    println!("push_str后: '{}'", s);  // push_str后: 'hello world'
    
    // push中文字符
    s.push('！');  // 中文感叹号
    s.push_str("你好");
    println!("添加中文: '{}'", s);  // 添加中文: 'hello world！你好'
}
```

**插入（insert、insert_str）**

```rust
fn main() {
    let mut s = String::from("hello world");
    
    // insert - 在指定字节位置插入字符
    s.insert(5, ',');  // 在第5个字节后插入
    println!("insert(5, ','): '{}'", s);  // insert(5, ','): 'hello, world'
    
    // insert_str - 插入字符串
    s.insert_str(0, "Hi, ");
    println!("insert_str(0, ...): '{}'", s);
    // insert_str(0, ...): 'Hi, hello, world'
}
```

**删除（pop、remove、clear、truncate）**

```rust
fn main() {
    // pop - 删除并返回最后一个字符
    let mut s1 = String::from("hello");
    let ch = s1.pop();
    println!("pop: ch={:?}, s='{}'", ch, s1);  // pop: ch=Some('o'), s='hell'
    
    // remove - 删除指定位置的字符
    let mut s2 = String::from("hello");
    let ch2 = s2.remove(1);  // 删除索引1处的字符
    println!("remove(1): ch={}, s='{}'", ch2, s2);  // remove(1): ch=e, s='hllo'
    
    // clear - 清空字符串
    let mut s3 = String::from("hello");
    s3.clear();
    println!("clear: s='{}', is_empty={}", s3, s3.is_empty());
    // clear: s='', is_empty=true
    
    // truncate - 截断到指定长度
    let mut s4 = String::from("hello world");
    s4.truncate(5);  // 保留前5个字节
    println!("truncate(5): '{}'", s4);  // truncate(5): 'hello'
}
```

**替换（replace、replace_range）**

```rust
fn main() {
    // replace - 替换所有匹配项
    let s1 = String::from("I like cats. Cats are cute.");
    let s2 = s1.replace("cats", "dogs");
    let s3 = s1.replace("Cats", "Dogs");  // 区分大小写
    println!("replace 'cats': '{}'", s2);
    // replace 'cats': 'I like dogs. Cats are cute.'
    println!("replace 'Cats': '{}'", s3);
    // replace 'Cats': 'I like cats. Dogs are cute.'
    
    // replacen - 替换前n个匹配项
    let s4 = "aaaa".to_string();
    let s5 = s4.replacen('a', "b", 2);
    println!("replacen(a, b, 2): '{}'", s5);  // replacen(a, b, 2): 'bbaa'
    
    // replace_range - 替换指定范围
    let mut s6 = String::from("hello world");
    s6.replace_range(6.., "Rust");
    println!("replace_range(6.., Rust): '{}'", s6);
    // replace_range(6.., Rust): 'hello Rust'
}
```

### 3.4 String的拼接

**使用+运算符**

```rust
fn main() {
    // + 运算符 - 移动左操作数，借用右操作数
    let s1 = String::from("hello");
    let s2 = String::from(" world");
    let s3 = s1 + &s2;  // s1被移动，s2被借用
    // println!("{}", s1);  // 错误！s1已被移动
    println!("s2: {}", s2);  // s2: world
    println!("s3: {}", s3);  // s3: hello world
    
    // 连续拼接
    let s4 = String::from("a");
    let s5 = String::from("b");
    let s6 = String::from("c");
    let result = s4 + &s5 + &s6;
    println!("连续拼接: {}", result);  // 连续拼接: abc
}
```

**使用format!宏**

format!宏不会获取所有权，更灵活。

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = String::from("world");
    
    // format! - 不获取所有权
    let s3 = format!("{} {}", s1, s2);
    println!("format!: {}", s3);  // format!: hello world
    println!("s1仍可用: {}", s1);  // s1仍可用: hello
    println!("s2仍可用: {}", s2);  // s2仍可用: world
    
    // 复杂格式化
    let name = "Alice";
    let age = 25;
    let city = "Beijing";
    let info = format!("{} is {} years old and lives in {}", name, age, city);
    println!("\n{}", info);
    // Alice is 25 years old and lives in Beijing
}
```

**使用push_str方法**

```rust
fn main() {
    let mut s = String::from("hello");
    
    // push_str - 直接修改，不创建新字符串
    s.push_str(" world");
    s.push_str("!");
    println!("push_str: {}", s);  // push_str: hello world!
}
```

**性能对比**

```rust
use std::time::Instant;

fn main() {
    let n = 10000;
    let word = "test";
    
    // 方法1: 使用 +
    let start = Instant::now();
    let mut s1 = String::new();
    for _ in 0..n {
        s1 = s1 + word;  // 每次都创建新String
    }
    let time1 = start.elapsed();
    
    // 方法2: 使用 push_str
    let start = Instant::now();
    let mut s2 = String::new();
    for _ in 0..n {
        s2.push_str(word);  // 直接修改
    }
    let time2 = start.elapsed();
    
    println!("+ 运算符: {:?}", time1);
    println!("push_str:  {:?}", time2);
    println!("push_str快了 {:.2}x", time1.as_nanos() as f64 / time2.as_nanos() as f64);
}
```

### 3.5 String的遍历

**按字节遍历（bytes）**

```rust
fn main() {
    let s = String::from("hello中文");
    
    println!("=== 按字节遍历 ===");
    for (i, byte) in s.bytes().enumerate() {
        print!("{}:{:3} ", i, byte);
        if (i + 1) % 5 == 0 {
            println!();
        }
    }
    println!();
    // 0:104 1:101 2:108 3:108 4:111
    // 5:228 6:184 7:173 8:230 9:150
    // 10:135
}
```

**按字符遍历（chars）**

```rust
fn main() {
    let s = String::from("hello世界🚀");
    
    println!("=== 按字符遍历 ===");
    for (i, ch) in s.chars().enumerate() {
        println!("{}: '{}' (Unicode: U+{:04X})", i, ch, ch as u32);
    }
    // 0: 'h' (Unicode: U+0068)
    // 1: 'e' (Unicode: U+0065)
    // 2: 'l' (Unicode: U+006C)
    // 3: 'l' (Unicode: U+006C)
    // 4: 'o' (Unicode: U+006F)
    // 5: '世' (Unicode: U+4E16)
    // 6: '界' (Unicode: U+754C)
    // 7: '🚀' (Unicode: U+1F680)
}
```

**切片访问注意事项**

```rust
fn main() {
    let s = String::from("你好世界");
    
    // 安全的切片 - 在字符边界
    let slice1 = &s[0..3];  // '你' = 3字节
    println!("安全切片: {}", slice1);  // 安全切片: 你
    
    let slice2 = &s[0..6];  // '你好' = 6字节
    println!("安全切片: {}", slice2);  // 安全切片: 你好
    
    // 危险的切片 - 不在字符边界
    // let bad_slice = &s[0..2];  // panic! 不是字符边界
    
    // 安全的做法：使用chars()
    let chars: Vec<char> = s.chars().collect();
    println!("\n安全获取字符:");
    println!("  第1个字符: {}", chars[0]);  // 第1个字符: 你
    println!("  第2个字符: {}", chars[1]);  // 第2个字符: 好
}
```

### 3.6 String与切片

**&str切片**

```rust
fn main() {
    let s = String::from("hello world");
    
    // 创建切片
    let hello = &s[0..5];
    let world = &s[6..11];
    println!("hello: {}", hello);  // hello: hello
    println!("world: {}", world);  // world: world
    
    // 完整切片
    let full: &str = &s[..];
    println!("full: {}", full);  // full: hello world
    
    // 字面量就是&str
    let literal: &str = "literal string";
    println!("literal: {}", literal);  // literal: literal string
}
```

**字符边界问题**

```rust
fn main() {
    let s = String::from("中文字符串");
    println!("字符串: '{}', 字节数: {}", s, s.len());
    // 字符串: '中文字符串', 字节数: 15
    
    // 每个中文字符占3字节
    println!("\n每个字符的字节范围:");
    let chars: Vec<(usize, char)> = s.char_indices().collect();
    for (idx, ch) in chars {
        println!("  '{}' 在字节 {}", ch, idx);
    }
    // '中' 在字节 0
    // '文' 在字节 3
    // '字' 在字节 6
    // '符' 在字节 9
    // '串' 在字节 12
}
```

**安全的切片操作**

```rust
fn main() {
    let s = String::from("hello世界");
    
    // 使用char_indices找字符边界
    let indices: Vec<usize> = s.char_indices().map(|(i, _)| i).collect();
    println!("字符边界: {:?}", indices);
    // 字符边界: [0, 1, 2, 3, 4, 5, 8]
    
    // 安全切片
    if indices.len() >= 6 {
        let slice = &s[indices[5]..indices[6]];
        println!("第6个字符: {}", slice);  // 第6个字符: 世
    }
}
```

### 3.7 字符串的高级操作

**查找（find、contains、starts_with）**

```rust
fn main() {
    let s = String::from("hello world, welcome to Rust");
    
    // find - 查找子串的位置
    match s.find("world") {
        Some(pos) => println!("find 'world' at: {}", pos),  // find 'world' at: 6
        None => println!("not found"),
    }
    
    // contains - 判断是否包含
    println!("contains 'Rust': {}", s.contains("Rust"));  // contains 'Rust': true
    println!("contains 'Python': {}", s.contains("Python"));  // contains 'Python': false
    
    // starts_with / ends_with
    println!("starts_with 'hello': {}", s.starts_with("hello"));
    // starts_with 'hello': true
    println!("ends_with 'Rust': {}", s.ends_with("Rust"));
    // ends_with 'Rust': true
}
```

**分割（split、split_whitespace、lines）**

```rust
fn main() {
    // split - 按分隔符分割
    let s1 = "apple,banana,orange";
    let fruits: Vec<&str> = s1.split(',').collect();
    println!("split(','):{:?}", fruits);
    // split(','): ["apple", "banana", "orange"]
    
    // split_whitespace - 按空白分割
    let s2 = "hello   world  rust";
    let words: Vec<&str> = s2.split_whitespace().collect();
    println!("split_whitespace: {:?}", words);
    // split_whitespace: ["hello", "world", "rust"]
    
    // lines - 按行分割
    let s3 = "line1\nline2\nline3";
    println!("lines:");
    for (i, line) in s3.lines().enumerate() {
        println!("  {}: {}", i, line);
    }
    // 0: line1
    // 1: line2
    // 2: line3
}
```

**修剪（trim、trim_start、trim_end）**

```rust
fn main() {
    let s = "  hello world  ";
    
    // trim - 移除两端空白
    println!("trim: '{}'", s.trim());  // trim: 'hello world'
    
    // trim_start - 移除开头空白
    println!("trim_start: '{}'", s.trim_start());  // trim_start: 'hello world  '
    
    // trim_end - 移除末尾空白
    println!("trim_end: '{}'", s.trim_end());  // trim_end: '  hello world'
    
    // trim_matches - 移除匹配的字符
    let s2 = "###hello###";
    println!("trim_matches('#'): '{}'", s2.trim_matches('#'));
    // trim_matches('#'): 'hello'
}
```

**大小写转换**

```rust
fn main() {
    let s = String::from("Hello World");
    
    // to_lowercase - 转小写
    let lower = s.to_lowercase();
    println!("to_lowercase: {}", lower);  // to_lowercase: hello world
    
    // to_uppercase - 转大写
    let upper = s.to_uppercase();
    println!("to_uppercase: {}", upper);  // to_uppercase: HELLO WORLD
    
    // 原始字符串不变
    println!("original: {}", s);  // original: Hello World
}
```

**字符串解析（parse）**

```rust
fn main() {
    // 字符串转数字
    let num_str = "42";
    let num: i32 = num_str.parse().unwrap();
    println!("parse '42': {}", num);  // parse '42': 42
    
    // 处理解析错误
    let invalid = "abc";
    match invalid.parse::<i32>() {
        Ok(n) => println!("parsed: {}", n),
        Err(e) => println!("parse error: {}", e),
    }  // parse error: invalid digit found in string
    
    // 解析其他类型
    let float_str = "3.14";
    let float: f64 = float_str.parse().unwrap();
    println!("parse '3.14': {}", float);  // parse '3.14': 3.14
    
    let bool_str = "true";
    let boolean: bool = bool_str.parse().unwrap();
    println!("parse 'true': {}", boolean);  // parse 'true': true
}
```

---

## 四、哈希映射（HashMap<K, V>）

### 4.1 HashMap基础

**HashMap的定义**

HashMap是一种键值对集合，通过哈希表实现，提供O(1)的平均查找性能。

```rust
use std::collections::HashMap;

fn main() {
    // 创建HashMap
    let mut scores = HashMap::new();
    
    // 插入键值对
    scores.insert(String::from("Blue"), 10);
    scores.insert(String::from("Red"), 50);
    
    println!("scores: {:?}", scores);
    // scores: {"Blue": 10, "Red": 50}
    
    // 查询
    let team = String::from("Blue");
    let score = scores.get(&team);
    println!("Blue team score: {:?}", score);  // Blue team score: Some(10)
}
```

**哈希表原理**

HashMap通过哈希函数将键映射到桶（bucket）中。

| 概念     | 说明               | 影响           |
| -------- | ------------------ | -------------- |
| 哈希函数 | 将键转换为整数     | 决定分布均匀性 |
| 桶       | 存储键值对的数组   | 决定容量       |
| 负载因子 | 元素数/桶数        | 超过0.75就扩容 |
| 冲突     | 多个键映射到同一桶 | 影响性能       |

```rust
use std::collections::HashMap;

fn main() {
    let mut map = HashMap::new();
    
    // 观察容量变化
    println!("=== HashMap容量增长 ===");
    for i in 1..=20 {
        map.insert(i, i * 10);
        if i <= 5 || i % 5 == 0 {
            println!("insert {} items: capacity >= {}", i, map.capacity());
        }
    }
}
```

**HashMap与BTreeMap的区别**

| 特性      | HashMap    | BTreeMap     |
| --------- | ---------- | ------------ |
| 底层实现  | 哈希表     | B树          |
| 键的顺序  | 无序       | 有序         |
| 查找/插入 | O(1)平均   | O(log n)     |
| 键的要求  | Hash + Eq  | Ord          |
| 内存开销  | 较大       | 较小         |
| 使用场景  | 大多数情况 | 需要有序数据 |

```rust
use std::collections::{HashMap, BTreeMap};

fn main() {
    // HashMap - 无序
    let mut hash_map = HashMap::new();
    hash_map.insert(3, "three");
    hash_map.insert(1, "one");
    hash_map.insert(2, "two");
    println!("HashMap (无序): {:?}", hash_map);
    // HashMap (无序): {1: "one", 3: "three", 2: "two"}
    
    // BTreeMap - 有序
    let mut btree_map = BTreeMap::new();
    btree_map.insert(3, "three");
    btree_map.insert(1, "one");
    btree_map.insert(2, "two");
    println!("BTreeMap (有序): {:?}", btree_map);
    // BTreeMap (有序): {1: "one", 2: "two", 3: "three"}
}
```

### 4.2 HashMap的创建

```rust
use std::collections::HashMap;

fn main() {
    // 1. new() - 创建空映射
    let mut map1: HashMap<String, i32> = HashMap::new();
    map1.insert(String::from("key1"), 100);
    println!("1. HashMap::new(): {:?}", map1);
    // 1. HashMap::new(): {"key1": 100}
    
    // 2. with_capacity() - 预分配
    let mut map2 = HashMap::with_capacity(10);
    map2.insert("a", 1);
    println!("2. with_capacity(10): cap >= {}", map2.capacity());
    // 2. with_capacity(10): cap >= 14
    
    // 3. 从ter收集
    let teams = vec!["Blue", "Red", "Green"];
    let scores = vec![10, 50, 30];
    let map3: HashMap<_, _> = teams.iter().zip(scores.iter()).collect();
    println!("3. 从ter收集: {:?}", map3);
    // 3. 从ter收集: {"Blue": 10, "Red": 50, "Green": 30}
    
    // 4. from_iter
    let map4: HashMap<_, _> = [("x", 1), ("y", 2), ("z", 3)].iter().cloned().collect();
    println!("4. from_iter: {:?}", map4);
    // 4. from_iter: {"x": 1, "y": 2, "z": 3}
}
```

### 4.3 HashMap的基本操作

**插入（insert、entry）**

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    
    // insert - 插入或更新
    scores.insert("Blue", 10);
    scores.insert("Red", 50);
    println!("insert: {:?}", scores);  // insert: {"Blue": 10, "Red": 50}
    
    // insert返回旧值
    let old_value = scores.insert("Blue", 25);
    println!("insert 'Blue' again: old={:?}, new={:?}", old_value, scores.get("Blue"));
    // insert 'Blue' again: old=Some(10), new=Some(25)
}
```

**查询（get、get_mut、contains_key）**

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert("Blue", 10);
    scores.insert("Red", 50);
    
    // get - 获取不可变引用
    match scores.get("Blue") {
        Some(&score) => println!("Blue: {}", score),  // Blue: 10
        None => println!("Not found"),
    }
    
    // get_mut - 获取可变引用
    if let Some(score) = scores.get_mut("Red") {
        *score += 10;  // 修改值
    }
    println!("Red score updated: {:?}", scores.get("Red"));
    // Red score updated: Some(60)
    
    // contains_key - 判断键是否存在
    println!("contains 'Blue': {}", scores.contains_key("Blue"));
    // contains 'Blue': true
    println!("contains 'Green': {}", scores.contains_key("Green"));
    // contains 'Green': false
}
```

**删除（remove、retain）**

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert("Blue", 10);
    scores.insert("Red", 50);
    scores.insert("Green", 30);
    
    // remove - 删除并返回值
    let removed = scores.remove("Red");
    println!("remove 'Red': {:?}", removed);  // remove 'Red': Some(50)
    println!("after remove: {:?}", scores);
    // after remove: {"Blue": 10, "Green": 30}
    
    // retain - 保留满足条件的项
    scores.insert("Yellow", 5);
    scores.retain(|_, &mut v| v >= 10);  // 保留值>=10的
    println!("after retain: {:?}", scores);
    // after retain: {"Blue": 10, "Green": 30}
}
```

### 4.4 HashMap的所有权

**键值的所有权转移**

```rust
use std::collections::HashMap;

fn main() {
    let field_name = String::from("Favorite color");
    let field_value = String::from("Blue");
    
    let mut map = HashMap::new();
    map.insert(field_name, field_value);
    // field_name和field_value的所有权已转移
    
    // println!("{}", field_name);  // 错误！已被移动
    println!("map: {:?}", map);
    // map: {"Favorite color": "Blue"}
}
```

**引用作为键值**

```rust
use std::collections::HashMap;

fn main() {
    let key = String::from("key");
    let value = String::from("value");
    
    let mut map = HashMap::new();
    map.insert(&key, &value);  // 使用引用
    
    // key和value仍可用
    println!("key: {}, value: {}", key, value);
    // key: key, value: value
    println!("map: {:?}", map);
    // map: {"key": "value"}
    
    // 注意：map的生命周期不能超过key和value
}
```

**Copy类型的特殊处理**

```rust
use std::collections::HashMap;

fn main() {
    let x = 10;
    let y = 20;
    
    let mut map = HashMap::new();
    map.insert(x, y);  // i32实现了Copy，会被复制
    
    // x和y仍可用
    println!("x={}, y={}", x, y);  // x=10, y=20
    println!("map: {:?}", map);  // map: {10: 20}
}
```

### 4.5 HashMap的遍历

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert("Blue", 10);
    scores.insert("Red", 50);
    scores.insert("Green", 30);
    
    // 1. 遍历键值对
    println!("=== 遍历键值对 ===");
    for (key, value) in &scores {
        println!("{}: {}", key, value);
    }
    
    // 2. 只遍历键
    println!("\n=== 只遍历键 ===");
    for key in scores.keys() {
        println!("{}", key);
    }
    
    // 3. 只遍历值
    println!("\n=== 只遍历值 ===");
    for value in scores.values() {
        println!("{}", value);
    }
    
    // 4. 可变遍历
    println!("\n=== 可变遍历 ===");
    for (_, value) in &mut scores {
        *value += 5;  // 所有值+5
    }
    println!("{:?}", scores);
}
```

### 4.6 HashMap的高级用法

**entry API详解**

entry API是操作HashMap的强大工具。

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert("Blue", 10);
    
    // or_insert - 键不存在时插入
    scores.entry("Red").or_insert(50);
    scores.entry("Blue").or_insert(20);  // Blue已存在，不插入
    println!("after or_insert: {:?}", scores);
    // after or_insert: {"Blue": 10, "Red": 50}
    
    // or_insert返回可变引用
    let blue_score = scores.entry("Blue").or_insert(0);
    *blue_score += 10;
    println!("Blue score updated: {:?}", scores.get("Blue"));
    // Blue score updated: Some(20)
}
```

**or_insert使用**

```rust
use std::collections::HashMap;

fn main() {
    let mut map = HashMap::new();
    
    // 简单计数器
    let numbers = vec![1, 2, 3, 2, 1, 3, 3];
    for num in numbers {
        let count = map.entry(num).or_insert(0);
        *count += 1;
    }
    println!("计数结果: {:?}", map);
    // 计数结果: {1: 2, 2: 2, 3: 3}
}
```

**and_modify使用**

```rust
use std::collections::HashMap;

fn main() {
    let mut scores = HashMap::new();
    scores.insert("Blue", 10);
    
    // and_modify - 键存在时修改，不存在时插入
    scores.entry("Blue")
        .and_modify(|v| *v += 10)
        .or_insert(50);
    
    scores.entry("Red")
        .and_modify(|v| *v += 10)
        .or_insert(50);
    
    println!("{:?}", scores);
    // {"Blue": 20, "Red": 50}
}
```

**统计词频示例**

```rust
use std::collections::HashMap;

fn main() {
    let text = "hello world wonderful world";
    let mut word_count = HashMap::new();
    
    for word in text.split_whitespace() {
        let count = word_count.entry(word).or_insert(0);
        *count += 1;
    }
    
    println!("=== 词频统计 ===");
    for (word, count) in &word_count {
        println!("{}: {}", word, count);
    }
    // hello: 1
    // world: 2
    // wonderful: 1
}
```

### 4.7 HashMap的性能

**哈希函数**

HashMap默认使用SipHash哈希算法，它提供了好的安全性和性能平衡。

```rust
use std::collections::HashMap;
use std::hash::{Hash, Hasher};
use std::collections::hash_map::DefaultHasher;

fn main() {
    // 查看哈希值
    fn calculate_hash<T: Hash>(t: &T) -> u64 {
        let mut hasher = DefaultHasher::new();
        t.hash(&mut hasher);
        hasher.finish()
    }
    
    println!("=== 哈希值示例 ===");
    println!("hash('hello'): {}", calculate_hash(&"hello"));
    println!("hash('world'): {}", calculate_hash(&"world"));
    println!("hash(42): {}", calculate_hash(&42));
    // 输出会是大整数，每次运行可能不同
}
```

**冲突解决**

当多个键映射到同一个桶时，会发生冲突。Rust的HashMap使用开放寻址法解决冲突。

```rust
use std::collections::HashMap;

fn main() {
    let mut map = HashMap::new();
    
    // 即使有冲突，HashMap也能正确存储
    for i in 0..100 {
        map.insert(i, i * 10);
    }
    
    println!("map.len(): {}", map.len());  // map.len(): 100
    println!("map.capacity(): {}", map.capacity());  // capacity会扩容
    println!("\n所有元素都被正确存储，无论是否有冲突");
}
```

**负载因子**

负载因子是元素数量与桶数量的比值。当负载因子超过0.75时，HashMap会自动扩容。

```rust
use std::collections::HashMap;

fn main() {
    let mut map = HashMap::new();
    
    println!("=== 负载因子与扩容 ===");
    for i in 1..=20 {
        map.insert(i, i);
        let load_factor = map.len() as f64 / map.capacity() as f64;
        if i <= 5 || i % 5 == 0 {
            println!("size: {}, capacity: {}, load_factor: {:.2}", 
                     map.len(), map.capacity(), load_factor);
        }
    }
    // 可以看到当负载因子接近0.75时，容量会翻倍
}
```

**容量调整**

```rust
use std::collections::HashMap;

fn main() {
    // 不预分配 - 会多次扩容
    let mut map1 = HashMap::new();
    for i in 0..1000 {
        map1.insert(i, i);
    }
    println!("map1 capacity: {}", map1.capacity());
    
    // 预分配 - 减少扩容次数
    let mut map2 = HashMap::with_capacity(1000);
    for i in 0..1000 {
        map2.insert(i, i);
    }
    println!("map2 capacity: {}", map2.capacity());
    
    println!("\n预分配能显著提高性能！");
}
```

**性能优化建议**

| 优化项   | 建议              | 原因         |
| -------- | ----------------- | ------------ |
| 预分配   | 使用with_capacity | 减少重新分配 |
| 键类型   | 使用小型键        | 减少内存开销 |
| 哈希函数 | 自定义Hasher      | 特殊场景优化 |
| 避免克隆 | 使用引用          | 减少内存复制 |

```rust
use std::collections::HashMap;
use std::time::Instant;

fn main() {
    let n = 10_000;
    
    // 测试：不预分配 vs 预分配
    let start = Instant::now();
    let mut map1 = HashMap::new();
    for i in 0..n {
        map1.insert(i, i * 10);
    }
    let time1 = start.elapsed();
    
    let start = Instant::now();
    let mut map2 = HashMap::with_capacity(n);
    for i in 0..n {
        map2.insert(i, i * 10);
    }
    let time2 = start.elapsed();
    
    println!("不预分配: {:?}", time1);
    println!("预分配:   {:?}", time2);
    println!("性能提升: {:.2}x", time1.as_nanos() as f64 / time2.as_nanos() as f64);
}
```

---

## 五、哈希集合（HashSet<T>）

### 5.1 HashSet基础

**HashSet的定义**

HashSet是一个不允许重复元素的集合，内部实际上HashMap<T, ()>。

```rust
use std::collections::HashSet;

fn main() {
    let mut set = HashSet::new();
    
    // 添加元素
    set.insert(1);
    set.insert(2);
    set.insert(3);
    set.insert(2);  // 重复元素不会被添加
    
    println!("HashSet: {:?}", set);  // HashSet: {1, 2, 3}
    println!("length: {}", set.len());  // length: 3
    
    // 查找元素
    println!("contains 2: {}", set.contains(&2));  // contains 2: true
    println!("contains 5: {}", set.contains(&5));  // contains 5: false
}
```

**HashSet与HashMap的关系**

| 特性     | HashSet<T>      | HashMap<K, V> |
| -------- | --------------- | ------------- |
| 存储内容 | 只有键          | 键值对        |
| 内部实现 | HashMap<T, ()>  | 哈希表        |
| 唯一性   | 元素唯一        | 键唯一        |
| 主要操作 | insert/contains | insert/get    |

```rust
use std::collections::{HashSet, HashMap};

fn main() {
    // HashSet - 集合
    let mut set = HashSet::new();
    set.insert("a");
    set.insert("b");
    println!("HashSet: {:?}", set);  // HashSet: {"a", "b"}
    
    // HashMap - 映射
    let mut map = HashMap::new();
    map.insert("a", 1);
    map.insert("b", 2);
    println!("HashMap: {:?}", map);  // HashMap: {"a": 1, "b": 2}
}
```

### 5.2 HashSet的创建与操作

```rust
use std::collections::HashSet;

fn main() {
    // 1. new() - 创建空集合
    let mut set1: HashSet<i32> = HashSet::new();
    set1.insert(1);
    println!("1. HashSet::new(): {:?}", set1);  // 1. HashSet::new(): {1}
    
    // 2. from_iter - 从ter创建
    let set2: HashSet<_> = [1, 2, 3, 2, 1].iter().cloned().collect();
    println!("2. from_iter: {:?}", set2);  // 2. from_iter: {1, 2, 3}
    
    // 3. fromVec - 去重
    let numbers = vec![1, 2, 3, 2, 1, 4];
    let set3: HashSet<_> = numbers.into_iter().collect();
    println!("3. fromVec: {:?}", set3);  // 3. fromVec: {1, 2, 3, 4}
    
    // 4. 基本操作
    let mut set4 = HashSet::new();
    set4.insert(10);
    set4.insert(20);
    set4.remove(&10);
    println!("4. after remove: {:?}", set4);  // 4. after remove: {20}
    
    set4.clear();
    println!("5. after clear: is_empty={}", set4.is_empty());
    // 5. after clear: is_empty=true
}
```

### 5.3 HashSet的集合运算

**并集（union）**

```rust
use std::collections::HashSet;

fn main() {
    let set1: HashSet<_> = [1, 2, 3].iter().cloned().collect();
    let set2: HashSet<_> = [3, 4, 5].iter().cloned().collect();
    
    // union - 并集（所有元素）
    let union: HashSet<_> = set1.union(&set2).cloned().collect();
    println!("set1: {:?}", set1);  // set1: {1, 2, 3}
    println!("set2: {:?}", set2);  // set2: {3, 4, 5}
    println!("union: {:?}", union);  // union: {1, 2, 3, 4, 5}
}
```

**交集（intersection）**

```rust
use std::collections::HashSet;

fn main() {
    let set1: HashSet<_> = [1, 2, 3, 4].iter().cloned().collect();
    let set2: HashSet<_> = [3, 4, 5, 6].iter().cloned().collect();
    
    // intersection - 交集（共同元素）
    let intersection: HashSet<_> = set1.intersection(&set2).cloned().collect();
    println!("intersection: {:?}", intersection);  // intersection: {3, 4}
}
```

**差集（difference）**

```rust
use std::collections::HashSet;

fn main() {
    let set1: HashSet<_> = [1, 2, 3, 4].iter().cloned().collect();
    let set2: HashSet<_> = [3, 4, 5, 6].iter().cloned().collect();
    
    // difference - 差集（set1中有但set2没有的）
    let diff: HashSet<_> = set1.difference(&set2).cloned().collect();
    println!("set1 - set2: {:?}", diff);  // set1 - set2: {1, 2}
    
    let diff2: HashSet<_> = set2.difference(&set1).cloned().collect();
    println!("set2 - set1: {:?}", diff2);  // set2 - set1: {5, 6}
}
```

**对称差集（symmetric_difference）**

```rust
use std::collections::HashSet;

fn main() {
    let set1: HashSet<_> = [1, 2, 3, 4].iter().cloned().collect();
    let set2: HashSet<_> = [3, 4, 5, 6].iter().cloned().collect();
    
    // symmetric_difference - 对称差集（两者唯一的元素）
    let sym_diff: HashSet<_> = set1.symmetric_difference(&set2).cloned().collect();
    println!("symmetric_difference: {:?}", sym_diff);
    // symmetric_difference: {1, 2, 5, 6}
}
```

**子集判断**

```rust
use std::collections::HashSet;

fn main() {
    let set1: HashSet<_> = [1, 2].iter().cloned().collect();
    let set2: HashSet<_> = [1, 2, 3, 4].iter().cloned().collect();
    
    // is_subset - 判断是否为子集
    println!("set1 is subset of set2: {}", set1.is_subset(&set2));
    // set1 is subset of set2: true
    
    // is_superset - 判断是否为父集
    println!("set2 is superset of set1: {}", set2.is_superset(&set1));
    // set2 is superset of set1: true
    
    // is_disjoint - 判断是否无交集
    let set3: HashSet<_> = [5, 6].iter().cloned().collect();
    println!("set1 and set3 disjoint: {}", set1.is_disjoint(&set3));
    // set1 and set3 disjoint: true
}
```

### 5.4 HashSet的遍历与转换

```rust
use std::collections::HashSet;

fn main() {
    let set: HashSet<_> = [3, 1, 4, 1, 5, 9].iter().cloned().collect();
    
    // 遍历元素
    println!("=== 遍历元素 ===");
    for item in &set {
        print!("{} ", item);
    }
    println!();
    
    // 转换为Vec
    let mut vec: Vec<_> = set.iter().cloned().collect();
    vec.sort();  // HashSet是无序的，排序后查看
    println!("\nHashSet转Vec: {:?}", vec);  // HashSet转Vec: [1, 3, 4, 5, 9]
    
    // 从Vec创建（去重）
    let numbers = vec![1, 2, 2, 3, 3, 3, 4];
    let unique: HashSet<_> = numbers.into_iter().collect();
    println!("Vec去重: {:?}", unique);  // Vec去重: {1, 2, 3, 4}
}
```

---

## 六、有序映射（BTreeMap<K, V>）

### 6.1 BTreeMap基础

BTreeMap基于B树实现，保持键的有序性。

```rust
use std::collections::BTreeMap;

fn main() {
    let mut map = BTreeMap::new();
    map.insert(3, "three");
    map.insert(1, "one");
    map.insert(2, "two");
    
    println!("BTreeMap (按键排序): {:?}", map);
    // BTreeMap (按键排序): {1: "one", 2: "two", 3: "three"}
}
```

### 6.2 BTreeMap的范围操作

```rust
use std::collections::BTreeMap;

fn main() {
    let mut map = BTreeMap::new();
    for i in 1..=10 {
        map.insert(i, i * 10);
    }
    
    // range - 范围查询
    println!("=== 范围查询 3..=7 ===");
    for (k, v) in map.range(3..=7) {
        println!("  {}: {}", k, v);
    }
    // 3: 30, 4: 40, 5: 50, 6: 60, 7: 70
    
    // first_key_value / last_key_value
    println!("\nfirst: {:?}", map.first_key_value());
    // first: Some((1, 10))
    println!("last: {:?}", map.last_key_value());
    // last: Some((10, 100))
}
```

---

## 七、有序集合（BTreeSet<T>）

```rust
use std::collections::BTreeSet;

fn main() {
    let mut set = BTreeSet::new();
    set.insert(5);
    set.insert(2);
    set.insert(8);
    set.insert(1);
    
    println!("BTreeSet (自动排序): {:?}", set);
    // BTreeSet (自动排序): {1, 2, 5, 8}
    
    // range - 范围查询
    println!("\n范围2..=5:");
    for item in set.range(2..=5) {
        print!("{} ", item);
    }
    println!();  // 2 5
}
```

---

## 八、双端队列（VecDeque<T>）

### 8.1 VecDeque基础

VecDeque是双端队列，两端都可以高效添加/删除元素。

```rust
use std::collections::VecDeque;

fn main() {
    let mut deque = VecDeque::new();
    
    // 后端操作
    deque.push_back(1);
    deque.push_back(2);
    println!("push_back: {:?}", deque);  // push_back: [1, 2]
    
    // 前端操作
    deque.push_front(0);
    println!("push_front: {:?}", deque);  // push_front: [0, 1, 2]
    
    // 删除
    let front = deque.pop_front();
    let back = deque.pop_back();
    println!("pop: front={:?}, back={:?}, deque={:?}", front, back, deque);
    // pop: front=Some(0), back=Some(2), deque=[1]
}
```

### 8.2 VecDeque的应用

```rust
use std::collections::VecDeque;

fn main() {
    // 实现队列
    let mut queue = VecDeque::new();
    queue.push_back("first");
    queue.push_back("second");
    queue.push_back("third");
    
    println!("=== 队列操作 ===");
    while let Some(item) = queue.pop_front() {
        println!("  {}", item);
    }
    // first, second, third
}
```

---

## 九、链表（LinkedList<T>）

```rust
use std::collections::LinkedList;

fn main() {
    let mut list = LinkedList::new();
    list.push_back(1);
    list.push_back(2);
    list.push_front(0);
    
    println!("LinkedList: {:?}", list);  // LinkedList: [0, 1, 2]
    
    // 为什么少用LinkedList：
    println!("\n注意：");
    println!("1. 没有索引访问，不能用list[0]");
    println!("2. 缓存局部性差，通常比Vec慢");
    println!("3. 大多数情况优先使用Vec或VecDeque");
}
```

---

## 十、二叉堆（BinaryHeap<T>）

### 10.1 BinaryHeap基础

BinaryHeap是最大堆，总是能快速获取最大元素。

```rust
use std::collections::BinaryHeap;

fn main() {
    let mut heap = BinaryHeap::new();
    
    // push - 添加元素
    heap.push(3);
    heap.push(1);
    heap.push(5);
    heap.push(2);
    
    println!("heap: {:?}", heap);  // heap: [5, 2, 3, 1]
    
    // peek - 查看最大值（不删除）
    println!("peek: {:?}", heap.peek());  // peek: Some(5)
    
    // pop - 弹出最大值
    println!("\npop顺序:");
    while let Some(max) = heap.pop() {
        print!("{} ", max);
    }
    println!();  // 5 3 2 1
}
```

### 10.2 BinaryHeap的应用

```rust
use std::collections::BinaryHeap;
use std::cmp::Reverse;

fn main() {
    // 最小堆 - 使用Reverse
    let mut min_heap = BinaryHeap::new();
    min_heap.push(Reverse(3));
    min_heap.push(Reverse(1));
    min_heap.push(Reverse(5));
    
    println!("=== 最小堆 ===");
    while let Some(Reverse(min)) = min_heap.pop() {
        print!("{} ", min);
    }
    println!();  // 1 3 5
    
    // Top K问题
    let numbers = vec![3, 1, 4, 1, 5, 9, 2, 6];
    let mut heap: BinaryHeap<_> = numbers.into_iter().collect();
    
    println!("\nTop 3 最大的元素:");
    for _ in 0..3 {
        if let Some(max) = heap.pop() {
            print!("{} ", max);
        }
    }
    println!();  // 9 6 5
}
```

---

## 十一、自定义数据结构

### 11.1 栈（Stack）

```rust
fn main() {
    struct Stack<T> {
        items: Vec<T>,
    }
    
    impl<T> Stack<T> {
        fn new() -> Self {
            Stack { items: Vec::new() }
        }
        
        fn push(&mut self, item: T) {
            self.items.push(item);
        }
        
        fn pop(&mut self) -> Option<T> {
            self.items.pop()
        }
        
        fn peek(&self) -> Option<&T> {
            self.items.last()
        }
        
        fn is_empty(&self) -> bool {
            self.items.is_empty()
        }
    }
    
    // 使用栈
    let mut stack = Stack::new();
    stack.push(1);
    stack.push(2);
    stack.push(3);
    
    println!("peek: {:?}", stack.peek());  // peek: Some(3)
    println!("pop: {:?}", stack.pop());  // pop: Some(3)
    println!("pop: {:?}", stack.pop());  // pop: Some(2)
}
```

### 11.2 队列（Queue）

```rust
use std::collections::VecDeque;

fn main() {
    struct Queue<T> {
        items: VecDeque<T>,
    }
    
    impl<T> Queue<T> {
        fn new() -> Self {
            Queue { items: VecDeque::new() }
        }
        
        fn enqueue(&mut self, item: T) {
            self.items.push_back(item);
        }
        
        fn dequeue(&mut self) -> Option<T> {
            self.items.pop_front()
        }
        
        fn is_empty(&self) -> bool {
            self.items.is_empty()
        }
    }
    
    // 使用队列
    let mut queue = Queue::new();
    queue.enqueue("first");
    queue.enqueue("second");
    queue.enqueue("third");
    
    println!("dequeue: {:?}", queue.dequeue());  // dequeue: Some("first")
    println!("dequeue: {:?}", queue.dequeue());  // dequeue: Some("second")
}
```

### 11.3 单链表

```rust
fn main() {
    #[derive(Debug)]
    struct Node<T> {
        value: T,
        next: Option<Box<Node<T>>>,
    }
    
    impl<T> Node<T> {
        fn new(value: T) -> Self {
            Node { value, next: None }
        }
    }
    
    // 创建链表: 1 -> 2 -> 3
    let mut head = Node::new(1);
    head.next = Some(Box::new(Node::new(2)));
    if let Some(ref mut node) = head.next {
        node.next = Some(Box::new(Node::new(3)));
    }
    
    println!("LinkedList head: {:?}", head);
}
```

### 11.5 二叉树

```rust
fn main() {
    #[derive(Debug)]
    struct TreeNode<T> {
        value: T,
        left: Option<Box<TreeNode<T>>>,
        right: Option<Box<TreeNode<T>>>,
    }
    
    impl<T: Ord> TreeNode<T> {
        fn new(value: T) -> Self {
            TreeNode { value, left: None, right: None }
        }
        
        fn insert(&mut self, value: T) {
            if value < self.value {
                match self.left {
                    Some(ref mut node) => node.insert(value),
                    None => self.left = Some(Box::new(TreeNode::new(value))),
                }
            } else {
                match self.right {
                    Some(ref mut node) => node.insert(value),
                    None => self.right = Some(Box::new(TreeNode::new(value))),
                }
            }
        }
    }
    
    // 使用二叉搜索树
    let mut root = TreeNode::new(5);
    root.insert(3);
    root.insert(7);
    root.insert(1);
    root.insert(9);
    
    println!("BST: {:?}", root);
}
```

### 11.6 图（Graph）

```rust
use std::collections::HashMap;

fn main() {
    struct Graph {
        adj_list: HashMap<i32, Vec<i32>>,
    }
    
    impl Graph {
        fn new() -> Self {
            Graph { adj_list: HashMap::new() }
        }
        
        fn add_edge(&mut self, from: i32, to: i32) {
            self.adj_list.entry(from).or_insert(Vec::new()).push(to);
        }
        
        fn neighbors(&self, node: i32) -> Option<&Vec<i32>> {
            self.adj_list.get(&node)
        }
    }
    
    // 创建图
    let mut graph = Graph::new();
    graph.add_edge(1, 2);
    graph.add_edge(1, 3);
    graph.add_edge(2, 4);
    graph.add_edge(3, 4);
    
    println!("1的邻居: {:?}", graph.neighbors(1));
    // 1的邻居: Some([2, 3])
}
```

---

## 十二、迭代器与集合

### 12.1 迭代器基础

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    // into_iter - 获取所有权
    let v1 = vec![1, 2, 3];
    for item in v1.into_iter() {
        print!("{} ", item);
    }
    println!();  // 1 2 3
    // println!("{:?}", v1);  // 错误！v1已被消耗
    
    // iter - 不可变借用
    for item in v.iter() {
        print!("{} ", item);
    }
    println!();  // 1 2 3 4 5
    
    // iter_mut - 可变借用
    let mut v2 = vec![1, 2, 3];
    for item in v2.iter_mut() {
        *item *= 2;
    }
    println!("iter_mut: {:?}", v2);  // iter_mut: [2, 4, 6]
}
```

### 12.2 迭代器适配器

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    // map - 映射
    let doubled: Vec<_> = v.iter().map(|x| x * 2).collect();
    println!("map: {:?}", doubled);  // map: [2, 4, 6, 8, 10]
    
    // filter - 过滤
    let evens: Vec<_> = v.iter().filter(|&&x| x % 2 == 0).collect();
    println!("filter: {:?}", evens);  // filter: [2, 4]
    
    // fold - 折叠
    let sum = v.iter().fold(0, |acc, x| acc + x);
    println!("fold (sum): {}", sum);  // fold (sum): 15
    
    // take/skip
    let first_3: Vec<_> = v.iter().take(3).collect();
    println!("take(3): {:?}", first_3);  // take(3): [1, 2, 3]
    
    let skip_2: Vec<_> = v.iter().skip(2).collect();
    println!("skip(2): {:?}", skip_2);  // skip(2): [3, 4, 5]
}
```

### 12.3 消费适配器

```rust
fn main() {
    let v = vec![1, 2, 3, 4, 5];
    
    // sum - 求和
    let sum: i32 = v.iter().sum();
    println!("sum: {}", sum);  // sum: 15
    
    // find - 查找
    let found = v.iter().find(|&&x| x > 3);
    println!("find (>3): {:?}", found);  // find (>3): Some(4)
    
    // any/all - 判断
    let has_even = v.iter().any(|&x| x % 2 == 0);
    println!("any even: {}", has_even);  // any even: true
    
    let all_positive = v.iter().all(|&x| x > 0);
    println!("all positive: {}", all_positive);  // all positive: true
}
```

---

## 十三、集合的选择指南

### 13.1 场景分析

| 需求               | 推荐集合          | 原因           |
| ------------------ | ----------------- | -------------- |
| 顺序存储，频繁索引 | Vec<T>            | O(1)索引访问   |
| 快速查找键值       | HashMap<K,V>      | O(1)查找       |
| 需要有序           | BTreeMap/BTreeSet | 保持排序       |
| 去重               | HashSet<T>        | O(1)查重       |
| 双端操作           | VecDeque<T>       | 两端 O(1)      |
| 优先级队列         | BinaryHeap<T>     | O(log n)取最值 |

### 13.2 性能对比表

| 操作     | Vec   | HashMap | HashSet | VecDeque | BinaryHeap |
| -------- | ----- | ------- | ------- | -------- | ---------- |
| 索引访问 | O(1)  | -       | -       | O(1)     | -          |
| 搜索     | O(n)  | O(1)*   | O(1)*   | O(n)     | O(n)       |
| 尾部插入 | O(1)* | O(1)*   | O(1)*   | O(1)     | O(log n)   |
| 头部插入 | O(n)  | -       | -       | O(1)     | -          |
| 删除     | O(n)  | O(1)*   | O(1)*   | O(n)     | O(log n)   |

*表示平均情况

---

## 十四、集合的高级特性

### 14.1 容量管理

```rust
fn main() {
    let mut v = Vec::with_capacity(10);
    println!("capacity: {}, len: {}", v.capacity(), v.len());
    // capacity: 10, len: 0
    
    for i in 0..5 {
        v.push(i);
    }
    println!("after push: capacity: {}, len: {}", v.capacity(), v.len());
    // after push: capacity: 10, len: 5
    
    // shrink_to_fit - 缩小到合适大小
    v.shrink_to_fit();
    println!("after shrink: capacity: {}, len: {}", v.capacity(), v.len());
    // after shrink: capacity: 5, len: 5
}
```

---

## 十五、实战案例

### 15.1 LRU缓存实现

```rust
use std::collections::HashMap;

fn main() {
    struct LRUCache {
        capacity: usize,
        cache: HashMap<i32, i32>,
        order: Vec<i32>,
    }
    
    impl LRUCache {
        fn new(capacity: usize) -> Self {
            LRUCache {
                capacity,
                cache: HashMap::new(),
                order: Vec::new(),
            }
        }
        
        fn get(&mut self, key: i32) -> Option<i32> {
            if let Some(&value) = self.cache.get(&key) {
                self.order.retain(|&k| k != key);
                self.order.push(key);
                Some(value)
            } else {
                None
            }
        }
        
        fn put(&mut self, key: i32, value: i32) {
            if self.cache.contains_key(&key) {
                self.cache.insert(key, value);
                self.order.retain(|&k| k != key);
                self.order.push(key);
            } else {
                if self.cache.len() >= self.capacity {
                    if let Some(lru_key) = self.order.first().cloned() {
                        self.cache.remove(&lru_key);
                        self.order.remove(0);
                    }
                }
                self.cache.insert(key, value);
                self.order.push(key);
            }
        }
    }
    
    // 测试
    let mut lru = LRUCache::new(2);
    lru.put(1, 1);
    lru.put(2, 2);
    println!("get(1): {:?}", lru.get(1));  // get(1): Some(1)
    lru.put(3, 3);  // 淘汰 key 2
    println!("get(2): {:?}", lru.get(2));  // get(2): None
    println!("get(3): {:?}", lru.get(3));  // get(3): Some(3)
}
```

### 15.2 文本分析器

```rust
use std::collections::HashMap;

fn main() {
    let text = "hello world wonderful world hello rust";
    let mut word_count = HashMap::new();
    
    // 词频统计
    for word in text.split_whitespace() {
        *word_count.entry(word).or_insert(0) += 1;
    }
    
    println!("=== 词频统计 ===");
    let mut counts: Vec<_> = word_count.iter().collect();
    counts.sort_by(|a, b| b.1.cmp(a.1));
    for (word, count) in counts {
        println!("{}: {}", word, count);
    }
    // world: 2
    // hello: 2
    // wonderful: 1
    // rust: 1
}
```

---

## 十六、性能优化

### 16.1 避免不必要的分配

```rust
use std::time::Instant;

fn main() {
    let n = 10_000;
    
    // 不预分配
    let start = Instant::now();
    let mut v1 = Vec::new();
    for i in 0..n {
        v1.push(i);
    }
    let time1 = start.elapsed();
    
    // 预分配
    let start = Instant::now();
    let mut v2 = Vec::with_capacity(n);
    for i in 0..n {
        v2.push(i);
    }
    let time2 = start.elapsed();
    
    println!("不预分配: {:?}", time1);
    println!("预分配:   {:?}", time2);
    println!("性能提升: {:.2}x", time1.as_nanos() as f64 / time2.as_nanos() as f64);
}
```

---

## 十七、常见错误与陷阱

### 17.1 所有权错误

```rust
fn main() {
    let v = vec![1, 2, 3];
    
    // 错误：移动后使用
    // let v2 = v;
    // println!("{:?}", v);  // 错误！v已被移动
    
    // 正确：使用借用
    let v2 = &v;
    println!("v: {:?}, v2: {:?}", v, v2);
    // v: [1, 2, 3], v2: [1, 2, 3]
}
```

### 17.2 性能陷阱

```rust
fn main() {
    // 陷阱1：频繁的重新分配
    // 不好：
    let mut bad = Vec::new();
    for i in 0..1000 {
        bad.push(i);  // 可能多次重新分配
    }
    
    // 好：
    let mut good = Vec::with_capacity(1000);
    for i in 0..1000 {
        good.push(i);  // 一次分配足够
    }
    
    println!("预分配能避免多次重新分配！");
}
```

---

## 十八、最佳实践

### 18.1 集合使用原则

1. **优先使用Vec**：大多数情况下Vec是最好的选择
2. **需要唯一性用HashSet**：快速去重和查找
3. **需要映射用HashMap**：键值对存储
4. **需要有序用BTree系列**：排序或范围查询

```rust
use std::collections::{HashMap, HashSet};

fn main() {
    // 场景1：顺序数据 -> Vec
    let scores = vec![95, 87, 92, 78, 88];
    println!("scores[2]: {}", scores[2]);  // scores[2]: 92
    
    // 场景2：去重 -> HashSet
    let numbers = vec![1, 2, 2, 3, 3, 3];
    let unique: HashSet<_> = numbers.into_iter().collect();
    println!("unique: {:?}", unique);  // unique: {1, 2, 3}
    
    // 场景3：键值对 -> HashMap
    let mut grades = HashMap::new();
    grades.insert("Alice", 95);
    grades.insert("Bob", 87);
    println!("Alice: {:?}", grades.get("Alice"));
    // Alice: Some(95)
}
```

### 18.2 API设计建议

```rust
fn main() {
    // 好：接受切片而非Vec
    fn process_good(data: &[i32]) -> i32 {
        data.iter().sum()
    }
    
    let v = vec![1, 2, 3];
    let arr = [4, 5, 6];
    
    println!("Vec: {}", process_good(&v));  // Vec: 6
    println!("Array: {}", process_good(&arr));  // Array: 15
}
```

---

## 十九、第三方集合库

### 19.1 常用集合库

| 库名     | 功能                  | 使用场景       |
| -------- | --------------------- | -------------- |
| indexmap | 保持插入顺序的HashMap | 需要有序键值对 |
| smallvec | 栈优化的向量          | 小数组优化     |
| im       | 不可变集合            | 函数式编程     |
| dashmap  | 并发HashMap           | 多线程访问     |
| petgraph | 图算法                | 图论问题       |
| lru      | LRU缓存               | 缓存策略       |

---

## 二十、进阶主题

### 20.1 泛型编程

```rust
fn main() {
    // 泛型函数
    fn print_collection<T: std::fmt::Debug>(items: &[T]) {
        for item in items {
            println!("{:?}", item);
        }
    }
    
    let numbers = vec![1, 2, 3];
    let words = vec!["hello", "world"];
    
    println!("=== Numbers ===");
    print_collection(&numbers);
    // 1, 2, 3
    
    println!("\n=== Words ===");
    print_collection(&words);
    // hello, world
}
```

---

## 附录

### 附录A：集合类型速查表

| 集合类型      | 特点       | 常用方法                | 时间复杂度 | 说明       |
| ------------- | ---------- | ----------------------- | ---------- | ---------- |
| Vec<T>        | 可增长数组 | push, pop, get          | O(1)/O(n)  | 最常用     |
| VecDeque<T>   | 双端队列   | push_front, push_back   | O(1)       | 双端操作   |
| LinkedList<T> | 双向链表   | push_front, push_back   | O(1)       | 很少使用   |
| HashMap<K,V>  | 哈希映射   | insert, get, remove     | O(1)*      | 键值对     |
| BTreeMap<K,V> | 有序映射   | insert, get, range      | O(log n)   | 有序键值   |
| HashSet<T>    | 哈希集合   | insert, contains        | O(1)*      | 去重       |
| BTreeSet<T>   | 有序集合   | insert, contains, range | O(log n)   | 有序去重   |
| BinaryHeap<T> | 最大堆     | push, pop, peek         | O(log n)   | 优先级队列 |

*平均情况

### 附录B：算法复杂度对照表

| 操作     | Vec        | HashMap | BTreeMap | HashSet | VecDeque   |
| -------- | ---------- | ------- | -------- | ------- | ---------- |
| 索引访问 | O(1)       | -       | -        | -       | O(1)       |
| 搜索     | O(n)       | O(1)*   | O(log n) | O(1)*   | O(n)       |
| 尾部插入 | O(1)*      | O(1)*   | O(log n) | O(1)*   | O(1)       |
| 头部插入 | O(n)       | -       | -        | -       | O(1)       |
| 中间插入 | O(n)       | -       | -        | -       | O(n)       |
| 删除     | O(n)       | O(1)*   | O(log n) | O(1)*   | O(n)       |
| 排序     | O(n log n) | -       | -        | -       | O(n log n) |

### 附录C：常用迭代器方法

| 方法    | 类型   | 作用       | 示例                       |
| ------- | ------ | ---------- | -------------------------- |
| map     | 适配器 | 转换元素   | iter().map(                |
| filter  | 适配器 | 过滤元素   | iter().filter(             |
| fold    | 适配器 | 聚合值     | iter().fold(0,             |
| collect | 消费器 | 收集为集合 | iter().collect::<Vec<_>>() |
| sum     | 消费器 | 求和       | iter().sum()               |
| find    | 消费器 | 查找第一个 | iter().find(               |
| any     | 消费器 | 存在判断   | iter().any(                |
| all     | 消费器 | 全部判断   | iter().all(                |

### 附录D：性能优化清单

1. **内存优化**
   - 使用`with_capacity`预分配
   - 避免不必要的克隆
   - 使用引用代替所有权转移

2. **速度优化**
   - 选择合适的集合类型
   - 使用迭代器链式调用
   - 避免频繁的中间分配

3. **权衡考虑**
   - 时间复杂度 vs 空间复杂度
   - 可读性 vs 性能
   - 标准库 vs 第三方库

### 附录E：学习资源推荐

1. **官方文档**
   - Rust标准库文档
   - The Rust Book

2. **优秀书籍**
   - Programming Rust
   - Rust in Action

3. **在线教程**
   - Rust by Example
   - Rustlings

---

## 总结

Rust的数据结构与集合是构建高效程序的基础。通过本教程的系统学习，您已经掌握了：

### 核心知识点

1. **基础集合**：Vec、String、HashMap、HashSet
2. **有序集合**：BTreeMap、BTreeSet
3. **特殊集合**：VecDeque、LinkedList、BinaryHeap
4. **迭代器**：零成本抽象，功能强大
5. **自定义结构**：栈、队列、链表、树、图
6. **实战应用**：LRU缓存、文本分析
7. **性能优化**：预分配、选择合适的数据结构

### 学习路线图

**第一阶段：基础掌握**

- 掌握Vec、String、HashMap
- 理解所有权对集合的影响
- 学会基本的增删改查操作

**第二阶段：深入理解**

- 掌握所有标准库集合
- 理解迭代器和零成本抽象
- 学会选择合适的数据结构

**第三阶段：高级应用**

- 实现自定义数据结构
- 性能优化和调优
- 参与实际项目应用

### 实践建议

1. **边学边练**：每个概念都要动手写代码
2. **关注性能**：但不要过度优化
3. **阅读源码**：标准库源码是最好的学习材料
4. **解决问题**：通过LeetCode等平台练习
5. **参与社区**：与其他开发者交流

**继续加油，掌握Rust数据结构与集合！**💪🚀

---

**文档版本**：v1.0  
**最后更新**：2024年  
**适用人群**：Rust初学者至中级开发者