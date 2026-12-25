# ClassIsland 集控配置 · 诸城市树一中学 树一8.3

静态集控仓库，班级 ID：`SYZXOPS`

- `manifest.json` 集控清单入口
- `policy.json` 集控策略（允许退出集控，未锁定设置/档案编辑）
- `SYZXOPS/classplans.json` 课表（周一~周五，单双周）
- `SYZXOPS/timelayouts.json` 作息（标准作息 / 周五作息）
- `SYZXOPS/subjects.json` 科目
- `schedule.yaml` 源课表，改课表时改它再重新生成 JSON，并递增 manifest.json 中对应 Version

客户端加入：把 ManagementPreset.json 放到 ClassIsland 安装目录，启动后加入集控，ID 填 `SYZXOPS`。
