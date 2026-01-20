> 客户跑路，所以把教程思路讲解一下，做个记录
> 本文档详细介绍如何使用 XMCrack 工具集移除 H5GG 类型插件中被非法添加的验证系统，并恢复软件的正常使用。

---

## 目录

1. [项目概述](#1-项目概述)
2. [技术原理](#2-技术原理)
3. [环境准备](#3-环境准备)
4. [工具详解](#4-工具详解)
5. [实战操作流程](#5-实战操作流程)
6. [高级定制](#6-高级定制)
7. [常见问题排查](#7-常见问题排查)
8. [附录](#附录)

---

## 1. 项目概述

### 1.1 项目背景

XMCrack 是一套针对 H5GG 类型 iOS 越狱插件的验证移除工具集。当你的软件被他人非法添加卡密验证系统后，可以使用本工具恢复软件的正常功能。

### 1.2 工具组成

| 文件 | 类型 | 用途 |
|------|------|------|
| `patch_dylib.py` | Python 脚本 | 静态二进制补丁，移除验证代码 |
| `XMCrack.xm` | Logos 源码 | 原生 UI 定制插件 |
| `XMCrack.dylib` | 动态库 | 编译后的定制插件 |

### 1.3 验证系统分析

H5GG 插件的验证体系通常包含两层：

```
┌─────────────────────────────────────────────────────┐
│                    前端层 (HTML/JS)                  │
│  ┌───────────────┐  ┌───────────────┐              │
│  │ 卡密输入框     │  │ 功能菜单      │              │
│  │ keyInputOverlay│  │ menuContainer │              │
│  └───────────────┘  └───────────────┘              │
├─────────────────────────────────────────────────────┤
│                    原生层 (Objective-C)              │
│  ┌───────────────┐  ┌───────────────┐              │
│  │ FloatButton   │  │ 验证逻辑      │              │
│  │ 悬浮球控件     │  │ 时间/权限校验  │              │
│  └───────────────┘  └───────────────┘              │
└─────────────────────────────────────────────────────┘
```

---

## 2. 技术原理

### 2.1 静态补丁原理

通过直接修改 `.dylib` 二进制文件中的字节数据，实现：

1. **文本替换**：用空格覆盖验证相关的字符串
2. **函数屏蔽**：将函数调用替换为 `void(0)`
3. **HTML 修改**：改变 DOM 元素的 ID 和样式

```
原始代码: showKeyInput();
补丁后:   void(0);       
         ↑ 长度必须相同，用空格填充
```

### 2.2 动态绕过原理

使用 Frida 在运行时注入 JavaScript 代码到 WebView：

```
App 启动 → Frida 附加 → 扫描 UIWebView → 注入 JS Payload → 隐藏验证 UI
```

### 2.3 原生 Hook 原理

使用 Logos/Theos 框架 Hook Objective-C 方法：

```objective-c
%hook FloatButton
- (void)setImage:(UIImage *)image {
    // 拦截图片设置，替换为自定义图标
    %orig(ourCustomImage);
}
%end
```

---

## 3. 环境准备

### 3.1 必需软件

#### macOS 开发环境

```bash
# 1. 安装 Homebrew (如未安装)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# 2. 安装 ldid (伪签名工具)
brew install ldid

# 3. 安装 Python 3 (如未安装)
brew install python3

# 4. 验证安装
ldid -h
python3 --version
```

#### Xcode 配置

1. 从 App Store 安装 Xcode
2. 安装命令行工具：
```bash
xcode-select --install
```

#### Theos 安装 (可选，用于编译 .xm)

```bash
# 设置环境变量
echo 'export THEOS=~/theos' >> ~/.zshrc
echo 'export PATH=$THEOS/bin:$PATH' >> ~/.zshrc
source ~/.zshrc

# 克隆 Theos
git clone --recursive https://github.com/theos/theos.git $THEOS
```

### 3.2 Frida 环境 (动态分析用)

```bash
# 安装 Frida 工具
pip3 install frida-tools

# 验证安装
frida --version
```

### 3.3 越狱设备要求

| 要求 | 说明 |
|------|------|
| iOS 版本 | 7.0+ |
| 越狱状态 | 已越狱 |
| 必装插件 | MobileSubstrate / Substitute |
| 可选插件 | Frida (用于动态调试) |

---

## 4. 工具详解

### 4.1 patch_dylib.py - 静态补丁脚本

#### 配置说明

```python
# 文件路径配置 (修改为你的实际路径)
DYLIB_ORIGINAL = "/path/to/original.dylib"  # 原始文件
OUTPUT_PATH = "/path/to/patched.dylib"       # 输出文件
```

#### 补丁类型详解

**类型一：文本补丁 (text_patches)**

用于清除硬编码的文本信息：

```python
text_patches = [
    # (原始字节, 描述)
    (b'952812897', 'QQ号'),           # 纯 ASCII
    ("中文文本".encode('utf-8'), '描述'),  # UTF-8 编码
]
```

**类型二：函数调用补丁 (call_patches)**

用于屏蔽 JavaScript 函数调用：

```python
call_patches = [
    # (原始代码, 替换代码, 描述)
    (b'showKeyInput();', b'void(0);       ', '显示卡密框'),
    # 注意：替换代码长度必须与原始代码相同
]
```

**类型三：HTML 结构补丁 (html_patches)**

用于修改嵌入的 HTML/CSS：

```python
html_patches = [
    # 隐藏验证遮罩
    (b'class="key-input-overlay"', b'style="display:none;"    ', '隐藏遮罩'),
    
    # 破坏元素 ID (防止 JS 找到)
    (b'id="keyInputOverlay"', b'id="keyInputOverlAX"', '破坏ID'),
    
    # 强制显示菜单
    (b'style="display: none;"', b'style="display: flex;"', '显示菜单'),
]
```

#### 字节对齐规则

```
重要：替换字节的长度必须等于原始字节的长度！

原始: showKeyInput();     (16 字节)
替换: void(0);            (8 字节)
填充: void(0);_______     (8 + 8 = 16 字节，用空格填充)
```

### 4.2 XMCrack.xm - 原生定制插件

#### 功能说明

Hook `FloatButton` 类，实现：
1. 自定义悬浮球图标
2. 阻止原始图标恢复

#### 代码结构

```objective-c
%hook FloatButton

// Hook 1: 视图加载时下载自定义图标
- (void)didMoveToWindow {
    %orig;
    // 异步下载图片
    // 使用关联对象存储
}

// Hook 2: 拦截图片设置
- (void)setImage:(UIImage *)image {
    // 只允许设置我们的图片
    // 阻止其他图片
}

%end
```

#### 自定义图标配置

```objective-c
// 修改这个 URL 为你的图标地址
NSURL *url = [NSURL URLWithString:@"https://your-image-host.com/icon.png"];
```

**图片要求：**
- 格式：PNG 或 JPG
- 尺寸：建议 120x120 像素
- 链接：必须是直链 (以 .png/.jpg 结尾)

---

## 5. 实战操作流程

### 5.1 方案选择

```
┌─────────────────────────────────────────────────────────┐
│                    选择合适的方案                        │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  需要永久移除验证？                                      │
│       │                                                 │
│       ├── 是 ──→ 使用 patch_dylib.py (静态补丁)         │
│       │                                                 │
│       └── 需要定制 UI？ │
│                 │                          │
│                 └── 是 ──→ 编译 XMCrack    │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 5.2 方案 A：静态补丁 (推荐)

#### 步骤 1：备份原始文件

```bash
# 创建工作目录
mkdir -p ~/Desktop/patch_work
cd ~/Desktop/patch_work

# 复制原始 dylib 并备份
cp /path/to/original.dylib ./target.dylib
cp ./target.dylib ./target_backup.dylib
```

#### 步骤 2：配置补丁脚本

编辑 `patch_dylib.py`：

```python
# 修改这两行为你的实际路径
DYLIB_ORIGINAL = "/Users/你的用户名/Desktop/patch_work/target_backup.dylib"
OUTPUT_PATH = "/Users/你的用户名/Desktop/patch_work/target_patched.dylib"
```

#### 步骤 3：分析目标文件 (可选)

使用 `strings` 命令查看可能需要补丁的字符串：

```bash
# 提取所有字符串
strings target.dylib > strings.txt

# 搜索关键词
grep -i "key" strings.txt
grep -i "activation" strings.txt
grep -i "input" strings.txt
```

#### 步骤 4：执行补丁

```bash
python3 patch_dylib.py
```

**预期输出：**

```
[*] 正在读取: /path/to/target_backup.dylib
[*] 文件大小: 1234567 字节

=== 正在处理：文本补丁 ===
[+] 已清理: QQ号1 (1处)
[+] 已清理: 品牌名称 (3处)

=== 正在处理：函数调用补丁 ===
[+] 已屏蔽: 显示卡密输入框 (1处)
[+] 已屏蔽: 显示卡密过期 (1处)

=== 正在处理：HTML 结构补丁 ===
[+] 已应用: 操作 1: 默认隐藏卡密遮罩 (1处)
[+] 已应用: 操作 2: 破坏遮罩层 ID (1处)

[*] 处理完成，总计修改: 8 处
[*] 正在保存到: /path/to/target_patched.dylib
[*] 正在进行伪签名 (ldid)...
[+] 全部完成!
```

#### 步骤 5：验证补丁

```bash
# 对比文件大小 (应该相同)
ls -la target_backup.dylib target_patched.dylib

# 验证签名
ldid -e target_patched.dylib
```

#### 步骤 6：部署到设备

```bash
# 通过 SSH 传输到越狱设备
scp target_patched.dylib root@<设备IP>:/Library/MobileSubstrate/DynamicLibraries/

# 重启 SpringBoard
ssh root@<设备IP> "killall SpringBoard"
```

### 5.4 方案 C：编译 XMCrack 插件

#### 步骤 1：配置项目

编辑 `XMCrack/XMCrack/XMCrack.xm`，修改图标 URL：

```objective-c
NSURL *url = [NSURL URLWithString:@"https://你的图床/你的图标.png"];
```

#### 步骤 2：使用 Xcode 编译

1. 打开 `XMCrack/XMCrack.xcodeproj`
2. 选择目标设备架构 (arm64)
3. Build (⌘B)

#### 步骤 3：获取编译产物

编译后的 `XMCrack.dylib` 位于：
```
~/Library/Developer/Xcode/DerivedData/XMCrack-xxx/Build/Products/
```

#### 步骤 4：创建 plist 过滤器

确保 `XMCrack.plist` 配置正确：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Filter</key>
    <dict>
        <key>Bundles</key>
        <array>
            <string>com.target.app</string>  <!-- 目标 App 的 Bundle ID -->
        </array>
    </dict>
</dict>
</plist>
```

#### 步骤 5：部署

```bash
# 复制到设备
scp XMCrack.dylib root@<设备IP>:/Library/MobileSubstrate/DynamicLibraries/
scp XMCrack.plist root@<设备IP>:/Library/MobileSubstrate/DynamicLibraries/

# 重启
ssh root@<设备IP> "killall SpringBoard"
```

---

## 6. 高级定制

### 6.1 添加新的文本补丁

在 `patch_dylib.py` 的 `text_patches` 数组中添加：

```python
text_patches = [
    # ... 现有补丁 ...
    
    # 添加新补丁
    ("要清除的文本".encode('utf-8'), '描述'),
    (b'ASCII_TEXT', '描述'),
]
```

### 6.2 添加新的函数屏蔽

```python
call_patches = [
    # ... 现有补丁 ...
    
    # 添加新的函数屏蔽
    # 格式: (原始调用, 替换代码, 描述)
    (b'newFunction();', b'void(0);     ', '新函数'),
    # 注意计算长度！
]
```

**长度计算技巧：**

```python
original = b'newFunction();'
print(f"原始长度: {len(original)}")  # 输出: 14

# 替换代码需要填充到 14 字节
replacement = b'void(0);' + b' ' * (14 - 8)  # 8 + 6 = 14
```

### 6.3 Hook 更多原生方法

在 `XMCrack.xm` 中添加新的 Hook：

```objective-c
// Hook 其他类
@interface SomeOtherClass : NSObject
- (void)someMethod;
@end

%hook SomeOtherClass

- (void)someMethod {
    NSLog(@"[XMCrack] someMethod called!");
    
    // 修改行为
    // %orig;  // 调用原始方法
    // 或者完全替换
}

%end
```

---

## 7. 常见问题排查

### 7.1 补丁脚本问题

#### 问题：`[!] 未找到原始文件`

**原因：** 路径配置错误

**解决：**
```bash
# 确认文件存在
ls -la "/你配置的路径/文件名.dylib"

# 使用绝对路径
DYLIB_ORIGINAL = "/Users/username/Desktop/file.dylib"
```

#### 问题：`[-] 未找到: xxx`

**原因：** 目标字符串在文件中不存在

**解决：**
```bash
# 搜索实际存在的字符串
strings target.dylib | grep -i "关键词"

# 使用十六进制编辑器查看
xxd target.dylib | less
```

#### 问题：补丁后 App 闪退

**可能原因：**
1. 字节长度不匹配
2. ldid 签名失败
3. 补丁破坏了关键代码

**排查步骤：**
```bash
# 1. 检查文件大小是否变化
ls -la original.dylib patched.dylib

# 2. 重新签名
ldid -S patched.dylib

# 3. 查看设备日志
ssh root@<IP> "tail -f /var/log/syslog"
```

### 7.2 Xcode 编译问题

#### 问题：`Undefined symbols for architecture arm64`

**解决：**
1. 检查 Framework 链接
2. 确认 Build Settings 中的架构设置

#### 问题：`Code signing error`

**解决：**
```bash
# 使用 ldid 手动签名
ldid -S XMCrack.dylib
```

### 7.3 设备端问题

#### 问题：插件不生效

**排查清单：**
- [ ] dylib 和 plist 文件名是否匹配
- [ ] plist 中的 Bundle ID 是否正确
- [ ] 文件权限是否正确 (755)
- [ ] 是否重启了 SpringBoard

```bash
# 检查文件权限
ssh root@<IP> "ls -la /Library/MobileSubstrate/DynamicLibraries/"

# 修复权限
ssh root@<IP> "chmod 755 /Library/MobileSubstrate/DynamicLibraries/XMCrack.dylib"
```

---

## 附录

### A. 项目文件结构

```
XMCrack/
├── patch_dylib.py              # Python 静态补丁脚本
├── XMCrack.dylib              # 编译后的插件
├── XMCrack/
│   └── XMCrack/
│       ├── XMCrack.xm         # Logos 源代码
│       ├── XMCrack.h          # 头文件
│       └── Package/
│           └── DEBIAN/
│               └── control    # Debian 包控制文件
└── 更新新图夜视_patched.dylib  # 补丁后的目标文件
```

### B. 常用命令速查

```bash
# === 文件分析 ===
strings file.dylib              # 提取字符串
xxd file.dylib | head -100      # 查看十六进制
otool -L file.dylib             # 查看依赖库
nm file.dylib                   # 查看符号表

# === 签名相关 ===
ldid -S file.dylib              # 伪签名
ldid -e file.dylib              # 查看签名
codesign -dvv file.dylib        # 详细签名信息

# === SSH 相关 ===
ssh root@<IP>                   # 连接设备 (默认密码: alpine)
scp file root@<IP>:/path/       # 传输文件到设备
```

### C. 参考资源

- [Theos Wiki](https://theos.dev/)
- [Logos Syntax](https://theos.dev/docs/logos-syntax)
- [ldid GitHub](https://github.com/xerub/ldid)

---

**文档版本：** 1.0  
**最后更新：** 2026-01-20
