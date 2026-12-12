# 复旦公众号活动收集

复旦大学相关微信公众号文章中的活动 / 讲座 / 比赛信息，自动抽取后以公开只读页面展示。

- 页面：`https://hajxkdne.github.io/fudan-vx-activity-collection/`（GitHub Pages）
- 数据：`activities.json`（由本地采集程序定期导出）
- 活动信息由程序自动抽取，可能存在误差；报名要求请以原文链接为准
- 本仓库只有静态页面和生成的数据，不含订阅、登录或推送功能

字段说明（`activities.json`）：

- `generated_at`：导出时间
- `new_count` / `total`：今日新增 / 当前可报名数量
- `taxonomy`：筛选维度（公众号类型 / 活动类型 / 学科）
- `groups[].events[]`：活动条目，字段同采集程序 `event_dict`，另带 `tags`
