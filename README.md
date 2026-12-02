# gamebox-feed

Gamebox 官方游戏目录订阅源（静态 feed 产物）。

## 订阅地址

默认（GitHub Raw，提交即生效）：

```text
https://raw.githubusercontent.com/GameboxTV/gamebox-feed/main/
```

GitHub Pages 镜像：

```text
https://gameboxtv.github.io/gamebox-feed/
```

客户端会在该根路径下请求：

- `manifest.json.gz`
- `feed/<PLATFORM>.games.json.gz`
- `feed/<PLATFORM>.i18n.json.gz`

目前包含 5 个平台（总计 14,911 条）：`FC` (2,544)、`SFC` (3,570)、`MD` (1,671)、`ARCADE` (2,107)、`FLASH` (5,019)。

格式规范见主仓库 `GameboxTV/gamebox` 的 `docs/feed.md`。

## 组件（plugins）

清单的 `plugins[]` 登记外部运行时 APK，客户端按需下载安装，不随宿主包内嵌：

| id | 包名 | 版本 | 来源 |
|---|---|---|---|
| `flash` | `com.gamebox.runtime.flash` | 2015422361 | [gamebox-runtime#runtime-1](https://github.com/GameboxTV/gamebox-runtime/releases/tag/runtime-1) |

Adobe Flash Player 11.1（`com.adobe.flashplayer`）不在此分发，需目标设备自行安装。
