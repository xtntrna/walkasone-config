# 动态配置发布内容源

本目录是 `xtntrna/walkasone-config` 的完整公开内容镜像，包含配置线、不可变快照、stable 指针和公开签名。私钥绝不放在本目录或仓库中。

## 唯一来源

- 工具版本、URL 和哈希：`apps/desktop/src-tauri/config/default-cfg-<line>.json`
- 公开基础地址、活跃配置线和公钥：`config/registry.json`
- 程序版本、配置线和 bundled snapshot：`config/app-versions.json`
- 已发布内容：`config/v1/channels/<line>/`

`app-versions.json` 中的 `snapshot` 是该程序版本发布时内置 defaults 对应的签名快照，不是远端当前 stable 版本。远端 stable 可继续前进，旧程序映射仍用于审计内置默认值。

## 日常校验

```bash
pnpm config:validate
node --test scripts/config-maintenance.test.mjs
```

校验不需要私钥，会检查 schema、配置线、URL、SHA-256、大小、Ed25519 签名、updates、active 配置线 updates 一致性、当前程序映射、客户端 `CONFIG_LINE`、公钥、桌面构建版本、`include_str!` 实际输入，以及合并 defaults 后的 `payload.tools` 客户端契约和内置 defaults 与映射快照的一致性。

## 发布新快照

1. 修改内置 defaults 或准备显式 payload。
2. 确认新版本大于该配置线所有历史快照版本；不得覆盖旧文件。
3. 执行：

   ```bash
   pnpm config:publish -- --version <n>
   ```

   默认使用内置 defaults；需要显式 payload 时追加 `--payload <path>`。传入 `--updates <path>` 时，会把同一份更新描述同步到所有 active 配置线并分别重签 stable，不改变其他配置线的快照指针。

4. 若这次快照对应新程序构建的内置 defaults，更新 `config/app-versions.json` 中该程序的 `snapshot`。
5. 再运行 `pnpm config:validate` 和专项测试。
6. 审查 Git diff 后提交。同步到 `xtntrna/walkasone-config` 是独立发布动作，本命令不会自动提交、推送或修改线上。

签名私钥默认从 `~/.walkasone/config-signing-key.pem` 读取，可用 `--key` 指定。发布前会确认私钥导出的公钥与 registry 匹配，并先在临时目录生成、验签全部变更，再事务提交；发布与恢复全程使用唯一 ticket 队列排他锁；空或损坏的 ticket 超过 60 秒保护期后才允许清理，且不会影响新 owner。I/O 失败会恢复原 stable 并移除新快照，立即回滚和崩溃恢复都按逐文件写盘进度与内容哈希检查归属，绝不回滚 pending 事务或覆盖已被外部修改的目标；发生冲突时保留 `.publish-*` 现场。临时发布目录和锁文件不得入库。CI 不运行签名发布。

`.github/workflows/config.yml` 在 Windows 上运行 Node 专项测试、公开树校验和桌面 Rust `default_config` 契约测试；Rust 测试会直接读取 stable 指向的快照，避免 JS 与客户端字段判断漂移。

## 回滚与兼容线

- 回滚是让已签名的 stable 重新指向仍保留的旧快照，并重新签名 stable；不是覆盖或删除新快照。
- 发布命令只创建新快照，不自动执行回滚。
- 不兼容的结构或语义变化必须新增 `cfg-NNNN`、独立 defaults、registry 记录和程序版本映射；旧配置线目录不得删除。
- HTTPS 已启用；基础地址只能通过更新 `registry.json` 和客户端构建并发布新快照来变更，不能在远端配置里动态修改客户端基础地址。
- 为兼容已发布的旧客户端，`stable.config.url` 暂时保留 `http://config.walkas.one` 的签名地址；Enforce HTTPS 会 301 到 HTTPS，新客户端从 HTTPS 读取 stable 并将快照/签名请求升级为 HTTPS。
