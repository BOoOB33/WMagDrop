# W MagDrop

**[DLL 最新版下载 · Download latest DLL](https://github.com/BOoOB33/WMagDrop/releases/latest/download/WMagDrop-L4N-DLL.zip)**　·　[旧版本 · Previous versions](HISTORY.md)

[Steam 创意工坊 · Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3865016218)  ·  [中文安装](docs/Install-ZH.md)  ·  [Install in English](docs/Install-EN.md)  ·  [武器作者](docs/Authors-ZH.md)  ·  [Mod authors](docs/Authors-EN.md)

换弹时，弹匣、空壳或快速装弹器会落地、翻转、堆叠，13 秒后开始淡出，满 15 秒消失。每次只启用一个版本，切换前停用旧核心。

Watch magazines, casings and speedloaders tumble and stack after a reload. Drops stay for 13 seconds, then fade over two seconds. **Use only one version at a time.**

## 下载 · Downloads

| 版本 · Version | 适用场景 · Use case |
| --- | --- |
| [DLL · 最新正式版 / Latest stable](https://github.com/BOoOB33/WMagDrop/releases/latest/download/WMagDrop-L4N-DLL.zip) | 已有配套 VPK 时选此包。Requires the matching VPK. This link skips pre-releases. |
| [完整包 · DLL + VPK](https://github.com/BOoOB33/WMagDrop/releases/latest/download/WMagDrop-L4N.zip) | 首次安装或 VPK 较旧时选此包，需 L4N。Use this for a fresh install or an older VPK. Requires L4N. Disable any other W MagDrop VPK. |
| [模型工程 · Model projects](https://github.com/BOoOB33/WMagDrop/raw/refs/heads/main/latest/WMagDrop-Model-Projects-1.2.1.zip) | 制作专属掉落模型时使用，含中英文教程。Optional templates for custom models with bilingual guides. |

[SHA-256 校验值 · Checksums](SHA256.txt)

## 1.2.2 正式版 · Stable release

**右键推击**　靠近地上的弹匣，低头对准它按右键。推到边缘时，翻滚方向会改变。连续推击会保留惯性，堆叠时露在外面的弹匣先受力。走过弹匣不会踢动它。射击反馈和 13 秒保留、2 秒淡出的设定不变。

**Right-click shove**　Look down at a nearby magazine and right-click. A glancing shove changes how it tumbles. Repeated shoves preserve momentum. The exposed magazine in a stack moves first. Walking through drops leaves them alone. Bullet impacts and the 13-second hold plus 2-second fade are unchanged.

**从 1.2.1 升级**　推击需要房主启用 1.2.2 VPK。若工坊版仍旧，请停用旧版并解压完整包。已装 1.2.2 配套 VPK 的玩家只需 DLL 包。与 1.2.2 Classic 预发布版文件一致，已装该版无需替换。已有武器模型和 QC 无需重编。

**Upgrading from 1.2.1**　The host needs the 1.2.2 VPK for shoves. If the Workshop copy is older, disable it and use the full package. With the matching VPK installed, use the DLL package. The files match the 1.2.2 Classic pre-release. Existing Classic users can keep their installation. No weapon model or QC changes are needed.

## 安装 · Installation

退出游戏，将 DLL 包里的 `bin` 合并到包含 `left4dead2.exe` 的游戏根目录。确认文件位于 `bin/neko/plugins/WMagDrop.dll`。房主启用新版 VPK。想看效果的玩家各自安装 L4N、DLL 和 VPK。工坊只更新 VPK，DLL 手动更新。

Exit the game and merge the extracted `bin` folder into the directory containing `left4dead2.exe`. Check for `bin/neko/plugins/WMagDrop.dll`. The host enables the VPK. Each viewer needs L4N, the DLL and the VPK. Workshop updates cover the VPK only. Update the DLL manually.

推击物理已用 19 个模型离线测试。最终版尚未进图对照或验证多人联机。
Shove physics passed offline tests with 19 models. In-game comparison and multiplayer testing are pending.
