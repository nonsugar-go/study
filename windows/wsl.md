# WSL

# インストール
- https://learn.microsoft.com/ja-jp/windows/wsl/install

## ESXi 仮想マシンで動かす場合
- ビデオカード > 3D グラフィックス: 3D サポートを有効化: [x]

## Windows 11

PowerShell \[管理者モード]

```pwsh
wsl -l --online
wsl --install
wsl -l -v
```

(再起動)

```bash
Enter new UNIX username: USERNAME
New password: PASSWORD
```

## 既定のインストールパスから別のフォルダーへ移動

- 既定のインストールパス: c/Users/USER/AppData/Local/wsl/

PowerShell \[管理者モード]

```pwsh
wsl --export Ubuunt ./Ubuntutar
wsl --unregister Ubuntu
wsl --import Ubunnt E:\wsl ./Ubuntu.tar
rm .\Ubuntu.tar
```

# 使い方

- コマンド プロンプトで wsl を実行するとコンソール接続できる。
- [ファイル名を指定して実行] > [wsl] もしくは [ファイル名を指定して実行] > [ubuntu] で接続できる。
- wsl -u root で root ユーザーでログインできる
- /mnt/c/ で C:\ ドライブに接続できる。
- Windows からは `\\wsl$\Ubuntu\` で wsl 側のファイルシステムにアクセスできる

# 初期設定

## Update

```bash
sudo apt update && sudo apt upgrade -y
```

## ~/.tmux.conf

```
set -g prefix F1
unbind C-b
setw -g mode-keys vi
set -s escape-time 0
bind-key -n F12 select-pane -P 'bg=colour88,fg=white'
bind-key -n S-F12 select-pane -P 'bg=black,fg=white'
```

## symlink

```bash
USERPROFILE=/mnt/c/Users/$(cmd.exe /c echo %USERNAME% | tr -d '\r')
ln -s $USERPROFILE/Desktop      ## または ln -s $USERPROFILE/OneDrive/Desktop
ln -s $USERPROFILE/Documents
ln -s $USERPROFILE/Downloads
ln -s $USERPROFILE/OneDrive
```

## zsh

- [zsh](/linux/zsh.md)

```bash
sudo apt install zsh
chsh -s /bin/zsh
```

- 初回ログイン時の `zsh-newuser-install` の問いには、`(0)  Exit, creating the file ~/.zshrc containing just a comment.` を選択

### Oh My Zsh

- https://ohmyz.sh/

```zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

<!-- cat ~/.zshrc.pre-oh-my-zsh >>~/.zshrc -->

### ~/.zshrc

- 下記の行を変更

```
plugins=(git python web-search z)
```

- 末尾に追加

```zsh
case ":$PATH:" in
  *":/snap/bin:"*) ;;
  *) export PATH="$PATH:/snap/bin" ;;
esac
case ":$PATH:" in
  *":/usr/local/go/bin:"*) ;;
  *) export PATH="$PATH:/usr/local/go/bin" ;;
esac
case ":$PATH:" in
  *":`go env GOPATH`/bin:"*) ;;
  *) export PATH="$PATH:$(go env GOPATH)/bin" ;;
esac
alias open=explorer.exe
alias bat=batcat
alias ctf="source ~/CTF/env"
clip() { iconv -t utf16le "$@" | clip.exe }
```

## neovim

```
sudo apt install neovim
sudo update-alternatives --config vi
sudo update-alternatives --config vim
sudo update-alternatives --config view
sudo update-alternatives --display vi
sudo update-alternatives --display vim
sudo update-alternatives --display view
```

- [NeoVim](/tools/vim/neovim.md)

### Plugin

- https://github.com/junegunn/vim-plug
- https://github.com/mattn/vim-maketable
- https://github.com/tpope/vim-commentary
- https://github.com/mattn/vim-lsp-settings
- https://github.com/mattn/vim-goimports

```zsh
sh -c 'curl -fLo "${XDG_DATA_HOME:-$HOME/.local/share}"/nvim/site/autoload/plug.vim --create-dirs \
       https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim'
mkdir -p ~/.config/nvim
```

### ~/.config/nvim/init.vim

```
set number
set colorcolumn=80
set scrolloff=5
fu! s:toggle_terminal()
  for i in range(1, winnr('$'))
    if getbufvar(winbufnr(i), '&buftype') ==# 'terminal'
      exe i . 'winc w'
      star
      retu
    end
  endfo
  bel 5sp | te
  star
endf
nn <silent> <C-\> :call <SID>toggle_terminal()<CR>
tno <silent> <C-\> <C-\><C-N><C-W>k
tno <silent> <C-W><C-W> <C-\><C-N><C-W>w
tno <silent> <C-W><C-P> <C-\><C-N><C-W>p
let g:netrw_banner = 0
let g:netrw_winsize = 20
au BufReadPost *
  \ if line("'\"") > 0 && line("'\"") <= line("$") | exe "normal! g'\"" | endif
aug AutoLexplore
  au!
  au VimEnter * if isdirectory(expand('%')) |
    \ execute 'Lexplore ' . fnameescape(expand('%')) | endif
aug END

call plug#begin()
Plug 'prabirshrestha/asyncomplete-lsp.vim'
Plug 'prabirshrestha/asyncomplete.vim'
Plug 'prabirshrestha/vim-lsp'
Plug 'mattn/vim-goimports'
Plug 'mattn/vim-lsp-settings'
Plug 'mattn/vim-maketable'
Plug 'rhysd/vim-go-impl'
Plug 'tpope/vim-commentary'
call plug#end()

function! s:on_lsp_buffer_enabled() abort
  if &buftype ==# 'nofile' || &filetype =~# '^\(quickrun\)' || getcmdwintype() ==# ':'
    return
  endif
  setlocal omnifunc=lsp#complete
  setlocal signcolumn=yes
  if exists('+tagfunc') | setlocal tagfunc=lsp#tagfunc | endif
  nmap <buffer> gd <plug>(lsp-definition)
  nmap <buffer> gs <plug>(lsp-document-symbol-search)
  nmap <buffer> gS <plug>(lsp-workspace-symbol-search)
  nmap <buffer> gr <plug>(lsp-references)
  nmap <buffer> gi <plug>(lsp-implementation)
  "nmap <buffer> gt <plug>(lsp-type-definition)
  "nmap <buffer> <leader>rn <plug>(lsp-rename)
  nnoremap <buffer> <f2> <plug>(lsp-rename)
  nmap <buffer> [g <plug>(lsp-previous-diagnostic)
  nmap <buffer> ]g <plug>(lsp-next-diagnostic)
  "nmap <buffer> K <plug>(lsp-hover)
  nmap <buffer> gh <plug>(lsp-hover)
  nnoremap <buffer> <expr><c-f> lsp#scroll(+4)
  nnoremap <buffer> <expr><c-d> lsp#scroll(-4)

  nmap <buffer> <f3> <plug>(lsp-code-action)

  let g:lsp_format_sync_timeout = 1000
  autocmd! BufWritePre *.rs,*.go call execute('LspDocumentFormatSync')
endfunction

aug vimrc_lsp_install
  au!
  au User lsp_buffer_enabled call s:on_lsp_buffer_enabled()
aug END

au User lsp_setup call lsp#register_server({
  \ 'name': 'Rust Language Server',
  \ 'cmd': {server_info->[expand('$HOME/.local/bin/rust-analyzer')]},
  \ 'whitelist': ['rust'],
  \ 'initialization_options': {
    \ 'check': {
      \ 'command': 'clippy',
      \ 'extraArgs': ['--', '-W', 'clippy::pedantic']},
    \ },
  \ })

aug filetype_go
  au!
  au FileType go setlocal tabstop=4 shiftwidth=4 expandtab
  au FileType go nnoremap <F5> :w<CR>:!go run %:S<CR>
  au FileType go inoremap <F5> <Esc>:w<CR>:!go run %:S<CR>
  au FileType go ia iferr if err != nil {<CR>return nil, err<CR>}
  au FileType go ia
    \ pkgm //go:build ignore<CR><CR>package main<CR><CR>func main() {<CR>}<C-O>O
aug END

aug filetype_rust
  au!
  au FileType rust nnoremap <F5> :w<CR>:!cargo run<CR>
  au FileType rust inoremap <F5> <Esc>:w<CR>:!cargo run<CR>
aug END

aug filetype_c_cpp
  au!
  au FileType c,cpp setlocal tabstop=2 shiftwidth=2 expandtab
  au FileType c,cpp nnoremap <F5> :w<CR>:make SRC=%:S<CR>
  au FileType c,cpp inoremap <F5> <Esc>:w<CR>:make SRC=%:S<CR>
  au FileType c,cpp setlocal commentstring=//\ %s
aug END

aug filetype_python
  au!
  au FileType python nnoremap 
    \ <F5> :w<CR>:!ruff check --fix %:S<CR>:e!<CR>:!python3 %:S<CR>
  au FileType python inoremap
    \ <F5> <Esc>:w<CR>:!ruff check --fix %:S<CR>:e!<CR>:!python3 %:S<CR>
aug END

aug filetype_html
  au!
  au FileType html setlocal tabstop=4 shiftwidth=4 expandtab
aug END
```

### PlugInstall

```zsh
$ vi
:PlugInstall
:q!

$ vi foo.md
:LspInstallServer
:q!

$ vi foo.py
:LspInstallServer
:q!
```

## CTF

```zsh
mkdir -p ~/CTF/bin
```

```zsh
sudo apt install 7zip bat bind9-dnsutils build-essential cmake \
  docker-compose-v2 fonts-noto-cjk gcc-multilib gdb gdbserver gobuster \
  hashcat hexer jq libimage-exiftool-perl libxml2-utils ltrace mpack nasm \
  ncal nmap openjdk-25-jdk openvpn poppler-utils python3-venv qpdf ruby-full \
  socat sqlite3 sqlmap strace tcpdump tshark unzip w3m wabt wireshark yq \
  z80dasm zip
```

```zsh
## for Docker
$ sudo usermod -aG docker $USER
```

```powershell
PS> wsl --shutdown
```

```zsh
curl -LsSf https://astral.sh/uv/install.sh | sh
source $HOME/.local/bin/env
uv self update  ## for update
```

```zsh
uv tool install flask-unsign
uv tool install git+https://github.com/RsaCtfTool/RsaCtfTool
uv tool install git-dumper
uv tool install ropper
uv tool install ruff
uv tool upgrade --all  # for update
```

```zsh
cd ~/CTF
uv venv
uv pip install -U \
  Flask gmpy2 pwntools pycryptodome pyshark pyzipper randcrack scapy \
  sympy z3-solver
source ~/CTF/.venv/bin/activate  # for activate venv
```

```zsh
sudo gem install one_gadget seccomp-tools
```

```zsh
cd ~/CTF
git clone https://github.com/pwndbg/pwndbg
cd pwndbg
./setup.sh
cd ~
echo "set follow-fork-mode parent" >>~/.gdbinit
```

<!--
### pwndbg (pwndbg でなく gdb-peda を使用する場合)

```bash
git clone https://github.com/longld/peda.git ~/peda
echo "source ~/peda/peda.py" >> ~/.gdbinit
```
-->

### Chromium, Firefox, Restfox

```zsh
sudo snap install chromium firefox restfox
```

```zsh
sudo snap refresh  ## for update
```

### gobuster / hashcat 用のワードリスト

```zsh
cd ~/CTF
curl -LO \
  https://raw.githubusercontent.com/danielmiessler/SecLists/master/Discovery/Web-Content/common.txt
curl -LO https://raw.githubusercontent.com/zacheller/rockyou/master/rockyou.txt.tar.gz
tar xvzf rockyou.txt.tar.gz
rm rockyou.txt.tar.gz
```

### bkcrack

- https://github.com/kimci86/bkcrack/releases/

```zsh
cd ~/CTF
curl -LO https://github.com/kimci86/bkcrack/releases/download/v1.8.1/bkcrack-1.8.1-Linux-x86_64.tar.gz
tar xvzf bkcrack-1.8.1-Linux-x86_64.tar.gz
rm bkcrack-1.8.1-Linux-x86_64.tar.gz
ln -sf ~/CTF/bkcrack-1.8.1-Linux-x86_64/bkcrack ~/CTF/bin
```

### UPX

- https://github.com/upx/upx/releases/

```zsh
cd ~/CTF
curl -LO https://github.com/upx/upx/releases/download/v5.2.1/upx-5.2.1-amd64_linux.tar.xz
tar xJf upx-5.2.1-amd64_linux.tar.xz
rm upx-5.2.1-amd64_linux.tar.xz
ln -sf ~/CTF/upx-5.2.1-amd64_linux/upx ~/CTF/bin
```

### JADX

- https://github.com/skylot/jadx/releases/

```zsh
cd ~/CTF
curl -LO https://github.com/skylot/jadx/releases/download/v1.5.6/jadx-1.5.6.zip
unzip jadx-1.5.6.zip -d jadx-1.5.6
rm jadx-1.5.6.zip
ln -sf ~/CTF/jadx-1.5.6/bin/jadx{,-gui} ~/CTF/bin
```

### Ghidra

- https://github.com/NationalSecurityAgency/ghidra

```zsh
curl -LO https://github.com/NationalSecurityAgency/ghidra/releases/download/Ghidra_12.2_build/ghidra_12.2_PUBLIC_20261016.zip
unzip ghidra_12.2_PUBLIC_20261016.zip -d ~/CTF
rm ./ghidra_12.2_PUBLIC_20261016.zip
ln -sf ~/CTF/ghidra_12.2_PUBLIC/ghidraRun ~/CTF/bin/ghidra
```

- CodeBrowser > Edit > Tool Options > Listing Fields > Operands Field > Markup Register Variable References: チェックを外す

### IDA Free

- https://hex-rays.com/ida-free
- https://hex-rays.com/pricing?section=individuals

```zsh
sudo apt install libxcb-cursor0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 \
  libxcb-render-util0 libxcb-shape0 libxcb-xinerama0 libxcb-xkb1 \
  libxkbcommon-x11-0
chmod +x ./ida-free-pc_94_x64linux.run
./ida-free-pc_94_x64linux.run
## Installation Directory: /home/XXXX/CTF/ida-free-9.4
mv ./idafree_*-*-*-*.hexlic ~/CTF/ida-free-9.4/
ln -sf ~/CTF/ida-free-9.4/ida ~/CTF/bin
```

### Burp Suite Community Edition

- https://portswigger.net/burp/communitydownload
- https://portswigger.net/burp/documentation/desktop/troubleshooting/launch-from-command-line

```zsh
cd ~/CTF
curl -L 'https://portswigger.net/burp/releases/download?product=desktop&version=2026.8&type=Jar' -o burpsuite_desktop_v2026.8.jar
echo -e '#!/bin/sh\njava -jar -Xmx4g ~/CTF/burpsuite_desktop_v2026.8.jar' >~/CTF/bin/burpsuite
chmod 755 ~/CTF/bin/burpsuite
```

### ~/CTF/env

```zsh
alias angr='docker run -it --rm -v "$PWD":/work -w /work angr/angr'
alias cur='curl -LO'
alias gdb='gdb -q'
alias gre='grep -Rin'
alias mkd='mydir=$(printf %02d $(($(ls -d [0-9][0-9]|tail -1)+1)))&&mkdir $mydir&&cd $mydir'  # Zsh-only
alias que='vi Question.txt'
alias sage='docker run -it --rm -v "$PWD":/work -w /work sagemath/sagemath sage'
ckp() {
  f="${1:-chall}"
  (strings $f; strings -el $f)|sort -u >strings.output
  checksec $f >checksec.output 2>&1
  file $f >file.output
  hexdump -C $f >hexdump.output
  ldd $f >ldd.output
  nm $f >nm.output
  objdump -DCM intel $f >objdump.output
  objdump -TC $f >dyn-syms.output
  objdump -dC $f -j .rodata >syms_rodata.output
  objdump -tC $f -j .bss >syms_bss.output
  objdump -tC $f -j .data >syms_data.output
  objdump -tC $f -j .text >syms_text.output
  pwn template $f >solver.py.output
  readelf -SW $f >sections.output
  readelf -r $f >relocs.output
  readelf -sW $f >syms.output
  strings -tx $f >strings-tx.output
}
wri() {
  [ -f Writeup.md ] || echo -e "# Writeup\n" >Writeup.md
  vi Writeup.md
}
case ":$PATH:" in
  *":/snap/bin:"*) ;;
  *) export PATH="$PATH:/snap/bin" ;;
esac
case ":$PATH:" in
  *":$HOME/CTF/bin:"*) ;;
  *) export PATH="$PATH:$HOME/CTF/bin" ;;
esac
source ~/CTF/.venv/bin/activate
```

## プログラミング言語

### C++

```zsh
sudo apt install clangd libboost-all-dev
cat /usr/include/boost/version.hpp | grep "BOOST_LIB_VERSION"
```

```zsh
$ vi foo.cpp
:LspInstallServer
:q!
```

### Golang

- https://go.dev/doc/install

```zsh
curl -LO https://go.dev/dl/go1.27.5.linux-amd64.tar.gz
sudo rm -rf /usr/local/go && sudo tar -C /usr/local -xzf go1.27.5.linux-amd64.tar.gz
rm ./go1.27.5.linux-amd64.tar.gz
```

```zsh
go install github.com/air-verse/air@latest
go install github.com/fatih/gomodifytags@latest
go install github.com/josharian/impl@latest
go install github.com/peco/peco/cmd/peco@latest
go install github.com/tc-hib/go-winres@latest
go install golang.org/x/tools/cmd/godoc@latest
go install golang.org/x/tools/cmd/goimports@latest
go install golang.org/x/tools/cmd/stringer@latest
```

```zsh
$ vi foo.go
:LspInstallServer
:q!
```

### Rust

- https://rust-lang.org/ja/tools/install/
- https://rust-analyzer.github.io/book/installation.html
- https://rust-analyzer.github.io/book/rust_analyzer_binary.html
- https://rust-analyzer.github.io/book/other_editors.html#vim-lsp
- https://rust-analyzer.github.io/book/configuration.html#check.command
- https://doc.rust-lang.org/clippy/

```zsh
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
. "$HOME/.cargo/env"
rustup update
mkdir -p ~/.local/bin
curl -L https://github.com/rust-lang/rust-analyzer/releases/latest/download/rust-analyzer-x86_64-unknown-linux-gnu.gz | gunzip -c - > ~/.local/bin/rust-analyzer
chmod +x ~/.local/bin/rust-analyzer
rustup component add rust-src
```

### Node.js

```zsh
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
source ~/.zshrc
nvm install --lts
```

<!--
```zsh
nvm ls
node --version
npm --version 
```
-->

### VSCode 拡張

- https://code.visualstudio.com/download
  - `VSCodeUserSetup-x64-1.*.*.exe`

- ローカル
  - [Japanese Language Pack for Visual Studio Code (Microsoft)](https://marketplace.visualstudio.com/items/?itemName=MS-CEINTL.vscode-language-pack-ja)
  - [Vim (vscodevim)](https://marketplace.visualstudio.com/items?itemName=vscodevim.vim)
  - [Remote Development (Microsoft)](https://marketplace.visualstudio.com/items/?itemName=ms-vscode-remote.vscode-remote-extensionpack)
  - [Markdown Preview Enhanced (Yiyi Wang)](https://marketplace.visualstudio.com/items/?itemName=shd101wyy.markdown-preview-enhanced)
  - [PowerShell (Microsoft)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.PowerShell)
- WSL: UBUNTU
  - [Live Sass Compiler (Glenn Marks)](https://marketplace.visualstudio.com/items?itemName=glenn2223.live-sass)
  - [Python (Microsoft)](https://marketplace.visualstudio.com/items?itemName=ms-python.python)
  - [Black Formatter (Microsoft)](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter)
  - [Go (Go Team at Google)](https://marketplace.visualstudio.com/items/?itemName=golang.Go)
    - CTRL+SHIFT+P: Go: Install/Update Tools
  - [JSON to Go (Mario Petričko)](https://marketplace.visualstudio.com/items?itemName=maracko.json-to-go)
  - [rust-analyzer (The Rust Programming Language)](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer)
  - [CodeLLDB (Vadim Chugunov)](https://marketplace.visualstudio.com/items?itemName=vadimcn.vscode-lldb)
  - [Extension Pack for Java (Microsoft)](https://marketplace.visualstudio.com/items?itemName=vscjava.vscode-java-pack)
  - [YAML (Red Hat)](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)
    ```json
    "yaml.schemas": {
      "kubernetes": ["*.yml","*.yaml"]
    }
    ```
  - [REST Client (Huachao Mao)](https://marketplace.visualstudio.com/items?itemName=humao.rest-client)
    - Ctrl+,: 拡張機能 > REST Client
      - Preview Option: full → exchange
      - Preview Response Panel Take Focus: ✅ → ☐

# その他

<!--
## sshd

```bash
sudo apt install openssh-server
sudo /etc/init.d/ssh start
```
-->

<!--
## Podman (Docker でなく Podman を使用する場合)

```bash
$ sudo apt install podman -y
```
-->

## ネットワークからの接続を許可する

- https://learn.microsoft.com/ja-jp/windows/wsl/networking?WT.mc_id=AZ-MVP-4021785#default-networking-mode-nat

- 管理者として実行する

```pwsh
## アドレスを調べておく
$wslip=(wsl hostname -I).split(' ')[0]
$port=3000
netsh int portproxy add v4tov4 listenport=$port listenaddress=0.0.0.0 connectport=$port connectaddr=$wslip
New-NetFirewallRule -DisplayName "TCP_$port" -Protocol TCP -LocalPort $port -Action Allow
```

- 削除

```pwsh
netsh int portproxy del v4tov4 listenport=$port listenaddress=0.0.0.0
Remove-NetFirewallRule -DisplayName "TCP_$port"
```

## ミラーモード

- https://learn.microsoft.com/ja-jp/windows/wsl/networking

### `C:\Users\USER\.wslconfig`

```bash
vi /mnt/c/Users/USER/.wslconfig
```

```ini
[wsl2]
networkingMode=mirrored
```

### WSL2 を停止して、再起動

```pwsh
wsl --shutdown
```

### Hyper-V Firewall Rule

- PowerShell (管理者)

```pwsh
Set-NetFirewallHyperVVMSetting -Name '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -DefaultInboundAction Allow
```

## Windows Terminal の設定

- Ctrl + V の無効化: 設定 > ⌨ 操作 > 貼り付け > Ctrl + V: 設定を🗑️をクリックして消す
- ビープ音を消す: 設定 > 規定値 > 詳細設定 > ベル通知スタイル > 音によるチャイム: チェックを外す

- https://learn.microsoft.com/ja-jp/windows/wsl/setup/environment
