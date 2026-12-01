# gamebox-feed

Gamebox 官方游戏目录订阅源（静态 feed 产物）。

## 订阅地址

```text
https://gameboxtv.github.io/gamebox-feed/
```

客户端会在该根路径下请求：

- `manifest.json.gz`
- `feed/<PLATFORM>.games.json.gz`
- `feed/<PLATFORM>.i18n.json.gz`

目前包含 5 个平台（总计 14,911 条）：`FC` (2,544)、`SFC` (3,570)、`MD` (1,671)、`ARCADE` (2,107)、`FLASH` (5,019)。

格式规范见主仓库 `GameboxTV/gamebox` 的 `docs/feed.md`。
