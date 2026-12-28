## 10:04 — Heartbeat (Mon 12-28, 10:04)
🟢 三端全绿：backend :3000/api/health 200 (15.6ms) / admin :8080 200 (4.2ms) / portal :8081 200 (0.9ms)
🟢 容器：14 Up（含 5 healthy）+ 1 Created + 1 Exited 4mo；0 unhealthy
🟢 内存 avail **747M**（09:10 578M ↑169M，**脱离 500M 报警线**）；used 3163M / total 3911M，buff/cache 879M；swap = 0；load 1.13/0.60/0.46（2 core，1min 略高观察）
🟢 磁盘 77%（8.7G 可用）；uptime 5d 15h33m
🟢 backend 近 70m ERROR/FATAL = **0**
🟢 GH：open 最新 #374 无新增；open PR 仅 #369；HEAD 2cc1a57a；工作区未跟踪 memory/pm-patrol-2026-12-28-0700.md
判定：内存 417→578→747M 连续回升，09:04 内存报警正式解除 → **静默**。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s ⑦ 内存处置（已回升，暂缓）

---

## 09:05 — Heartbeat (Mon 12-28, 09:05)
🟢 三端全绿：backend :3000/api/health 200 (367ms) / admin :8080 200 (62ms) / portal :8081 200 (1ms)
🟢 容器：14 Up（Up 5d，含 5 healthy）+ 1 Created + 1 Exited 4mo；0 unhealthy
🔴 内存 avail **417M**（09:04 457M ↓40M，连续 2 轮跌破 500M 报警线）；used 3494M / total 3911M，buff/cache 604M；swap = 0；load 0.53/0.35/0.46（2 core ✅）
　└ 大户：java kafka 943M、openclaw 611M、3× npm exec @model ~410M、backend 143M、grafana 120M、prometheus 95M
🟢 磁盘 77%（8.8G）；uptime 5d 14h30m
🟢 backend 近 75m ERROR/FATAL = **0**
🟢 GH：open 最新 #374 无新增；open PR 仅 #369；HEAD 5251f41e；工作区未跟踪 memory/pm-patrol-2026-12-28-0700.md
判定：功能面全绿，但内存连续 2 轮 <500M（457→417M）且**无 swap** → **已在 09:04 上报用户，本轮为恶化确认，不重复打扰**。
处置建议（待用户授权）：降 kafka -Xmx / 回收 3× npm exec @model (~410M) 与重复 MCP postgres / 加 swap。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s ⑦ 内存 <500M 处置授权

---