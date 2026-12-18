# pianone-bucket

[English](README.md) | [简体中文](README.zh-CN.md)

这是一个精选 Scoop bucket，收录在 `main`、`extras` 或较成熟的社区 bucket 中尚未提供的实用软件。

本 bucket 以小而易维护为目标。我会综合考虑软件的实用性、来源可信度、下载地址与校验值的可靠性、安装和卸载行为是否适合 Scoop，以及长期维护成本。

## 已收录软件

| 软件（manifest 名称） | 用途 |
| --- | --- |
| [Sunshine 基地版](https://github.com/AlkaidLab/foundation-sunshine) (`foundation-sunshine`) | 为 Moonlight 提供低延迟游戏和桌面串流，支持虚拟显示器。 |
| [Hex Helper](https://github.com/steampunkboy666/hex-helper) (`hex-helper`) | 提供英雄联盟海克斯大乱斗的出装和强化建议。 |
| [Moonlight V+ for PC](https://github.com/qiin2333/moonlight-qt) (`moonlight-vplus`) | 基于 Moonlight Qt 的增强型桌面客户端，支持 Foundation Sunshine 扩展。 |
| [皎月连](https://www.natpierce.cn/) (`natpierce`) | 内网穿透与虚拟组网工具。 |
| [PP 钢琴键盘](https://github.com/Peiratooo/Peirato-s-Piano-Keyboard) (`pp-piano-keyboard`) | 支持电脑或 MIDI 键盘演奏、琴键可视化，以及 MIDI 播放与跟练。 |
| [ToDesk](https://www.todesk.com/) (`todesk`) | 远程控制和支持计算机，并传输文件。 |
| [Wu10Man](https://github.com/WereDev/Wu10Man) (`wu10man`) | 管理 Windows 更新、服务和预装应用（上游已停更）。 |
| [Zed 简体中文版](https://github.com/ReachForStar/zed-ZH_CN) (`zed-zh-cn`) | 提供简体中文界面的 Zed 代码编辑器。 |

## 使用方法

添加 bucket：

```pwsh
scoop bucket add pianone-bucket https://github.com/Nliuco/pianone-bucket
```

安装软件：

```pwsh
scoop install pianone-bucket/<app-name>
```

将 `<app-name>` 替换为 manifest 名称。

## 收录说明与下架请求

pianone-bucket 是一个独立维护的非商业个人 Scoop bucket。本仓库维护第三方软件的安装清单，Scoop 按清单中的链接从上游发布渠道下载软件。清单尽量标注项目主页和许可证，软件的使用和分发遵循各自的许可证。

如果您是软件作者或相关权利人，希望本仓库移除某个软件的安装清单，请通过 [GitHub Issues](https://github.com/Nliuco/pianone-bucket/issues) 联系我，并注明软件名称。我会在核实请求后尽快移除对应清单。

## 贡献

提交软件候选前，请先确认它尚未收录在 Scoop 的 `main`、`extras` 或维护良好的社区 bucket 中。请附上项目官网和官方下载来源，并说明为什么值得在此 bucket 维护。

新增 manifest 应遵循 [Scoop 应用清单指南](https://github.com/ScoopInstaller/Scoop/wiki/App-Manifests) 和 [Scoop 贡献指南](https://github.com/ScoopInstaller/.github/blob/main/.github/CONTRIBUTING.md)。
