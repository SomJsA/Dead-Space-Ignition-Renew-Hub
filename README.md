# 死亡空间：导火索 · 重燃
**Dead Space: Ignition Reignited**

[移植版 / Port](https://github.com/SomJsA/Dead-Space-Ignition-Port)　·　[Godot 版 / Godot](https://github.com/SomJsA/HLEIG-Godot)　·　[自建服务器 / Server](https://github.com/SomJsA/HLEIG-Ignition-Private-Server/tree/community-server-test-1)

想保留原版画面，选 **移植版**。想体验 Godot 重绘的界面和小游戏，选 **Godot 版**。只有需要自己运营房间或排行榜时才下载服务器。

Choose the **Port** for the original renderer, or **Godot** for a rebuilt front end using the same game logic. Download the **Server** only if you want to host rooms or leaderboards.

## 下载与源码 · Downloads & source

| 项目 / Project | 测试构建 / Test builds | 源码 / Source |
| --- | --- | --- |
| **移植版** · Original Xbox renderer | [Windows x64 · B2](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/download/lan-test-build-2/HLEIG-Xbox-Windows-x64-LAN-Test-Build-2.zip) · [Linux x64 · B1](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/download/lan-test-build-1/HLEIG-Xbox-Linux-x64-LAN-Test-Build-1.tar.gz) | [浏览仓库 / Repository](https://github.com/SomJsA/Dead-Space-Ignition-Port) · [版本与源码包 / Releases](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases) |
| **Godot 版** · Godot front end | [Windows x64 · B1](https://github.com/SomJsA/HLEIG-Godot/releases/download/lan-test-build-1/HLEIG-Godot-Windows-x64-LAN-Test-Build-1.zip) · [Linux x64 · B1](https://github.com/SomJsA/HLEIG-Godot/releases/download/lan-test-build-1/HLEIG-Godot-Linux-x64-LAN-Test-Build-1.tar.gz) | [浏览仓库 / Repository](https://github.com/SomJsA/HLEIG-Godot) · [版本与源码包 / Releases](https://github.com/SomJsA/HLEIG-Godot/releases) |
| **自建服务器** · Community server | [Python 3.10+ · Test 1](https://github.com/SomJsA/HLEIG-Ignition-Private-Server/releases/download/community-server-test-1/HLEIG-Community-Server-Test-1.zip) · [部署 / Setup](https://github.com/SomJsA/HLEIG-Ignition-Private-Server/blob/community-server-test-1/SOURCE_RELEASE.md) | [对应源码 / Source](https://github.com/SomJsA/HLEIG-Ignition-Private-Server/tree/community-server-test-1) · [版本 / Releases](https://github.com/SomJsA/HLEIG-Ignition-Private-Server/releases) |

[下载校验与版本说明 / Checksums & build notes](BUILDS.md)

## 开始前 · Before you play

- **数据**　两个客户端共用你自行准备的 `Franco.marker`。程序包不含原版游戏数据。两端的存档和凭据分开保管。  
  **Data**　Both clients accept the same user-supplied `Franco.marker`. Game data is excluded. Keep saves and credentials separate.
- **局域网**　移植版和 Godot 版混合联机时，双方选择「硬件破解 MP1」第 1 关。房主选择网卡，房客使用房主的 IPv4 地址、端口和房间码加入。  
  **LAN**　For cross-client play, select Hardware Crack MP1, level 1. The host picks a network adapter and shares the IPv4 address, port and room code.
- **公网**　项目不提供内置公网服。表中的 B1、B2 是早期局域网测试包，请勿使用旧版预设公网入口。自建服务器的新增接口需要相应客户端支持。  
  **Internet**　Bring your own server. Use B1 and B2 for LAN testing only. Leave legacy presets disabled. New server features require compatible clients.

非官方社区项目。游戏、商标和原始素材归各自权利人所有。  
Unofficial community project. The game, trademarks and original assets belong to their respective owners.
