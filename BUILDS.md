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
| [R0.8-SHA256SUMS.txt](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/R0.8-SHA256SUMS.txt) | 380 | `741feba4f81eff8602cf1a05db3e17021501917d167617415dbf9d12a9085eb2` |
| [somjs-dead-space-ignition-godotremake-R0.8-Source.zip](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-R0.8-Source.zip) | 461,161 | `e2ac203ad68c3afa2822f25010bb075f398b0d1d56e846bd81e61f48b250d893` |
| [somjs-dead-space-ignition-godotremake-android-arm64-R0.8.apk](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-android-arm64-R0.8.apk) | 158,224,031 | `43ba2d33e34ce6e17562e9e6a244cd49f696734f18e3c3e81a85de1c42445f7f` |
| [somjs-dead-space-ignition-godotremake-windows-x64-B5-W1-public.zip](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-windows-x64-B5-W1-public.zip) | 266,148,918 | `07e9af27e2ceb1262934229a179b8724b7a747f5e8920e48fab85e709b41c63b` |

## Android

| 版本 / Edition | 应用 ID / Application ID | 签名证书 SHA-256 / Signing certificate SHA-256 |
| --- | --- | --- |
| port | `org.somjs.hleig.xbox360` | `b5f980624e39e2d41e5a10e09aa2b51e5ef85896840308aa2d25d12894f14fab` |
| godotremake | `org.somjs.hleig.godot` | `e485cd27453996aa48700075dda7fad3bc5ff40788a2aa61cbd69db12736d792` |

两版的 Android versionCode 为 69，安装包内的 versionName 为 `0.4.0-rc.2`。已安装同应用 ID、同签名的旧版 Port 时，可覆盖更新。GodotRemake 的较早 R0.8 APK 使用过另一张证书。若已安装该版本，请先备份存档，再全新安装当前 APK。实机更新及存档迁移待验。

Both Android packages have versionCode 69 and versionName `0.4.0-rc.2`. Earlier Port builds can update in place when the app ID and signing certificate match. The earlier GodotRemake R0.8 APK had a different signer. Back up your save before a fresh install of this APK. On-device upgrades and save migration remain unverified.
