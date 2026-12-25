# ClassIsland 集控配置 · 诸城市树一中学 树一8.3

静态集控仓库，按客户端 CUID 下发（班级 ID 仍填 `SYZXOPS`）

- `manifest.json` 集控清单入口
- `policy.json` 集控策略（允许退出集控，未锁定设置/档案编辑）
- `b9234024-3214-4a67-9dd0-25e28a2302ab/` 树一8.3 教室客户端（按 CUID 命名）下的课表/作息/科目
- `0588a9df-694b-45bd-9b6b-9913ebb733ef/` 树一8.4 教室客户端（按 CUID 命名）下的课表/作息/科目
- `SYZXOPS/` 旧的按班级 ID 下发配置，保留作回退
- `schedule.yaml` 源课表，改课表时改它再重新生成 JSON，并递增 manifest.json 中对应 Version

客户端加入：把 ManagementPreset.json 放到 ClassIsland 安装目录，启动后加入集控，ID 填 `SYZXOPS`。
