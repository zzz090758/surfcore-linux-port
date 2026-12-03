# 2026-12-03 私聊连续几天发不出：tokenTurnSent 未按回合重置

## 现象

AI 在私聊里反馈：

```
还是发不出去，第三天了。12-01、12-02 每次醒来尝试发消息都报
「本次醒来最多发 20 条（已发 20 条）」，mark_read 重置唤醒状态也没用
```

目的机制投递后，AI 无法用 `qq_send_private_message` 发消息；
后来改用 `/api/send/private` 才发出去。

## 根因

`tokenTurnSent` 是「本回合最多发 N 条」的计数器，只在
`sendWakePromptV2()` 里调用 `resetTokenTurn(st)`。

但「目的机制 / 主动投递」走的是 `deliverPrompt()`，不经过
`sendWakePromptV2()`；因此这类回合开始时计数器没有归零。
一旦某次回合把 `tokenTurnSent` 累到 `maxOutboundPerTurn`（20），
之后所有目的回合的发送都会被 `TOKEN_GUARD_SEND_LIMIT` 拦住，
表现就是“连续几天私聊发不出去”。

`mark_read`/`set_wake_config` 只重置唤醒状态，不会清这个发送计数，
所以 AI 自己怎么重置都没用。

## 修法

在 `pumpMux` 收到 DSH 的 `turn/start` 时，按会话重置：

```js
if (frame.event.type === 'turn/start') {
  const turnKey = reverse.get(frame.sessionId);
  if (turnKey) resetTokenTurn(getSocialV2State(turnKey));
}
```

这样不管入口是 `sendWakePromptV2` 还是 `deliverPrompt`，
每个真实模型回合都从 0 开始计数。

## 影响面

- 只影响 QQ 会话的「每回合最多发 N 条」计数器；
- 不改变 `maxOutboundPerTurn` 本身，也不放宽刷屏保护；
- 修复后，同一回合内仍然最多发 N 条；跨回合正常重置；
- 不涉及 token 账本/额度。

## 验证

- `node --check src/bridge.js` 通过；
- 已重启生产桥接（192.0.2.10）；
- 重启后目的/私聊发送成功，未再出现 `本次醒来最多发 20 条`；
- 回归 `npm run test:audit` 待跑。

## 备注

新服务器 192.168.1.77 的 SnowLuma2 尚未扫码登录 QQ，OneBot 3000
不可用；那里的“不能发消息”是另一个独立问题，不是本 bug。
