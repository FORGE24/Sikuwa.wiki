# 常见问题 (FAQ)

快速查找常见问题的答案。

## 安装和环境

### Q1: 怎样安装 Sikuwa？

**A:**

```bash
# 方式 1: 从源码安装（推荐开发）
git clone https://github.com/FORGE24/Sikuwa.git
cd Sikuwa
pip install -e .

# 方式 2: 从 PyPI 安装（发布版本）
pip install sikuwa

# 方式 3: 使用预编译版本
# 下载 dist.exe（仅 Windows）
```

### Q2: `sikuwa doctor` 报错了怎么办？

**A:** 按输出的提示修复环境：

```bash
[✗] Python 3.9 (需要 3.7+)
    → 升级 Python

[✗] Nuitka not found
    → pip install nuitka

[✗] C++ Compiler not found
    → Windows: 安装 MSVC 或 MinGW
    → Linux: sudo apt-get install build-essential
    → macOS: xcode-select --install
```

### Q3: 支持 Python 3.6 吗？

**A:** 不支持。Sikuwa 要求 Python 3.7+（为了 `dataclasses` 和其他现代特性）。

### Q4: 在 macOS M1/M2 上能用吗？

**A:** 可以，但需要注意：

```bash
# M1/M2 (ARM 架构)
sikuwa build -p macos
# 会自动检测 ARM64 架构，生成本地代码
```

---

## 项目配置

### Q5: sikuwa.toml 有哪些必需字段？

**A:** 最小配置只需要这些：

```toml
[sikuwa]
project_name = "my_project"
main_script = "main.py"
```

其他字段都有默认值：

```toml
version = "1.0.0"         # 默认
output_dir = "dist"       # 默认
platforms = ["windows"]   # 默认
```

### Q6: 怎样支持多平台构建？

**A:**

```toml
[sikuwa]
platforms = ["windows", "linux", "macos"]
```

然后：

```bash
# 构建所有平台
sikuwa build

# 构建特定平台
sikuwa build -p windows
sikuwa build -p linux
```

### Q7: 怎样指定依赖包？

**A:** 在 `sikuwa.toml` 中配置：

```toml
[sikuwa.nuitka]
include_packages = [
    "requests",
    "flask",
    "numpy",
]

# 包含整个包的数据文件
include_package_data = [
    "requests.*",
]
```

---

## 构建和编译

### Q8: 怎样选择编译模式？

**A:** 默认使用 Nuitka，可以切换：

```bash
# Nuitka 模式（默认，推荐）
sikuwa build -m nuitka

# Native 模式（Python → C/C++ → 机器码）
sikuwa build -m native

# 配置文件中指定
# sikuwa.toml
# [sikuwa]
# compiler_mode = "native"
```

**选择建议：**

| 场景 | 推荐模式 | 原因 |
|------|---------|------|
| 快速原型 | Nuitka | 编译快，兼容性好 |
| 性能关键 | Native | 更快，但需要 C 编译器 |
| JNI 互操作 | Native | 生成标准 .dll/.so |
| 跨平台应用 | Nuitka | 开箱即用 |

### Q9: 编译很慢怎么办？

**A:** 按优先级尝试：

```bash
# 1. 使用缓存（最快）
sikuwa build
# 第一次慢，后续利用缓存快速

# 2. 启用增量编译
# 会自动启用

# 3. 启用并行编译
# sikuwa.toml
# [sikuwa]
# parallel_jobs = 4

# 4. 优化包含包
# 只包含必要的包，避免包含整个 numpy/pandas

# 5. 使用 Native 模式
sikuwa build -m native
# 比 Nuitka 快 20-30%

# 6. 使用分布式构建
# [sikuwa.distributed]
# enabled = true
# workers = ["192.168.1.2:8000"]
```

### Q10: 编译失败了，怎样调试？

**A:** 启用详细模式查看详细日志：

```bash
# 详细输出
sikuwa build -v

# 查看完整日志
cat sikuwa_logs/build.log

# 查看错误
tail -100 sikuwa_logs/error.log

# 如果是 Nuitka 问题
nuitka --help
nuitka --show-memory-usage main.py
```

常见错误：

| 错误 | 原因 | 解决方案 |
|------|------|---------|
| `ModuleNotFoundError` | 缺少依赖 | 在 `include_packages` 中添加 |
| `SyntaxError` | Python 代码有语法错误 | 检查源代码 |
| `Compilation failed` | C 编译器错误 | 检查 C 编译器是否安装 |
| `Permission denied` | 文件权限问题 | 检查 dist/ 目录权限 |

---

## 缓存和性能

### Q11: 怎样清空缓存？

**A:**

```bash
# 清空编译缓存
sikuwa clean

# 或手动删除
rm -rf build/
rm -rf dist/

# 如果还要清空 Sikuwa 内部缓存
rm -rf ~/.sikuwa/cache/
```

### Q12: 缓存不准确怎么办？

**A:** 缓存基于源代码哈希，如果出现不一致：

```bash
# 强制重新构建（不使用缓存）
sikuwa build --force

# 清空缓存再构建
sikuwa clean
sikuwa build
```

### Q13: 怎样查看缓存命中率？

**A:**

```bash
# 构建完成后查看日志
sikuwa build -v

# 输出中会显示
# [INFO] Cache hit rate: 65%
# [INFO] Compilation time: 5s (vs 30s without cache)
```

---

## 热重载和开发

### Q14: 怎样启用热重载？

**A:**

```bash
# 启动热重载监控
sikuwa hot-reload

# 当代码改变时，自动重新构建
# 适合开发调试
```

### Q15: 怎样跳过特定文件的编译？

**A:**

```toml
[sikuwa]
exclude = [
    "tests/",
    "*.test.py",
    "__pycache__/",
]
```

---

## 输出和部署

### Q16: 输出的可执行文件在哪？

**A:**

```bash
# 默认位置
dist/my_project.exe    # Windows
dist/my_project        # Linux/macOS

# 自定义输出位置
# sikuwa.toml
# [sikuwa]
# output_dir = "build/output"
```

### Q17: 怎样减小可执行文件大小？

**A:**

```toml
[sikuwa.nuitka]
# 只包含必要的包
include_packages = [
    "requests",  # ✅ 必需
    # 不要包含 "numpy", "pandas" 等大包
]

# 启用 LTO (Link Time Optimization)
lto = true

# 移除调试符号（需要自定义构建）
```

### Q18: 可执行文件能共享吗？

**A:** 可以，但要注意：

```bash
# Nuitka 生成的可执行文件是自包含的
dist/my_project.exe
# 可以直接分享，接收方无需 Python 环境

# Native 生成的 .dll/.so 文件
# 需要配置 PATH 或放在同目录
dist/
  ├── my_project.exe
  └── my_library.dll  # 需要一起分享
```

---

## 安全和扫描

### Q19: 怎样启用安全扫描？

**A:**

```bash
# 自动扫描
sikuwa build

# 只扫描，不构建
sikuwa security-scan

# 查看扫描结果
cat sikuwa_logs/security.log
```

### Q20: 怎样处理安全警告？

**A:** 常见的安全警告：

| 警告 | 含义 | 处理方案 |
|------|------|---------|
| 硬编码密钥 | 代码里有密钥/密码 | 使用环境变量或配置文件 |
| 不安全函数 | 使用 eval()、exec() | 改用安全的替代函数 |
| 过期依赖 | 依赖包有漏洞 | 升级依赖版本 |

---

## 常见错误

### Q21: "Command not found: sikuwa"

**A:** Sikuwa 未正确安装：

```bash
# 重新安装
pip install -e .

# 验证安装
sikuwa --version

# 如果还是不行，检查 pip 位置
which pip
which python

# 确保用同一个 Python 环境
```

### Q22: "Config file not found: sikuwa.toml"

**A:**

```bash
# 创建配置文件
sikuwa init

# 或指定配置文件
sikuwa build -c /path/to/config.toml
```

### Q23: "Python version not supported"

**A:**

```bash
# 检查 Python 版本
python --version

# 需要 Python 3.7+
# 升级 Python 或使用虚拟环境
python3.11 -m venv venv
source venv/bin/activate  # Linux/macOS
venv\Scripts\activate     # Windows
```

### Q24: "Out of memory during compilation"

**A:** 内存不足，尝试：

```bash
# 1. 关闭其他程序
# 2. 启用虚拟内存
# 3. 分割项目为多个模块
# 4. 使用分布式构建

# 或者配置内存限制
# sikuwa.toml
# [sikuwa]
# max_memory = "4GB"
```

---

## 贡献和开发

### Q25: 怎样为 Sikuwa 贡献代码？

**A:** 看 [贡献指南](./05-Contributing.md)，简要步骤：

```bash
# 1. Fork 仓库
# 2. 创建分支
git checkout -b feature/xxx

# 3. 修改代码和测试
pytest tests/

# 4. 提交 PR
git push origin feature/xxx
```

### Q26: Sikuwa 的许可证是什么？

**A:** GPL v3（开源）。

可以自由使用、修改和分发，但衍生作品也必须开源。

---

## 联系和反馈

### 还有问题？

- 查看 [Wiki 主页]
- 提交 [GitHub Issue](https://github.com/FORGE24/Sikuwa/issues)
- 加入 [GitHub Discussions](https://github.com/FORGE24/Sikuwa/discussions)
- 联系维护者

---

**最后更新**：2026/1/17
