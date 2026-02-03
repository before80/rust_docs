+++
title = "安装"
date = 2026-01-22T12:04:38+08:00
weight = 1
type = "docs"
description = ""
isCJKLanguage = true
draft = false

+++

# Rust安装与环境配置详细教程

## 前言

​	欢迎来到Rust的世界！本教程将手把手带您完成Rust在Windows和Linux系统上的完整安装与配置过程。作为一门注重安全性和性能的系统编程语言，Rust近年来在开发者社区中越来越受欢迎。无论您是完全的编程新手，还是从其他语言转过来的开发者，本教程都将帮助您顺利搭建Rust开发环境。

---

## 一、Rust简介与安装前准备

### 1.1 Rust语言简介

**Rust的特点与优势**

​	Rust是一门系统编程语言，由Mozilla Research开发，于2015年发布1.0版本。它的设计目标是提供内存安全、并发安全，同时保持高性能。

Rust的核心优势包括：

| 特性 | 说明 | 与其他语言对比 |
|------|------|--------------|
| 内存安全 | 编译时检查，无需垃圾回收 | C/C++需手动管理，容易出错；Java/Python有GC但性能开销大 |
| 零成本抽象 | 高级特性不牺牲性能 | 性能接近C/C++，但更安全 |
| 并发安全 | 编译器保证线程安全 | 避免数据竞争，比Go更严格 |
| 所有权系统 | 独特的内存管理机制 | Rust独有的创新 |
| 丰富的类型系统 | 强类型、类型推导 | 结合了静态和动态语言的优点 |
| 现代工具链 | Cargo包管理器、rustfmt等 | 开箱即用的完整生态 |

**Rust的应用场景**

​	Rust适用于以下场景：

```txt
1. 系统编程
   - 操作系统内核
   - 设备驱动程序
   - 文件系统

2. Web后端开发
   - 高性能Web服务器
   - 微服务架构
   - API服务

3. 嵌入式开发
   - IoT设备
   - 实时系统
   - 固件开发

4. 命令行工具
   - ripgrep（文本搜索）
   - exa（ls替代品）
   - bat（cat替代品）

5. WebAssembly
   - 浏览器应用
   - 前端性能优化

6. 区块链
   - 智能合约
   - 加密货币
```

**为什么要学习Rust**

| 理由 | 详细说明 |
|------|---------|
| 就业前景好 | 越来越多的公司采用Rust（Google、Microsoft、Amazon等） |
| 薪资待遇高 | Stack Overflow调查显示Rust开发者薪资位居前列 |
| 学习曲线陡峭但值得 | 虽然难学，但掌握后能力提升显著 |
| 社区活跃友好 | Rust社区以包容和友善著称 |
| 技能可迁移 | 学会Rust后理解其他语言更容易 |

**Rust的版本管理机制**

Rust采用快速迭代的发布周期，每6周发布一个新版本：

| 版本类型 | 更新频率 | 稳定性 | 适用场景 |
|---------|---------|--------|----------|
| Stable（稳定版） | 每6周 | 最稳定 | 生产环境推荐 |
| Beta（测试版） | 每6周 | 较稳定 | 提前测试新特性 |
| Nightly（每夜版） | 每天 | 不稳定 | 体验最新特性、编译器开发 |

版本号格式：`主版本.次版本.修订版本`，例如 `1.75.0`

### 1.2 系统要求检查

在安装Rust之前，需要确认您的系统满足基本要求。

**Windows系统要求**

| 项目 | 最低要求 | 推荐配置 |
|------|---------|----------|
| 操作系统 | Windows 7 SP1 (64位) | Windows 10/11 (64位) |
| CPU | x86-64架构 | 现代多核处理器 |
| 内存 | 2GB RAM | 4GB+ RAM |
| 硬盘空间 | 1.5GB可用空间 | 5GB+（包含工具链和缓存） |
| 显卡 | 无特殊要求 | 无特殊要求 |
| 网络 | 互联网连接（安装时） | 稳定的网络连接 |

**检查Windows版本**：

```powershell
# 在PowerShell中运行
systeminfo | findstr /B /C:"OS Name" /C:"OS Version"
# 输出示例：
# OS Name:                   Microsoft Windows 11 Pro
# OS Version:                10.0.22621 N/A Build 22621
```

**Linux系统要求**

| 发行版 | 最低版本 | 推荐版本 | 说明 |
|--------|---------|----------|------|
| Ubuntu | 16.04 LTS | 22.04 LTS或更新 | 最流行的发行版 |
| Debian | 9 (Stretch) | 11 (Bullseye)或更新 | 稳定性好 |
| CentOS/RHEL | 7 | 8或更新 | 企业环境常用 |
| Fedora | 30 | 最新版本 | 前沿特性 |
| Arch Linux | 滚动更新 | 最新版本 | 激进更新 |
| openSUSE | Leap 15.0 | Leap 15.5或Tumbleweed | 欧洲流行 |

**检查Linux发行版信息**：

```bash
# 查看发行版信息
cat /etc/os-release
# 输出示例（Ubuntu）：
# NAME="Ubuntu"
# VERSION="22.04.3 LTS (Jammy Jellyfish)"
# ID=ubuntu
# ID_LIKE=debian
# PRETTY_NAME="Ubuntu 22.04.3 LTS"

# 查看内核版本
uname -r
# 输出示例：5.15.0-89-generic

# 查看CPU架构
uname -m
# 输出示例：x86_64
```

**硬件配置建议**

| 使用场景 | CPU | 内存 | 硬盘 |
|---------|-----|------|------|
| 学习基础语法 | 双核+ | 2GB | 2GB |
| 小型项目开发 | 四核+ | 4GB | 5GB |
| 大型项目开发 | 六核+ | 8GB+ | 10GB+ |
| 编译大型依赖 | 八核+ | 16GB+ | 20GB+ |

**磁盘空间需求详解**

```txt
Rust工具链占用空间分布：
├── rustup（工具链管理器）      ~50MB
├── stable工具链                ~500MB
│   ├── rustc（编译器）
│   ├── cargo（包管理器）
│   └── 标准库
├── cargo缓存                   ~500MB-5GB（随使用增长）
│   ├── 依赖包源码
│   ├── 编译产物
│   └── 注册表索引
├── 编译目标文件                ~100MB-1GB（每个项目）
└── 文档和示例                  ~200MB

总计：约2-10GB（取决于使用情况）
```

### 1.3 前置依赖了解

Rust需要一些底层工具来完成编译和链接过程。理解这些工具的作用对排查问题很有帮助。

**C/C++编译器的作用**

虽然Rust是独立的编程语言，但它需要C/C++编译器来完成几个关键任务：

| 任务 | 说明 | 为什么需要 |
|------|------|-----------|
| 编译C依赖 | 许多Rust库依赖C库 | 例如OpenSSL、SQLite等 |
| 系统库链接 | 链接操作系统提供的库 | 调用系统API |
| 构建脚本 | 编译build.rs脚本 | 自定义构建逻辑 |
| FFI调用 | 外部函数接口 | 与其他语言互操作 |

**链接器的作用**

链接器（Linker）将编译后的目标文件组合成最终的可执行文件：

```txt
编译流程：
源代码(.rs) → 编译器(rustc) → 目标文件(.o/.obj) 
                                    ↓
                              链接器(ld/link.exe)
                                    ↓
                            可执行文件(.exe/无扩展名)
```

不同平台使用的链接器：

| 平台 | 链接器 | 来源 |
|------|-------|------|
| Windows (MSVC) | link.exe | Visual Studio |
| Windows (GNU) | ld.exe | MinGW/MSYS2 |
| Linux | ld | GNU binutils |
| macOS | ld64 | Xcode |

**包管理器的作用**

包管理器帮助安装和管理系统软件：

| 平台 | 包管理器 | 命令示例 |
|------|---------|---------|
| Windows | Chocolatey | `choco install rust` |
| Ubuntu/Debian | apt | `sudo apt install rustc` |
| CentOS/RHEL | yum/dnf | `sudo yum install rust` |
| Fedora | dnf | `sudo dnf install rust` |
| Arch | pacman | `sudo pacman -S rust` |
| macOS | Homebrew | `brew install rust` |

⚠️ **重要提示**：虽然可以通过系统包管理器安装Rust，但官方强烈推荐使用rustup，因为：
- 系统包管理器的Rust版本通常较旧
- 无法方便地切换版本
- 缺少rustup的管理功能

### 1.4 选择安装方式

**四种主要安装方式对比**

| 安装方式 | 优点 | 缺点 | 推荐度 | 适用场景 |
|---------|------|------|--------|----------|
| rustup（官方） | 版本管理方便、工具链完整、跨平台一致 | 需要网络下载 | ⭐⭐⭐⭐⭐ | 所有场景 |
| 包管理器 | 安装快速、系统集成好 | 版本旧、更新慢、功能受限 | ⭐⭐ | 快速体验 |
| 源码编译 | 最新特性、可自定义 | 耗时长、复杂度高 | ⭐ | 编译器开发 |
| Docker镜像 | 环境隔离、一致性好 | 需要Docker、资源占用 | ⭐⭐⭐ | CI/CD、容器化开发 |

**rustup安装方式（强烈推荐）**

rustup是Rust官方的工具链管理器，类似于Node.js的nvm或Python的pyenv。

优势详解：
1. 版本管理
   - 轻松切换stable/beta/nightly
   - 支持安装特定版本
   - 项目级别版本控制

2. 组件管理
   - 按需安装组件（rustfmt、clippy等）
   - 统一的更新机制
   - 完整的工具链生态

3. 跨平台支持
   - Windows、Linux、macOS统一体验
   - 交叉编译目标管理
   - 一致的命令行接口

4. 自动更新
   - 一条命令更新所有工具
   - 保持最新特性和bug修复

**包管理器安装方式**

通过系统包管理器安装的限制：

| 限制 | 说明 | 影响 |
|------|------|------|
| 版本滞后 | 通常落后官方几个版本 | 无法使用新特性 |
| 无法切换版本 | 只能安装一个版本 | 多项目兼容性问题 |
| 组件不全 | 可能缺少rustfmt、clippy | 开发体验差 |
| 更新不便 | 依赖系统更新周期 | 安全性和性能更新延迟 |

**源码编译安装**

只在以下情况考虑：
- 您是Rust编译器开发者
- 需要未发布的最新特性
- 需要修改编译器本身
- 特殊平台或架构支持

**本教程的选择**

本教程将重点介绍rustup安装方式，这是Rust官方推荐且99%的开发者都在使用的方式。

---

## 二、Windows环境下安装Rust

### 2.1 安装前置工具

Windows上运行Rust需要C++构建工具。Rust支持两种工具链：MSVC（Microsoft Visual C++）和GNU（MinGW）。我们推荐MSVC工具链，因为它与Windows集成更好。

**安装Visual Studio Build Tools**

Visual Studio Build Tools提供了Windows上编译所需的工具，而不需要安装完整的Visual Studio IDE。

**步骤1：下载Build Tools**

访问Microsoft官网下载页面：[https://visualstudio.microsoft.com/zh-hans/downloads/](https://visualstudio.microsoft.com/zh-hans/downloads/)

在页面中找到"用于Visual Studio 的工具" → "生成工具"

| 版本 | 大小 | 说明 |
|------|------|------|
| Build Tools 2022 | ~5MB（安装器） | 最新版本，推荐 |
| Build Tools 2019 | ~5MB（安装器） | 也可使用 |

**步骤2：运行安装器**

双击下载的安装器（`vs_BuildTools.exe`），会打开Visual Studio Installer。

选择以下工作负载：

☑ 使用C++的桌面开发包含的组件：
  - MSVC v143构建工具（x64/x86）
  - Windows 11 SDK
  - C++ CMake工具
  - 测试适配器

**安装空间需求**：

| 组件 | 磁盘空间 |
|------|----------|
| MSVC编译器 | ~2GB |
| Windows SDK | ~1.5GB |
| 其他工具 | ~500MB |
| 总计 | ~4GB |

**步骤3：确认安装**

安装完成后，打开"开发者命令提示符"（Developer Command Prompt）验证：

```cmd
cl
# 输出类似：
# Microsoft (R) C/C++ Optimizing Compiler Version 19.37.32822 for x64
# Copyright (C) Microsoft Corporation.  All rights reserved.
# 
# usage: cl [ option... ] filename... [ /link linkoption... ]
```

**常见问题**：

| 问题 | 原因 | 解决方案 |
|------|------|----------|
| 下载速度慢 | 网络问题 | 使用VPN或等待低峰期 |
| 安装失败 | 磁盘空间不足 | 清理磁盘，保证至少5GB空间 |
| cl命令找不到 | 环境变量未配置 | 使用"开发者命令提示符" |

**安装MSVC工具链（已包含在Build Tools中）**

MSVC（Microsoft Visual C++）工具链包含：

```txt
MSVC工具链组成：
├── cl.exe         - C/C++编译器
├── link.exe       - 链接器
├── lib.exe        - 库管理器
├── nmake.exe      - 构建工具
└── msbuild.exe    - 项目构建系统
```

**安装Windows SDK**

Windows SDK提供了Windows API的头文件和库：

| SDK版本 | 支持系统 | 说明 |
|---------|---------|------|
| Windows 11 SDK | Win11/10/8.1 | 最新特性 |
| Windows 10 SDK | Win10/8.1/7 | 广泛兼容 |

Build Tools安装时会自动包含最新的Windows SDK。

**验证工具链安装**

在PowerShell中运行以下命令验证：

```powershell
# 检查MSVC编译器
where.exe cl
# 输出：C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\...\cl.exe

# 检查链接器
where.exe link
# 输出：C:\Program Files (x86)\Microsoft Visual Studio\2022\BuildTools\VC\Tools\MSVC\...\link.exe

# 检查Windows SDK
dir "C:\Program Files (x86)\Windows Kits\10\Include"
# 应该看到SDK版本目录，如：10.0.22621.0
```

### 2.2 使用rustup安装（推荐）

现在开始安装Rust本身。这是最关键的步骤。

**下载rustup-init.exe**

访问Rust官方网站：[https://www.rust-lang.org/zh-CN/tools/install](https://www.rust-lang.org/zh-CN/tools/install)

或直接下载链接：[https://win.rustup.rs/x86_64](https://win.rustup.rs/x86_64)

文件大小：约8MB

**运行安装程序**

双击下载的`rustup-init.exe`，会打开命令行窗口显示：

```txt
Welcome to Rust!

This will download and install the official compiler for the Rust
programming language, and its package manager, Cargo.

Rustup metadata and toolchains will be installed into the Rustup
home directory, located at:

  C:\Users\YourName\.rustup

This can be modified with the RUSTUP_HOME environment variable.

The Cargo home directory is located at:

  C:\Users\YourName\.cargo

This can be modified with the CARGO_HOME environment variable.

The cargo, rustc, rustup and other commands will be added to
Cargo's bin directory, located at:

  C:\Users\YourName\.cargo\bin

This path will then be added to your PATH environment variable by
modifying the HKEY_CURRENT_USER/Environment/PATH registry key.

You can uninstall at any time with rustup self uninstall and
these changes will be reverted.

Current installation options:

   default host triple: x86_64-pc-windows-msvc
     default toolchain: stable (default)
               profile: default
  modify PATH variable: yes

                                                                                                                  
1) Proceed with standard installation (default - just press enter)                                                 
2) Customize installation 
3) Cancel installation 
>   
```

**选择安装选项**

对于初学者，推荐选择选项1（默认安装）：

| 选项 | 说明 | 推荐度 |
|------|------|--------|
| 1) Proceed | 默认配置，stable版本，MSVC工具链 | ⭐⭐⭐⭐⭐ |
| 2) Customize | 自定义工具链、安装路径等 | ⭐⭐⭐ |
| 3) Cancel | 取消安装 | - |

输入`1`并按回车，开始安装。

**安装过程详解**

安装过程中会看到类似的输出：

```txt
info: profile set to 'default' 
info: default host triple is x86_64-pc-windows-msvc 
info: syncing channel updates for 'stable-x86_64-pc-windows-msvc'
info: latest update on 2025-12-11, rust version 1.92.0 (ded5c06cf 2025-12-08) 
info: downloading component 'cargo' 
info: downloading component 'clippy'   
info: downloading component 'rust-docs' 
 20.5 MiB /  20.5 MiB (100 %)  12.2 MiB/s in  1s   
info: downloading component 'rust-std'     
 20.8 MiB /  20.8 MiB (100 %)  12.5 MiB/s in  1s   
info: downloading component 'rustc'       
 54.5 MiB /  68.6 MiB ( 79 %)  25.6 KiB/s in  1m 48s ETA:  9m 26s   
info: retrying download for 'https://static.rust-lang.org/dist/2025-12-11/rustc-1.92.0-x86_64-pc-windows-msvc.tar.xz'   
 68.6 MiB /  68.6 MiB (100 %)   5.4 MiB/s in 11s  
info: downloading component 'rustfmt'    
info: installing component 'cargo'    
info: installing component 'clippy'    
info: installing component 'rust-docs'  
 20.5 MiB /  20.5 MiB (100 %)   2.9 MiB/s in  6s  
info: installing component 'rust-std'   
info: installing component 'rustc'    
 68.6 MiB /  68.6 MiB (100 %)  26.9 MiB/s in  2s  
info: installing component 'rustfmt'  
info: default toolchain set to 'stable-x86_64-pc-windows-msvc'                                                                                                                         
  stable-x86_64-pc-windows-msvc installed - rustc 1.92.0 (ded5c06cf 2025-12-08)                                                                                                                          
Rust is installed now. Great! 

To get started you may need to restart your current shell. 
This would reload its PATH environment variable to include    
Cargo's bin directory (%USERPROFILE%\.cargo\bin).                                                                     
Press the Enter key to continue.  
```

下载的组件说明：

| 组件 | 大小 | 说明 |
|------|------|------|
| cargo | ~10MB | 包管理器和构建工具 |
| clippy | ~5MB | 代码检查工具 |
| rust-docs | ~20MB | 离线文档 |
| rust-std | ~50MB | 标准库 |
| rustc | ~100MB | 编译器 |
| rustfmt | ~5MB | 代码格式化工具 |
| 总计 | ~190MB | 完整工具链 |

**验证安装是否成功**

⚠️ **重要**：安装完成后，需要重新打开命令行窗口（或重启终端），让PATH环境变量生效。

打开新的PowerShell窗口，运行：

```powershell
# 检查rustc版本
rustc --version
# 输出：rustc 1.75.0 (82e1608df 2023-12-21)

# 检查cargo版本
cargo --version
# 输出：cargo 1.75.0 (1d8b05cdd 2023-11-20)

# 检查rustup版本
rustup --version
# 输出：rustup 1.26.0 (5af9b9484 2023-04-05)

# 查看已安装的工具链
rustup show
# 输出：
# Default host: x86_64-pc-windows-msvc
# rustup home:  C:\Users\YourName\.rustup
# 
# installed toolchains
# --------------------
# stable-x86_64-pc-windows-msvc (active, default)

# active toolchain
# ----------------
# name: stable-x86_64-pc-windows-msvc
# active because: it's the default toolchain
# installed targets:
#   x86_64-pc-windows-msvc
```

如果所有命令都正常输出版本信息，恭喜您！Rust已成功安装。

### 2.3 配置环境变量

rustup安装时会自动配置Windows环境变量，但了解它们对排查问题很有帮助。

**Rust相关环境变量**

| 变量名 | 默认值 | 作用 |
|---------|---------|------|
| RUSTUP_HOME | `%USERPROFILE%\.rustup` | rustup数据目录 |
| CARGO_HOME | `%USERPROFILE%\.cargo` | cargo数据目录 |
| PATH | ...;`%CARGO_HOME%\bin` | 可执行文件路径 |

**查看环境变量**

```powershell
# 查看PATH
$env:PATH -split ';' | Select-String cargo
# 输出：C:\Users\YourName\.cargo\bin

# 查看RUST_HOME
$env:RUSTUP_HOME
# 输出：C:\Users\YourName\.rustup

# 查看CARGO_HOME
$env:CARGO_HOME
# 输出：C:\Users\YourName\.cargo
```

**目录结构**

```txt
C:\Users\YourName\
├── .rustup\              # rustup目录
│   ├── toolchains\     # 工具链存放位置
│   ├── downloads\      # 下载缓存
│   └── settings.toml   # 配置文件
└── .cargo\               # cargo目录
    ├── bin\            # 可执行文件
    │   ├── cargo.exe
    │   ├── rustc.exe
    │   └── rustup.exe
    ├── registry\       # 依赖包注册表
    └── config.toml     # cargo配置
```

### 2.7 验证Windows安装

**创建第一个Rust程序**

```powershell
# 创建新项目
cargo new hello_rust
cd hello_rust

# 查看项目结构
tree /F
# 输出：
# hello_rust
# │   Cargo.toml
# │
# └───src
#         main.rs

# 编译并运行
cargo run
# 输出：
#    Compiling hello_rust v0.1.0 (E:\...\hello_rust)
#     Finished dev [unoptimized + debuginfo] target(s) in 2.34s
#      Running `target\debug\hello_rust.exe`
# Hello, world!
```

**默认生成的main.rs代码**

```rust
fn main() {
    println!("Hello, world!");
    // 输出：Hello, world!
}
```

恭喜！您已成功在Windows上安装Rust并运行了第一个程序！

---

## 三、Linux环境下安装Rust

### 3.1 Ubuntu/Debian系统安装

**安装前置依赖**

```bash
# 更新包管理器
sudo apt update
# 输出：Get:1 http://archive.ubuntu.com/ubuntu jammy InRelease [270 kB]
# ...

# 安装必要工具
sudo apt install -y build-essential curl
# 输出：Reading package lists... Done
# Building dependency tree... Done
# ...
# Setting up build-essential (12.9ubuntu3) ...

# 验证安装
gcc --version
# 输出：gcc (Ubuntu 11.4.0-1ubuntu1~22.04) 11.4.0

curl --version
# 输出：curl 7.81.0 (x86_64-pc-linux-gnu)
```

**build-essential包含的工具**

| 工具 | 说明 |
|------|------|
| gcc | GNU C编译器 |
| g++ | GNU C++编译器 |
| make | 构建工具 |
| libc6-dev | C标准库开发文件 |

**使用rustup安装**

```bash
# 下载并运行安装脚本
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 会显示类似输出：
# Welcome to Rust!
# 
# This will download and install the official compiler for the Rust
# programming language, and its package manager, Cargo.
# ...
# 
# 1) Proceed with installation (default)
# 2) Customize installation
# 3) Cancel installation
# >

# 输入1按回车
```

**配置Shell环境**

```bash
# 安装完成后，添加到PATH
source "$HOME/.cargo/env"

# 或者重新加载.bashrc
source ~/.bashrc

# 验证安装
rustc --version
# 输出：rustc 1.75.0 (82e1608df 2023-12-21)

cargo --version  
# 输出：cargo 1.75.0 (1d8b05cdd 2023-11-20)
```

**测试程序**

```bash
# 创建测试项目
cargo new hello_linux
cd hello_linux

# 运行
cargo run
# 输出：
#    Compiling hello_linux v0.1.0 (/home/user/hello_linux)
#     Finished dev [unoptimized + debuginfo] target(s) in 1.23s
#      Running `target/debug/hello_linux`
# Hello, world!
```

### 3.2 CentOS/RHEL系统安装

```bash
# 安装开发工具
sudo yum groupinstall "Development Tools" -y
sudo yum install curl -y

# 使用rustup安装
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

# 配置环境
source "$HOME/.cargo/env"

# 验证
rustc --version
# 输出：rustc 1.75.0 (82e1608df 2023-12-21)
```

---

## 四、Rustup工具详解

### 4.1 Rustup简介

​	rustup是Rust的工具链管理器，一个工具管理所有其他工具。

**rustup与其他工具的关系**

```txt
rustup（管理器）
  │
  ├── rustc（编译器）
  ├── cargo（包管理器）
  ├── rustfmt（代码格式化）
  ├── clippy（代码检查）
  └── rust-docs（文档）
```

### 4.2 工具链管理

**三种版本渠道**

| 版本 | 更新频率 | 稳定性 | 适用场景 |
|------|---------|--------|----------|
| stable | 6周 | 高 | 生产环境 |
| beta | 6周 | 中 | 提前测试 |
| nightly | 每天 | 低 | 实验特性 |

**安装多个工具链**

```bash
# 安装beta版本
rustup install beta
# 输出：info: syncing channel updates for 'beta-x86_64-unknown-linux-gnu'
# ...

# 安装nightly版本  
rustup install nightly
# 输出：info: syncing channel updates for 'nightly-x86_64-unknown-linux-gnu'
# ...

# 查看已安装的工具链
rustup toolchain list
# 输出：
# stable-x86_64-unknown-linux-gnu (default)
# beta-x86_64-unknown-linux-gnu
# nightly-x86_64-unknown-linux-gnu
```

**切换默认工具链**

```bash
# 切换到nightly
rustup default nightly
# 输出：info: using existing install for 'nightly-x86_64-unknown-linux-gnu'
# info: default toolchain set to 'nightly-x86_64-unknown-linux-gnu'

rustc --version
# 输出：rustc 1.77.0-nightly (a2d9d73e6 2024-01-15)

# 切回 stable
rustup default stable
# 输出：info: using existing install for 'stable-x86_64-unknown-linux-gnu'  
# info: default toolchain set to 'stable-x86_64-unknown-linux-gnu'
```

### 4.6 Rustup常用命令

| 命令 | 作用 | 示例 |
|------|------|------|
| rustup update | 更新所有工具链 | `rustup update` |
| rustup show | 查看当前配置 | `rustup show` |
| rustup doc | 打开离线文档 | `rustup doc --book` |
| rustup component | 管理组件 | `rustup component add rustfmt` |
| rustup self update | 更新rustup本身 | `rustup self update` |

---

## 五、Cargo包管理器

### 5.1 Cargo简介

​	Cargo是Rust的包管理器和构建工具，类似于npm（Node.js）或pip（Python）。

**Cargo的核心功能**

| 功能 | 说明 |
|------|------|
| 项目管理 | 创建、编译、测试项目 |
| 依赖管理 | 下载和管理第三方库 |
| 构建系统 | 编译代码，生成可执行文件 |
| 文档生成 | 自动生成API文档 |
| 发布管理 | 发布到crates.io |

### 5.2 Cargo基本命令

```bash
# 创建新项目
cargo new my_project
# 输出：Created binary (application) `my_project` package

# 创建库项目
cargo new --lib my_library  
# 输出：Created library `my_library` package

# 编译项目
cargo build
# 输出：
#    Compiling my_project v0.1.0
#     Finished dev [unoptimized + debuginfo] target(s) in 0.50s

# 运行项目
cargo run
# 输出：
#     Finished dev [unoptimized + debuginfo] target(s) in 0.02s  
#      Running `target/debug/my_project`
# Hello, world!

# 检查代码（不生成可执行文件）
cargo check
# 输出：
#     Checking my_project v0.1.0
#     Finished dev [unoptimized + debuginfo] target(s) in 0.15s

# 运行测试
cargo test
# 输出：running 0 tests
# test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured
```

**编译模式对比**

| 模式 | 命令 | 优化级别 | 编译速度 | 运行速度 | 使用场景 |
|------|------|--------|--------|--------|----------|
| Debug | `cargo build` | 无 | 快 | 慢 | 开发调试 |
| Release | `cargo build --release` | 高 | 慢 | 快 | 生产部署 |

---

## 六、配置国内镜像源

### 6.1 为什么需要镜像源

​	由于网络原因，国内访问 crates.io 和 GitHub 等服务可能很慢。配置国内镜像可以显著提速。

**速度对比**

| 源 | 下载速度 | 稳定性 |
|------|--------|--------|
| 官方源 | 50-200KB/s | 不稳定 |
| 中科大镜像 | 5-20MB/s | 稳定 |
| 字节跳动镜像 | 5-20MB/s | 稳定 |
| 清华镜像 | 5-20MB/s | 稳定 |

### 6.2 配置Cargo镜像

**配置文件位置**

Windows: `C:\Users\YourName\.cargo\config.toml`

Linux/macOS: `~/.cargo/config.toml`

> 如果 cargo 版本低于 1.68，则必须设置为完整克隆仓库，`[source.ustc]` 里的 `registry` 需要修改为：
>
> ```toml
> [source.ustc]
> registry = "https://mirrors.ustc.edu.cn/crates.io-index/"
> ```
>
> 完整克隆仓库速度**远慢于**新版的稀疏索引，因此**强烈建议升级 cargo 版本**。详见[相关镜像](https://mirrors.ustc.edu.cn/help/crates.io-index.html#related-mirrors)。
>
> 如果正在使用的 cargo 版本低于 1.38，则需要修改的文件为 `config` 文件，而不是 `config.toml` 文件。

**创建配置文件**

Windows PowerShell:
```powershell
# 创建配置文件
New-Item -Path "$env:USERPROFILE\.cargo\config.toml" -ItemType File -Force

# 使用记事本编辑
notepad "$env:USERPROFILE\.cargo\config.toml"
```

Linux/macOS:
```bash
# 创建配置文件
mkdir -p ~/.cargo
touch ~/.cargo/config.toml

# 使用vim编辑
vim ~/.cargo/config.toml
```

**中科大镜像配置（推荐）**

参见: [https://mirrors.ustc.edu.cn/help/crates.io-index.html](https://mirrors.ustc.edu.cn/help/crates.io-index.html)

在 config.toml 中填写：

```toml
[source.crates-io]
replace-with = 'ustc'

[source.ustc]
registry = "sparse+https://mirrors.ustc.edu.cn/crates.io-index/"

[registries.ustc]
index = "sparse+https://mirrors.ustc.edu.cn/crates.io-index/"
```

**字节跳动镜像配置**

​	参见: [https://rsproxy.cn/#getStarted](https://rsproxy.cn/#getStarted)

```toml
[source.crates-io]
replace-with = 'rsproxy-sparse'
[source.rsproxy]
registry = "https://rsproxy.cn/crates.io-index"
[source.rsproxy-sparse]
registry = "sparse+https://rsproxy.cn/index/"
[registries.rsproxy]
index = "https://rsproxy.cn/crates.io-index"
[net]
git-fetch-with-cli = true
```

**清华镜像配置**

参见: [https://mirrors.tuna.tsinghua.edu.cn/help/crates.io-index/](https://mirrors.tuna.tsinghua.edu.cn/help/crates.io-index/)

```toml
[source.crates-io]
replace-with = 'mirror'

[source.mirror]
registry = "sparse+https://mirrors.tuna.tsinghua.edu.cn/crates.io-index/"

[registries.mirror]
index = "sparse+https://mirrors.tuna.tsinghua.edu.cn/crates.io-index/"
```

> 注：`sparse+` 表示在使用稀疏索引，链接末尾的 `/` 不能缺少。
>
> 注：`$CARGO_HOME`：在 Windows 系统默认为：`%USERPROFILE%\.cargo`，在类 Unix 系统默认为：`$HOME/.cargo`。
>
> 注：cargo 仍会尝试读取不带 `.toml` 扩展名的配置文件（即 `$CARGO_HOME/config`），但从 1.39 版本起，cargo 引入了对 `.toml` 扩展名的支持，并将其设为首选格式。请根据使用的 cargo 版本选择适当的配置文件名。
>
> 注：使用 `cargo search`、`cargo info` 等命令时需要添加 `--registry mirror`，例如 `cargo search --registry mirror reqwest`。

**验证镜像配置**

```bash
# 创建测试项目
cargo new mirror_test
cd mirror_test

# 添加依赖
cargo add serde
# 输出：
#     Updating `rsproxy` index
#       Adding serde v1.0.193 to dependencies
# 注意这里显示的是镜像名称

# 计时下载
cargo build
# 应该很快完成（几秒内）
```

### 6.3 配置Rustup镜像

**设置环境变量**

Windows PowerShell（永久生效）：
```powershell
# 设置Rustup镜像
[System.Environment]::SetEnvironmentVariable('RUSTUP_DIST_SERVER', 'https://rsproxy.cn', 'User')
[System.Environment]::SetEnvironmentVariable('RUSTUP_UPDATE_ROOT', 'https://rsproxy.cn/rustup', 'User')

# 验证
$env:RUSTUP_DIST_SERVER
# 输出：https://rsproxy.cn
```

Linux/macOS（添加到 ~/.bashrc 或 ~/.zshrc）：
```bash
export RUSTUP_DIST_SERVER="https://rsproxy.cn"
export RUSTUP_UPDATE_ROOT="https://rsproxy.cn/rustup"

# 重新加载
source ~/.bashrc

# 验证
echo $RUSTUP_DIST_SERVER
# 输出：https://rsproxy.cn
```

**测试Rustup镜像**

```bash
# 更新Rust
rustup update
# 输出：
# info: syncing channel updates for 'stable-x86_64-unknown-linux-gnu'
# info: checking for self-updates
# ...
# 会从镜像下载，速度很快
```

---

## 七、IDE和编辑器配置

### 7.1 Visual Studio Code配置

**安装VS Code**

1. 访问 https://code.visualstudio.com/
2. 下载并安装
3. 打开VS Code

**安装Rust扩展**

| 扩展名称 | 功能 | 推荐度 |
|---------|------|--------|
| rust-analyzer | Rust语言服务器，提供代码补全、跳转等 | ⭐⭐⭐⭐⭐ |
| CodeLLDB | 调试器支持 | ⭐⭐⭐⭐ |
| crates | 依赖管理，显示版本信息 | ⭐⭐⭐ |
| Even Better TOML | TOML文件支持 | ⭐⭐⭐ |

**安装rust-analyzer**

1. 打开VS Code
2. 按Ctrl+Shift+X打开扩展市场
3. 搜索"rust-analyzer"
4. 点击"Install"

**配置rust-analyzer**

按Ctrl+,打开设置，搜索"rust-analyzer"，推荐配置：

```json
{
  "rust-analyzer.check.command": "clippy",
  "rust-analyzer.cargo.loadOutDirsFromCheck": true,
  "rust-analyzer.procMacro.enable": true
}
```

**创建调试配置**

创建 .vscode/launch.json：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "lldb",
      "request": "launch",
      "name": "Debug",
      "cargo": {
        "args": [
          "build",
          "--bin=${workspaceFolderBasename}",
          "--package=${workspaceFolderBasename}"
        ],
        "filter": {
          "name": "${workspaceFolderBasename}",
          "kind": "bin"
        }
      },
      "args": [],
      "cwd": "${workspaceFolder}"
    }
  ]
}
```

**测试配置**

创建测试项目：
```bash
cargo new vscode_test
cd vscode_test
code .
```

打开 src/main.rs，应该看到：
- 语法高亮
- 代码补全
- 错误提示

### 7.2 IntelliJ IDEA配置

**安装Rust插件**

1. 打开IDEA
2. File → Settings → Plugins
3. 搜索"Rust"
4. 安装"Rust"插件
5. 重启 IDE

**功能特性**

| 功能 | 说明 |
|------|------|
| 代码补全 | 智能补全，支持导入 |
| 代码导航 | 跳转到定义、查找引用 |
| 重构 | 重命名、提取变量等 |
| 调试 | 支持断点调试 |
| 集成Cargo | 右键菜单直接执行 |

### 7.3 其他编辑器

**Vim/Neovim配置**

使用rust.vim插件：
```vim
" 在 .vimrc 中添加
Plug 'rust-lang/rust.vim'

" 启用自动格式化
let g:rustfmt_autosave = 1
```

**Sublime Text配置**

1. 安装Package Control
2. 安装"Rust Enhanced"
3. 安装"LSP"和"LSP-rust-analyzer"

---

## 八、Rust工具链组件详解

### 8.1 Rustc编译器

**Rustc基本使用**

```bash
# 创建源文件
echo 'fn main() { println!("Hello from rustc!"); }' > hello.rs

# 编译
rustc hello.rs
# 生成 hello.exe (Windows) 或 hello (Linux)

# 运行
./hello
# 输出：Hello from rustc!
```

**编译选项**

| 选项 | 作用 | 示例 |
|------|------|------|
| `-O` | 优化编译 | `rustc -O hello.rs` |
| `--edition` | 指定Rust版本 | `rustc --edition 2021 hello.rs` |
| `-o` | 指定输出文件名 | `rustc -o myapp hello.rs` |
| `--crate-type` | 指定生成类型 | `rustc --crate-type lib mylib.rs` |

### 8.2 Rustfmt代码格式化

**安装rustfmt**

```bash
rustup component add rustfmt
# 输出：info: component 'rustfmt' is up to date
```

**使用rustfmt**

创建测试文件 ugly.rs：
```rust
fn main(){let x=5;let y=10;println!("{}",x+y);}
```

格式化：
```bash
rustfmt ugly.rs
```

格式化后：
```rust
fn main() {
    let x = 5;
    let y = 10;
    println!("{}", x + y);
    // 输出：15
}
```

**Cargo集成**

```bash
# 格式化整个项目
cargo fmt

# 检查是否符合格式（CI中使用）
cargo fmt -- --check
```

### 8.3 Clippy代码检查

**安装clippy**

```bash
rustup component add clippy
# 输出：info: component 'clippy' is up to date
```

**使用clippy**

创建测试项目：
```rust
// src/main.rs
fn main() {
    let x = 5;
    let y = x; // 未使用的变量
    println!("{}", x);
}
```

运行lippy：
```bash
cargo clippy
# 输出：
# warning: unused variable: `y`
#  --> src/main.rs:3:9
#   |
# 3 |     let y = x;
#   |         ^ help: if this is intentional, prefix it with an underscore: `_y`
```

**Clippy检查类型**

| 类型 | 说明 | 例子 |
|------|------|------|
| 性能 | 性能问题 | 不必要的clone |
| 正确性 | 逻辑错误 | 可疑的比较 |
| 可读性 | 代码风格 | 过长的函数 |
| 复杂度 | 代码复杂度 | 嵌套太深 |

---

## 十三、常见问题与解决方案

### 13.1 安装错误处理

**Windows常见问题**

| 问题 | 错误信息 | 原因 | 解决方案 |
|------|---------|------|----------|
| MSVC未安装 | "link.exe not found" | 缺少C++工具 | 安装Build Tools |
| 权限不足 | "Access denied" | 需要管理员权限 | 右键"以管理员身份运行" |
| 网络连接失败 | "Connection timeout" | 网络问题 | 配置镜像源或使用代理 |
| PATH未更新 | "rustc not found" | 环境变量未生效 | 重启终端或系统 |

**Linux常见问题**

```bash
# 问题1：缺少gcc
error: linker `cc` not found
# 解决：
sudo apt install build-essential  # Ubuntu/Debian
sudo yum install gcc              # CentOS/RHEL

# 问题2：curl未安装
bash: curl: command not found
# 解决：
sudo apt install curl

# 问题3：权限问题
Permission denied
# 解决：
chmod +x ~/.cargo/bin/rustc
```

### 13.2 编译错误排查

**常见编译错误**

```rust
// 错误1：变量未初始化
fn main() {
    let x;
    println!("{}", x);
    // 错误：use of possibly-uninitialized variable: `x`
}

// 解决：
fn main() {
    let x = 5;
    println!("{}", x);
    // 输出：5
}

// 错误2：不可变变量修改
fn main() {
    let x = 5;
    x = 10;  // 错误：cannot assign twice to immutable variable
    println!("{}", x);
}

// 解决：
fn main() {
    let mut x = 5;
    x = 10;
    println!("{}", x);
    // 输出：10
}
```

### 13.3 运行时错误

**Panic错误**

```rust
fn main() {
    let v = vec![1, 2, 3];
    let x = v[10];  // 数组越界
    println!("{}", x);
    // 运行时panic：index out of bounds
}

// 安全处理：
fn main() {
    let v = vec![1, 2, 3];
    match v.get(10) {
        Some(x) => println!("{}", x),
        None => println!("索引越界"),
        // 输出：索引越界
    }
}
```

---

## 附录A：命令速查表

### Rustup命令

| 命令 | 作用 |
|------|------|
| `rustup update` | 更新所有工具链 |
| `rustup install <version>` | 安装特定版本 |
| `rustup default <version>` | 设置默认工具链 |
| `rustup show` | 显示当前配置 |
| `rustup component add <name>` | 添加组件 |
| `rustup doc` | 打开文档 |
| `rustup self uninstall` | 卸载Rust |

### Cargo命令

| 命令 | 作用 |
|------|------|
| `cargo new <name>` | 创建新项目 |
| `cargo build` | 编译项目 |
| `cargo run` | 编译并运行 |
| `cargo test` | 运行测试 |
| `cargo check` | 检查代码 |
| `cargo clean` | 清理编译产物 |
| `cargo doc` | 生成文档 |
| `cargo add <crate>` | 添加依赖 |

---

## 附录B：系统要求对照表

| 平台 | CPU | 内存 | 硬盘 | 操作系统 |
|------|-----|------|------|----------|
| Windows | x86_64 | 2GB+ | 5GB+ | Win7 SP1+ |
| Linux | x86_64 | 2GB+ | 5GB+ | 内核3.2+ |
| macOS | x86_64/ARM64 | 2GB+ | 5GB+ | 10.12+ |

---

## 附录C：镜像源列表

| 镜像 | URL | 维护方 |
|------|-----|--------|
| 中科大 | https://mirrors.ustc.edu.cn | 中国科学技术大学 |
| 字节跳动 | https://rsproxy.cn | 字节跳动 |
| 清华 | https://mirrors.tuna.tsinghua.edu.cn | 清华大学 |
| 上交 | https://mirrors.sjtug.sjtu.edu.cn | 上海交通大学 |

---

## 总结

恭喜您完成Rust安装和环境配置！现在您已经掌握：

✅ 在Windows和Linux上安装Rust  
✅ 配置IDE和编辑器  
✅ 使用国内镜像加速下载  
✅ 掌握rustup和cargo基本命令  
✅ 了解常见问题的解决方法  

**下一步**：开始学习Rust语法，编写更多有趣的程序！

**学习资源**：
- 官方书籍：https://doc.rust-lang.org/book/
- Rust中文社区：https://rustcc.cn/
- Rust练习题：https://github.com/rust-lang/rustlings

**最后提示**：
Rust的学习曲线较陡，但请不要气馁。每个编译器错误都是学习的机会，每次成功编译都是进步的证明。加油！