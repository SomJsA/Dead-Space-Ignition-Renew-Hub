# 下载校验 · Verify downloads

[返回首页 / Home](README.md)

以下为逐个文件核对的 SHA-256。下载后按文件名查找对应的整行。  
Find the exact filename below and compare the full SHA-256 digest before extracting.

```text
783868a805180e827da791b45cffd0a86d13b5b45fefdf8872c912ca35696ecd  HLEIG-Xbox-Windows-x64-LAN-Test-Build-2.zip
a71228e2fb06dbfd02ce7561068c39c8688166a01a1d14c5c987301ef32825de  HLEIG-Xbox-Linux-x64-LAN-Test-Build-1.tar.gz
fc7fada4f71f125ec2199e430b17c0d674e953f0b22542bd6da3d408a86d5964  HLEIG-Godot-Windows-x64-LAN-Test-Build-1.zip
6d657a743e929d334dabc4b9a1652237620ec6646fc49bb66d5579970a91e3f3  HLEIG-Godot-Linux-x64-LAN-Test-Build-1.tar.gz
6a6f23e4898cd7329827f5c63f806b1b76f144d7fb12ac6007b57bd28f2b71c1  HLEIG-Community-Server-Test-1.zip
```

**Windows · PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\HLEIG-Xbox-Windows-x64-LAN-Test-Build-2.zip
```

**Linux**

```sh
sha256sum HLEIG-Godot-Linux-x64-LAN-Test-Build-1.tar.gz
```

## 版本说明 · Build notes

- **[Port B2](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/tag/lan-test-build-2)** · Windows x64。Linux 使用 [Port B1](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/tag/lan-test-build-1)。  
  B2 is Windows only. Linux uses B1.
- **[Godot B1](https://github.com/SomJsA/HLEIG-Godot/releases/tag/lan-test-build-1)** · 仅按联机测试范围使用，Windows 请从 `HLEIG-Online.exe` 进入局域网房间。  
  For multiplayer testing. On Windows, open the LAN lobby through `HLEIG-Online.exe`.
- **[Server Test 1](https://github.com/SomJsA/HLEIG-Ignition-Private-Server/releases/tag/community-server-test-1)** · Python 源码即运行包。服务器无需 `Franco.marker`。现有服务升级前须保留数据库、配置和备份。  
  The Python source package is runnable without game data. Preserve your database, configuration and backups when upgrading.
