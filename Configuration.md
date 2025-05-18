# Program Configuration

This section provides instructions and custom configuration examples for essential tools in your Windows development environment. Each section contains the configuration file location and key customizations applied

## Windows Terminal

* **Config File**: `Microsoft.PowerShell_Profile.ps1`
* **Location**: `C:\Users\username\Documents\PowerShell`
* **Dependencies**: Nerd-Fonts

## WezTerm

* **Config File**: `wezterm.lua`
* **Location**: `$ENV:USERPROFILE\.config\wezterm`
* **Dependencies**: Nerd-Fonts

## Git

* **Config File**: `.gitconfig`
* **Location**: `$ENV:USERPROFILE\.gitconfig`
* **Dependencies**: Lazygit, Delta

## Neovim

* **Config File**: `init.lua` 
* **Location**: `$ENV:LOCALAPPDATA\nvim`
* **Dependencies**: C Compiler, Fzf, fd-find, ripgrep, Nerd-Fonts, lazygit (optional)

Neovim is a modern, highly extensible text editor that's a fork of the original Vim editor, built to be more flexible and easier to use. It's designed for programmers and other users who need a powerful, customizable editor for various tasks, including writing code, editing text files, and more.

### LazyVim Installation

LazyVim: Setting up Neovim from scratch can be a bit daunting, as it requires configuring many things manually. LazyVim is a "Neovim distribution" (often called a "distro"). It comes pre-configured with a lot of sensible defaults, useful plugins, and a nice interface, making it much easier to get started. Here's the steps:

* Backup and even remove your current configuration
  
  ```powershell
  Move-Item $env:LOCALAPPDATA\\nvim $env:LOCALAPPDATA\\nvim.bak
  
  # Optional but remommended to avoid conflicts
  Move-Item $env:LOCALAPPDATA\\nvim-data $env:LOCALAPPDATA\\nvim-data.bak
  ```

* Clone the starter or you can clone the configured file
  
  ```powershell
  # Clone the Starter Boilerplate
  git clone https://github.com/LazyVim/starter $env:LOCALAPPDATA\nvim
  # Otherwise, you can use mine
  git clone https://github.com/alarwasyi98/neovim $env:LOCALAPPDATA\nvim
  ```
  
* Remove `.git` folder, so you can add your repo later
  
  ```powershell
  Remove-Item $env:LOCALAPPDATA\\nvim\\.git -Recurse -Force
  ```
  
* Start Neovim
  
  ```powershell
  nvim
  ```

    You will prompted to installation process. If there's any error, try to quit and restart neovim. Don't worry, as long as every requirement installed, there will not be any error appear. 

### Configure, Add, and Overriding Plugins

The files `autocmds.lua`, `keymaps.lua`, `lazy.lua` and `options.lua` under `lua/config` will be automatically loaded at the appropriate time, so you don't need to require those files manually. LazyVim comes with a set of default config files that will be loaded before your own

```sh
~/.config/nvim
├── lua
│   ├── config
│   │   ├── autocmds.lua
│   │   ├── keymaps.lua
│   │   ├── lazy.lua
│   │   └── options.lua
│   └── plugins
│       ├── spec1.lua
│       ├── **
│       └── spec2.lua
└── init.lua
```

> [!caution]
> Do not require `autocmds`, `keymaps`, `lazy` or `options` under `lua/config` or `lazyvim.config` manually. LazyVim will load those files automatically.


## NuShell

* **Config File**: `config.nu`
* **Location**: `$ENV:APPDATA\nushell`
* **Dependencies**: None


## PowerShell

* **Config File**: `Microsoft.PowerShell_Profile.ps1`
* **Location**: `$ENV:USERPROFILE\Documents\PowerShell`
* **Dependencies**: Terminal, Nerd-Fonts

## Starship

* **Config File**: `starship.toml`
* **Location**: `$ENV:USERPROFILE\.config\starship`
* **Dependencies**: Nerd-Fonts, Terminal, Shell

## Superfile

* **Config File**: `config.toml`
* **Location**: `$ENV:LOCALAPPDATA\superfile`
* **Dependencies**: ffmpeg, Nerd-Fonts. 

Superfile (`spf`) is sleek and visually appealing, making it a great choice for lightweight file or directory with excellent interface. 
