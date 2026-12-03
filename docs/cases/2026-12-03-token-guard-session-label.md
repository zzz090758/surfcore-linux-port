# 2026-12-03 Token 防爆破提醒带会话 QQ/群号

## 需求

Token 防爆破报错只说“本次醒来最多发 20 条”/“该会话……”，
在多会话同时运行时不知道是哪个群/私聊。

## 修改

新增 `sessionLabelForGuard(key)`：

- `private:100000000` → `QQ 123456`
- `group:100000000` → `群 789012`
- 其他 → 原 key

应用到：

- `tokenGuardSendBlock()` 的 `error` / `hint`；
- `tokenGuardWakeBlock()` 的 budget / per-group / session-limit / day 错误；
- 错误事件仍保留原始 `key` 作为 subject。

示例：

```text
QQ 100000000：Token 防爆破：本次醒来最多发 20 条（已发 20 条）……
群 100000000：Token 防爆破：這個會話今天已經醒了 20/20 次……
```

## 影响

- 只改错误提示文案，不改拦截阈值/计数；
- AI 和操作者都能直接看到具体会话；
- 不涉及 token 账本或发送逻辑。

## 验证

- `node --check src/bridge.js` 通过；
- `node scripts/test-token-guard.mjs` 通过；
- 已重启 192.0.2.10 桥接；
- 回归 `npm run test:audit` 待跑。
