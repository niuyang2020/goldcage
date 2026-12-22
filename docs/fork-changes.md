# Fork 小改版说明（niuyang2020/goldcage）

基于上游 jidouqie/goldcage 的小改动，目标是补安全短板、减少版本漂移，不改变隔离模型。
许可证仍为 PolyForm Noncommercial 1.0.0，禁止商用。

## 改动

1. **网页桌面登录验证可配置**：`compose.yaml` 新增 `CUSTOM_USER`/`PASSWORD`
   （由 `.env` 的 `DESKTOP_USER`/`DESKTOP_PASSWORD` 注入）。强烈建议设置，
   否则桌面仅靠 `127.0.0.1` 绑定保护，本机任意程序可连接操控。
2. **Selkies 来源限定**：`SELKIES_ALLOWED_ORIGINS` 默认只允许
   `http://127.0.0.1:3000,http://localhost:3000`（改了 `DESKTOP_PORT` 需同步设置），
   不再允许任意来源。
3. **Selkies 命令通道默认关闭**：`SELKIES_COMMAND_ENABLED=false`，
   确需使用时在 `.env` 设为 `true`。
4. **sing-box 镜像版本固定**：默认 `v1.14.10`（可用 `SINGBOX_VERSION` 覆盖），
   不再跟随 `latest` 漂移。
5. **底座镜像可固定**：构建参数 `BASE_IMAGE` 可在 `.env` 覆盖，
   建议固定到版本标签或 digest。
6. **出口一致性自检**：新增 `egress-check` 命令，对比国内外出口 IP，
   不一致说明宿主机代理规则分流导致直连泄漏。`egress-check 300` 可周期检查。

## 未改动（评估后认为投入产出比低或风险高）

- Chrome `--no-sandbox`：恢复沙箱需定制 seccomp 允许 user namespace，待单独验证。
- `box-*` 脚本名、用户名等特征：改名牵动大量引用，且只能防主动翻文件系统的检测。
- hostrun 默认权限：仍建议不要开启；开启时自行在 `authorized_keys` 加 `restrict,command=` 白名单。

## 使用提醒

- 宿主机代理必须用**全局模式**，规则分流会让国内域名直连泄漏真实 IP。
- 不要开启 hostrun、不要映射敏感目录，否则隔离边界失效（见 docs/architecture.md 第 10 节）。
- IP 质量、付款方式、账号行为对风控的影响大于环境指纹，本 fork 不解决这些问题。
