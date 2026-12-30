# 全新 macOS 開發環境設定

適用 Apple Silicon 與 macOS 26 以上，需要管理者帳號。zsh、git、ssh-agent、終端機等 macOS 已經提供的東西直接沿用，不另外安裝。

## 1. 安裝 Homebrew

打開內建的「終端機」：

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/opt/homebrew/bin/brew shellenv)"
```

安裝程式會一併裝好 Command Line Tools（含 git、clang）。最後提示的 `~/.zprofile` 設定可以略過，第 3 節已包含。

## 2. 安裝工具

```bash
brew install -y \
  gh glab jq starship \
  zsh-autosuggestions zsh-syntax-highlighting zsh-history-substring-search \
  node go uv
brew install -y --cask visual-studio-code font-meslo-lg-nerd-font
```

之後用 `brew upgrade` 一次更新全部。

## 3. 設定 `.zshrc`

直接貼上，會覆蓋現有的 `~/.zshrc`：

```bash
cat > ~/.zshrc <<'EOF'
# Homebrew
eval "$(/opt/homebrew/bin/brew shellenv)"

# uv 的工具在 ~/.local/bin；go install 的在 ~/go/bin
export PATH="$HOME/.local/bin:$HOME/go/bin:$PATH"

# 讓貼上的指令可以帶 # 註解
setopt INTERACTIVE_COMMENTS

# History
HISTSIZE=100000
SAVEHIST=100000
setopt SHARE_HISTORY HIST_IGNORE_ALL_DUPS HIST_IGNORE_SPACE

# Completion
autoload -Uz compinit && compinit
setopt COMPLETE_IN_WORD ALWAYS_TO_END
zstyle ':completion:*' menu select
zstyle ':completion:*' matcher-list 'm:{[:lower:][:upper:]}={[:upper:][:lower:]}' 'r:|=*' 'l:|=* r:|=*'
zstyle ':completion:*' special-dirs true
zstyle ':completion:*' list-colors ''

# Prompt
eval "$(starship init zsh)"

# Aliases
alias ls='ls -G'
alias ll='ls -lh'
alias la='ls -lah'

# Plugins（history-substring-search 必須在 syntax-highlighting 之後）
source "$HOMEBREW_PREFIX/share/zsh-autosuggestions/zsh-autosuggestions.zsh"
source "$HOMEBREW_PREFIX/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh"
source "$HOMEBREW_PREFIX/share/zsh-history-substring-search/zsh-history-substring-search.zsh"
bindkey '^[[A' history-substring-search-up
bindkey '^[[B' history-substring-search-down
bindkey '^[OA' history-substring-search-up
bindkey '^[OB' history-substring-search-down
EOF
```

套用 Starship 主題、修正 completion 目錄權限（避免出現 `insecure directories`），再重新載入：

```bash
mkdir -p ~/.config
starship preset catppuccin-powerline -o ~/.config/starship.toml
chmod go-w "$HOMEBREW_PREFIX/share"
chmod -R go-w "$HOMEBREW_PREFIX/share/zsh"
exec zsh
```

## 4. 設定字型

- **終端機**：**終端機 → 設定 → 描述檔 → 文字 → 字體 → 更改**，選 `MesloLGM Nerd Font`。
- **VS Code**：沿用本 repo 的 [settings.json](settings.json)，放到 `~/Library/Application Support/Code/User/`。macOS 沒有 Consolas，`editor.fontFamily` 要加上 Menlo，否則會變成 Courier New：

  ```json
  "editor.fontFamily": "Consolas, Menlo, 'Courier New', monospace"
  ```

## 5. 設定 Git、GitHub 與 GitLab

```bash
git config --global user.name "你的名字"
git config --global user.email "你的信箱"
git config --global init.defaultBranch main
git config --global pull.ff only              # 或 pull.rebase true，依團隊習慣
git config --global fetch.prune true
git config --global push.autoSetupRemote true
git config --global core.editor "code --wait"
mkdir -p ~/.config/git && echo '.DS_Store' >> ~/.config/git/ignore
```

登入 GitHub，選 `GitHub.com` → `SSH` → 產生新的 SSH key 並設定 passphrase → `Login with a web browser`。`gh` 會建立 `~/.ssh/id_ed25519` 並上傳公鑰：

```bash
gh auth login
```

讓 macOS 把 passphrase 記在 Keychain，再測試連線：

```bash
cat >> ~/.ssh/config <<'EOF'
Host *
  AddKeysToAgent yes
  UseKeychain yes
EOF
ssh -T git@github.com
```

首次連線核對 [GitHub 的指紋](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) 後輸入 `yes`，再輸入一次 passphrase，之後就不會再問。出現 `Hi <使用者名稱>!` 即成功。

### 公司自架的 GitLab

以下的 `gitlab.example.com` 都換成公司的網址。登入時選 `Token`，依畫面上的連結建立 Personal Access Token 再貼上，Git 協定選 `SSH`：

```bash
glab auth login --hostname gitlab.example.com
```

沿用上面產生的 SSH key，把公鑰上傳到 GitLab 後測試連線：

```bash
GITLAB_HOST=gitlab.example.com glab ssh-key add ~/.ssh/id_ed25519.pub --title "Mac"
ssh -T git@gitlab.example.com
```

首次連線核對 `https://gitlab.example.com/help/instance_configuration` 上的指紋後輸入 `yes`，出現 `Welcome to GitLab, @<使用者名稱>!` 即成功。

如果 clone 網址是 `ssh://git@gitlab.example.com:2222/...` 這種帶連接埠的格式，測試時要加上 `-p 2222`。

### 用 SSH Key 簽署 commit（選用）

```bash
git config --global gpg.format ssh
git config --global user.signingkey "$HOME/.ssh/id_ed25519.pub"
git config --global commit.gpgsign true
git config --global tag.gpgsign true
gh auth refresh -h github.com -s admin:ssh_signing_key
gh ssh-key add ~/.ssh/id_ed25519.pub --type signing --title "Mac signing key"
```

簽署時不會讀 `~/.ssh/config`，所以要在開啟 shell 時先從 Keychain 載入金鑰：

```bash
echo '/usr/bin/ssh-add --apple-load-keychain &>/dev/null' >> ~/.zshrc
```

## 6. 程式語言

- **Go**：Homebrew 的 `go` 一直是最新版，不需要額外設定。
- **Node**：Homebrew 的 `node` 目前是 26，也就是現在的 LTS。Node 27 預計 2027 年 4 月發布、10 月才成為 LTS，屆時 `brew upgrade` 會直接升到 27。想留在 LTS，就在 Homebrew 推出 27 後改裝 `node@26`：

  ```bash
  brew uninstall node
  brew install -y node@26
  ```

- **Python**：先裝一份 uv 管理的 Python 3.12（只需跑一次，所有專案共用），避免專案用到系統內附的舊版。之後在專案內用 `uv init`、`uv add <package>`、`uv run` 即可。

  ```bash
  uv python install 3.12
  ```

## 7. macOS 系統設定

Finder 顯示隱藏檔、副檔名與路徑列：

```bash
defaults write com.apple.finder AppleShowAllFiles -bool true
defaults write -g AppleShowAllExtensions -bool true
defaults write com.apple.finder ShowPathbar -bool true
killall Finder
```

加快按鍵重複，並關閉智慧引號與破折號，避免貼上的指令被改成 `“` 或 `—`：

```bash
defaults write -g InitialKeyRepeat -int 15
defaults write -g KeyRepeat -int 2
defaults write -g ApplePressAndHoldEnabled -bool false    # 長按字母改為連續輸入，不跳出重音選單
defaults write -g NSAutomaticQuoteSubstitutionEnabled -bool false
defaults write -g NSAutomaticDashSubstitutionEnabled -bool false
```

鍵盤設定要登出再登入才會生效。想還原某一項，把 `write` 改成 `delete` 並拿掉後面的值，例如 `defaults delete -g KeyRepeat`。

## 8. Docker（需要時再裝）

```bash
brew install -y colima docker
colima start
docker run --rm hello-world
```

用完執行 `colima stop` 釋放資源。需要 `docker build` 時再加裝 buildx：

```bash
brew install -y docker-buildx
mkdir -p ~/.docker/cli-plugins
ln -sfn "$(command -v docker-buildx)" ~/.docker/cli-plugins/docker-buildx
```

## 9. macOS 注意事項

- 本機是 `arm64`，編譯給 x86 Linux 主機要指定平台：`GOOS=linux GOARCH=amd64 go build ./...`。
- 內建的 `sed`、`date` 等是 BSD 版，參數與 Linux 不同，例如 `sed -i` 要寫成 `sed -i ''`。
- 檔案系統預設不分大小寫，import 路徑大小寫寫錯時，本機能跑但 Linux CI 會失敗。
- 連接埠 5000 與 7000 預設被「AirPlay 接收器」佔用，可到 **系統設定 → 一般 → AirDrop 與接續互通** 關閉。
