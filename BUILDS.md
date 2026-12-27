# 下载校验 · Verify downloads

[返回首页 / Home](README.md)

以下为逐个文件核对的 SHA-256。下载后按文件名查找对应的整行。
Find the exact filename below and compare the full SHA-256 digest before extracting.

## B5 Windows 勘误 / Windows corrections

两个 B5 Windows 包的内层目录、启动器标题和 `START-HERE.txt` 仍显示 B4。请按下载文件名及下方 SHA-256 确认 B5，解压后直接运行 `HLEIG-Online.exe`。用各自的启动器打开存档目录。

Both B5 Windows bundles still show B4 in the inner directory, launcher title, and `START-HERE.txt`. Identify B5 by the download filename and its SHA-256 below. Extract the bundle and run `HLEIG-Online.exe`. Open the save folder from the launcher for that edition.

两个 B5 源码包的 Windows 构建命令应为下面一行。在已解压的 `B5` 目录运行。

Use the following corrected Windows build command for either B5 source bundle. Run it from the extracted `B5` directory.

```powershell
.\windows\build-windows-launcher.ps1 -Online -Output .\out\HLEIG-Online.exe
```

## SHA-256

```text
25d797d2b875e05d05bc193022418d1474ea99c5ac6dc4228a2f31b16c4933e8  somjs-dead-space-ignition-port-windows-x64-B5.zip
eb553644008b0890df68038e4a27692b7043c3cc7f0b8613782ef7601badddf9  somjs-dead-space-ignition-port-android-arm64-B5.apk
e5d19aa65b4c7e9f8c1cb5c96a3edd35f4f13e19fa573386a0c70fe138c862e9  somjs-dead-space-ignition-port-B5-Source.zip
7ec7667a49e72aa861cec9308704ead5e8aff351736ccf713914b48d51a1b8f6  somjs-dead-space-ignition-port-B5-SHA256SUMS.txt
12e440a909779d89cc66db2460424ad652f07d33a8dbe8bf62fda13d216f37ac  somjs-dead-space-ignition-godotremake-windows-x64-B5.zip
2dacd2de0abbd8f47709d44ba44050322fb17bd9e1979eb4dedf73e84ee6bdf4  somjs-dead-space-ignition-godotremake-android-arm64-B5.apk
279a1be0c8256f6272b7bb4fde54ad48569360dd51e8a6149b2994d8c4681564  somjs-dead-space-ignition-godotremake-B5-Source.zip
dee06f5f9781409f195238af8d18a64159061253cacb6fa5df990b7519a78941  somjs-dead-space-ignition-godotremake-ios-arm64-B5-unsigned.ipa
9818504333b68c5d382e203fc4aef438670dfe26ae54984f2434465e844ac6f1  somjs-dead-space-ignition-godotremake-B5-SHA256SUMS.txt
04c94d04a1c67dc8fe09f044aef275fcdc8c63bddaf4b0bf38ae909dcb2f66c0  HLEIG-Xbox-Windows-x64-B4.zip
bdad099fab6d21511b9ce8147f393c69e66d8c0c6198ebdfdd6f828619d2936c  HLEIG-Xbox-Android-arm64-B4.apk
01cbab38516eb5b4282288eda7878dc7c883a348b792999784316057102d80ac  HLEIG-Xbox-B4-Source.zip
dee75816716f85c5d843378cb23956bbc882bbbf958bc636b9f955d986af251d  HLEIG-Xbox-B4-SHA256SUMS.txt
27083169c64ef765fa6cc71b4cf9d1d763da837d0d51311606ca13944f27a26d  HLEIG-Godot-Windows-x64-B4.zip
b51e976ab7ed340702e0f9f60289b11921bba285da40065133a868273b0956be  HLEIG-Godot-Android-arm64-B4.apk
88fb1e52e2865f574943a3771ee18d2f8732ed044f8e3277b85f591377bd8b86  HLEIG-Godot-B4-Source.zip
099d3c12b588fbedc67aeb089388d822aaab7e7f02f6f568fd55474b6d63d8e3  HLEIG-Godot-B4-SHA256SUMS.txt
593538b55b21f6106420963a3746c720658b28d7b450a44f151477e431cb9cc4  HLEIG-Xbox-Windows-x64-LAN-Test-Build-3.zip
99a161fdfc8015e87e3d2228dc046f55a89dffca7250f13bd0354b294447a62d  HLEIG-Xbox-Windows-x64-LAN-Test-Build-3-Source.zip
a71228e2fb06dbfd02ce7561068c39c8688166a01a1d14c5c987301ef32825de  HLEIG-Xbox-Linux-x64-LAN-Test-Build-1.tar.gz
e922055b61f39f5487cebf5113b9fa5888f91df4edd13636aa80ee77cc691126  HLEIG-Godot-Windows-x64-LAN-Test-Build-3.zip
77fc1d1210b6235b662d04072cb226f7c9294a43e694c0ae6f34c8c5e40c9a7f  HLEIG-Godot-Windows-x64-LAN-Test-Build-3-Source.zip
6d657a743e929d334dabc4b9a1652237620ec6646fc49bb66d5579970a91e3f3  HLEIG-Godot-Linux-x64-LAN-Test-Build-1.tar.gz
6a6f23e4898cd7329827f5c63f806b1b76f144d7fb12ac6007b57bd28f2b71c1  HLEIG-Community-Server-Test-1.zip
3e931a11a6c2e402de4bcf372d3be226670eaa651dea2467f12f744cd8407803  HLEIG-Franco-Tools-v0.2.0.zip
479979b80bf30073169b8458dd08e7967a33dc76bcd3fce6055bbffe6be31cb6  HLEIG-Franco-Tools-v0.1.0.zip
```

**Windows · PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\HLEIG-Xbox-Windows-x64-B4.zip
```

**Linux**

```sh
sha256sum HLEIG-Godot-Linux-x64-LAN-Test-Build-1.tar.gz
```

## 版本说明 · Build notes

- **B5**　五端手柄、独立振动开关、存档迁移、账号配对及 iOS 自签。设备振动默认关。真实手柄和振感仍需实测。
  Controller input on five targets, independent vibration settings, save transfer, account pairing and a self-signed iOS option. Device vibration starts off. Real controller play and haptics still need testing.

- **Godot Windows B4 R1**　联机运行时结束后退出游戏窗口，让启动器恢复大厅。安卓版沿用同一份 B4 APK。
  When the LAN runtime ends, the Windows game window closes so the launcher can show the lobby. The Android B4 APK is unchanged.

- **B4 · Windows x64 / Android arm64**　两个前端均含战役和局域网硬件破解 MP1 第 1 关。Godot 按观看记录解锁，移植版可直接跳到未观看影片。Windows 双端已验证放置、旋转和棋盘同步。Android Godot 房主与 Windows 移植版客席已实测开房、放镜、旋转和重新建房。实体双端操作和全路线通关待测。
  Both editions include the campaign and LAN Hardware Crack MP1, level 1. Godot gates replays by viewing history. The Port can jump to unseen films. Windows peers synchronized mirror placement and rotation. An Android Godot host and a Windows Port guest tested room creation, mirror actions and a fresh room. Two-player physical input and full campaign routes remain unverified.
- **B4 源码 / Source**　源码包含本轮改动及校验工具，完整重编需另备引擎、SDK、宿主工程与自有游戏数据。
  Source archives include the changes and verification tools. A complete rebuild needs the engine, SDK, host checkout and your own game data.

- **Windows x64 · [Xbox B3](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/tag/lan-test-build-3) / [Godot B3](https://github.com/SomJsA/HLEIG-Godot/releases/tag/lan-test-build-3)**　从 `HLEIG-Online.exe` 进入。双端在同一台 Windows 主机的虚拟网卡上交换房主，每方向 139 帧输入和棋盘状态一致。快速匹配单独在本机服务器上测到双方进入加载。Godot B3 仅含联机入口。
  Launch `HLEIG-Online.exe`. Both host roles matched across 139 input and board frames each on one Windows machine using a virtual adapter. Quick match reached loading on a local server. Godot B3 is multiplayer-only.
- **[移植版 / Port · Linux B1](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/tag/lan-test-build-1) · [Godot · Linux B1](https://github.com/SomJsA/HLEIG-Godot/releases/tag/lan-test-build-1)**　需 Python 3.10+、iproute2 和图形运行库。先运行 `python3 lan/lan_play.py interfaces` 查看网卡。
  Requires Python 3.10+, iproute2 and graphics libraries. List adapters with `python3 lan/lan_play.py interfaces`.
- **[Server Test 1](https://github.com/SomJsA/HLEIG-Ignition-Private-Server/releases/tag/community-server-test-1)** · Python 源码即运行包。服务器无需 `Franco.marker`。现有服务升级前须保留数据库、配置和备份。
  The Python source package is runnable without game data. Preserve your database, configuration and backups when upgrading.

## 联机提示 · Connection tips

Windows B4 的房主可以改用空闲端口。把复制的整段邀请粘到加入界面的地址框，或分别输入 IPv4、端口和 12 位房间码。房主批准后双方准备。仅在可信子网上打开房间码广播。

If the default port is busy, the host can choose another one. Paste the invitation into the address field, or enter the IPv4 address, port and 12-character code manually. Both players ready up after the host approves. Share codes by broadcast only on trusted networks.

每个 B3 的 `-Source.zip` 包含 Windows 联机启动器、本机房间助手相关源码、测试及程序文件清单。游戏运行时、引擎及原始游戏数据另行准备。早期 Windows B1/B2 请勿使用旧预设公网入口。

Each B3 `-Source.zip` covers the Windows multiplayer launcher and local peer, tests and program checksums. Runtime, engine and game data are separate. Leave legacy presets off in older Windows B1/B2 builds.
