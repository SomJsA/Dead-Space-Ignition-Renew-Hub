# R0.8 · Windows B5-W1 · Android v69 · iOS B5-I1

[下载 / Downloads](README.md) · [安装与联机](PLAY.zh-CN.md) · [Player guide](PLAY.md)

移植版仅提供 Windows x64 PC 版，推荐使用手柄。两版分别提供程序和源码的 SHA-256 清单。可在 PowerShell 运行 `Get-FileHash -Algorithm SHA256 -LiteralPath '文件名'` 核对下载。

Port is only available for Windows x64 PCs. We recommend a gamepad. Each edition has its own list of checksums for the downloads and source overlay. In PowerShell, run `Get-FileHash -Algorithm SHA256 -LiteralPath 'filename'` and compare the result.

## [port](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Port/releases/tag/lan-test-build-5-w1-a69)

| 文件 / File | 字节 / Bytes | SHA-256 |
| --- | ---: | --- |
| [somjs-dead-space-ignition-port-B5-W1-A69-SHA256SUMS.txt](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Port/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-port-B5-W1-A69-SHA256SUMS.txt) | 237 | `66ec2bf6ca37adf2ddc8ae630b1d5741221284247d9165cb9dfc464b7d5bf07e` |
| [somjs-dead-space-ignition-port-B5-W1-A69-Source.zip](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Port/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-port-B5-W1-A69-Source.zip) | 314,679 | `098c1eb8029b283d82866569d8d6e1efcd4044005e5a4216770c642097347264` |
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

GodotRemake 的 Android versionCode 为 69，安装包内的 versionName 为 `0.4.0-rc.2`。GodotRemake 的较早 R0.8 APK 使用过另一张证书。若已安装该版本，请先备份存档，再全新安装当前 APK。实机更新及存档迁移待验。

The GodotRemake Android package has versionCode 69 and versionName `0.4.0-rc.2`. The earlier GodotRemake R0.8 APK had a different signer. Back up your save before a fresh install of this APK. On-device upgrades and save migration remain unverified.

## iOS · GodotRemake

| 文件 / File | 字节 / Bytes | SHA-256 |
| --- | ---: | --- |
| [somjs-dead-space-ignition-godotremake-ios-arm64-R0.8-unsigned.ipa](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-ios-arm64-R0.8-unsigned.ipa) | 158,837,885 | `194c6e844dda38dff90252338ca8fe693077d51a68b990ac7b5d1697102c22c2` |
| [SHA256SUMS-iOS-R0.8.txt](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/SHA256SUMS-iOS-R0.8.txt) | 133 | `c77b3f4407ca74c201ace5f22615c0ce9813fbb0666f4e39a0c79eb7270b1969` |

未签名 arm64 AOT 测试包，支持 iOS 16.3+。应用 ID 为 `org.somjs.hleig.godot`，显示版本为 1.0.0，构建号为 1.0.1。

Unsigned arm64 AOT test build for iOS 16.3 or later. App ID `org.somjs.hleig.godot`, version 1.0.0, build 1.0.1. [安装与导入 / Installation and import](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/INSTALL-iOS.md)
