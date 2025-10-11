GTNH 2.8 renamed item ID of fuel rods. This will break reactor control, since it is based on item IDs to identify items.

# Migration Guide

1. Stop all the reactors and exit OC program.
2. Migrate game saves to 2.8.
3. Update reactor control to 0.3.x.
4. Restart the OC computer and run `reactor setup`.
5. Examine all your reactor instances. For every layout, if you see the item name became an internal item ID rather than regular item name, reselect it via item selection.
6. Save the configuration and restart your reactors.

---

GTNH 2.8 对燃料棒的物品 ID 进行了重命名，会导致已有的反应堆配置无法正确运行。

# 迁移指南

1. 停止所有堆并退出程序。
2. 迁移存档至 2.8。
3. 更新反应堆控制到 0.3 版本。
4. 重启 OC 电脑并运行 `reactor setup`。
5. 检查所有的反应堆实例，对于所有的发电/升温/冷却布局，如果其中的物品变成了内部 ID 而不是常规的物品名称，就在物品选单中重新选择一下该物品。
6. 保存配置并重启反应堆。