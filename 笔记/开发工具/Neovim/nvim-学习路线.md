# Neovim 学习路线（2026-12 环境版）

> 为你这台机器定制：Arch + niri(wayland) + kitty + nvim 0.12.6 + LazyVim。
> 学习目标：从 VSCode 迁移到 nvim 写 Python / Java 学习代码，同时把 vim 操作练成肌肉记忆。

---

## 0. 先认识你的环境

| 项 | 值 |
|---|---|
| 编辑器 | nvim 0.12.6（LazyVim 发行版） |
| 终端 | kitty（`Mod+Return` 打开），字号 13 |
| leader 键 | **空格（Space）** |
| Python | basedpyright（LSP）+ ruff（检查/格式化）+ nvim-dap-python（调试）+ venv-selector |
| Java | jdtls（Maven 项目支持）+ java-debug-adapter + java-test（调试/测试） |
| 配置位置 | `~/.config/nvim/`（改完重启 nvim 生效） |

几个基础命令，先记着：

- `:q` 退出 / `:w` 保存 / `:wq` 保存并退出 / `:q!` 不保存强退
- `:e 文件` 打开文件 / `:Ex` 目录浏览 / `:Lazy` 插件面板 / `:Mason` 工具面板
- `:checkhealth` 体检 / `:Tutor` 内置 vim 教程（**第一周必须跑一遍**）
- `:help 关键词` 帮助，`:help <leader>ff` 这类键位也能查

> 心态：nvim 不是"VSCode 少点按钮"，而是**动词 + 对象**的语言。
> 先学 30 个动作，你会觉得慢；练到第 2 周，手指会自己找路。

---

## 1. 第 1-3 天：先活下来（20 个必会操作）

**模式**（这是 vim 的根）：

- `i` 插入（光标前） / `a` 插入（光标后） / `o` 下一行插入 / `O` 上一行插入
- `Esc` 回普通模式（或 `Ctrl+[`，更快）
- `v` 可视模式（选中）/ `V` 行可视 / `Ctrl+v` 块可视
- `:` 命令行模式

**移动**（不要用方向键，逼自己用）：

| 键 | 作用 |
|---|---|
| `h` `j` `k` `l` | 左 下 上 右 |
| `w` / `b` / `e` | 下一个词 / 上一个词 / 词尾 |
| `0` / `^` / `$` | 行首 / 行首非空 / 行尾 |
| `gg` / `G` | 文件头 / 文件尾 |
| `5G` 或 `:5` | 跳到第 5 行 |
| `f<char>` / `t<char>` | 行内跳到字符上/前 |
| `%` | 括号/引号间跳转 |
| `Ctrl+o` / `Ctrl+i` | 跳转历史（后退/前进） |
| `zz` | 当前行居中 |

**编辑**：

| 键 | 作用 |
|---|---|
| `x` | 删一个字符 |
| `dd` / `yy` / `p` | 删行 / 复制行 / 粘贴 |
| `u` / `Ctrl+r` | 撤销 / 重做 |
| `r<char>` | 替换一个字符 |
| `>>` / `<<` | 整行缩进 / 反缩进 |
| `.` | **重复上一次修改**（vim 最强键之一） |
| `~` | 大小写切换 |

**搜索**：

- `/关键词` 向下搜，`?关键词` 向上搜，`n` 下一个，`N` 上一个
- `*` 搜光标下的词

---

## 2. 第 4-7 天：文本对象与组合（进阶关键）

vim 的杀手锏是 **动词 + 文本对象**，例如：

| 组合 | 含义 |
|---|---|
| `ciw` | 改 光标所在词（change inner word） |
| `diw` / `daw` | 删词 / 删一个词连带空格 |
| `ci"` / `da"` | 改引号内 / 删引号（含引号） |
| `ci(` / `da(` | 改括号内 / 删括号（含括号） |
| `yip` | 复制整段 |
| `cit` | 改 HTML/XML 标签内 |

口诀：动词 `d`(删) `c`(改) `y`(复制) `v`(选中)，对象 `i`(内) `a`(含分隔符)，
再加 `w` 词 `"` 引号 `(` 圆括号 `[` 方括号 `{` 花括号 `t` 标签 `p` 段落。

**寄存器**：`"ayy` 复制到 a 寄存器，`"ap` 粘贴 a 寄存器；`"+yy` 复制到系统剪贴板。

**宏**：`qa` 开始录制到 a → 操作 → `q` 结束 → `@a` 回放 → `@@` 再来一次。批量改代码神器。

**标记**：`ma` 打标记 a → 移到别处 → `'a` 跳回。

---

## 3. 第 2 周：LazyVim 工作流（Space 前缀）

按 `空格` 等半秒会弹出 which-key 菜单，不用背，**边按边看**。核心入口：

### 文件与搜索

| 键 | 作用 |
|---|---|
| `<leader>ff` | 找文件（模糊搜索） |
| `<leader>fr` | 最近文件 |
| `<leader>fg` | 全局 grep 搜索 |
| `<leader>e` | 文件树 |
| `<leader>fb` | buffer 列表 |
| `<leader>ss` | 符号搜索（当前文件） |

（`<leader>` 就是空格）

### LSP（写代码的核心体验）

| 键 | 作用 |
|---|---|
| `gd` | 跳转到定义 |
| `gD` | 跳转到声明 |
| `gr` | 找引用 |
| `gi` | 找实现 |
| `K` | 悬停文档/类型信息 |
| `<leader>ca` | 代码动作（快速修复） |
| `<leader>cr` | 重命名符号 |
| `<leader>cf` | 格式化文件 |
| `<leader>cd` | 看诊断说明 |
| `]d` / `[d` | 下一个/上一个诊断 |
| `<leader>xx` | 诊断面板（trouble） |

### 窗口 / 终端

| 键 | 作用 |
|---|---|
| `Ctrl+h/j/k/l` | 在分屏之间跳转 |
| `<leader>-` | 水平分屏 |
| `<leader>\|` | 垂直分屏 |
| `<leader>wd` | 关闭当前窗口 |
| `<leader>wm` | 窗口最大化（zoom） |
| `<leader>ft` | 打开终端 |

> 记不住没关系：**空格按下去看菜单**，这是 LazyVim 最大的好处。

---

## 4. Python 工作流

1. 用 `<leader>ff` 打开 `~/Study/Python/xxx.py`
2. 首次打开：`<leader>cv`（venv-selector）选你的 venv，或直接 `:VenvSelect`
    （你的 venv 在 `~/Study/Python/.venv`）
3. 行内报错：`]d` 跳过去，`K` 看类型，`<leader>ca` 修
4. 保存即格式化（ruff），保存即检查（basedpyright）
5. 运行当前文件：`<leader>pr`（之前配的自定义键位，会开底部终端跑 `python3 文件`）
6. 调试：`<leader>db` 打断点 → `<leader>dc` 启动 → `<leader>du` 打开调试面板
7. 装包：`pip install` 还是走你的 venv 终端，nvim 不负责装包

## 5. Java 工作流（Maven 项目）

1. **先打开项目根目录**（含 `pom.xml`），否则 jdtls 认不出 Maven 项目：
   ```bash
   cd ~/Study/Java/coding-diary && nvim .
   ```
   或 nvim 里 `<leader>ff` 打开根目录下的文件（jdtls 会向上找 `pom.xml`）。
2. 首次导入：状态栏有 `jdtls` 进度，Maven 依赖索引要等一会儿（后台进行，别急着敲）。
3. 主要键位（jdtls 专属）：
   - `<leader>tt` 运行全部测试 / `<leader>tr` 运行最近测试 / `<leader>tT` 选择测试
   - `<leader>co` 整理 import
   - `<leader>cxv` / `<leader>cxc` 提取变量/常量，`<leader>cxm` 提取方法（visual 模式）
   - `gd` / `gr` 照常可用
4. 运行/调试 main 方法：在 main 里 `<leader>db` 打断点 → `<leader>dc`，
   jdtls 会自动扫描项目里的 main class，选一个启动（它本质是 DAP 启动）
   没配断点也能直接 `<leader>dc` 跑起来；不想用调试器就 `<leader>ft` 开终端跑 `mvn -q exec:java` 或 `javac`/`java`
5. 项目编译：终端里 `mvn compile`（nvim 不替你跑 Maven）

---

## 6. 一周练习计划（每天 15-20 分钟）

| 天 | 练什么 | 验收 |
|---|---|---|
| D1 | `:Tutor` 第 1-2 章 + 20 个必会操作 | 能不看键位表移动、改、存 |
| D2 | 文本对象：`ciw` `ci"` `da(`，改 10 处 | 改词/引号内不用进插入模式找边界 |
| D3 | `diw` `yip` `>>` `u` `Ctrl+r`，整理一段乱代码 | 缩进、撤销不误伤 |
| D4 | `<leader>ff` `<leader>fg` `<leader>e` `<leader>ss` 四处找东西 | 能在 Study 目录里 3 秒找到文件 |
| D5 | LSP：`gd` `gr` `K` `<leader>ca` `<leader>cr` | 在 Java 项目里跳定义、改名、看引用 |
| D6 | 调试：Python `<leader>pr` 跑通，Java `<leader>dc` 断点停住 | 两个语言各跑通一次 |
| D7 | 宏 `qa ... q @a` + 用实际作业练手 | 能录制宏批量改 5 行以上 |

## 7. 避坑清单

- **不要改 LazyVim 默认键位**，先适应，两周后再按需覆盖（改 `lua/config/keymaps.lua`）
- **改配置后先 `:Lazy reload` 或重启**，不生效多半是没重载
- Java 项目一定要从项目根打开（有 `pom.xml`），否则补全像瞎的
- jdtls 首次导入 Maven 慢是正常的，等状态栏进度走完
- 终端里 `nvim` 退出用 `:q`；如果卡在插入模式，先 `Esc`
- 出错先 `:messages` 看日志，再 `:checkhealth`

## 8. 资源

- `:Tutor`（nvim 内置，第一周反复练）
- `:help` + `:help lsp` + `:help dap`
- LazyVim 文档：https://lazyvim.github.io
- Neovim 文档：https://neovim.io/doc/
