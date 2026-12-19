# 🔰 每日签到 · daily-checkin

> 一个由 GitHub Actions 驱动的自动签到机器人，每天自动打卡，让贡献图保持常绿。

![每日签到](https://github.com/baidaili/daily-checkin/actions/workflows/daily-checkin.yml/badge.svg)

## 📌 这是什么

这是一个自动签到项目。GitHub Actions 会每天定时运行一次，自动向本仓库提交一条打卡记录，
让绿色方格出现在贡献图上——就像每天来 GitHub 签个到一样。

## ⚙️ 工作原理

- ` .github/workflows/daily-checkin.yml` 定义了定时任务
- 每天 **UTC 12:00**（北京时间 20:00）自动触发
- 脚本向 `checkin.log` 追加一行日期记录并自动提交
- 提交署名 `baidaili`，因此会计入贡献图

## 📅 签到记录

所有的打卡记录都保存在 [`checkin.log`](checkin.log) 中，可以点击查看历史签到。

## ✨ 特点

- 完全托管在 GitHub 云端，无需本地电脑开机
- 也可以手动触发：进入 Actions 页面点击 "Run workflow"
- 零依赖、零维护，配置好之后不用再管

---

*Keep the graph green. 🟩*
# daily-checkin
