# 死亡空间：导火索 · 重燃
**Dead Space Ignition Renew**

重温《死亡空间 2》之前的故事。这里汇集了两个社区移植版本、游戏数据工具和操作指南。  
Explore the story leading up to *Dead Space 2*. This hub brings together two community editions, data tools and player guides.

## 版本选择与下载 · Choose your edition

**强烈推荐 GodotRemake，Windows 玩家也建议首选这版。**  
**We strongly recommend GodotRemake, including on Windows.**

| 版本 / Edition | 平台 / Platforms | 特点与维护 / Features & support | 下载与源码 / Links |
| --- | --- | --- | --- |
| ⭐ **GodotRemake** | Windows x64<br>Android arm64<br>iOS 16.3+ arm64（需自签 / self-signing required） | 支持触控和游戏内助手，优先更新。<br>Touch controls, an in-game assistant and priority updates. | [0.96 测试版 / Test build](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/tag/v0.96) · [下载 / Releases](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases) · [源码 / Source](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot) |
| **Port** · Xbox 360 前端版 | Windows x64 | 保留原版渲染，推荐手柄。**仅针对 [Issues](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Port/issues) 反馈的问题修复，不做常规更新。**<br>Original Xbox 360 rendering. Gamepad recommended. Fixes only for bugs reported through GitHub Issues. | [下载 / Releases](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Port/releases) · [源码 / Source](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Port) |

安装包、校验文件和更新说明见各版本的 Releases 页面。Bug 修复可能需要一周左右。  
See each edition’s Releases page for downloads, checksums and release notes. Bug fixes may take about a week.

## 游戏数据 · Game data

两版共用一个 `Franco.marker`，存档和凭据各自独立。安装包不含原版游戏数据。  
Both editions use the same `Franco.marker` and keep separate saves and credentials. Game data is not included.

[获取或制作 Franco.marker / How to get Franco.marker](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Franco-Tools/blob/main/HOW_TO_GET_FRANCO.md) · [制作工具 / Franco Tools](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Franco-Tools/releases) · [源码 / Source](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Franco-Tools)

## 操作手册与联机 · Guides & multiplayer

- [玩家手册 · 导入数据、战役和联机](PLAY.zh-CN.md) · [Player guide](PLAY.md)
- [下载校验与版本说明 / Checksums & build notes](BUILDS.md)
- [服主手册 / Hosting guide](HOST.md) · [自建服务器 / Community server](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Server/releases) · [源码 / Source](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Server)

## 开发历史 · Development history

| 仓库 / Repository | 状态 / Status | 为什么停了？ / Why we moved on |
| --- | --- | --- |
| [Dead Space Ignition PS3 Port](https://github.com/SomJsA/Dead-Space-Ignition-PS3-Port) | **已废弃，归档只读**<br>Discontinued · Read-only | 这是我们开发初期走过的一条弯路。试过 PS3 静态重编译后，我们发现 Xbox 360 版更容易移植，就换了方向。这里只保留代码和研究记录，不提供可玩版本。<br>The PS3 port was an early detour. After trying static recompilation on PS3, we found the Xbox 360 version easier to port and switched tracks. This archive contains code and research notes only, with no playable build. |

## 声明 · Disclaimer

非官方社区项目。游戏、商标和原始素材归各自权利人所有。  
Unofficial community project. The game, trademarks and original assets belong to their respective owners.
