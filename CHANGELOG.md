# vnavmesh unstuck CN 1.2.3.18

适用于国服 Dalamud API 15，保留 vnavmesh 内部名。已有本仓库的用户可直接更新，首次进入地图可能重新生成缓存。

## 移动控制

- 一份插件同时提供 vnavmesh 和 Navex 两套 IPC。先发起移动的一方保留控制权。另一方可以查询和规划，不能直接覆盖正在执行的路线。原版 SimpleMove 忙时返回 false，Path.MoveTo 没有返回值，遇到占用会忽略请求并写调试日志。
- Path.Stop 只停止原版路线和排队移动。Navex.Move.Stop 只取消兼容计划。需要停止所有移动时使用 /vnav stop。
- 原版 Path.IsRunning、剩余路径、容差和 IPC 移动许可与兼容计划分开。Nav.PathfindCancelAll 取消原版查询，不再强制重载地图。显式 Reload、Rebuild、切图和全局移动开关仍影响双方。
- 修复暂停、切图、重算、死亡和过场期间的控制权与过期结果问题。后台 IPC 请求转到框架线程处理，查询使用独立上下文。

## 路线与兼容

- 增加地面与飞行混合规划、起降、潜水转场、旗标楼层解析、可降落面筛选和飞行障碍净空检查。
- 增加跨地块及斜向跳跃、下落连接和地图触发式 Warp / ClientPath。特殊连接依赖地图和游戏接管，不操作 NPC 对话或菜单。
- 修复首次运行没有配置文件时的报错。延续中文界面与两阶段脱困。

## 安装与风险

仅启用一个导航插件。请先停用原版 vnavmesh、独立 Navex 和桥接插件。启动时若检测到独立 Navex 已加载，本插件只提供原版接口。兼容模式为通过 DailyRoutines 的依赖检查会修改 OmenTools 的进程内原生代码，卸载时不会自动还原。版本变化可能导致兼容失败，切换版本或回退时请重启游戏。

已离线核对 40 个原版 IPC 和 33 个兼容 IPC 的类型，并测试控制权、计划、网格与模拟路线。尚未完成此版本的游戏内验证。地形、旗标和客户端接管仍可能因地图而异。

## 鸣谢

感谢 vnavmesh 原作者 veyn 及贡献者、AtmoOmen 的原项目 Navex（BSD-3-Clause）、DotRecast 等。完整声明见随包 THIRD_PARTY_NOTICES.md。

SHA256 81b5ae4f46ccb8ace1853a83aef17cbd70d5d90680ac7ba3785aa919d36495b3
