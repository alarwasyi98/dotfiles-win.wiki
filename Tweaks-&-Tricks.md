To make some tweaks to Windows and improve the consistency of their UI, there are several applications that can handle and solve such issues. The following tweaks and tips will make your windows fully follow Fluent Design principles.

<details>

<summary>Showcase</summary>

_Currently Applied Scheme: **Gruvbox**_

### Spotify Interface

![Screenshot_83](https://github.com/user-attachments/assets/b0b95841-6902-490b-bb37-84723132c8fe)

### File Manager Appearance

![Screenshot_85](https://github.com/user-attachments/assets/3be6ba02-0c0a-4711-ad0d-fb748454e246)

### VS Code Appearance

![Screenshot_93](https://github.com/user-attachments/assets/072fc3c8-6a85-4b15-8963-71f52bdc8d23)

</details>

## Getting Started

These applications help bridge the gap between Windows’ native UI and Fluent Design principles (acrylic blur, mica effects, consistent animations).  

| Tool                  | Description                                   | Download                                                          |
| --------------------- | --------------------------------------------- | ----------------------------------------------------------------- |
| **Files Community**   | Modern file explorer with tabs and Fluent UI  | [GitHub](https://github.com/files-community/Files)                |
| **Fluent Weathers**   | Modern weather widget apps with Win Fluent UI | [Microsoft Store](https://apps.microsoft.com/detail/9PFD136M8457) |
| **Screenbox**         | Media player with acrylic UI                  | [GitHub](https://github.com/huynhsontung/Screenbox)               |
| **Spicetify**         | Fluent-themed Spotify skins                   | [GitHub](https://github.com/spicetify/spicetify-cli)              |
| **Sucrose Wallpaper** | Animated wallpapers with mica integration     | [GitHub](https://github.com/Taiizor/Sucrose)                      |
| **Windhawk**          | Mod engine for Win32 apps                     | [Official Site](https://windhawk.net)                             |
| **Wino Mail**         | Fluent-design email client                    | [Microsoft Store](https://apps.microsoft.com/detail/9NCRCVJC50WL) |
| **YASB Reborn**       | Topbar waybar-like for Windows                | [GitHub](https://github.com/amnweb/yasb)                          |

## Installation

With these command, you can create a custom script to bulk-install, otherwise, run individual app as you wish!

```shell
winget install --Id Files-Community.Files -e --silent
winget install --Id 9PFD136M8457 -e --silent # FluentWeather
winget install --Id 9NTSNMSVCB5L -e --silent # Screenbox Media Player
winget install --Id Spicetify.Spicetify -e --silent
winget install --Id Taiizor.SucroseWallpaperEngine -e --silent
winget install --Id RamenSoftware.Windhawk -e --silent
winget install --Id 9NCRCVJC50WL -e --silent # Wino Mail
winget install --Id AmN.yasb -e --silent
```