# Dead Space Ignition Port · Player guide

[Builds and downloads](README.md) · [中文手册](PLAY.zh-CN.md) · [Checksums](BUILDS.md) · [Hosting](HOST.md)

**Playing on the same network? Choose Local Network Play.** Try Android as the host and Windows as the guest. Select **Hardware Crack MP1, level 1** on both devices. LAN play needs no account or separate server and does not submit results to a public leaderboard.

| What you want to do | Start here |
| --- | --- |
| Install the game or switch editions | [Game data](#data) |
| Start a save, resume, back up progress or jump to a chapter | [Campaign and assistant](#campaign) |
| Play with someone on your network or virtual LAN | [Two-player LAN](#lan) |
| Join a community server over the Internet | [Community servers](#server) |
| Fix room discovery, approval or readiness issues | [Troubleshooting](#help) |

<a id="data"></a>
## Set up your game data

Both editions use the same `Franco.marker`. Each edition stores progress and credentials separately. Keep a copy of the data package and export your save before upgrading.

- **Windows x64 B5-W1** — Extract to a new folder and run `HLEIG-Online.exe`. Choose **Import Franco.marker** or use **Locate game data** to select an extracted folder containing the marker. Both editions support campaign and LAN play.
- **Android arm64 v69** — Install the APK for your edition and select **Import Franco.marker** in the launcher. Pick the archive in the system file picker. Import it once per edition and wait for the ready message. Back up your save before installing.
 GodotRemake now uses a dedicated release certificate. If you installed an earlier test APK or the first R0.8 APK with a different signer, export your save before a fresh install. The port APK retains the v46 development signer. The .beta, .rc and older QA apps remain separate. If installation fails, keep the existing app and its data, and record the exact error.
- **iOS GodotRemake AOT test build** — Requires iOS 16.3 or later. Self-sign the [unsigned IPA](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/somjs-dead-space-ignition-godotremake-ios-arm64-R0.8-unsigned.ipa) for direct installation, or import it in LiveContainer with JIT-Less mode set up. In the lobby, use **Import Franco.marker** after copying it into the app’s Documents folder, or use **Import via Wi-Fi** from a computer on the same trusted local network. [Full iOS instructions](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Godot/releases/download/lan-test-build-5-w1-a69/INSTALL-iOS.md)

**Controllers and vibration** — Controller vibration defaults to on. Device vibration defaults to off. With the assistant enabled, click both sticks on Windows or use MODE on Android if the controller sends that key.

See [How to get Franco.marker](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Franco-Tools/blob/main/HOW_TO_GET_FRANCO.md) to prepare a package from game files you have permission to use.

<a id="campaign"></a>
## Campaign and assistant

The following steps use Android Godot v69. To start on Android Xbox, select **Start game**. The launcher follows the system language.

1. Tap **Play Campaign**. At the title, tap **Start** near the bottom of the screen. On **CREATE SAVE**, choose **Create new game data**, press the green **A** button and wait for **SUCCESS**.
2. Choose **Ignition**. Select **Continue** if you have a save. To take a break, use **Pause** in the game, then choose **Resume Game** in the pause menu.
3. For the assistant, select **Enable Assistant** before launch. In the game, tap the translucent dot on the right and choose **Open Story Tree**. Windows campaign builds with the assistant use **F7**.
4. Pick a chapter at the top left. Chapters 2 and 3 have multiple routes. Tap a route label for a closer view. Drag to pan, pinch or use **− / +** to zoom, and choose **Fit View** for the full tree. Select a film thumbnail or a numbered minigame. Check the destination, then use **Confirm Jump** or **Cancel**. Branch cards mark story decisions. Direct entry to the choice screen is still being tested.
5. To skip just one playable minigame, hold **Hold to Skip Minigame** until the game advances. A dimmed control means skipping is unavailable at this point.

**Keep a separate backup.** Exit the campaign normally. Under **Campaign Save**, choose **Export Current Save** and save the ZIP outside the app folder. On a new installation, choose **Import Save ZIP** and verify **Continue** after a restart. **Set Resume Checkpoint** changes where you resume. For a replay, use the story tree. If a signature conflict prevents an update, keep the old app until you have verified the exported save.

### Android navigation preview

The separate preview follows the system language. Game dialogue, videos and native menus keep the language of the game data. For B5, follow the steps above.

| Task | English | 简体中文 |
| --- | --- | --- |
| Start a campaign | Play → Play Campaign | 游戏 → 进入战役 |
| Import game data | Play → Import Franco.marker | 游戏 → 导入 Franco.marker |
| Save a copy elsewhere | Saves → Export Current Save | 存档 → 导出存档 |
| Restore a ZIP | Saves → Import Save ZIP | 存档 → 导入存档 ZIP |
| Browse routes | Enable Assistant → in-game dot → Open Story Tree | 启用助手 → 游戏内圆点 → 打开剧情树 |
| Change routes | Chapter 2 → 2A or 2B, Chapter 3 → 3A through 3D | 第二章 → 2A、2B 或第三章 → 3A 至 3D |
| Cancel or go | Cancel / Confirm Jump | 取消 / 确认跳转 |
| Return to the map | Overview | 全图 |
| Skip one minigame | Hold to Skip Minigame | 长按跳过当前小游戏 |

Browsing chapters, switching routes and tapping a card only change the preview. Confirm to start loading. The countdown shows the time left before a timeout. On small screens **Ch.** stands for **Chapter**.

### Viewing history and story jumps

A **Locked** card shows its location and type. Its image and confirmation button stay hidden. The campaign records progress even when the assistant is off.

- **Cutscenes** unlock near the end of playback. Leaving early keeps the card locked.
- **Story choices** unlock when you see the options. Select 15, 2A5 or 2B5 and tap **Confirm Jump** to return to the prompt. You decide which route to take.
- **Minigames** unlock when the playable screen appears. To skip the current game, open the assistant and use **Hold to Skip Minigame**. That action works independently of the Story Tree.

Both editions track viewed scenes and played minigames. Old saves do not automatically fill in viewing history.

### Windows assistant and chapter tabs preview

Start either Windows B5-W1 edition from `HLEIG-Online.exe`.

1. Tick **Enable assistant** and select **Play campaign**. To browse first, open **Story tree** from the launcher and close it when finished.
2. Press **F7** in the game and choose **Open Story Tree**. Choose a chapter on the top row. Chapter 2 has routes 2A and 2B. Chapter 3 has routes 3A through 3D. Changing tabs moves the view. When you return to a chapter, the tree remembers the last route you viewed in this session.
3. Use **− / +** to zoom or **Overview** to see the whole tree. Select a movie or minigame card and check its number. Choose **Confirm Jump** to start a separate session. The progress indicator counts down to a 20-second timeout.
4. To skip just the current single-player minigame, choose **Skip Minigame** once play begins. The newer Godot campaign scripts offer three decision cards that take you back to a choice. You make the decision. Xbox cannot jump directly to these three prompts.

Change the language in the launcher. Use **Open save folder** to back up this edition. The Godot and Xbox profiles use separate folders under `Documents\HLEIG\PrivateTest` by default. To use **Import save**, select the old `userdata` folder for Godot or `userdata-xbox` for Xbox. Existing campaign saves take precedence.

### iPhone bilingual lobby preview

Choose **Play Campaign** for single player. To join a LAN host, open **Local Network**, choose **Paste Invitation**, check the full invitation and tap **Join Room**. Allow local network access when iOS asks. Wait for the host to approve your request, then tap **Ready**. Button labels depend on your system language.

The preview hides the invitation field while the room is active. **Diagnostics** temporarily replaces the room controls. Tap **Close** to return to the same room.

| Task | English | 简体中文 |
| --- | --- | --- |
| Start single player | Play Campaign | 进入战役 |
| Join the host | Local Network → Paste Invitation → Join Room | 局域网联机 → 粘贴邀请 → 加入房间 |
| Wait for the match | Ready / Cancel Ready | 准备 / 取消准备 |
| Leave the room | Leave | 离开房间 |
| Copy details for support | Diagnostics → Copy Diagnostics | 诊断 → 复制诊断信息 |

If you see an incomplete starter save warning, finish copying the LAN files into `Documents/LAN/Saves`. Tap **Ready** again if you are still in the room, or rejoin if you have left. Keep the campaign files in `Documents/Saves` untouched.

<a id="lan"></a>
## Two-player LAN

Connect both devices to a network that lets them reach one another. Wi-Fi and Ethernet on the same router can work together. Use compatible game data and select **Hardware Crack MP1, level 1** for cross-edition matches.

### Host

1. On Android, choose **Local Network Play**, pick the adapter connected to the router (often `wlan0`), then choose **Host on selected adapter** and confirm. On Windows, open **Host LAN room**, choose your adapter and select **Start listening**.
2. Keep **TCP 27878** unless it is busy. If you choose another available port, share the actual port.
3. Select **Hardware Crack**, level 1, and choose **Create room**. Use **Copy** to send your guest the entire invitation privately. Leave the room open.

Example only. Use the host's actual invitation in the game.

```text
192.168.1.20:27878 ABCD2345EFGH
```

### Guest

| Device | Steps |
| --- | --- |
| Windows | Open **Join LAN room**, select your own adapter and paste the complete invitation into the address field. Click **Continue**. In **LAN direct play**, check the prefilled 12-character code and click **Join**. |
| Android | In **Local Network Play**, select your adapter and **Join by host address**. Paste the entire invitation, confirm, check the prefilled code and tap **Join**. |
| iPhone test build | In **Local Network**, use **Paste Invitation** or paste into the text field, then tap **Join Room**. Allow local network access when prompted. This build is guest-only. A full match on two devices is still pending. |

### Start, play and rejoin

The host selects **Accept guest**. **Both players select Ready**. Once both are ready, the host selects **Start match**. Wait for both boards to appear. On your turn move the cursor and press **A** to place a reflector. Press **A** on a rotatable reflector to turn it. Check that your partner can see the change.

Use **Leave room** to exit. The room closes when the host leaves. If the guest leaves and **Set up rematch** appears, the host can select it and copy a fresh invitation. Ask for the latest invitation after a new room is created or a join request is cancelled.

**Virtual LAN** — Join the same virtual network first. Each player selects their virtual adapter. Use the host's virtual IPv4 and room code. If discovery is unavailable, paste the full invitation. A service that only accelerates internet traffic may not provide a route between the two players.

<a id="server"></a>
## Community servers

**B5 test scope** — Campaign, LAN, and pairing with a compatible self-hosted account service.

Internet access starts disabled on supported Windows and Android builds. Both players need the same server.

Check which sign-in method your operator supports. Enter the full HTTPS address provided by the operator, using a domain or fixed IP with a trusted certificate. Keep the `/hleig` suffix when supplied. Do not append `/healthz`, `/v1` or `/v2`.

### New candidates with Player account

1. Open **Custom server**, choose **Player account** and enter the game address, for example `https://example.org/hleig`. Choose **Open Account Center**. Verify that the operator's site opens at `/accounts/`. The example address is a placeholder.
2. Choose a unique username and password. Keep your player ID. Signup sends no email. An optional recovery address can also be added later under **Account security**. In **My games**, choose **Dead Space Ignition**. Keep the default game ID or request a leaderboard name. Only approved names appear publicly.
3. Generate a pairing code and enter it in your launcher within five minutes. Use your password and email codes only in the Account Center. **Account security** lists devices across games. Revoking a single device preserves scores.
4. Choose **Reset password** and enter your username or player ID and recovery email. Older accounts can use their verified email. Only resets send a code. You need a recovery address for self-service resets. Previous sessions and device grants expire. Pair again to reconnect.

### Legacy servers with a shared token

Use the operator's root address for Test 1. Choose **Custom server**, enter the private token and your numeric identification code, then save or bind. Confirm device replacement only if you intend to remove that device and clear its scores. Legacy clients cannot redeem player pairing codes.

Choose **Online multiplayer**. The host shares only the room code with the guest. Keep your pairing code private. The longer address-and-code invitation is for LAN rooms.

No public server is preconfigured. See the [bilingual hosting guide](HOST.md) to run your own service. LAN players can skip server setup.

<a id="help"></a>
## Troubleshooting

| Symptom | First check |
| --- | --- |
| No nearby rooms | Paste the entire invitation. Verify that both adapters are on the intended network. Guest Wi-Fi may isolate devices. |
| `peer_timeout` before the host sees a request | Check the host's adapter, address, active listener and port. Try hosting from Android. Limit any necessary firewall exception to the trusted network, application and port. Leave the firewall enabled. |
| Invalid room code | Copy a fresh invitation from the host. Keep community server codes and credentials out of the LAN address field. |
| Ready or Start is unavailable | The host must approve the guest, both players must use a compatible level and both must be ready. |
| Game data mismatch | Compare game versions, level and data source. Keep personal saves and credentials separate. |
| Cannot connect to a community server | Check the full HTTPS address, sign-in mode, client version and device clock. Stop and contact the operator if you see a certificate warning. |
| Code expired or device limit reached | Check **Account security**. Each game allows up to five devices. Revoke an unused device if needed, then generate a fresh code in **My games**. |
| iOS reports incomplete data | Wait for copying to finish. Check `Franco/x360rs_verified/58410A7B/default.xex`, `Franco/host_movies_theora/`, `Franco.marker` and `Franco.SHA256`. Retry from the lobby. |

When reporting a problem, include both versions, which device hosted, the last successful step and the exact error. Hide room codes, pairing codes, email codes, access tokens and personal details.
