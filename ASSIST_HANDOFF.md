# Assist MOD — 快速接手（唯一固定入口）

仓库：`flqin5261-ctrl/shattered-pixel-dungeon`；固定知识库分支：`assist-memory`。
本分支只维护项目记忆；**禁止以此分支的源码作为新 APK 的开发基线**。

## 30 秒恢复上下文
1. 读 [PROJECT_STATE.json](docs/assist/PROJECT_STATE.json)：版本、真实代码 SHA、CI、真机状态。
2. 读 [USER_REQUIREMENTS.md](docs/assist/USER_REQUIREMENTS.md)：硬约束和交付偏好。
3. 按下表只读与当前任务有关的文件，核对真实代码分支及最新提交。
4. 若用户只是讨论方案，不擅自改游戏；已确定的决策按需登记。实际修改后更新知识库。

| 任务 | 额外读取 |
|---|---|
| Bug / 卡死 / 闪退 | [OPEN_ISSUES.md](docs/assist/OPEN_ISSUES.md)、[MODULE_MAP.md](docs/assist/MODULE_MAP.md)，必要时历史 Bug |
| 数值 / 功能 / UI | [MODULE_MAP.md](docs/assist/MODULE_MAP.md)、[DECISIONS.md](docs/assist/DECISIONS.md) 对应条目 |
| 世界生成 / Streaming / 存档 / 渲染 | [DECISIONS.md](docs/assist/DECISIONS.md)、历史架构及相关代码；高风险须扩大核查 |
| 发版 / 构建 / 签名 | [PROJECT_STATE.json](docs/assist/PROJECT_STATE.json)、[MEMORY_PROTOCOL.md](docs/assist/MEMORY_PROTOCOL.md)、真实分支 workflow |
| 用户问历史、否决方案 | [DECISIONS.md](docs/assist/DECISIONS.md)、[RELEASE_NOTES_RECENT.md](docs/assist/RELEASE_NOTES_RECENT.md)，按需查历史 |

## 当前重点
最新 CI 验证版 1.0.6；用户最后报告的卡死发生在 1.0.5，1.0.6 真机结果尚未确认。
先处理真实反馈，不要把 CI 通过当成真机修复成功。详细复测见 BUG-001。
版本信息以 PROJECT_STATE.json 和真实 GitHub 记录为准，不在此重复维护。

## 历史与更新
旧文档已完整保留在 [历史快照](https://github.com/flqin5261-ctrl/shattered-pixel-dungeon/tree/3a96f79d5ecc598dc24ba799f3cb3786bec7f30f/docs/assist) 和 [原交接总说明](https://github.com/flqin5261-ctrl/shattered-pixel-dungeon/blob/3a96f79d5ecc598dc24ba799f3cb3786bec7f30f/ASSIST_HANDOFF.md)；旧文档中“当前版本”等措辞仅代表当时，不是现在。
更新规则见 [MEMORY_PROTOCOL.md](docs/assist/MEMORY_PROTOCOL.md)。不需要每次全文重读或重写历史。
