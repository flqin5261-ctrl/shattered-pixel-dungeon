# 模块导航（先定位，再查真实代码）

以下 Java 路径均相对于 `core/src/main/java/com/shatteredpixel/shatteredpixeldungeon/`。名称是定位线索，不保证未来版本行号不变。

| 主题 | 入口 / 关键词 |
|---|---|
| Hero 行动圈、秒杀、拾取、开箱 | actors/hero/Hero.java: actAttack, actPickUp, curAction, ready, next；actors/Actor.java；actors/buffs/GenesisEcho.java: ultraReach, forceSlay |
| 神器恢复、能量戒指、60级经验 | actors/hero/Hero.java: earnExp, maxExp；actors/hero/Belongings.java；items/artifacts/Artifact.java, AlchemistsToolkit.java；items/rings/RingOfEnergy.java |
| 天赋、装备叠加、快捷栏 | actors/hero/Talent.java, Belongings.java；actors/buffs/GenesisEcho.java；ui/QuickSlotButton.java；items/wands/Wand.java；windows/WndBag.java |
| Streaming / 世界坐标 / 存档 | levels/InfiniteWorldLevel.java, InfiniteWorldState.java；Hero.onMotionComplete；Dungeon.saveAll |
| 渲染 / Fog / 水背景 | scenes/GameScene.java: refreshInfiniteWorldWindow；DungeonTerrainTilemap；Tilemap；Vertexbuffer |
| 随机事件 | levels/InfiniteWorldRandomEvent.java, InfiniteWorldState.java, InfiniteWorldLevel.java；actors/buffs/InfiniteWorldEventBuff.java；ui/BuffIndicator.java；windows/WndAssist.java |
| 狂欢/暗无天日/卧底/掉落 | actors/mobs/Mob.java, InfiniteWorldEventBoss.java, InfiniteWorldUndercoverMob.java；事件 loot chunk index；items/Generator.java |
| 商人、NPC、Ankh | levels/InfiniteWorldLevel.java；actors/mobs/npcs/InfiniteWorldSupplyNPC.java；InfiniteWorldShopkeeper；items/Generator.java |
| 编译与签名 | build.gradle；.github/workflows/build-assist.yml；核对真实发布分支 |

高风险路径：Actor 调度、移动回调、绝对坐标、存档序列化、VBO、怪物跨窗 rebase、签名。先查 [DECISIONS.md](DECISIONS.md)，再按需读取历史架构。
