# 下载校验 · Verify downloads

[返回首页 / Home](README.md)

以下为逐个文件核对的 SHA-256。下载后按文件名查找对应的整行。  
Find the exact filename below and compare the full SHA-256 digest before extracting.

```text
593538b55b21f6106420963a3746c720658b28d7b450a44f151477e431cb9cc4  HLEIG-Xbox-Windows-x64-LAN-Test-Build-3.zip
99a161fdfc8015e87e3d2228dc046f55a89dffca7250f13bd0354b294447a62d  HLEIG-Xbox-Windows-x64-LAN-Test-Build-3-Source.zip
a71228e2fb06dbfd02ce7561068c39c8688166a01a1d14c5c987301ef32825de  HLEIG-Xbox-Linux-x64-LAN-Test-Build-1.tar.gz
e922055b61f39f5487cebf5113b9fa5888f91df4edd13636aa80ee77cc691126  HLEIG-Godot-Windows-x64-LAN-Test-Build-3.zip
77fc1d1210b6235b662d04072cb226f7c9294a43e694c0ae6f34c8c5e40c9a7f  HLEIG-Godot-Windows-x64-LAN-Test-Build-3-Source.zip
6d657a743e929d334dabc4b9a1652237620ec6646fc49bb66d5579970a91e3f3  HLEIG-Godot-Linux-x64-LAN-Test-Build-1.tar.gz
6a6f23e4898cd7329827f5c63f806b1b76f144d7fb12ac6007b57bd28f2b71c1  HLEIG-Community-Server-Test-1.zip
```

**Windows · PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\HLEIG-Xbox-Windows-x64-LAN-Test-Build-3.zip
```

**Linux**

```sh
sha256sum HLEIG-Godot-Linux-x64-LAN-Test-Build-1.tar.gz
```

## 版本说明 · Build notes

- **Windows x64 · [Xbox B3](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/tag/lan-test-build-3) / [Godot B3](https://github.com/SomJsA/HLEIG-Godot/releases/tag/lan-test-build-3)**　从 `HLEIG-Online.exe` 进入。双端在同一台 Windows 主机的虚拟网卡上交换房主，每方向 139 帧输入和棋盘状态一致。快速匹配单独在本机服务器上测到双方进入加载。Godot B3 仅含联机入口。  
  Launch `HLEIG-Online.exe`. Both host roles matched across 139 input and board frames each on one Windows machine using a virtual adapter. Quick match reached loading on a local server. Godot B3 is multiplayer-only.
- **[移植版 / Port · Linux B1](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/tag/lan-test-build-1) · [Godot · Linux B1](https://github.com/SomJsA/HLEIG-Godot/releases/tag/lan-test-build-1)**　需 Python 3.10+、iproute2 和图形运行库。先运行 `python3 lan/lan_play.py interfaces` 查看网卡。  
  Requires Python 3.10+, iproute2 and graphics libraries. List adapters with `python3 lan/lan_play.py interfaces`.
- **[Server Test 1](https://github.com/SomJsA/HLEIG-Ignition-Private-Server/releases/tag/community-server-test-1)** · Python 源码即运行包。服务器无需 `Franco.marker`。现有服务升级前须保留数据库、配置和备份。  
  The Python source package is runnable without game data. Preserve your database, configuration and backups when upgrading.

## 联机提示 · Connection tips

Windows B3 的房主可以改用空闲端口。把复制的整段邀请粘到加入界面的地址框，或分别输入 IPv4、端口和 12 位房间码。房主批准后双方准备。仅在可信子网上打开房间码广播。

If the default port is busy, the host can choose another one. Paste the invitation into the address field, or enter the IPv4 address, port and 12-character code manually. Both players ready up after the host approves. Share codes by broadcast only on trusted networks.

每个 B3 的 `-Source.zip` 包含 Windows 联机启动器、本机房间助手相关源码、测试及程序文件清单。游戏运行时、引擎及原始游戏数据另行准备。早期 Windows B1/B2 请勿使用旧预设公网入口。

Each B3 `-Source.zip` covers the Windows multiplayer launcher and local peer, tests and program checksums. Runtime, engine and game data are separate. Leave legacy presets off in older Windows B1/B2 builds.
