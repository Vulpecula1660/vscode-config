# 全新 WSL 開發環境設定

適用 WSL 2 與 Ubuntu 24.04。git、curl 等 Ubuntu 映像已經提供的東西直接沿用，不另外安裝。

## 1. 安裝 WSL 與 Ubuntu

以系統管理員身分開啟 PowerShell：

```powershell
wsl --install -d Ubuntu-24.04
```

明確指定 `Ubuntu-24.04`，不要用 `-d Ubuntu`：後者會隨時間指向最新的 LTS（可用 `wsl --list --online` 查看），本文件的版本說明以 24.04 為準。

若要求重新開機，重開後啟動 Ubuntu 並依畫面建立 Linux 使用者名稱與密碼。接著回到 PowerShell，更新 WSL 並確認 Ubuntu-24.04 的 `VERSION` 是 2：

```powershell
wsl --update
wsl --list --verbose
```

## 2. 更新 Ubuntu 並安裝基礎工具

以下改在 Ubuntu 中執行：

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install -y build-essential zsh keychain
```

- `build-essential`：Homebrew 需要的編譯工具。
- `keychain`：讓所有 shell 共用同一個 ssh-agent，passphrase 不用重複輸入。

建立空的 `.zshrc` 避免首次啟動 zsh 進入設定精靈，再把預設 shell 改為 zsh：

```bash
touch ~/.zshrc
chsh -s "$(command -v zsh)"
exec zsh
```

`chsh` 會要求輸入 Linux 使用者密碼；因 PAM 設定失敗時改用 `sudo chsh -s "$(command -v zsh)" "$USER"`。

確認目前與預設的 shell 都是 zsh：

```bash
ps -p $$ -o comm=
getent passwd "$USER" | cut -d: -f7
```

## 3. 安裝 Homebrew

```bash
NONINTERACTIVE=1 /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
```

最後提示的 shell 設定可以略過，第 6 節已包含。

## 4. 安裝常用工具

```bash
brew install -y gh glab jq starship
```

不使用 GitLab 時可以拿掉 `glab`。

## 5. 安裝 zsh 外掛

```bash
brew install -y \
  zsh-autosuggestions \
  zsh-syntax-highlighting \
  zsh-history-substring-search
```

之後用 `brew upgrade` 一次更新所有 Homebrew 套件，用 `sudo apt update && sudo apt upgrade` 更新 Ubuntu 套件。

## 6. 設定 `.zshrc`

直接貼上，會覆蓋現有的 `~/.zshenv` 與 `~/.zshrc`。`.zshenv` 那行是關掉 Ubuntu 在 `/etc/zsh/zshrc` 預先執行的 `compinit`，避免重複執行拖慢啟動：

```bash
echo 'skip_global_compinit=1' > ~/.zshenv

cat > ~/.zshrc <<'EOF'
# Homebrew
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"

# uv 的工具在 ~/.local/bin；go install 的在 ~/go/bin
export PATH="$HOME/.local/bin:$HOME/go/bin:$PATH"

# 讓貼上的指令可以帶 # 註解
setopt INTERACTIVE_COMMENTS

# History（Ubuntu 沒有預設的 HISTFILE，不設就不會保存）
HISTFILE="$HOME/.zsh_history"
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

# SSH agent（金鑰於第 10 節建立）
if [[ -f "$HOME/.ssh/id_ed25519" ]]; then
  eval "$(keychain --eval --quiet id_ed25519)"
fi

# Prompt
eval "$(starship init zsh)"

# Aliases
alias ls='ls --color=auto'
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

exec zsh
```

若出現 `insecure directories`，用 `autoload -Uz compaudit; compaudit` 列出目錄，確認由自己或 root 擁有後，只對這些目錄執行 `chmod go-w <目錄>`。之後新工具的補全沒出現時，用 `rm -f ~/.zcompdump && exec zsh` 重建快取。

## 7. 設定 Starship

```bash
mkdir -p ~/.config
starship preset catppuccin-powerline -o ~/.config/starship.toml
exec zsh
```

這個 preset 使用 Nerd Font 圖示，字型在下一節安裝；此時提示字元出現 `▯` 是正常的。

## 8. 安裝 Nerd Font

字型只裝在 Windows 端：WSL 的畫面由 Windows Terminal 繪製，WSL 內不需要安裝字型。

1. 下載 [Meslo.zip](https://github.com/ryanoasis/nerd-fonts/releases/latest/download/Meslo.zip)，想換其他字型可到 <https://www.nerdfonts.com/font-downloads> 預覽挑選。
2. 解壓縮後全選 `.ttf` → 右鍵 →「安裝」。
3. 重開 Windows Terminal，到 **設定 → Ubuntu 24.04 → 外觀 → 字型** 選 `MesloLGM Nerd Font`。
4. VS Code 的整合終端機需另外在使用者設定中指定：

   ```json
   "terminal.integrated.fontFamily": "'MesloLGM Nerd Font', monospace"
   ```

在 WSL 執行以下命令，依序出現 Apple logo、powerline 三角形、資料夾圖示就代表生效；顯示 `▯` 多半是終端機沒重開，或選到別的字型：

```bash
echo -e "\uf179 \ue0b0 \uf07c"
```

## 9. 設定 Git

```bash
git config --global user.name "你的名字"
git config --global user.email "你的信箱"
git config --global init.defaultBranch main
git config --global pull.ff only              # 或 pull.rebase true，依團隊習慣
git config --global fetch.prune true
git config --global push.autoSetupRemote true
git config --global core.editor "code --wait"
```

`code` 指令來自 Windows 端的 VS Code，需要先在 Windows 安裝 VS Code 與 WSL 擴充功能。

## 10. 設定 SSH Key、GitHub 與 GitLab

存放路徑直接 Enter 使用預設的 `~/.ssh/id_ed25519`，並設定 passphrase：

```bash
ssh-keygen -t ed25519 -C "你的信箱"
eval "$(keychain --eval --quiet id_ed25519)"
```

第 6 節的 `.zshrc` 已包含 keychain，之後每次重開 WSL 只會問一次 passphrase。

### 登入 GitHub 並上傳公鑰

```bash
gh auth login
```

依序選擇 `GitHub.com` → `SSH` → 上傳 `~/.ssh/id_ed25519.pub` → `Login with a web browser`。瀏覽器沒有自動開啟時，手動到 <https://github.com/login/device> 輸入畫面上的一次性代碼。

也可以手動上傳：把公鑰送進 Windows 剪貼簿，貼到 GitHub 的 **Settings → SSH and GPG keys → New SSH key**，Key type 選 `Authentication Key`：

```bash
clip.exe < ~/.ssh/id_ed25519.pub
```

測試連線：

```bash
ssh -T git@github.com
```

首次連線核對 [GitHub 的指紋](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints) 後輸入 `yes`。出現 `Hi <使用者名稱>!` 即成功，後面接著斷線是正常的（GitHub 不提供 shell）。之後 clone 要用 SSH 網址 `git@github.com:owner/repo.git` 才會走這把金鑰。

### 公司自架的 GitLab（選用）

以下的 `gitlab.example.com` 都換成公司的網址。登入時選 `Token`，依畫面上的連結建立 Personal Access Token 再貼上，Git 協定選 `SSH`：

```bash
glab auth login --hostname gitlab.example.com
```

沿用上面產生的 SSH key，把公鑰上傳到 GitLab 後測試連線：

```bash
GITLAB_HOST=gitlab.example.com glab ssh-key add ~/.ssh/id_ed25519.pub --title "WSL"
ssh -T git@gitlab.example.com
```

首次連線核對 `https://gitlab.example.com/help/instance_configuration` 上的指紋後輸入 `yes`，出現 `Welcome to GitLab, @<使用者名稱>!` 即成功。

如果 clone 網址是 `ssh://git@gitlab.example.com:2222/...` 這種帶連接埠的格式，測試時要加上 `-p 2222`。

### 用 SSH Key 簽署 commit（選用）

同一把金鑰也能用來簽署 commit，GitHub 上會顯示 `Verified`：

```bash
git config --global gpg.format ssh
git config --global user.signingkey "$HOME/.ssh/id_ed25519.pub"
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

再把公鑰以**簽署金鑰**的身分加到 GitHub（與上面的 Authentication Key 是分開的兩筆）：

```bash
gh auth refresh -h github.com -s admin:ssh_signing_key
gh ssh-key add ~/.ssh/id_ed25519.pub --type signing --title "WSL signing key"
```

或手動在 **New SSH key** 頁面再加一次同一把公鑰，Key type 改選 `Signing Key`。

## 11. 安裝程式語言

```bash
brew install -y go uv
```

### Go

Homebrew 的 `go` 一直是最新版，不需要額外設定。

### Node

以下兩種方式**擇一**，不要同時安裝，否則 `node` 指向哪一個取決於 PATH 順序。

| | 方式 A：Homebrew | 方式 B：fnm |
|---|---|---|
| 適合 | 所有專案用同一個版本 | 不同專案需要不同版本 |
| 切換版本 | 不方便 | 進入目錄時依 `.nvmrc` / `.node-version` 自動切換 |
| 更新 | 跟著 `brew upgrade` | 自行執行 `fnm install` |

#### 方式 A：Homebrew

```bash
brew install -y node
node --version
```

Homebrew 的 `node` 目前是 26，也就是現在的 LTS。Node 27 預計 2027 年 4 月發布、10 月才成為 LTS，屆時 `brew upgrade` 會直接升到 27。想留在 LTS，就在 Homebrew 推出 27 後改裝 `node@26`。帶版本號的 formula 不會自動加入 PATH，要再 link 一次：

```bash
brew uninstall node
brew install -y node@26
brew link --force --overwrite node@26
```

#### 方式 B：fnm

安裝 fnm，並把設定加到 `.zshrc` 最後（只需執行一次）：

```bash
brew install -y fnm
cat >> ~/.zshrc <<'EOF'

# Node（依 .nvmrc / .node-version 自動切換版本）
eval "$(fnm env --use-on-cd --shell zsh)"
EOF
exec zsh
```

安裝最新的 LTS 並設為預設：

```bash
fnm install --lts
fnm default lts-latest
fnm use lts-latest
node --version
```

日後要換到新的 LTS，重跑同一段即可。專案指定的版本尚未安裝時，在該目錄執行 `fnm install`。

#### pnpm

需要 pnpm 時，兩種方式都用以下指令；fnm 的全域套件是跟著 Node 版本走的，換版本後要重裝：

```bash
npm install -g pnpm
```

### Python

Ubuntu 24.04 已內建 `python3`（3.12），搭配 `uv` 就足夠，不需要 `brew install python`。

Ubuntu 預設只有 `python3`，直接打 `python` 會找不到指令。安裝官方的 `python-is-python3`，讓 `python` 指向 `python3`：

```bash
sudo apt install -y python-is-python3
python --version
```

不要改用 `alias python=python3`：alias 只在互動式 shell 有效，腳本、Makefile 與其他程式呼叫 `python` 時仍會找不到。

在專案目錄中：

```bash
uv init                  # 建立 pyproject.toml
uv add <package>         # 加入依賴，並自動建立 .venv
uv run <script.py>       # 用專案的 .venv 執行
```

需要其他版本時，uv 會下載獨立的 CPython，不影響系統的 `python3`：

```bash
uv python install 3.13
```

不想用專案管理（沒有 `pyproject.toml`）時，改用 `uv venv` 建立 `.venv`，再用 `uv pip install <package>` 安裝。

## 12. 安裝 Docker Engine

直接在 WSL 內安裝 Docker Engine，不使用 Docker Desktop。若 Windows 已安裝 Docker Desktop，先在其 **Settings > Resources > WSL Integration** 關閉 Ubuntu-24.04 的整合，或直接解除安裝；兩套並存時 `docker` 連到哪個 daemon 不確定，映像與 volume 也會散落在兩處。

先移除可能衝突的自帶套件：

```bash
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
  sudo apt remove -y "$pkg"
done
```

加入 Docker 官方 apt repository：

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

sudo tee /etc/apt/sources.list.d/docker.sources > /dev/null <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

安裝 Engine、CLI 與外掛：

```bash
sudo apt update
sudo apt install -y \
  docker-ce \
  docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

啟動 daemon 並把自己加入 `docker` 群組，之後執行 `docker` 就不需要 `sudo`：

```bash
sudo systemctl enable --now docker
sudo usermod -aG docker "$USER"
```

群組變更要重新登入才生效：回到 PowerShell 執行 `wsl --shutdown` 再重開，或用 `newgrp docker` 讓目前這個 shell 立即生效。

`systemctl` 需要 systemd，Ubuntu for WSL 預設已啟用。若 `systemctl is-system-running` 回報 `offline`，改用 `sudo service docker start`，或在 `/etc/wsl.conf` 加入以下設定後執行 `wsl --shutdown`：

```ini
[boot]
systemd=true
```

### 驗證

```bash
docker version              # 只顯示 Client 沒有 Server 就是連不到 daemon
docker run --rm hello-world
docker compose version
docker buildx version
```

### 注意事項

- 不要用 Homebrew 安裝 `docker`：brew 的 formula 只有 CLI，會和 apt 安裝的 CLI 互相蓋掉。
- 映像、容器與 volume 都存在 Ubuntu 的 `ext4.vhdx`，會讓該檔案持續變大。定期 `docker system prune`（加 `--volumes` 會一併刪除未使用的 volume 與其資料）。

## 13. 驗證安裝

```bash
brew doctor
command -v zsh brew git gh glab jq starship keychain node python python3 go uv docker code
git --version
node --version
python3 --version
go version
docker version
gh auth status
ssh -T git@github.com
```

`command -v` 只會列出找得到的指令，少了哪一個就代表那個沒裝好。用 fnm 安裝 Node 時，再加上 `fnm list` 確認已安裝的版本。

## 14. WSL 資源設定（選用）

Windows 端的 `%UserProfile%\.wslconfig` 可限制所有 WSL 2 發行版使用的 CPU 與記憶體。預設上限是 Windows 記憶體的 50% 與全部邏輯處理器，沒有適合所有電腦的固定值，建議從 Windows 的 **WSL Settings** 依硬體與工作負載調整。手動編輯時，以下數值只是範例：

```ini
[wsl2]
memory=8GB
processors=4
```

修改 `.wslconfig` 後要 `wsl --shutdown` 再重新啟動。除非願意自行補回 VS Code 等 Windows 路徑，否則保留 `/etc/wsl.conf` 的 `appendWindowsPath=true` 預設值。
