# Mac Init Tools

一份用于初始化全新 macOS 开发环境的工具清单。涵盖从包管理器、核心 CLI、构建依赖，到各类语言运行时、云与 Kubernetes 工具、IaC 以及常用桌面应用的安装方式。

每个工具都包含：

- **用途**：这个工具是做什么的
- **前置依赖 / 建议依赖**（如有）：安装前需要准备什么
- **安装命令**：可直接复制执行的命令
- **验证命令 / 说明**（如有）：安装后如何验证或需要的额外配置

> 大部分工具基于 [Homebrew](https://brew.sh) 安装，请先完成「基础前置」一节后再按需选装其余工具。所有工具按用途分类，可根据自己的需求挑选，无需全部安装。

## 目录

- 基础前置（Homebrew、HashiCorp Tap）
- Git / GitHub
- Core CLI
- GNU/Linux-like Tools
- Build Dependencies
- Shell Quality
- Python / Python Developer Tools
- Runtimes（Node、Go、Rust）
- AI / Agent CLI
- Cloud CLIs
- Terraform / OpenTofu / IaC
- HashiCorp Tools
- Kubernetes
- Ops / Security / Secrets
- Apps / Casks

## 基础前置

### Homebrew

用途：macOS 包管理器，用来安装、升级和卸载 CLI 工具、开发库和桌面应用。

前置依赖：需要 macOS Command Line Tools。Homebrew 安装脚本通常会提示安装。

安装命令：

```sh
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

验证命令：

```sh
brew --version
```

### HashiCorp Tap

用途：HashiCorp 官方 Homebrew 软件源，用来安装 Terraform、Packer、Vault 等 HashiCorp 工具。

安装命令：

```sh
brew tap hashicorp/tap
```

## Git / GitHub

### Git

用途：版本控制工具，用来管理代码提交、分支、合并和远程仓库。

安装命令：

```sh
brew install git
```

### Git LFS

用途：Git 大文件扩展，用来管理模型、图片、视频等不适合直接放进 Git 的大文件。

前置依赖：Git。

安装命令：

```sh
brew install git-lfs
git lfs install
```

### GitHub CLI

用途：GitHub 命令行工具，命令名是 `gh`，可用于登录 GitHub、创建 PR、查看 issue、管理 repo。

安装命令：

```sh
brew install gh
```

## Core CLI

### curl

用途：命令行 HTTP 客户端，用来请求 API、下载文件、调试网络服务。macOS 自带 curl，Homebrew 版通常更新。

安装命令：

```sh
brew install curl
```

### wget

用途：命令行下载工具，适合下载文件、递归抓取和脚本化下载。

安装命令：

```sh
brew install wget
```

### jq

用途：JSON 命令行处理器，用来格式化、查询和转换 JSON。

安装命令：

```sh
brew install jq
```

### yq

用途：YAML/JSON/TOML/XML 命令行处理器，常用于配置文件读取和修改。

安装命令：

```sh
brew install yq
```

### tree

用途：以树状结构显示目录内容。

安装命令：

```sh
brew install tree
```

### watch

用途：周期性重复执行命令并刷新输出，适合观察状态变化。

安装命令：

```sh
brew install watch
```

### tmux

用途：终端复用器，可在一个终端里管理多个会话和窗口，适合远程服务器和长任务。

安装命令：

```sh
brew install tmux
```

### fzf

用途：命令行模糊搜索工具，用于快速查找文件、历史命令、Git 分支等。

安装命令：

```sh
brew install fzf
```

### ripgrep

用途：高速文本搜索工具，命令名是 `rg`，常用于在代码库里搜索内容。

安装命令：

```sh
brew install ripgrep
```

### fd

用途：更友好的文件查找工具，常作为 `find` 的替代。

安装命令：

```sh
brew install fd
```

### bat

用途：带语法高亮和 Git diff 标记的 `cat` 替代工具。

安装命令：

```sh
brew install bat
```

### eza

用途：现代 `ls` 替代工具，支持图标、颜色、Git 状态和树状输出。

安装命令：

```sh
brew install eza
```

### autojump

用途：智能目录跳转工具，根据历史访问目录快速跳转。

重复/冲突说明：和 zoxide 功能重复，通常选择其中一个作为主要目录跳转工具。

说明：安装后需要在 shell 配置里加载 `/opt/homebrew/etc/profile.d/autojump.sh`。

安装命令：

```sh
brew install autojump
```

### zoxide

用途：智能目录跳转工具，根据访问频率快速 `cd` 到常用目录。

说明：安装后需要配置 shell 初始化。

安装命令：

```sh
brew install zoxide
```

### direnv

用途：进入目录时自动加载/卸载环境变量，适合项目级 `.envrc`。

说明：安装后需要配置 shell hook。

安装命令：

```sh
brew install direnv
```

### starship

用途：跨 shell 的高性能命令行提示符，可显示 Git、语言版本、云环境等信息。

说明：安装后需要配置 shell 初始化。

安装命令：

```sh
brew install starship
```

### htop

用途：交互式进程监控工具，比 `top` 更易读。

安装命令：

```sh
brew install htop
```

### btop

用途：现代系统资源监控工具，显示 CPU、内存、磁盘、网络和进程。

安装命令：

```sh
brew install btop
```

### ncdu

用途：交互式磁盘占用分析工具，用来找出大目录和大文件。

安装命令：

```sh
brew install ncdu
```

### duf

用途：更易读的磁盘空间查看工具，类似增强版 `df`。

安装命令：

```sh
brew install duf
```

### dust

用途：更直观的磁盘占用分析工具，类似增强版 `du`。

安装命令：

```sh
brew install dust
```

## GNU/Linux-like Tools

### coreutils

用途：GNU 版核心命令集合，如 `ls`、`cp`、`mv`、`date` 等，行为更接近 Linux。

安装命令：

```sh
brew install coreutils
```

### findutils

用途：GNU 版 `find`、`xargs` 等查找工具，行为更接近 Linux。

安装命令：

```sh
brew install findutils
```

### gnu-sed

用途：GNU 版 `sed`，脚本兼容性更接近 Linux。

说明：默认命令名是 `gsed`；如需覆盖系统 `sed`，需要把 `/opt/homebrew/opt/gnu-sed/libexec/gnubin` 加到 PATH 前面。

安装命令：

```sh
brew install gnu-sed
```

### gawk

用途：GNU 版 `awk`，用于文本处理和脚本。

说明：默认命令名是 `gawk`；如需让 `awk` 指向 GNU 版，需要把 `/opt/homebrew/opt/gawk/libexec/gnubin` 加到 PATH 前面。

安装命令：

```sh
brew install gawk
```

### grep

用途：GNU 版 `grep`，文本搜索工具，行为更接近 Linux。

说明：默认命令带 `g` 前缀，例如 `ggrep`；如需覆盖系统 `grep`，需要把 `/opt/homebrew/opt/grep/libexec/gnubin` 加到 PATH 前面。

安装命令：

```sh
brew install grep
```

### gnu-tar

用途：GNU 版 `tar`，用于打包和解包，兼容更多 Linux 脚本参数。

安装命令：

```sh
brew install gnu-tar
```

## Build Dependencies

### openssl@3

用途：TLS/SSL 和加密库，很多语言运行时、数据库驱动和网络工具会依赖它。

安装命令：

```sh
brew install openssl@3
```

### pkgconf

用途：库编译配置查询工具，常用于 C/C++ 依赖构建。

安装命令：

```sh
brew install pkgconf
```

### cmake

用途：跨平台构建系统生成器，常用于 C/C++ 项目。

安装命令：

```sh
brew install cmake
```

### ninja

用途：高速构建工具，常和 CMake 搭配使用。

安装命令：

```sh
brew install ninja
```

### autoconf

用途：生成 `configure` 脚本的构建工具，常见于老牌 C/C++ 项目。

安装命令：

```sh
brew install autoconf
```

### automake

用途：生成 Makefile 模板的构建工具，常和 autoconf 搭配。

安装命令：

```sh
brew install automake
```

### libffi

用途：外部函数接口库，Python、Ruby 等语言扩展经常依赖它。

安装命令：

```sh
brew install libffi
```

### readline

用途：命令行输入编辑库，很多 REPL 和数据库 CLI 会依赖它。

安装命令：

```sh
brew install readline
```

### sqlite

用途：轻量级嵌入式数据库，也常作为 Python 等工具链的构建依赖。

安装命令：

```sh
brew install sqlite
```

### xz

用途：压缩库和压缩工具，常作为语言运行时和包管理器的依赖。

安装命令：

```sh
brew install xz
```

### zstd

用途：Zstandard 压缩工具和库，常用于快速压缩和包管理缓存。

安装命令：

```sh
brew install zstd
```

## Shell Quality

### shellcheck

用途：Shell 脚本静态检查工具，用来发现语法、引用和可移植性问题。

安装命令：

```sh
brew install shellcheck
```

### shfmt

用途：Shell 脚本格式化工具。

安装命令：

```sh
brew install shfmt
```

### zsh-completions

用途：补充 zsh 命令补全，提升命令行输入体验。

安装命令：

```sh
brew install zsh-completions
```

## Python

### python@3.12

用途：Python 3.12 运行时和开发环境。

安装命令：

```sh
brew install python@3.12
```

### python@3.13

用途：Python 3.13 运行时和开发环境。

安装命令：

```sh
brew install python@3.13
```

### uv

用途：高速 Python 包管理和项目管理工具，可替代部分 `pip`、`pip-tools`、`venv` 工作流。

安装命令：

```sh
brew install uv
```

### pipx

用途：隔离安装 Python CLI 应用，避免污染全局 Python 环境。

安装命令：

```sh
brew install pipx
```

### pyenv

用途：管理多个 Python 版本。

建议依赖：构建 Python 时建议同时安装 `openssl@3 readline sqlite xz zstd`。

安装命令：

```sh
brew install pyenv
```

### pyenv-virtualenv

用途：pyenv 的虚拟环境插件，用来按项目管理 Python 虚拟环境。

前置依赖：pyenv。

安装命令：

```sh
brew install pyenv-virtualenv
```

## Python Developer Tools

### pre-commit

用途：Git 提交前自动运行格式化、检查和测试钩子。

前置依赖：Git。

安装命令：

```sh
brew install pre-commit
```

### ruff

用途：高速 Python linter 和 formatter。

安装命令：

```sh
brew install ruff
```

### black

用途：Python 代码格式化工具。

安装命令：

```sh
brew install black
```

### mypy

用途：Python 静态类型检查工具。

安装命令：

```sh
brew install mypy
```

### ipython

用途：增强版 Python 交互式 shell。

安装命令：

```sh
brew install ipython
```

### jupyterlab

用途：Jupyter Notebook 的 Web IDE，用于数据分析、实验和文档化计算。

安装命令：

```sh
brew install jupyterlab
```

### cookiecutter

用途：项目模板生成工具，用模板快速创建标准项目结构。

安装命令：

```sh
brew install cookiecutter
```

## Runtimes

### node

用途：Node.js JavaScript/TypeScript 运行时，也提供 npm；Codex CLI 等 npm 工具需要它。

安装命令：

```sh
brew install node
```

### go

用途：Go 语言运行时和编译器，很多 DevOps/Kubernetes 工具生态使用 Go。

安装命令：

```sh
brew install go
```

### rust

用途：Rust 语言工具链，提供 `rustc` 和 `cargo`。

安装命令：

```sh
brew install rust
```

## AI / Agent CLI

### Codex CLI

用途：OpenAI Codex 命令行工具，用于在终端里让 Codex 读取、修改和运行本地项目。

前置依赖：node、npm。

安装命令：

```sh
npm install -g @openai/codex
```

验证命令：

```sh
codex --version
```

### Claude Code CLI

用途：Anthropic Claude 的命令行编码助手，用于在终端里让 Claude 读取、修改和运行本地项目。

前置依赖：node、npm。

安装命令：

```sh
npm install -g @anthropic-ai/claude-code
```

验证命令：

```sh
claude --version
```

## Cloud CLIs

### awscli

用途：AWS 官方命令行工具，用来管理 AWS 资源和执行自动化脚本。

安装命令：

```sh
brew install awscli
```

### azure-cli

用途：Microsoft Azure 官方命令行工具，用来管理 Azure 资源。

安装命令：

```sh
brew install azure-cli
```

### gcloud-cli

用途：Google Cloud 官方命令行工具，用来管理 GCP 资源。

安装命令：

```sh
brew install --cask gcloud-cli
```

### doctl

用途：DigitalOcean 官方命令行工具。

安装命令：

```sh
brew install doctl
```

## Terraform / OpenTofu / IaC

### Terraform

用途：HashiCorp 基础设施即代码工具，用 `.tf` 文件声明和管理云资源、网络、Kubernetes 资源等基础设施。

前置依赖：HashiCorp Tap。

安装命令：

```sh
brew install hashicorp/tap/terraform
```

### OpenTofu

用途：Terraform 的开源分支/替代品，命令名是 `tofu`。

重复/冲突说明：和 Terraform 功能高度重复，但命令不冲突；同一个 IaC 项目不建议混用 `terraform` 和 `tofu`。

安装命令：

```sh
brew install opentofu
```

### terraform-ls

用途：Terraform Language Server，为编辑器提供 Terraform 自动补全、跳转和诊断。

建议依赖：Terraform 或 OpenTofu。

安装命令：

```sh
brew install terraform-ls
```

### tflint

用途：Terraform 静态检查工具，用来发现配置错误、云资源参数问题和最佳实践问题。

建议依赖：Terraform 或 OpenTofu。

安装命令：

```sh
brew install tflint
```

### terraform-docs

用途：从 Terraform module 自动生成变量、输出和 provider 文档。

建议依赖：Terraform 或 OpenTofu。

安装命令：

```sh
brew install terraform-docs
```

### terragrunt

用途：Terraform/OpenTofu 的封装工具，用来复用配置、管理多环境和远程 state。

前置依赖：Terraform 或 OpenTofu。

安装命令：

```sh
brew install terragrunt
```

## HashiCorp Tools

### Packer

用途：HashiCorp 镜像构建工具，用来自动构建 VM 镜像、云镜像和容器镜像。

前置依赖：HashiCorp Tap。

安装命令：

```sh
brew install hashicorp/tap/packer
```

### Vault

用途：HashiCorp 密钥管理工具，用来管理 token、密码、证书和动态凭证。

前置依赖：HashiCorp Tap。

安装命令：

```sh
brew install hashicorp/tap/vault
```

## Kubernetes

### kubernetes-cli

用途：Kubernetes 官方命令行工具，命令名是 `kubectl`。

说明：需要 Kubernetes 集群或本地集群工具才能实际使用。

安装命令：

```sh
brew install kubernetes-cli
```

### helm

用途：Kubernetes 包管理器，用 Chart 安装和管理应用。

前置依赖：kubectl。

安装命令：

```sh
brew install helm
```

### k9s

用途：Kubernetes 终端 UI，用来查看和操作集群资源。

前置依赖：kubectl。

安装命令：

```sh
brew install k9s
```

### kubectx

用途：快速切换 Kubernetes context 和 namespace。

前置依赖：kubectl。

安装命令：

```sh
brew install kubectx
```

### kustomize

用途：Kubernetes YAML 配置定制工具，用 overlay 管理不同环境配置。

前置依赖：kubectl。

安装命令：

```sh
brew install kustomize
```

### stern

用途：Kubernetes 多 pod 日志聚合和过滤工具。

前置依赖：kubectl。

安装命令：

```sh
brew install stern
```

### kind

用途：用 Docker/容器运行本地 Kubernetes 集群，适合测试。

前置依赖：容器运行环境，如 Orbstack 或 Docker Desktop。

安装命令：

```sh
brew install kind
```

### minikube

用途：本地 Kubernetes 集群工具，适合本机学习和开发测试。

前置依赖：虚拟化或容器运行环境。

安装命令：

```sh
brew install minikube
```

## Ops / Security / Secrets

### ansible

用途：自动化运维和配置管理工具，用 YAML playbook 管理服务器。

前置依赖：Python、SSH 访问目标机器。

安装命令：

```sh
brew install ansible
```

### ansible-lint

用途：Ansible playbook 静态检查工具。

前置依赖：ansible。

安装命令：

```sh
brew install ansible-lint
```

### sops

用途：加密配置文件和 secrets，常与 age、GPG、KMS 一起使用。

前置依赖：需要 age、GPG 或云 KMS 之一作为加密后端。

安装命令：

```sh
brew install sops
```

### age

用途：简单现代的文件加密工具，常和 sops 搭配。

安装命令：

```sh
brew install age
```

### gnupg

用途：GPG 加密和签名工具，可用于 Git commit 签名、文件加密和 sops。

安装命令：

```sh
brew install gnupg
```

### ssh-copy-id

用途：把本机 SSH 公钥复制到远程服务器的 `authorized_keys`。

安装命令：

```sh
brew install ssh-copy-id
```

### rsync

用途：高效文件同步工具，适合备份、部署和远程同步。

说明：macOS 自带旧版 rsync，Homebrew 版通常更新。

安装命令：

```sh
brew install rsync
```

### nmap

用途：网络扫描和端口探测工具，用于排查网络和安全审计。

安装命令：

```sh
brew install nmap
```

### mtr

用途：结合 `ping` 和 `traceroute` 的网络诊断工具。

说明：部分功能可能需要 sudo 权限。

安装命令：

```sh
brew install mtr
```

### iproute2mac

用途：在 macOS 上提供类似 Linux `ip` 命令的网络查看体验。

安装命令：

```sh
brew install iproute2mac
```

## Apps / Casks

### iTerm2

用途：macOS 终端应用，功能比系统 Terminal 更丰富。

安装命令：

```sh
brew install --cask iterm2
```

### Visual Studio Code

用途：代码编辑器，支持丰富插件和语言服务。

安装命令：

```sh
brew install --cask visual-studio-code
```

### JetBrains Mono Nerd Font

用途：带 Nerd Font 图标补丁的 JetBrains Mono 字体，适合终端、编辑器和 shell prompt。

安装命令：

```sh
brew install --cask font-jetbrains-mono-nerd-font
```

### Orbstack

用途：macOS 上的容器、Docker 和轻量 Linux VM 运行环境。

重复/冲突说明：和 Docker Desktop 功能重叠，通常二选一。

安装命令：

```sh
brew install --cask orbstack
```

### Docker Desktop

用途：Docker 官方桌面版，提供容器运行环境、Docker CLI 集成和 Kubernetes 可选能力。

重复/冲突说明：和 Orbstack 功能重叠，通常二选一。

安装命令：

```sh
brew install --cask docker-desktop
```

### 1Password CLI

用途：1Password 命令行工具，命令名是 `op`，用于在脚本和终端里读取密钥。

安装命令：

```sh
brew install --cask 1password-cli
```
