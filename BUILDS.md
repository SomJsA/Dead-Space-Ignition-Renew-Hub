# R0.8 · Windows B5-W1 · Android v69

[下载 / Downloads](README.md) · [安装与联机](PLAY.zh-CN.md) · [Player guide](PLAY.md)

两版的 SHA256SUMS.txt 各列出 Windows ZIP、Android APK 和 B5 源码增量 ZIP。可在 PowerShell 运行 `Get-FileHash -Algorithm SHA256 -LiteralPath '文件名'` 核对下载。

Each SHA256SUMS.txt covers the Windows ZIP, Android APK and B5 source overlay for one edition. In PowerShell, run `Get-FileHash -Algorithm SHA256 -LiteralPath 'filename'` and compare the result.

## [port](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Port/releases/tag/lan-test-build-5-w1-a69)

| 文件 / File | 字节 / Bytes | SHA-256 |
| --- | ---: | --- |
| [somjs-dead-space-ignition-port-B5-W1-A69-SHA256SUMS.txt](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Port/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-port-B5-W1-A69-SHA256SUMS.txt) | 360 | `8c7ba81434fd1540a4a8079babf47f15b5273790bcad65c39cecd0c535213419` |
| [somjs-dead-space-ignition-port-B5-W1-A69-Source.zip](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Port/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-port-B5-W1-A69-Source.zip) | 314,679 | `098c1eb8029b283d82866569d8d6e1efcd4044005e5a4216770c642097347264` |
| [somjs-dead-space-ignition-port-android-arm64-rc2-v69.apk](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Port/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-port-android-arm64-rc2-v69.apk) | 26,719,793 | `0bef63b665c122fb0e9c8958ce0d1116bc2c3bdf75ffada6d538d1fac3844cc8` |
| [somjs-dead-space-ignition-port-windows-x64-B5-W1.zip](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Port/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-port-windows-x64-B5-W1.zip) | 61,369,093 | `197bf935eae6ab0389ad49669f04b748184ac1e8e21fea11101026cb4805b711` |

## [godotremake](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/tag/lan-test-build-5-w1-a69)

| 文件 / File | 字节 / Bytes | SHA-256 |
| --- | ---: | --- |
| [PUBLIC-SHA256SUMS.txt](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/PUBLIC-SHA256SUMS.txt) | 750 | `1c5bb739c7df6e9957f10b5708c1ab97790812f7d8c17dca73f085d9d111bd13` |
| [somjs-dead-space-ignition-godotremake-public-Source.zip](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-public-Source.zip) | 463,167 | `ec300844fd3385d140a8b4b43740a4155269949ac6cce8a1ffb75ce8550029e8` |
| [somjs-dead-space-ignition-godotremake-android-arm64-public.apk](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-android-arm64-public.apk) | 158,314,342 | `9eb5077c013be75f2a402e3d7e568bab4bd3e1adecf6c5a7a8d6f3a0f7adbca6` |
| [somjs-dead-space-ignition-godotremake-windows-x64-B5-W1-public.zip](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-windows-x64-B5-W1-public.zip) | 266,148,918 | `07e9af27e2ceb1262934229a179b8724b7a747f5e8920e48fab85e709b41c63b` |

## Android

**port**　`org.somjs.hleig.xbox360`　·　**godotremake**　`org.somjs.hleig.godot`

开发签名证书 / Development certificate SHA-256　`678bc77f55e04c5fda6e21d9ae1cf25603646732e06d7dd850ee0ff44ee4c98e`

实测范围为隔离环境新装、签名校验和启动器冷启。该候选使用新的公开候选签名，不能覆盖旧签名安装。实机验证与存档迁移不在本轮范围内。

The isolated environment verified fresh installs, signature checks and launcher cold starts. This candidate uses a new public-candidate signer and cannot update an older differently signed install. Physical-device tests and save migration are outside this round.

