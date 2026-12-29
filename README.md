# W MagDrop

**[DLL 最新版下载 · Download latest DLL](https://github.com/BOoOB33/WMagDrop/raw/refs/heads/main/latest/WMagDrop-L4N-DLL-1.2.1.zip)**　·　[旧版本 · Previous versions](HISTORY.md)

[Steam 创意工坊 · Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3865016218)  ·  [中文安装](docs/Install-ZH.md)  ·  [Install in English](docs/Install-EN.md)  ·  [武器作者](docs/Authors-ZH.md)  ·  [Mod authors](docs/Authors-EN.md)

换弹时，弹匣、空壳或快速装弹器会落地、翻转、堆叠，13 秒后开始淡出，满 15 秒消失。每次只启用一个版本，切换前停用旧核心。

Watch magazines, casings and speedloaders tumble and stack after a reload. Drops stay for 13 seconds, then fade over two seconds. **Use only one version at a time.**

## 下载 · Downloads

| 版本 · Version | 适用场景 · Use case |
| --- | --- |
| [L4N 1.2.1 · DLL](https://github.com/BOoOB33/WMagDrop/raw/refs/heads/main/latest/WMagDrop-L4N-DLL-1.2.1.zip) | 已订阅工坊的玩家下载此包，另需 Windows 版 L4N。Workshop subscribers need this DLL and L4N for Windows. |
| [L4N 1.2.1 · DLL + VPK](https://github.com/BOoOB33/WMagDrop/raw/refs/heads/main/latest/WMagDrop-L4N-1.2.1.zip) | 离线安装，仍需 L4N。Offline package for users with L4N. Disable the Workshop copy first. |
| [模型工程 · Model projects](https://github.com/BOoOB33/WMagDrop/raw/refs/heads/main/latest/WMagDrop-Model-Projects-1.2.1.zip) | 制作专属掉落模型时使用，含中英文教程。Optional templates for custom models with bilingual guides. |

[SHA-256 校验值 · Checksums](SHA256.txt)

## 1.2.1 正式版 · Stable release

弹匣下落、翻滚时会在两次物理更新之间平滑移动。击中已经停稳的弹匣，它会再次弹起、翻滚。打在旁边的地面上不会触发范围推力。

Drops now move and rotate smoothly between physics updates. A direct hit can knock a stationary magazine into the air and set it spinning. Nearby impacts do not apply a radial push.

已安装 1.2.0 的玩家只需退出游戏，替换 bin/neko/plugins/WMagDrop.dll，再启动游戏。VPK 仍显示 1.2.0，这是正常的。作者包补齐了双语枪名和教程，已有模型与 QC 无需重编。

Upgrading from 1.2.0? Exit the game, replace bin/neko/plugins/WMagDrop.dll and restart. The VPK still shows 1.2.0. The author package includes bilingual weapon names and updated guides. Existing models and QC files need no changes.

## 安装 · Installation

退出游戏，将 DLL 包里的 `bin` 合并到包含 `left4dead2.exe` 的游戏根目录。确认文件位于 `bin/neko/plugins/WMagDrop.dll`。房主启用新版 VPK。想看效果的玩家各自安装 L4N、DLL 和 VPK。工坊只更新 VPK，DLL 手动更新。

Exit the game and merge the extracted `bin` folder into the directory containing `left4dead2.exe`. Check for `bin/neko/plugins/WMagDrop.dll`. The host enables the VPK. Each viewer needs L4N, the DLL and the VPK. Workshop updates cover the VPK only. Update the DLL manually.

本机开房已测试。双机联机与专用服务器尚未验证。Tested on a Windows listen server. Two-PC play and dedicated servers remain unverified.
