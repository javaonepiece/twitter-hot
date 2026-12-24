# X（Twitter）热榜 Top20

工作日 09:00–18:00 的每个整点，抓取 [getdaytrends.com](https://getdaytrends.com/) 全球（Worldwide）推特趋势榜前 20 个热门趋势标题与热度，由 AI 逐条总结内容，更新到 GitHub Pages，并发送钉钉卡片消息。

- 展示页面：https://javaonepiece.github.io/twitter-hot/
- 每次执行都会生成独立历史快照：`history/YYYYMMDD-HHMMSS.html`，首页只展示最新一期
- 钉钉卡片展示前 5 个热门趋势标题，点击任一标题或按钮跳转到**本期独立快照页**，不同时间段的卡片看到各自时间段的详情
- 调度：`0 9-18 * * 1-5`（Asia/Shanghai，工作日 09:00–18:00 每个整点，共 10 次/天）

## 本地脚本

```bash
python3 twitter_push.py collect   # 抓取推特全球趋势 Top20 -> pending.json
# 由 AI 读取 pending.json，写入 ai_summaries.json
python3 twitter_push.py publish   # 生成页面、发布 GitHub Pages、发送钉钉卡片
```

`config.json` 保存钉钉机器人和 GitHub 仓库配置，仅保留在运行环境中，不纳入版本管理。