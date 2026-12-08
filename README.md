# Linux Installation

Install Neovim and dependencies using Homebrew.

On Ubuntu, you will need to run these commands:

```bash
sudo apt update && sudo apt upgrade - y
sudo apt install -y build-essential
```

```bash
brew -y install fzf gcc llvm make neovim node python ripgrep tree-sitter tree-sitter-cli unzip wget
```

Clone this repo into `~/.config/nvim` using SSH.

```bash
git clone git@github.com:diegosol127/nvim.git ~/.config/nvim
```

# Windows Installation

Install the Chocolatey package manager for simplicity. The docs can be found [here](https://docs.chocolatey.org/en-us/choco/setup/). Enter the following command into an administrative `pwsh` prompt.
> TODO: Change this to Scoop for reduced elevation approvals
```pwsh
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

Install Neovim and dependencies using Chocolately (admin privileges required).

```pwsh
choco install -y fzf gzip llvm make mingw neovim nodejs python ripgrep tree-sitter unzip wget
```

> Note that on Windows, Python may be redirected by default to use the Microsoft Store execution alias before your local installation. To remedy this, go to: `Settings -> Apps -> Advanced app settings -> App execution alias`, find all Python execution aliases, and turn them off.

Clone this repo into `%LOCALAPPDATA%/nvim` using SSH.

```pwsh
git clone git@github.com:diegosol127/nvim.git $env:LOCALAPPDATA\nvim
```

It is important to make sure that `make` installed and recognized as a system call to build components of telescope. If `telescope-fzf-native` fails to build with `Lazy`, you can build it yourself.

```pwsh
cd $env:LOCALAPPDATA\nvim-data\lazy\telescope-fzf-native.nvim
make
```

# To Do

### LSP Updates
- [ ] Add LSP for Bash
- [x] Add LSP for C
- [x] Add LSP for C++
- [ ] Add LSP for CMake
- [x] Add LSP for Python

### Plugins
- [x] Whichkey
- [x] FTerm
- [x] Oil
