# 长期要求（只记录已明确的项目约束）

- R-01 固定应用名 Shattered Pixel Dungeon · Assist；applicationId `com.shatteredpixel.shatteredpixeldungeon.assist`；保持现有 AOSP test-key 签名，允许覆盖安装。
- R-02 每个可安装版本递增 versionCode；版本名按 1.0.6 → 1.0.7 → … → 1.0.9 → 1.1.0 递进。不要覆盖历史发布分支或随意回滚。
- R-03 不为局部功能/修复无故提高 WORLD_GEN_VERSION；旧世界应保持原 generatorVersion 和探索/物品状态。
- R-04 目标是真正水平无限、随机多环境、可互动、长期探索的无界地牢；不要只做文字描述，功能要实际生效。
- R-05 改动后构建验证，交付可安装 APK，最好同时交付 CI ZIP；区分代码、CI 和真机证据。保持已有功能，避免无关改动。
- R-06 优先效率：普通小改只读相关文件；重大架构或反复故障扩大审计；少做重复汇报，完成后总结真实改动和未验证点。
- R-07 任何未来新增要求仅在用户确认后登记；建议、试验、已否决方案与硬约束分开。当前用户明确的新指令优先。
