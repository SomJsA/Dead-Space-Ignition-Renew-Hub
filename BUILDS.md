# Windows B5-W1 · Android v69

[下载 / Downloads](README.md) · [安装与联机](PLAY.zh-CN.md) · [Player guide](PLAY.md)

两版的 SHA256SUMS.txt 各列出 Windows ZIP、Android APK 和 B5 源码增量 ZIP。可在 PowerShell 运行 `Get-FileHash -Algorithm SHA256 -LiteralPath '文件名'` 核对下载。

Each SHA256SUMS.txt covers the Windows ZIP, Android APK and B5 source overlay for one edition. In PowerShell, run `Get-FileHash -Algorithm SHA256 -LiteralPath 'filename'` and compare the result.

## [port](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/tag/lan-test-build-5-w1-a69)

| 文件 / File | 字节 / Bytes | SHA-256 |
| --- | ---: | --- |
| [somjs-dead-space-ignition-port-B5-W1-A69-SHA256SUMS.txt](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-port-B5-W1-A69-SHA256SUMS.txt) | 360 | `8c7ba81434fd1540a4a8079babf47f15b5273790bcad65c39cecd0c535213419` |
| [somjs-dead-space-ignition-port-B5-W1-A69-Source.zip](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-port-B5-W1-A69-Source.zip) | 314,679 | `098c1eb8029b283d82866569d8d6e1efcd4044005e5a4216770c642097347264` |
| [somjs-dead-space-ignition-port-android-arm64-rc2-v69.apk](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-port-android-arm64-rc2-v69.apk) | 26,719,793 | `0bef63b665c122fb0e9c8958ce0d1116bc2c3bdf75ffada6d538d1fac3844cc8` |
| [somjs-dead-space-ignition-port-windows-x64-B5-W1.zip](https://github.com/SomJsA/Dead-Space-Ignition-Port/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-port-windows-x64-B5-W1.zip) | 61,369,093 | `197bf935eae6ab0389ad49669f04b748184ac1e8e21fea11101026cb4805b711` |

## [godotremake](https://github.com/SomJsA/HLEIG-Godot/releases/tag/lan-test-build-5-w1-a69)

| 文件 / File | 字节 / Bytes | SHA-256 |
| --- | ---: | --- |
| [somjs-dead-space-ignition-godotremake-B5-W1-A69-SHA256SUMS.txt](https://github.com/SomJsA/HLEIG-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-B5-W1-A69-SHA256SUMS.txt) | 381 | `ee690ef029ca03a247b8a8dfd7d2dd39f040bd91ca1c08b87acd4909884ac20c` |
| [somjs-dead-space-ignition-godotremake-B5-W1-A69-Source.zip](https://github.com/SomJsA/HLEIG-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-B5-W1-A69-Source.zip) | 462,947 | `eabb3338e3d6640984681c81a9b72ad0cec226403f365b3e13f74ecad26a816b` |
| [somjs-dead-space-ignition-godotremake-android-arm64-rc2-v69.apk](https://github.com/SomJsA/HLEIG-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-android-arm64-rc2-v69.apk) | 158,215,925 | `2287b63771f57edfb766958c0a4147fc24a3f6ca2c89054e9d3531a6328e9fdb` |
| [somjs-dead-space-ignition-godotremake-windows-x64-B5-W1.zip](https://github.com/SomJsA/HLEIG-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-windows-x64-B5-W1.zip) | 268,441,399 | `229638fd00959ef07ce8212d0c4b35120fc18a39ecac14898bee724e0cb6d62a` |

## Android

**port**　`org.somjs.hleig.xbox360`　·　**godotremake**　`org.somjs.hleig.godot`

开发签名证书 / Development certificate SHA-256　`b5f980624e39e2d41e5a10e09aa2b51e5ef85896840308aa2d25d12894f14fab`

实测范围为隔离模拟器新装、v46 同签更新、设置保留和启动器冷启。实机验证待补。旧存档迁移不在本轮范围内。

An isolated emulator verified fresh installs, same-signer v46 updates, settings retention and launcher cold starts. Physical-device tests are pending. This round excludes save migration.
