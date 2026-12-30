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
| [R0.8-SHA256SUMS.txt](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/R0.8-SHA256SUMS.txt) | 382 | `109b85f25d9ae2314c18c85501eddeb71f68653f05b24b957a94e4df1caa2d01` |
| [somjs-dead-space-ignition-godotremake-R0.8-Source.zip](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-R0.8-Source.zip) | 461,114 | `add515cb1df7271c9a807234a1b5dd73e47509f13bff773467a62bf43e8a5686` |
| [somjs-dead-space-ignition-godotremake-android-arm64-public.apk](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-android-arm64-public.apk) | 158,314,342 | `9eb5077c013be75f2a402e3d7e568bab4bd3e1adecf6c5a7a8d6f3a0f7adbca6` |
| [somjs-dead-space-ignition-godotremake-windows-x64-B5-W1-public.zip](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-windows-x64-B5-W1-public.zip) | 266,148,918 | `07e9af27e2ceb1262934229a179b8724b7a747f5e8920e48fab85e709b41c63b` |

## Android

| 版本 / Edition | 应用 ID / Application ID | 签名证书 SHA-256 / Signing certificate SHA-256 |
| --- | --- | --- |
| port | `org.somjs.hleig.xbox360` | `b5f980624e39e2d41e5a10e09aa2b51e5ef85896840308aa2d25d12894f14fab` |
| godotremake | `org.somjs.hleig.godot` | `678bc77f55e04c5fda6e21d9ae1cf25603646732e06d7dd850ee0ff44ee4c98e` |

两版的 Android versionCode 为 69，安装包内的 versionName 为 `0.4.0-rc.2`。已安装同应用 ID、同签名的旧版 Port 时，可覆盖更新。旧版本若使用不同签名，需先备份存档再全新安装。实机更新及存档迁移待验。

Both Android packages have versionCode 69 and versionName `0.4.0-rc.2`. Earlier Port builds can update in place when the app ID and signing certificate match. For an installation with a different signer, back up your save before a fresh install. On-device upgrades and save migration remain unverified.
