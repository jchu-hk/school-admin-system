# PM 每日状态汇报 — 2026-12-22 (Tue 09:00)

## 数据来源
gh issue list (open=55) / memory/pm-patrol-2026-12-22.md / HEARTBEAT.md / 实时健康检查

## 1. 已完成（近 24h）
- 无 GitHub Issue 关闭（最近关闭仍为 #372 / 2026-10-04）
- 近 24h 无 issue/PR 更新（`updated:>=2026-12-21` 返回 0 条）
- 系统侧：三端 200 全绿、16 容器 0 unhealthy（kafka 12-21 21:04 抖动已自愈）、load 已回落
- 本地分支 `fix/schema-drift-lunch-notification` 已有 commit e044a4db（2026-10-06），但**未部署**（PR #375 已 merged 未部署 → 需确认实际状态）

## 2. 进行中
- 无 in-progress（55 个 open issue 中 0 有 assignee，无 label=in-progress）
- ready-for-review 积压：#365、#274、#262、#261、#140

## 3. 阻塞项
- **核心阻塞**：capabilities=none + 仅 main 分支 + allowAny=false → 无法 spawn DEV/QA/DEVOPS，所有修复无法推进
- 分支积压：fix/i18n-lang-switch、fix/i18n-language-switch-367-368-366、fix/remove-agents-menu-365、fix/schema-drift-lunch-notification 存在 main 之外，未合并（最老 8-18，已 4 个月）

## 4. 需用户确认（6 项）
1. **#374 schema 漂移总修授权**（attendance_daily_reports.school_id、LunchChange.created_by）— 每天 13:00/14:00/18:00 cron 持续报错
2. **PR #369**（i18n 修复，2026-08-20 开）→ rebase / 合并 / 关闭
3. **spawn 策略放宽** → allowAny=true 或开放 DEV/QA/DEVOPS
4. **分支清理** → 4 个 fix/* 分支合并或删除
5. **#365 处置**（移除侧边栏 Agents 菜单项，ready-for-review）
6. **kafka healthcheck Timeout 放宽**（12-21 21:04 复发 1 次，10s 过紧）

## 5. 下一步
- 若授权：优先修 #374（P1，唯一 P1 功能性 bug）
- 其次：#368/#367（i18n，P1）→ 与 PR #369 合并解决
- M1 Blocker 组（#331-#313 等 P0）依赖 spawn 恢复
- 当前无 start condition 满足的任务 → 全部等待用户决策
