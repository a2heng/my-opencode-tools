# my-opencode-tools

给 [OpenCode](https://opencode.ai) 用的工具：

| 目录 | 类型 | 作用 |
| --- | --- | --- |
| [`cache-hit/`](cache-hit/) | **Web 看板**（零依赖 Node） | 浏览器里实时查看各会话的提示词缓存命中率、每步 tokens 与花费 |

> 原本的 `opencode-live-compact` 插件已于 2026-12-05 移除（改回 OpenCode 自带压缩）。

## cache-hit —— Web 看板

```bash
cd cache-hit
node server.mjs --port 8788
# 打开 http://127.0.0.1:8788
```

零依赖，Node 18+ 即可；自动从 `~/.config/opencode/service.json` /
`~/.local/state/opencode/service.json` 读取 OpenCode 地址和密码，
也可用 `OPENCODE_URL` / `OPENCODE_PASSWORD` / `PORT` / `HOST` 覆盖。只读，不写 OpenCode 数据。
功能与接口见 [`cache-hit/README.md`](cache-hit/README.md)。

## 隐私

仓库里没有任何账号、密码、token、本机会话内容或真实用户路径：

- OpenCode 的 `service.json`（含密码）只在本机读取，已在 `.gitignore` 中排除；
- 看板/插件不随仓库分发任何会话数据或日志；
- README 里的示例路径都是占位符（`/path/to/...`、`~/.config/...`）。

## License

[MIT](LICENSE)。`cache-hit/` 亦为 MIT。
