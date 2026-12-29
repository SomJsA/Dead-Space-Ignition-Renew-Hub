# Community Server Test 1 · 自建联机服务器

[中文玩家手册](PLAY.zh-CN.md) · [Player guide](PLAY.md) · [下载与校验 / Downloads and hashes](BUILDS.md)

**两台设备在同一个局域网？** 直接选「局域网联机」即可。只有需要公网房间、配对或社区排行榜时才需要部署这套服务。客户端默认关闭公网功能，没有预置服主地址。

**Playing on the same LAN?** Choose **Local Network Play**. Run this service for Internet rooms, matchmaking or community leaderboards. Clients ship with Internet play disabled and no default community server.

### 多游戏账号中心 · Multi-game Account Center

以下第 1 至 5 节是已归档的 **Test 1 共享令牌版**。新版 **账号中心候选版** 有独立部署包和中英运维手册。未经升级的 Test 1 客户端无法兑换配对码。确认两端的启动器都有「玩家账号」后再切换。

Sections 1–5 cover the archived **Test 1 shared-token server**. The **Account Center candidate** ships separately with bilingual operator instructions. Upgrade both launchers and confirm that they offer **Player account** before switching modes.

| 路径 / Path | 账号候选如何使用 / Player-mode routing |
| --- | --- |
| `/accounts/` | 所有游戏共用的账号中心，转发时保留完整路径。 / Shared Account Center. Preserve the complete path. |
| `/hleig` | 玩家填入的游戏地址后缀，网关转发游戏请求时去掉此前缀。 / Game base URL suffix. Strip this prefix only when forwarding to the game. |
| `/hleig/healthz` | 只检查游戏服务是否可达。 / Game health check only. |
| `/internal/` | 仅限内部服务，禁止公网代理。 / Private service network only. Keep it off the public gateway. |

注册使用唯一用户名和密码，不发邮件。提供自助密码重置前须配置并验证邮件中继。每款游戏有各自的设备授权、榜名、审核队列与成绩库。新榜名需管理员批准。每款游戏默认展示不同的随机编号。请按独立包手册在本机审核，避免把服务密钥发给玩家。

Registration requires a unique username and password and sends no email. Verify mail delivery before enabling self-service password resets. Each game has its own device grants, names, review queue and score store. Until approval, use the existing name or the game's random ID. Review names locally using the operator guide. Keep service keys private.

## 1. 准备 · Prerequisites

下载 [Test 1 服务端 ZIP](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Server/releases/download/community-server-test-1/HLEIG-Community-Server-Test-1.zip)，核对下方 SHA-256，在新目录解压。以下命令适用于 Linux。已有服务升级请先跳到第 5 节。

Download the [Test 1 server archive](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Server/releases/download/community-server-test-1/HLEIG-Community-Server-Test-1.zip), check the SHA-256 below and extract into a new directory. Commands assume Linux. For an upgrade, start at section 5.

```text
6a6f23e4898cd7329827f5c63f806b1b76f144d7fb12ac6007b57bd28f2b71c1
```

| 选择 · Option | 适用环境 | Use when |
| --- | --- | --- |
| A · Docker Compose + Caddy | 新服务器，可独占 TCP 80、443。需要 Docker Engine、Compose 插件、OpenSSL。 | A fresh host with TCP 80 and 443 available, Docker Engine, the Compose plugin and OpenSSL. |
| B · 现有网关 / Existing proxy | 已有 HTTPS 网关。用 Python 3.10+ 在本机回环启动 API。 | Another web server already owns HTTPS. Run the Python 3.10+ API on loopback. |

两条路径选一条。固定公网 IP 可以直接使用，域名可选。下文地址仅为示例，全部换成自己的地址。防火墙和云端入站规则都要允许所用入口。保留后台 API 的私有访问范围。

Pick **one** option. A fixed public IP works without a domain. Replace all example addresses. Check both the cloud firewall and the host firewall. Keep the backend API private.

## 2. 首次启动 · First deployment

先在解压根目录为新实例生成访问令牌。使用独立的部署账号，保持 `secrets` 目录权限为 `0700`。下列命令遇到已有配置会停止。不要把令牌写入客户端源码、邀请或截图。

From the extracted root, create a token for a new instance using a dedicated account. Keep the `secrets` directory at `0700`. These commands stop if configuration already exists. Keep tokens out of client code, invitations and screenshots.

```sh
cd deploy
(
    set -eu
    test ! -e .env
    test ! -e secrets/api-token
    install -d -m 700 secrets
    umask 077
    openssl rand -hex -out secrets/api-token 32
    test -s secrets/api-token
)
```

### A · Docker Compose

停留在 `deploy/`。将 `.env.example` 复制为 `.env`，按表格选择一行填写。地址不要加 `https://` 或路径。保持生产 ACME 目录默认值。Caddy 要能接收外部的 TCP 80 与 443。令牌文件采用随包部署方式，允许非 root 的 API 容器读挂载文件，宿主机上的父目录仍仅限部署账号。[Compose 密钥挂载](https://docs.docker.com/compose/how-tos/use-secrets/)

Stay in `deploy/`. Copy `.env.example` to `.env` and use one row below. Omit the scheme and path. Keep the default production ACME directory. Make TCP 80 and 443 reachable from outside. The file permission below lets the unprivileged container read the mounted secret within a private host directory. [Compose secrets](https://docs.docker.com/compose/how-tos/use-secrets/)

| 入口 · Endpoint | `HLEIG_PUBLIC_HOST` | `HLEIG_TLS_NAME` | 客户端 · Client URL |
| --- | --- | --- | --- |
| IPv4 | `203.0.113.20` | 可省略 / omit | `https://203.0.113.20` |
| DNS | `leaderboard.example.com` | 可省略 / omit | `https://leaderboard.example.com` |
| IPv6 | `[2001:db8::20]` | `2001:db8::20` | `https://[2001:db8::20]` |

```sh
chmod 0444 secrets/api-token
docker compose config --quiet && docker compose up -d --build
docker compose ps
docker compose logs --tail=60 edge
```

`stats` 应为 healthy，`edge` 负责 HTTPS。服务端配置启用了 `shortlived`。Let's Encrypt 颁发的 IP 证书有效期为 160 小时。保留 `caddy-data`，定期从外网检查证书有效期与续签日志。[IP 短期证书](https://letsencrypt.org/2026/01/15/6day-and-ip-general-availability) · [Caddy 证书验证](https://caddyserver.com/docs/automatic-https#acme-challenges)

Expect `stats` to report healthy. The `edge` service handles HTTPS. The supplied configuration requests the `shortlived` profile. Let's Encrypt IP certificates last 160 hours. Preserve `caddy-data` and monitor the served certificate and renewal logs. [IP certificates](https://letsencrypt.org/2026/01/15/6day-and-ip-general-availability) · [Caddy issuer settings](https://caddyserver.com/docs/caddyfile/directives/tls)

### B · 现有 HTTPS 网关 / Existing HTTPS gateway

在 `deploy/` 执行以下前台试运行。长期运行时，用服务管理器配置相同的工作目录、非特权账号、启动参数和重启策略。网关继续负责证书续签和重载。

From `deploy/`, run this foreground check. For ongoing use, configure your service manager with the same working directory, unprivileged account, arguments and a restart policy. Your existing gateway remains responsible for renewal and reload.

```sh
install -d -m 700 ../data
python3 ../run.py --host 127.0.0.1 --port 8787 \
  --db ../data/leaderboard.sqlite3 --token-file secrets/api-token
```

在独立站点把 `/healthz`、`/v1/` 和 `/v2/xam/` 原路径转到 `http://127.0.0.1:8787`，保留 HTTP 方法和 `Authorization`。不要把令牌或请求正文写进访问日志。IP 直连还需核对未提供 SNI 时返回的默认证书包含目标 IP。

On a dedicated site, proxy `/healthz` and the `/v1/` and `/v2/xam/` prefixes to `http://127.0.0.1:8787` with paths, methods and `Authorization` preserved. Exclude credentials and request bodies from access logs. For an IP address, verify that the default certificate served without SNI covers that IP.

## 3. 验收 · Verification

先从外网测试前两条请求。再在服务器的私有 `deploy/` 目录执行最后一条，使用同一 HTTPS 地址。遇到证书错误应先修复证书，始终保留客户端信任验证。

Run the first two requests from outside the server network. Run the last one privately from `deploy/` with the same HTTPS base URL. Keep TLS verification enabled. Resolve any certificate error before sending credentials.

```sh
base_url='https://203.0.113.20'
curl --silent --show-error --fail --max-time 10 -w '\n%{http_code}\n' "$base_url/healthz"
curl --silent --show-error --max-time 10 -o /dev/null -w '%{http_code}\n' "$base_url/v1/info"
```

```sh
base_url='https://203.0.113.20'
printf 'header = "Authorization: Bearer %s"\n' "$(cat secrets/api-token)" |
  curl --config - --silent --show-error --fail --max-time 10 -w '\n%{http_code}\n' "$base_url/v1/info"
```

| 检查 · Request | 合格结果 · Expected |
| --- | --- |
| `GET /healthz` | `200`，网关可以访问服务 / Gateway reaches the service |
| `GET /v1/info`，匿名 / anonymous | `401`，鉴权生效 / Authentication required |
| `GET /v1/info`，有效令牌 / valid token | `200`，检查 `rooms.enabled` / Confirm `rooms.enabled` |

## 4. 邀请玩家 · Invite players

通过可信渠道把 HTTPS 根地址和必要的访问令牌交给成员。玩家在支持公网功能的版本中打开「自定义服务器」，填写地址和凭据。每人使用自己的身份码。进房时只向对手分享房间码。不要把管理员权限或个人身份码交给对方。

Share the HTTPS base URL and required access token privately with trusted members. On a supported build, enable **Custom Server** and enter the address and credentials. Each player uses their own identity code. Share only the room code with the other player. Keep admin access and personal identity codes private.

房主先在客户端绑定设备。用两个独立客户端验证创建、凭邀请码加入、双方准备、开始、加载和实际操作。再检查双方退出并加入新房。要验排行榜，用两个不同的已绑定账号进行符合资格的对局，再检查榜单回读。公网接口健康与实际对局要分别验收。

The host binds a device first. Use two independent clients to check room creation, joining by invitation, both players ready, start, loading and actual moves. Leave and join a fresh room. To test ranking, use two distinct bound accounts for an eligible match and check the resulting leaderboard. Verify API health and playability separately.

## 5. 备份、升级与回退 · Backup, upgrade and rollback

先结束正在进行的比赛。服务重启会关闭房间。Compose 部署使用原项目名，在旧 `deploy/` 目录执行。若安装时使用了 `-p`，每条 Compose 命令都要带同一项目名。

Finish active matches. Restarting the service closes rooms. For Compose, start in the old `deploy/` directory. Keep the original project name, including the same `-p` option on every command if you used one.

```sh
(
    set -eu
    backup_dir="$(mktemp -d)"
    docker inspect --format '{{.Image}}' "$(docker compose ps -q stats)" > "$backup_dir/stats-image-id"
    printf 'Backup directory %s\n' "$backup_dir"
    docker compose stop stats
    docker compose cp stats:/var/lib/hleig/. "$backup_dir/"
    test -s "$backup_dir/leaderboard.sqlite3"
)
```

核对备份并转存到安全的持久目录。保留旧包、`.env`、访问令牌和持久卷。将原配置复制到新包的 `deploy/`，在该目录执行以下命令，并重做第 3、4 节。若备份失败，先在旧目录用 `docker compose start stats` 恢复原服务，排查后再升级。

Verify the backup and move it to durable private storage. Keep the previous package, `.env`, access token and volumes. Copy the existing configuration into the new `deploy/` directory, run the commands there and repeat sections 3 and 4. If backup fails, restart the original service with `docker compose start stats` in the old directory and investigate before upgrading.

```sh
docker compose config --quiet && docker compose up -d --build --no-deps stats
docker compose ps
```

程序回退时，回到旧目录，用同一项目名和数据卷重建旧 `stats`。方案 B 先停止 API，备份整个 `data/`，再用原账号和路径切换程序。数据库恢复要单独决定，先停止写入，并保留完整的一组 SQLite 文件。恢复会丢失备份后的写入。

For a software rollback, rebuild the previous `stats` from its old directory using the same project and data volume. With option B, stop the API and back up the whole `data/` directory before switching programs under the original account and paths. Decide separately whether to restore data. Stop writes and use the complete set of SQLite files. Restoring loses changes made since the backup.

[部署细节 / Deployment notes](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Server/blob/community-server-test-1/deploy/README.zh-CN.md) · [房间协议 / Room API](https://github.com/SomJsA/Dead-Space-Ignition-Renew-Server/blob/community-server-test-1/ROOM_API.md)
