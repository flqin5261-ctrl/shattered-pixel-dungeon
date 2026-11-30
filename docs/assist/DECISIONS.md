# 设计决策与历史教训

状态：有效 / 历史失败 / 待核实。不是新的功能授权。

| ID | 状态 | 决策 / 原因 |
|---|---|---|
| D-01 | 有效 | 24×24 Chunk、7×7 窗口、168×168 local map；绝对世界坐标保存。切窗时 rebase local action/actor；禁止把 local cell 当永久坐标。 |
| D-02 | 有效 | 移动切窗入口 Hero.onMotionComplete → InfiniteWorldLevel.afterHeroMotionComplete；hysteresis LOW=24、HIGH=144、STEP=3 Chunk。提前切窗曾造成原地走路和 A/B 闪烁。 |
| D-03 | 有效 | 保留原版 animated water backdrop 与 WATER skip；同步 VBO 上传。历史失败：永久隐藏水背景导致黑地图；只标 dirty 不能解决 GPU 未上传。 |
| D-04 | 有效 | 切窗和事件结束的无奖励清理使用 despawnFromInfiniteWorld，而不是正常 die，防止额外经验/掉落。 |
| D-05 | 有效 | 事件持久化物品使用绝对坐标和 chunk 索引；pickup/streaming 不扫描全部历史；真实步行才触发一路繁花，传送不算。 |
| D-06 | 有效 | 随机事件互斥；加载期间不提前 GameScene.add 事件怪，等场景就绪。保留五种事件及正常奖励。 |
| D-07 | 有效 | 同步秒杀先清 curAction/attackTarget；远程拾取先清动作再进入 spendAndNext。不要用超时吞动作掩盖死循环。 |
| D-08 | 有效 | 高强化/叠加的数值计算必须有限且有溢出保护；无上限充能用批量计算，不用与充能量成比例的 while。1.0.6 对能量戒指运行倍率设置 1,000,000 安全上限；炼金工具箱 charge 饱和 int 上限。 |
| D-09 | 历史失败 | 普通装备只写 item.level 会跳过升级副作用；用 item.upgrade，Mage Staff 核对 updateWand。 |
| D-10 | 历史失败 | ScrollPane 在挂到 Window 前 setRect 会空相机崩溃；Window.resize 后再最终布局，避免偏移。 |
| D-11 | 有效 | Ankh 不属于 Generator.Category；商人专用保证和 V23 utility pool 不应被类别式生成器遗漏。 |
| D-12 | 待核实 | 1.0.6 充能循环是已确认存在的代码缺陷；它是否是截图卡死的实际根因尚缺真机复测/线程栈。不要把日志顺序当作线程栈证明。 |

旧设计、失败方案细节：[历史架构](ARCHITECTURE_AND_INVARIANTS.md)、[历史 Bug](BUG_HISTORY_AND_FIXES.md)。历史记录中的旧参数不能直接覆盖当前源码。
