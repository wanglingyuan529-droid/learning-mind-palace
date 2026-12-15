# Neovim 环境修复记录（2026-12-04）

> 本文记录 2026-12-04 这次「2K 屏换 nvim」环境检查与修复的完整改动，方便以后换电脑或重装时照着来。
> 配套文档：`nvim-学习路线.md`（怎么用 nvim）。

## 一、环境结论

| 项目 | 状态 |
|------|------|
| Arch Linux + niri (Wayland) + 2K 屏 (2560x1440) | ✅ |
| nvim v0.12.6 + LazyVim v8 + 39 插件 | ✅ 原配置保留并补全 |
| kitty 终端（字号 10 → 13） | ✅ |
| Python：basedpyright + ruff + debugpy | ✅（debugpy 在 `~/Study/Python/.venv`） |
| Java：jdtls + java-debug-adapter + java-test | ✅ |
| treesitter：java / python / tsx 等 parser | ✅ |
| lazygit / tree-sitter-cli | ✅ 已装 |

## 二、本次改动清单

### 1. 备份
```bash
# 备份位置（原 VSCode/旧 nvim 配置不重要时可删）
~/.config/nvim.bak.20261204-002335
```

### 2. 环境变量（新终端生效）
`~/.bashrc` 末尾之前已有一行 `export PATH="$HOME/.local/bin:$PATH"`，在其后新增：
```bash
export PATH="$HOME/.local/share/nvim/mason/bin:$PATH"
```
作用：让 `jg`、`rg`、`basedpyright`、`jdtls` 等 mason 安装的命令在终端里可用。

### 3. LazyVim 启用 Java extra
`~/.config/nvim/lua/config/lazy.lua` 的 extras 列表新增：
```lua
{ import = "lazyvim.plugins.extras.lang.java" },
```
Java 的 LSP（jdtls）、调试（java-debug-adapter）、测试（java-test）由这个 extra 接管。

### 4. Python 补丁
`~/.config/nvim/lua/plugins/python.lua`：
- ruff / basedpyright 的 `root_dir` 加了回退：练习目录没有 `pyproject.toml`/`.git` 时退回文件所在目录，保证 LSP 一定启动。
- nvim-dap-python 指向 `~/Study/Python/.venv/bin/python`（该 venv 已装 debugpy 1.8.22）。

### 5. kitty
`~/.config/kitty/__custom__.conf`：`font_size 10.0 → 13.0`（2K 屏适配）。
kitty 需要**新开窗口**才生效（已打开的窗口不会自动变）。

### 6. treesitter parser
```bash
nvim --headless "+TSInstall java" +qa
# 已装：java, python, tsx, json, yaml, toml, markdown, lua, vim, c, bash 等
```

### 7. jdtls 手动安装（非标准，重要）
**背景**：mason 的 `:MasonInstall jdtls` 在国内网络下极慢（Eclipse 官方源 51MB，直连 16KB/s 且会断开），mason 内部安装还容易卡住。所以改为手动装到 mason 目录，让 mason 和 nvim-jdtls 都认为它是正常的。

**手动安装步骤（换机重装时照抄）**：
```bash
# 1) 下载（8 段并发 + 断点续传，脚本见 /tmp/dl_jdtls3.sh 的思路；也可以直接 curl 慢慢下）
#    URL: https://download.eclipse.org/jdtls/snapshots/jdt-language-server-1.63.0-202610191322.tar.gz
#    代理: curl -x http://127.0.0.1:7890 ...
# 2) 解压到 mason 包目录
mkdir -p ~/.local/share/nvim/mason/packages/jdtls
tar -xzf /tmp/jdtls.tar.gz -C ~/.local/share/nvim/mason/packages/jdtls
# 3) 布置共享目录（mason 布局：share/jdtls）
mkdir -p ~/.local/share/nvim/mason/share/jdtls
cp /tmp/lombok.jar ~/.local/share/nvim/mason/share/jdtls/lombok.jar
cp -r ~/.local/share/nvim/mason/packages/jdtls/plugins ~/.local/share/nvim/mason/share/jdtls/plugins
cp -r ~/.local/share/nvim/mason/packages/jdtls/config_linux ~/.local/share/nvim/mason/share/jdtls/config
# 4) 创建启动器包装脚本（jdtls 官方 bin 是 python3 脚本）
cat > ~/.local/share/nvim/mason/bin/jdtls <<'WRAP'
#!/bin/sh
exec python3 "$HOME/.local/share/nvim/mason/packages/jdtls/bin/jdtls" "$@"
WRAP
chmod +x ~/.local/share/nvim/mason/bin/jdtls
# 5) 写 receipt（让 mason 认识它，见下方 JSON）
# 6) 验证
~/.local/share/nvim/mason/bin/jdtls --version   # 出现 WARNING 但 exit 0 即可
nvim ~/Study/Java/coding-diary/src/main/java/arraylist/ArrayListDemo1.java
# 打开后 :LspInfo 应看到 jdtls
```

**receipt 文件**：`~/.local/share/nvim/mason/packages/jdtls/mason-receipt.json`
（内容见同目录备份，或从本记录末尾复制）。

**lombok.jar**：LazyVim java extra 会无条件给 jdtls 传 `--jvm-arg=-javaagent:$MASON/share/jdtls/lombok.jar`；文件不存在 jdtls 直接启动失败，所以 `share/jdtls/lombok.jar` 必须存在。

### 8. mason registry 已刷新
`~/.local/share/nvim/mason/registries/.../registry.json` 更新到 2026-12-03 版本。

## 三、验证记录

- `:checkhealth`：Python/Java 的 LSP 条目应全绿（部分 health 项在 headless 下会误报，交互界面看为准）
- 打开 Python 文件：LSP clients = `basedpyright, ruff`
- 打开 Java 文件：LSP clients = `jdtls`（首次启动会导入 Maven 项目，等 10~60 秒）
- `:Mason` 界面：jdtls / java-debug-adapter / java-test 显示已安装

## 四、日常使用

```bash
# 代码放在
~/Study/Python/          # Python 练习
~/Study/Java/coding-diary/   # Java 学习代码（Maven 项目）

# 打开后常用
space space   # 模糊找文件
space /       # 全局搜文本
space w d     # 关窗口/文件
:K           # 查光标下键位
:Mason       # 管理 LSP/工具
```

## 五、注意

- **jdtls 更新**：以后 `:MasonUpdate` 后如果提示 jdtls 可升级，**先别升级**——升级会走官方源，慢且可能装坏；要升级就照上面第 7 节重装。
- **PATH**：只在**新开的终端**生效，当前已开的终端要 `source ~/.bashrc` 或重开。
- **kitty 字号**：`Ctrl+=` / `Ctrl+-` 临时缩放，`Ctrl+0` 复位；永久改 `~/.config/kitty/__custom__.conf` 的 `font_size`。
```bash
# receipt JSON（备份）
cat ~/.local/share/nvim/mason/packages/jdtls/mason-receipt.json
```
