# W MagDrop

[Steam 创意工坊 · Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3865016218)  ·  [中文安装](Install-ZH.md)  ·  [Install in English](Install-EN.md)  ·  [武器作者](Authors-ZH.md)  ·  [Mod authors](Authors-EN.md)

换弹时，弹匣、空壳或快速装弹器会落地、翻转、堆叠，13 秒后开始淡出，满 15 秒消失。每次只启用一个版本，切换前停用旧核心。

Watch magazines, casings and speedloaders tumble and stack after a reload. Drops stay for 13 seconds, then fade over two seconds. **Use only one version at a time.**

## 下载 · Downloads

| 版本 · Version | 适用场景 · Use case |
| --- | --- |
| [L4N 1.2.0 · DLL](WMagDrop-L4N-DLL-1.2.0.zip) | 已订阅工坊的玩家下载此包，另需 Windows 版 L4N。Workshop subscribers need this DLL and L4N for Windows. |
| [L4N 1.2.0 · DLL + VPK](WMagDrop-L4N-1.2.0.zip) | 离线安装，仍需 L4N。Offline package for users with L4N. Disable the Workshop copy first. |
| [Core 3.0.4 · 旧版 VPK / Legacy](WMagDrop-Core-3.0.4.vpk) | 不依赖 DLL，沿用旧版触发规则。No DLL required. Uses legacy drop rules. |
| [Core 3.0.1 · 工坊原版 / Workshop archive](WMagDrop-Core-3.0.1.vpk) | 升级前工坊实际分发的旧包，免 DLL。Exact previous Workshop download. No DLL required. |
| [模型工程 · Model projects](WMagDrop-Model-Projects-1.2.0.zip) | 制作专属掉落模型时使用，含中英文教程。Optional templates for custom models with bilingual guides. |

在 GitHub 文件页点 **Download raw file** 下载单个文件。[SHA-256 校验值](SHA256.txt)

Open a file and use **Download raw file** to download it. [SHA-256 checksums](SHA256.txt)

## 新版 · L4N 1.2.0

退出游戏，将 DLL 包里的 `bin` 合并到包含 `left4dead2.exe` 的游戏根目录。确认文件位于 `bin/neko/plugins/WMagDrop.dll`。房主启用新版 VPK。想看效果的玩家各自安装 L4N、DLL 和 VPK。工坊只更新 VPK，DLL 手动更新。

Exit the game and merge the extracted `bin` folder into the directory containing `left4dead2.exe`. Check for `bin/neko/plugins/WMagDrop.dll`. The host enables the VPK. Each viewer needs L4N, the DLL and the VPK. Workshop updates cover the VPK only. Update the DLL manually.

本机开房已测试。双机联机与专用服务器尚未验证。Tested on a Windows listen server. Two-PC play and dedicated servers remain unverified.

## 旧版 · Legacy Core

退出游戏，停用工坊新版和其他掉落核心，移出 WMagDrop.dll。将旧版 VPK 放进 `Left 4 Dead 2/left4dead2/addons`，重新启动并启用 WMagDrop | Core。3.0.4 来自本地正式版备份。要回到这次升级前工坊订阅的版本，请选 3.0.1。

Exit the game, disable the current Workshop item and other drop cores, and remove WMagDrop.dll. Put the legacy VPK in `Left 4 Dead 2/left4dead2/addons`, restart and enable WMagDrop | Core. Choose 3.0.4 for the previous local release or 3.0.1 to restore the previous Workshop version.
