# CachyOS Support Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add full CachyOS (Arch-based) support to terminal-setup script with pacman package manager integration.

**Architecture:** Extend the existing OS detection and package installation functions to support Arch Linux. Add dedicated `install_cli_tools_arch()` and `install_shell_arch()` functions following the existing pattern for Debian/macOS.

**Tech Stack:** Bash, pacman, yay/paru (optional AUR helper)

---

## File Structure

| File | Purpose |
|------|---------|
| `setup.sh` | Main setup script - add arch detection and installation functions |
| `configs/.zshrc` | Zsh config - add Arch zsh plugin paths |
| `configs/config.fish` | Fish config - fix pnpm path for Linux |
| `README.md` | Documentation - add CachyOS to supported platforms |
| `README_CN.md` | Chinese docs - add CachyOS to supported platforms |

---

### Task 1: OS Detection for Arch/CachyOS

**Files:**
- Modify: `setup.sh:64-89`

- [ ] **Step 1: Add arch detection in detect_os() function**

Modify the `detect_os()` function to detect Arch-based systems before Debian detection:

```bash
detect_os() {
    local uname_out
    uname_out="$(uname -s)"

    case "$uname_out" in
        Darwin)
            echo "macos"
            ;;
        Linux)
            # Check if running inside WSL
            if grep -qiE '(microsoft|wsl)' /proc/version 2>/dev/null; then
                echo "wsl"
            elif [[ -f /etc/arch-release ]]; then
                echo "arch"
            elif [[ -f /etc/debian_version ]] || grep -qi 'debian\|ubuntu' /etc/os-release 2>/dev/null; then
                echo "debian"
            else
                echo "unsupported"
            fi
            ;;
        MINGW*|MSYS*|CYGWIN*)
            echo "windows-native"
            ;;
        *)
            echo "unsupported"
            ;;
    esac
}
```

- [ ] **Step 2: Add arch case to OS info output**

Modify lines 93-109 to add arch output:

```bash
case "$OS" in
    macos)
        info "Detected ${BOLD}macOS${NC}"
        ;;
    debian)
        info "Detected ${BOLD}Debian/Ubuntu Linux${NC}"
        ;;
    arch)
        info "Detected ${BOLD}Arch Linux / CachyOS${NC}"
        ;;
    wsl)
        info "Detected ${BOLD}Windows WSL${NC} (Debian/Ubuntu layer)"
        ;;
    windows-native)
        error "Native Windows (MINGW/MSYS/Cygwin) is not supported.\n  Please install WSL: https://learn.microsoft.com/en-us/windows/wsl/install\n  Then run this script inside WSL."
        ;;
    *)
        error "Unsupported OS: $(uname -s)\n  This script supports macOS, Debian/Ubuntu, Arch/CachyOS, and Windows WSL."
        ;;
esac
```

- [ ] **Step 3: Commit OS detection changes**

```bash
git add setup.sh
git commit -m "feat: add Arch/CachyOS OS detection"
```

---

### Task 2: Package Installation Functions for Arch

**Files:**
- Modify: `setup.sh:150-171`

- [ ] **Step 1: Extend pkg_install() for pacman**

Modify the `pkg_install()` function to add pacman support:

```bash
pkg_install() {
    local pkg="$1"
    case "$OS" in
        macos)
            if brew list "$pkg" &>/dev/null; then
                success "$pkg already installed"
                return 0
            fi
            info "Installing $pkg..."
            run_cmd brew install "$pkg"
            ;;
        debian|wsl)
            if dpkg -s "$pkg" &>/dev/null 2>&1; then
                success "$pkg already installed"
                return 0
            fi
            info "Installing $pkg..."
            run_cmd sudo apt-get install -y "$pkg"
            ;;
        arch)
            if pacman -Qi "$pkg" &>/dev/null 2>&1; then
                success "$pkg already installed"
                return 0
            fi
            info "Installing $pkg..."
            run_cmd sudo pacman -S --noconfirm "$pkg"
            ;;
    esac
    success "$pkg installed"
}
```

- [ ] **Step 2: Add AUR helper detection function**

Add after the `has_cmd()` function (around line 192):

```bash
# Detect AUR helper (yay or paru)
detect_aur_helper() {
    if command -v yay &>/dev/null; then
        echo "yay"
    elif command -v paru &>/dev/null; then
        echo "paru"
    else
        echo ""
    fi
}

# Install package from AUR (if helper exists)
aur_install() {
    local pkg="$1"
    local helper
    helper="$(detect_aur_helper)"
    if [[ -n "$helper" ]]; then
        info "Installing $pkg via AUR ($helper)..."
        run_cmd $helper -S --noconfirm "$pkg"
        success "$pkg installed from AUR"
        return 0
    else
        return 1
    fi
}
```

- [ ] **Step 3: Commit package installation functions**

```bash
git add setup.sh
git commit -m "feat: add pacman and AUR helper support for Arch"
```

---

### Task 3: Package Manager Step for Arch

**Files:**
- Modify: `setup.sh:200-227`

- [ ] **Step 1: Add arch case to package manager step**

Modify the package manager initialization section to add pacman:

```bash
case "$OS" in
    macos)
        if ! has_cmd brew; then
            info "Installing Homebrew..."
            run_cmd /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
            # Auto-detect Homebrew prefix (Apple Silicon vs Intel)
            if [[ -d /opt/homebrew ]]; then
                eval "$(/opt/homebrew/bin/brew shellenv)"
            elif [[ -d /usr/local/Homebrew ]]; then
                eval "$(/usr/local/bin/brew shellenv)"
            fi
            success "Homebrew installed"
        else
            success "Homebrew already installed"
        fi
        ;;
    debian|wsl)
        info "Updating apt package index..."
        run_cmd sudo apt-get update
        # Ensure basic build tools are available
        pkg_install "curl"
        pkg_install "git"
        pkg_install "wget"
        pkg_install "unzip"
        pkg_install "build-essential"
        success "apt package manager ready"
        ;;
    arch)
        info "Ensuring pacman is ready..."
        # pacman is always available on Arch, just ensure basic tools
        pkg_install "curl"
        pkg_install "git"
        pkg_install "wget"
        pkg_install "unzip"
        pkg_install "base-devel"
        success "pacman package manager ready"
        ;;
esac
```

- [ ] **Step 2: Commit package manager step**

```bash
git add setup.sh
git commit -m "feat: add pacman initialization for Arch"
```

---

### Task 4: Terminal Emulator Step for Arch

**Files:**
- Modify: `setup.sh:235-265`

- [ ] **Step 1: Add arch case for terminal emulator**

Modify the terminal emulator step to add Ghostty manual prompt for Arch:

```bash
case "$OS" in
    macos)
        if [[ ! -d "/Applications/Ghostty.app" ]]; then
            info "Installing Ghostty..."
            run_cmd brew install --cask ghostty
            success "Ghostty installed"
        else
            success "Ghostty already installed"
        fi
        ;;
    arch)
        # Ghostty on Arch: check if already installed, otherwise prompt manual install
        if has_cmd ghostty; then
            success "Ghostty already installed"
        else
            warn "Ghostty is not installed."
            echo -e "  Options to install Ghostty on Arch/CachyOS:"
            echo -e "    • AUR (yay/paru): ${BOLD}yay -S ghostty-git${NC} or ${BOLD}paru -S ghostty-git${NC}"
            echo -e "    • Official site:  ${BOLD}https://ghostty.org${NC}"
            echo -e "    • Or use any other terminal (kitty, alacritty, foot, etc.)"
            echo ""
            info "Skipping Ghostty installation — install it manually if desired."
        fi
        ;;
    debian)
        # Ghostty on Linux: check if already installed, otherwise try snap/flatpak or skip
        if has_cmd ghostty; then
            success "Ghostty already installed"
        else
            warn "Ghostty is not easily available on Linux via apt."
            echo -e "  Options to install Ghostty on Linux:"
            echo -e "    • Snap:    ${BOLD}sudo snap install ghostty${NC}"
            echo -e "    • Build:   ${BOLD}https://ghostty.org/docs/install/build${NC}"
            echo -e "    • Or use any other terminal (kitty, alacritty, etc.)"
            echo ""
            info "Skipping Ghostty installation — install it manually if desired."
        fi
        ;;
    wsl)
        info "WSL detected — terminal emulator runs on the Windows side."
        echo -e "  Install Ghostty for Windows: ${BOLD}https://ghostty.org${NC}"
        echo -e "  Or use Windows Terminal, which works great with WSL."
        info "Skipping terminal emulator installation."
        ;;
esac
```

- [ ] **Step 2: Commit terminal emulator step**

```bash
git add setup.sh
git commit -m "feat: add Ghostty manual prompt for Arch"
```

---

### Task 5: Fish Shell Smart Detection for Arch

**Files:**
- Modify: `setup.sh:111-130`

- [ ] **Step 1: Add Fish shell smart detection before shell choice**

Add before the shell choice section (around line 111):

```bash
# ─── Fish shell smart detection for Arch/CachyOS ──────────────────────
if [[ "$OS" == "arch" && "$SHELL" == *"fish"* ]]; then
    echo ""
    echo -e "${BLUE}检测到系统默认使用 Fish shell${NC}"
    echo -e "  ${BOLD}建议继续使用 Fish 以保持一致性${NC}"
    echo ""
fi
```

- [ ] **Step 2: Commit Fish smart detection**

```bash
git add setup.sh
git commit -m "feat: add Fish shell smart detection for Arch/CachyOS"
```

---

### Task 6: Shell Installation for Arch

**Files:**
- Modify: `setup.sh:330-462`

- [ ] **Step 1: Add install_shell_arch() function**

Add the `install_shell_arch()` function after `install_shell_linux()` (around line 457):

```bash
install_shell_arch() {
    if [[ "$SHELL_CHOICE" == "fish" ]]; then
        if ! has_cmd fish; then
            info "Installing Fish..."
            run_cmd sudo pacman -S --noconfirm fish
            success "Fish installed"
        else
            success "Fish already installed"
        fi

        FISH_PATH="$(which fish)"
        if ! grep -qxF "$FISH_PATH" /etc/shells 2>/dev/null; then
            info "Adding Fish to /etc/shells..."
            echo "$FISH_PATH" | sudo tee -a /etc/shells >/dev/null
        fi

        if [[ "$SHELL" != "$FISH_PATH" ]]; then
            info "Setting Fish as default shell..."
            run_cmd chsh -s "$FISH_PATH"
            success "Default shell changed to Fish"
        else
            success "Fish is already the default shell"
        fi
    else
        # Install Zsh if not present
        if ! has_cmd zsh; then
            info "Installing Zsh..."
            run_cmd sudo pacman -S --noconfirm zsh
            success "Zsh installed"
        else
            success "Zsh already installed"
        fi

        # Install Zsh plugins from pacman
        local plugins=(zsh-autosuggestions zsh-syntax-highlighting zsh-completions)
        for plugin in "${plugins[@]}"; do
            if pacman -Qi "$plugin" &>/dev/null 2>&1; then
                success "$plugin already installed"
            else
                info "Installing $plugin..."
                run_cmd sudo pacman -S --noconfirm "$plugin"
                success "$plugin installed"
            fi
        done

        ZSH_PATH="$(which zsh)"
        if [[ "$SHELL" != "$ZSH_PATH" ]]; then
            info "Setting Zsh as default shell..."
            run_cmd chsh -s "$ZSH_PATH"
            success "Default shell changed to Zsh"
        else
            success "Zsh is already the default shell"
        fi
    fi
}
```

- [ ] **Step 2: Add arch case to shell installation dispatch**

Modify the case statement at line 459-462:

```bash
case "$OS" in
    macos)  install_shell_macos ;;
    debian|wsl) install_shell_linux ;;
    arch) install_shell_arch ;;
esac
```

- [ ] **Step 3: Commit shell installation for Arch**

```bash
git add setup.sh
git commit -m "feat: add shell installation function for Arch"
```

---

### Task 7: CLI Tools Installation for Arch

**Files:**
- Modify: `setup.sh:470-614`

- [ ] **Step 1: Add install_cli_tools_arch() function**

Add the `install_cli_tools_arch()` function after `install_cli_tools_linux()` (around line 609):

```bash
install_cli_tools_arch() {
    # All tools available in official Arch repos
    local TOOLS=(bat eza fd ripgrep btop zoxide jq fzf zellij starship lazygit git-delta tealdeer)

    for tool in "${TOOLS[@]}"; do
        local pkg="$tool"
        # Package name mappings for Arch
        case "$tool" in
            fd)         pkg="fd" ;;          # Arch uses 'fd' directly
            git-delta)  pkg="git-delta" ;;
            tldr)       pkg="tealdeer" ;;
        esac

        if pacman -Qi "$pkg" &>/dev/null 2>&1; then
            success "$tool already installed"
        else
            info "Installing $tool..."
            run_cmd sudo pacman -S --noconfirm "$pkg"
            success "$tool installed"
        fi
    done

    # Ensure ~/.local/bin is in PATH
    if [[ ":$PATH:" != *":$HOME/.local/bin:"* ]]; then
        export PATH="$HOME/.local/bin:$PATH"
    fi
}
```

- [ ] **Step 2: Add arch case to CLI tools dispatch**

Modify the case statement at line 611-614:

```bash
case "$OS" in
    macos)      install_cli_tools_macos ;;
    debian|wsl) install_cli_tools_linux ;;
    arch)       install_cli_tools_arch ;;
esac
```

- [ ] **Step 3: Commit CLI tools installation for Arch**

```bash
git add setup.sh
git commit -m "feat: add CLI tools installation for Arch"
```

---

### Task 8: Starship Installation for Arch

**Files:**
- Modify: `setup.sh:616-660`

- [ ] **Step 1: Add arch case to Starship installation**

Modify the Starship installation section:

```bash
if has_cmd starship; then
    success "Starship already installed"
else
    case "$OS" in
        macos)
            info "Installing Starship..."
            run_cmd brew install starship
            ;;
        arch)
            info "Installing Starship via pacman..."
            run_cmd sudo pacman -S --noconfirm starship
            ;;
        debian|wsl)
            info "Installing Starship..."
            if [[ -f "$SCRIPT_DIR/bin/linux-x86_64/starship" ]]; then
                # Use bundled binary (most reliable)
                run_cmd sudo cp "$SCRIPT_DIR/bin/linux-x86_64/starship" /usr/local/bin/starship
                run_cmd sudo chmod +x /usr/local/bin/starship
            else
                # Download from GitHub releases (starship.rs installer may fail on some WSL setups)
                info "Bundled binary not found, downloading from GitHub..."
                local starship_arch
                case "$(uname -m)" in
                    x86_64)  starship_arch="x86_64" ;;
                    aarch64) starship_arch="aarch64" ;;
                    *) error "Unsupported arch for Starship: $(uname -m)" ;;
                esac
                local starship_tmp
                starship_tmp="$(mktemp -d)"
                if $DRY_RUN; then
                    echo -e "${YELLOW}[DRY-RUN]${NC} Download starship from GitHub releases"
                else
                    curl -fsSL "https://github.com/starship/starship/releases/latest/download/starship-${starship_arch}-unknown-linux-musl.tar.gz" \
                        | tar xz -C "$starship_tmp" \
                        && sudo cp "$starship_tmp/starship" /usr/local/bin/starship \
                        && sudo chmod +x /usr/local/bin/starship
                    rm -rf "$starship_tmp"
                fi
            fi
            ;;
    esac
    success "Starship installed"
fi
```

- [ ] **Step 2: Commit Starship installation for Arch**

```bash
git add setup.sh
git commit -m "feat: add Starship pacman installation for Arch"
```

---

### Task 9: Ghostty Config for Arch

**Files:**
- Modify: `setup.sh:779-813`

- [ ] **Step 1: Add arch case to Ghostty config deployment**

Modify the `deploy_ghostty_config()` function:

```bash
deploy_ghostty_config() {
    local ghostty_config_dir
    case "$OS" in
        macos)
            ghostty_config_dir="$HOME/Library/Application Support/com.mitchellh.ghostty"
            ;;
        arch|debian)
            ghostty_config_dir="$HOME/.config/ghostty"
            ;;
        wsl)
            info "Ghostty config: configure on the Windows side if using Ghostty for Windows."
            info "Deploying Linux-side config to ~/.config/ghostty/ for reference."
            ghostty_config_dir="$HOME/.config/ghostty"
            ;;
    esac

    mkdir -p "$ghostty_config_dir"
    if [[ -f "$ghostty_config_dir/config" ]] || [[ -f "$ghostty_config_dir/config.ghostty" ]]; then
        local existing
        existing="$(ls "$ghostty_config_dir"/config* 2>/dev/null | head -1)"
        run_cmd cp "$existing" "${existing}.bak.$(date +%s)"
        warn "Backed up existing Ghostty config"
    fi

    # macOS uses config.ghostty, Linux uses config
    case "$OS" in
        macos)
            run_cmd cp "$CONFIGS_DIR/ghostty.config" "$ghostty_config_dir/config.ghostty"
            ;;
        arch|debian|wsl)
            run_cmd cp "$CONFIGS_DIR/ghostty.config" "$ghostty_config_dir/config"
            ;;
    esac
    success "Ghostty config deployed"
}
```

- [ ] **Step 2: Commit Ghostty config for Arch**

```bash
git add setup.sh
git commit -m "feat: add Ghostty config deployment for Arch"
```

---

### Task 10: Update Zsh Config for Arch Plugin Paths

**Files:**
- Modify: `configs/.zshrc:21-34`

- [ ] **Step 1: Add Arch zsh plugin paths**

Modify the Zsh plugins section to include Arch paths:

```bash
# ─── Zsh plugins (via Homebrew / system packages) ──────────────────────
# Autosuggestions (fish-like suggestions)
if [[ -n "$BREW_PREFIX" && -f "$BREW_PREFIX/share/zsh-autosuggestions/zsh-autosuggestions.zsh" ]]; then
    source "$BREW_PREFIX/share/zsh-autosuggestions/zsh-autosuggestions.zsh"
elif [[ -f /usr/share/zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh ]]; then
    # Arch Linux path
    source /usr/share/zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.zsh
elif [[ -f /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh ]]; then
    # Debian/Ubuntu path
    source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh
    ZSH_AUTOSUGGEST_HIGHLIGHT_STYLE='fg=8'
    ZSH_AUTOSUGGEST_STRATEGY=(history completion)
fi

# Completions
if [[ -n "$BREW_PREFIX" && -d "$BREW_PREFIX/share/zsh-completions" ]]; then
    fpath=("$BREW_PREFIX/share/zsh-completions" $fpath)
elif [[ -d /usr/share/zsh/plugins/zsh-completions ]]; then
    # Arch Linux path
    fpath=(/usr/share/zsh/plugins/zsh-completions $fpath)
elif [[ -d /usr/share/zsh-completions ]]; then
    # Debian/Ubuntu path
    fpath=(/usr/share/zsh-completions $fpath)
fi
autoload -Uz compinit && compinit

# Substring + case-insensitive completion
zstyle ':completion:*' matcher-list 'm:{a-zA-Z}={A-Za-z}' 'r:|=*' 'l:|=*'
```

- [ ] **Step 2: Add Arch zsh-syntax-highlighting path**

Modify lines 116-123:

```bash
# ─── zsh-syntax-highlighting ──────────────────────────────────────────
# Load this at the very end of .zshrc so widgets created by compinit,
# zle -N, and other plugins are included in syntax highlighting.
if [[ -n "$BREW_PREFIX" && -f "$BREW_PREFIX/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh" ]]; then
    source "$BREW_PREFIX/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh"
elif [[ -f /usr/share/zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh ]]; then
    # Arch Linux path
    source /usr/share/zsh/plugins/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
elif [[ -f /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh ]]; then
    # Debian/Ubuntu path
    source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
fi
```

- [ ] **Step 3: Commit Zsh config update**

```bash
git add configs/.zshrc
git commit -m "feat: add Arch Linux zsh plugin paths"
```

---

### Task 11: Fix pnpm Path for Linux in Fish Config

**Files:**
- Modify: `configs/config.fish:40-45`

- [ ] **Step 1: Update pnpm path to be Linux-compatible**

Modify the pnpm section to detect OS:

```fish
# pnpm
if test (uname -s) = "Darwin"
    set -gx PNPM_HOME "$HOME/Library/pnpm"
else
    set -gx PNPM_HOME "$HOME/.local/share/pnpm"
end
if not string match -q -- $PNPM_HOME $PATH
  set -gx PATH "$PNPM_HOME" $PATH
end
# pnpm end
```

- [ ] **Step 2: Commit Fish config update**

```bash
git add configs/config.fish
git commit -m "fix: use Linux-compatible pnpm path in Fish config"
```

---

### Task 12: Fix pnpm Path for Linux in Zsh Config

**Files:**
- Modify: `configs/.zshrc:109-115`

- [ ] **Step 1: Update pnpm path to detect OS**

Modify the pnpm section:

```bash
# ─── pnpm ────────────────────────────────────────────────────
if [[ "$(uname -s)" == "Darwin" ]]; then
    export PNPM_HOME="$HOME/Library/pnpm"
else
    export PNPM_HOME="$HOME/.local/share/pnpm"
fi
case ":$PATH:" in
    *":$PNPM_HOME:"*) ;;
    *) export PATH="$PNPM_HOME:$PATH" ;;
esac
```

- [ ] **Step 2: Commit Zsh pnpm path fix**

```bash
git add configs/.zshrc
git commit -m "fix: use Linux-compatible pnpm path in Zsh config"
```

---

### Task 13: Update README for CachyOS Support

**Files:**
- Modify: `README.md:21-29`

- [ ] **Step 1: Add CachyOS to supported platforms table**

```markdown
## Supported Platforms

| Platform | Status | Package Manager |
|----------|--------|----------------|
| 🍎 **macOS** | ✅ Primary — battle-tested | Homebrew |
| 🐧 **Arch / CachyOS** | ✅ Supported | pacman |
| 🐧 **Debian / Ubuntu** | 🧪 Experimental — works but not extensively tested | apt + bundled binaries |
| 🪟 **Windows (WSL)** | 🧪 Experimental — works but not extensively tested | apt (inside WSL) |
| 🪟 **Windows (native)** | ⛔ Not supported | Use WSL instead |
```

- [ ] **Step 2: Add CachyOS Quick Start section**

Add after the Debian/Ubuntu Quick Start section (around line 46):

```markdown
### Arch / CachyOS

```bash
git clone https://github.com/sigon/terminal-setup.git
cd terminal-setup && ./setup.sh
```
```

- [ ] **Step 3: Update Platform Notes section**

Add Arch/CachyOS section in Platform Notes (around line 125):

```markdown
### Arch / CachyOS
- Full support, everything installs via pacman
- Ghostty needs manual installation (AUR: `yay -S ghostty-git` or download from ghostty.org)
- CachyOS defaults to Fish shell — the script will detect and recommend Fish
- All CLI tools available in official Arch repos
```

- [ ] **Step 4: Commit README update**

```bash
git add README.md
git commit -m "docs: add Arch/CachyOS to supported platforms"
```

---

### Task 14: Update Chinese README for CachyOS Support

**Files:**
- Modify: `README_CN.md`

- [ ] **Step 1: Update supported platforms table**

Update the Chinese version with the same changes as README.md.

- [ ] **Step 2: Commit Chinese README update**

```bash
git add README_CN.md
git commit -m "docs: add Arch/CachyOS support in Chinese README"
```

---

### Task 15: Final Verification and Push

**Files:**
- None

- [ ] **Step 1: Run dry-run test**

Test the script syntax is valid:

```bash
bash -n setup.sh && echo "Syntax OK"
```

- [ ] **Step 2: Create summary commit if needed**

Check if there are uncommitted changes:

```bash
git status
```

- [ ] **Step 3: Push to remote**

```bash
git push -u origin master
```

---

## Self-Review

**1. Spec coverage:**
- ✅ OS detection for Arch - Task 1
- ✅ pacman integration - Task 2, 3
- ✅ Ghostty manual prompt - Task 4
- ✅ Fish smart detection - Task 5
- ✅ Shell installation - Task 6
- ✅ CLI tools installation - Task 7
- ✅ Starship installation - Task 8
- ✅ Ghostty config - Task 9
- ✅ Zsh plugin paths - Task 10
- ✅ pnpm path fix - Task 11, 12
- ✅ README update - Task 13, 14

**2. Placeholder scan:** No TBD/TODO found.

**3. Type consistency:** All function names and paths are consistent across tasks.
