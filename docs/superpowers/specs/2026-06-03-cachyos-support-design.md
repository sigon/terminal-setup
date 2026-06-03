---
name: CachyOS Support Design
description: Add full CachyOS (Arch-based) support to terminal-setup script
type: project
---

# CachyOS 支持设计

## 概述

将 terminal-setup 脚本扩展支持 CachyOS（Arch Linux 衍生版），提供与 macOS 同等的完整支持。

## 背景

- **CachyOS**: 基于 Arch Linux 的发行版，使用 pacman 包管理器
- **当前支持**: macOS (主要), Debian/Ubuntu (实验性), WSL (实验性)
- **需求**: 添加 CachyOS 作为第四个完全支持的平台

## 设计决策

| 决策点 | 选择 | 原因 |
|--------|------|------|
| Ghostty 安装 | 手动安装提示 | CachyOS 用户通常有自己的终端偏好，避免复杂化 |
| sudo 使用 | 保持用 sudo | 与 Debian 行为一致，脚本已有 sudo 假设 |
| Fish shell | 智能检测提示 | CachyOS 默认 fish，提示用户保持一致性 |
| AUR helper | 检测已安装的 yay/paru | 不强制安装，利用用户已有工具 |
| 配置路径 | 与 Debian 一致 | Arch 遵循标准 Linux XDG 路径规范 |

## 架构变更

### OS 检测扩展

```bash
detect_os() {
    case "$(uname -s)" in
        Darwin) echo "macos" ;;
        Linux)
            if grep -qiE '(microsoft|wsl)' /proc/version 2>/dev/null; then
                echo "wsl"
            elif [[ -f /etc/arch-release ]]; then
                echo "arch"  # 新增
            elif [[ -f /etc/debian_version ]]; then
                echo "debian"
            else
                echo "unsupported"
            fi
        ;;
    esac
}
```

### 包安装函数扩展

```bash
pkg_install() {
    local pkg="$1"
    case "$OS" in
        macos)  brew install "$pkg" ;;
        debian|wsl) sudo apt-get install -y "$pkg" ;;
        arch)   sudo pacman -S --noconfirm "$pkg" ;;  # 新增
    esac
}
```

### Arch 特有函数

```bash
# 检测 AUR helper
detect_aur_helper() {
    if command -v yay &>/dev/null; then echo "yay"
    elif command -v paru &>/dev/null; then echo "paru"
    else echo ""
    fi
}

# 安装 AUR 包（如果 helper 存在）
aur_install() {
    local pkg="$1"
    local helper="$(detect_aur_helper)"
    if [[ -n "$helper" ]]; then
        $helper -S --noconfirm "$pkg"
    else
        return 1  # 无 helper，fallback 到二进制下载
    fi
}
```

## 详细改动

### 1. setup.sh 改动清单

| 位置 | 改动 |
|------|------|
| 64-89 | detect_os() 添加 arch 检测 |
| 93-109 | OS 信息输出添加 arch case |
| 150-171 | pkg_install() 添加 pacman 分支 |
| 175-187 | cask_install() 无需改动（macOS 专用） |
| 200-227 | 包管理器步骤添加 pacman 初始化 |
| 235-265 | 终端安装：arch case 添加 Ghostty 手动提示 |
| 330-462 | Shell 安装：添加 install_shell_arch() 函数 |
| 483-614 | CLI 工具：添加 install_cli_tools_arch() 函数 |
| 616-660 | Starship：添加 pacman 安装路径 |
| 779-813 | Ghostty 配置：arch 路径与 debian 一致 |

### 2. CLI 工具包名映射

Arch 官方仓库包名（直接 pacman）：

| 工具 | pacman 包名 |
|------|-------------|
| bat | bat |
| eza | eza |
| fd | fd-find → fd (symlink) |
| ripgrep | ripgrep |
| btop | btop |
| zoxide | zoxide |
| jq | jq |
| fzf | fzf |
| zellij | zellij |
| starship | starship |
| lazygit | lazygit |
| delta | git-delta |
| tldr | tealdeer |

**注意**: Arch 的 `fd` 包名是 `fd`（不是 `fd-find`），无需 symlink

### 3. Zsh 插件路径

Arch 的 Zsh 插件路径与 Debian 不同：

| 插件 | Arch 路径 |
|------|-----------|
| zsh-autosuggestions | `/usr/share/zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh` |
| zsh-syntax-highlighting | `/usr/share/zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh` |
| zsh-completions | `/usr/share/zsh/plugins/zsh-completions` |

需要更新 configs/.zshrc 的路径判断。

### 4. Fish shell 智能提示

```bash
# 在 shell 选择之前
if [[ "$OS" == "arch" ]]; then
    # 检测 CachyOS 是否默认 fish
    if [[ "$SHELL" == *"fish"* ]]; then
        echo -e "${BLUE}检测到系统默认使用 Fish shell${NC}"
        echo -e "  ${BOLD}建议继续使用 Fish 以保持一致性${NC}"
        echo ""
    fi
fi
```

### 5. 配置文件路径

| 配置 | 路径 |
|------|------|
| 字体 | `~/.local/share/fonts/` |
| Ghostty | `~/.config/ghostty/config` |
| Starship | `~/.config/starship.toml` |
| Fish | `~/.config/fish/config.fish` |
| Zsh | `~/.zshrc` |

与 Debian 一致，无需额外处理。

### 6. pnpm 路径修正

Linux 统一路径：`~/.local/share/pnpm`

需要更新：
- configs/config.fish 第 41 行
- configs/.zshrc 第 110 行

## 实现步骤

1. **Phase 1: OS 检测与基础框架**
   - 添加 arch 检测
   - 扩展 pkg_install()
   - 添加 pacman 初始化步骤

2. **Phase 2: CLI 工具安装**
   - 实现 install_cli_tools_arch()
   - 处理包名差异（fd 等）
   - 添加 AUR helper 检测

3. **Phase 3: Shell 与配置**
   - 实现 install_shell_arch()
   - Fish 智能提示
   - Zsh 插件路径适配

4. **Phase 4: 配置文件部署**
   - Ghostty 手动提示
   - 配置路径处理
   - pnpm 路径修正

5. **Phase 5: 测试与文档**
   - README 更新支持平台表
   - 添加 CachyOS 使用说明

## 验收标准

- [ ] `./setup.sh --dry-run` 在 Arch 系统上正确检测 OS
- [ ] Fish shell 安装与配置正常
- [ ] Zsh + 插件安装与配置正常
- [ ] 所有 CLI 工具正确安装
- [ ] Starship prompt 正常显示
- [ ] 配置文件正确部署
- [ ] README 文档更新

## 风险与备选方案

| 风险 | 备选方案 |
|------|----------|
| Arch 包名变化 | 使用包名检测而非硬编码 |
| yay/paru 版本差异 | 通用 --noconfirm 参数 |
| Zsh 插件路径差异 | 使用路径检测而非硬编码 |