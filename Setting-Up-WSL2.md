# Windows Subsystem for Linux (WSL) 2

Developers can access the power of both Windows and Linux at the same time on a Windows machine. The Windows Subsystem for Linux (WSL) lets developers install a Linux distribution (such as Ubuntu, OpenSUSE, Kali, Debian, Arch Linux, etc) and use Linux applications, utilities, and Bash command-line tools directly on Windows, unmodified, without the overhead of a traditional virtual machine or dualboot setup.

![20240808_Screenshot_153](https://github.com/user-attachments/assets/3baaf23c-d479-4cb2-acbf-c2436656935a)

## Prerequisites

You must be running Windows 10 22H2 (Build 19041 or higher) or Windows 11 to have WSL Capabilities on your Windows machine. 
- Windows 10/11
- (Feature) Windows Subsystem for Linux
- (Feature) Virtual Machine Platform

## Installation & Enabling Features

To enable the **Virtual Machine Platform** and **Windows Subsystem for Linux** features on your Windows machine using the command line, you can use the **DISM (Deployment Image Servicing and Management)** tool. Here are the steps and commands to do that:

You can run the following complete script to enable both features and then restart your system:

```powershell
# Enable Virtual Machine Platform
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

# Enable Windows Subsystem for Linux
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart

# Restart the computer
Restart-Computer
```

If you don't familiar with DISM and decide to run Powershell, you can run this command:

```powershell
# Enable Virtual Machine Platform
Enable-WindowsOptionalFeature -Online -FeatureName VirtualMachinePlatform -NoRestart

# Enable Windows Subsystem for Linux
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux -NoRestart

# Restart the computer
Restart-Computer
```

Make sure you have all requierements above to running Linux on your Windows machine. Run this command to get latest version of WSL.

```
wsl --update
```

> [!note] 
> It's recommended to have WSL Version 2.4.4 or above to running any available distro properly. Run wsl --version to verify.

After the installation process is finished, restart your computer you can list all available distribution you can installed in with:

```sh
wsl --list --online
```

I this case, I will install archlinux that officially join WSL on March 2025. 

```sh
wsl --install archlinux
```

## Basic Operation 

```sh
# Get install
wsl --install archlinux
# Turn off WSL
wsl --shutdown -d [distro]
# Terminating distro
wsl --terminate -d [distro]
# Uninstall distro
wsl --unregister -d [distro]
```

> [!warning]
> Don’t use `wsl --uninstall` command to remove a distro. It will completely remove WSL itself from your computer

## Post-Installation

> [!tip]
> Keep in mind that the images are built regularly, it is strongly recommended running `pacman -Syu` right after the first launch due to the rolling release nature of Arch Linux.

### Setup Locale

Locale are used by [glibc](https://archlinux.org/packages/?name=glibc) and other locale-aware programs or libraries for rendering text, correctly displaying regional monetary values, time and date formats, alphabetic idiosyncrasies, and other locale-specific standards.

To display the currently set locale and its related environmental settings, type:

```sh
locale
```

to list all enabled locales, type:

```sh
locale --all-locales
```

set the default `locale`

```sh
echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen
echo "LANG=en_US.UTF-8" > /etc/locale.conf
echo "LC_ALL=en_US.UTF-8" >> /etc/environment
locale-gen en_US.UTF-8
```

> [!note] 
> `locale-gen` is used for generate the locale, and `UTF-8` is recommended over other character sets

### Sudoers

This operation will give user-group elevated rights to run any command. So if you didn't do this step, you will still using `root` user instead of yours. This step can be skipped when you running Linux in virtual desktop.

Install `sudo`, `git`, `vim` and `vi` as prerequisites

```sh
pacman -S sudo git vi
```

After that, you can now access to sensitive filesystem. Run these commands as `root`. If you was in your different users, type `sudo su` first.

```sh
# Give the user sudo acceess
EDITOR=vi visudo
# Scroll down and Uncomment this line
%wheel ALL=(ALL:ALL) ALL
# alternative oneliner command
echo "%wheel ALL=(ALL) ALL" > /etc/sudoers.d/wheel
```

> [!tip] Pro Tips
> Always validate `visudo` after editing and make sure everything's good.
> 
>```sh
> sudo visudo -c
> ```

Congratulation Pal! Now your user has sudo access and could eliminate any commands.

### Users Management

At the first time you login to your WSL, you'll logged on as `root`. If you wan to add different users, you have to add them to `wheel` group. 

First thing first, give your `root` user a password so it can be (at least) secure. The letter should be invisible by default, so triple check it.

```sh
passwd
```

So let's create a new users using following command, the command should create a directory based on your `username`, input your username into groups, and set bash as default login shell.

```sh
useradd --create-home --groups wheel --shell /bin/bash yourusername
passwd yourusername
```

To setup default user in WSL is kinda different with OG Arch Linux. Set default user login by edit `/etc/wsl.conf` file and write down this letter:

```sh
[user]
default=yourusername
```

```sh
echo "[user]" | sudo tee -a /etc/wsl.conf
echo "default=yourusername" | sudo tee -a /etc/wsl.conf
```

If you're lost, you can use this PowerShell command to set default user-login. **ensure that the user has been created.**

```sh
wsl --manage archlinux --set-default-user <username>
```

The change will apply at the next session. To terminate your current session, run the following command in a PowerShell prompt:

```sh
wsl --terminate archinux
```

### Package Managers

In this step you will direct Linux to setup the package manager and tell them pull request from fastest repo mirror list available. 

Keep in mind that you can using any package manager that compatible with the kernel. So you can configure any packages partially using various package managers.

`pacman` stands for Package Manager is the default on your arch system. WSL is sutomatically generate keyring so you dont have to do this anymore.

```sh
sudo pacman-key --init
sudo pacman-key --populate
sudo pacman -Sy archlinux-keyring
sudo pacman -Su
```

Update all of packages repo(s) and upgrade them. It's like running `sudo apt-update && sudo apt-full-upgrade` in Ubuntu

```sh
sudp pacman -Syuu
```

>  [!tip]
> We can little bit modify `pacman` to show us "eye candy" as progress bar. I'll show you how. Type this first:
> 
> ```sh
> sudo vim /etc/pacman.conf
> ```
> You will prompted to `/etc/pacman.conf` file which is the `pacman` config file. Uncomment or append these following lines:
> 
> ```sh
> Color
> VerbosePkgLists
> ParallelDownloads=5
> ILoveCandy
> ```
> If you still can't see the "eye candy", comment `NoProgressBar`

In the other hand, `yay` and `paru` is an Arch User Repository (AUR). AUR is a community driven repository by Arch users. If you want to add  `yay` and `paru` as alternative to `pacman`, do these steps:

> [!caution]
> Make sure you have `base-devel` installed properly to build the package

```sh
# yay
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si

# paru 
sudo pacman -S --needed base-devel
git clone https://aur.archlinux.org/paru.git
cd paru
makepkg -si
```

## Development Environment

There's several programs to make everything running properly.  Here's the list of configured packages of the dotfiles. 

```sh
# Code Editor
sudo pacman -Sy vim neovim nano emacs

# Shell(s)
bash bash-completion fish zsh zsh-autocomplete zsh-autosuggestions zsh-syntax-hightlighting zsh-history-substring-search

# CLI Tools
sudo pacman -Sy bat fzf fd ripgrep zoxide stow eza curl wget zip unzip jq trash-cli tmux lazygit starship git-delta

# Fonts
sudo pacman -Sy ttf-firacode-nerd ttf-hack-nerd 

# Neovim dependencies
sudo pacman -Sy neovim git wget curl lazygit base-devel fzf ripgrep fd imagemagick

# Some interesting tools
googler #cli-browser
xdg-user-dirs # well-known directory

### ONELINER ###
sudo pacman -Sy base-devel vim neovim bash bash-completion fish zsh zsh-autocomplete zsh-autosuggestions zsh-syntax-highlighting zsh-history-substring-search bat fzf fd ripgrep zoxide stow eza curl wget zip unzip jq trash-cli tmux lazygit starship git-delta

# Miscellaneous
yay -S shell-color-scripts-git # show unique ASCII
```

### Dotfiles Installation

Seting up everything from scratch will take a long time. There's several ways to automate task in Linux and UNIX system. However, we will take the dotfiles method which is popular method around Linux community to automate simple even complex tasks. 

I use `stow` as dotfiles manager. Stow is a symlink(s) farm that collect configured symlink and contribute it whenever prompted.

```sh
# Dotfiles Installation
git clone https://github.com/alarwasyi98/dotfiles ~/.dotfiles
cd .dotfiles
```

```sh
stow .
# or
stow <apps> # i.e stow nvim | and so on
```

