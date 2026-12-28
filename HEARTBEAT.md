## 21:04 — Heartbeat (Mon 12-28, 21:04)
🟢 三端全绿：backend :3000/api/health 200 (47.8ms) / admin :8080 200 (2.3ms) / portal :8081 200 (0.5ms)
🟢 容器：13 Up(6d) + 1 Up(13h) + 1 Created + 1 Exited 4mo；0 unhealthy
🟡 内存 avail **575M**（20:04 521M ↑54M，回升脱离连续下降，>500M 线 ✅）；used 3336M / 3911M，buff/cache 762M；swap 0；load 1.90/1.36/0.80（2 core，1min 偏高 ⚠️）
　└ 大户：java kafka 1006M、openclaw 592M、python3 143M、npm 134M
🟢 磁盘 77%（8.7G 可用）；uptime 6d 2h33m
🟢 GH：open 55，最新 #374 无新增；open PR 仅 #369；HEAD b87c47d8；未跟踪 memory/pm-patrol-2026-12-28-{0700,1400,1900}.md
判定：内存 521→575M 回升（20:04 的 <500M 升级条件未触发），功能面全绿 → **观察不打扰**（load 1min 1.90 偏高，下轮复查）。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s ⑦ load 1min 偏高观察

---

## 20:04 — Heartbeat (Mon 12-28, 20:04)
🟢 三端全绿：backend :3000/api/health 200 (9.2ms) / admin :8080 200 (7.7ms) / portal :8081 200 (3.1ms)
🟢 容器：8 Up(6d) + 5 Up(6d,healthy) + 1 Up(12h) + 1 Created + 1 Exited 4mo；0 unhealthy
🟡 内存 avail **521M**（18:04 663M → 19:00 648M → 521M，2h 内 -142M，仍 >500M 线但接近）；used 3390M / 3911M，buff/cache 703M；swap 0；load 0.55/0.40/0.36（2 core ✅）
　└ 大户：java kafka 941M、openclaw 592M、python3 143M、npm 134M
🟢 磁盘 77%（8.7G 可用）；uptime 6d 1h33m
🟢 GH：open 55，最新 #374 无新增；open PR 仅 #369；HEAD b87c47d8；未跟踪 memory/pm-patrol-2026-12-28-{0700,1400,1900}.md
判定：功能面全绿；内存 663→648→521M 连续 2 轮下降（-142M/2h）→ **观察不打扰**，下轮若 <500M 则升级上报（无 swap，同 09:04 情形）。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s ⑦ 内存趋势观察（521M 接近线）

---

## 19:00 — Heartbeat (Mon 12-28, 19:00)
🟢 三端全绿：backend :3000/api/health 200 (4.8ms) / admin :8080 200 (4.3ms) / portal :8081 200 (0.5ms)
🟢 容器：8 Up(6d) + 5 Up(6d,healthy) + 1 Up(11h) + 1 Created + 1 Exited 4mo；0 unhealthy
🟢 内存 avail **648M**（18:04 663M ↓15M，平稳，>500M 线 ✅）；used 3263M / 3911M，buff/cache 843M；swap 0；load 0.41/0.61/0.59（2 core ✅）
🟢 磁盘 77%（8.7G 可用）；uptime 6d 0h29m
🟢 GH：open 55，最新 #374 无新增；open PR 仅 #369；HEAD b87c47d8；notes: memory/pm-patrol-2026-12-28-1900.md
判定：全绿、无新 Issue/PR、无新可启动任务 → **静默**。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s

---

## 18:04 — Heartbeat (Mon 12-28, 18:04)
🟢 三端全绿：backend :3000/api/health 200 (11ms) / admin :8080 200 (5.0ms) / portal :8081 200 (0.5ms)
🟢 容器：13 Up(6d,含 5 healthy) + 1 Up(10h) + 1 Created + 1 Exited 4mo；0 unhealthy
🟢 内存 avail **663M**（17:04 673M ↓10M，平稳，>500M 线 ✅）；used 3247M / total 3911M，buff/cache 850M；swap 0；load 0.20/0.37/0.36（2 core ✅）
🟢 磁盘 77%（8.7G 可用）；uptime 5d 23h33m
🟢 GH：open 最新 #374 无新增；open PR 仅 #369；HEAD b87c47d8；未跟踪 memory/pm-patrol-2026-12-28-0700.md、-1400.md（HEARTBEAT.md 本地已改）
判定：全绿、无新 Issue/PR、无新可启动任务 → **静默**。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s

---

## 17:04 — Heartbeat (Mon 12-28, 17:04)
🟢 三端全绿：backend :3000/api/health 200 (11ms) / admin :8080 200 (5.9ms) / portal :8081 200 (0.8ms)
🟢 容器：13 Up(5d,含5 healthy) + 1 Up(9h) + 1 Created + 1 Exited 4mo；0 unhealthy
🟢 内存 avail **673M**（16:04 676M ↓3M，平稳，>500M 线 ✅）；used 3237M / total 3911M，buff/cache 872M；swap 0；load 0.92/0.48/0.40（2 core ✅）
🟢 磁盘 77%（8.7G 可用）；uptime 5d 22h33m
🟢 GH：open 最新 #374 无新增；open PR 仅 #369；HEAD b87c47d8；未跟踪 memory/pm-patrol-2026-12-28-0700.md、-1400.md
判定：全绿、无新 Issue/PR、无新可启动任务 → **静默**。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s

---

## 16:04 — Heartbeat (Mon 12-28, 16:04)
🟢 三端全绿：backend :3000/api/health 200 (13ms) / admin :8080 200 (3.9ms) / portal :8081 200 (0.5ms)
🟢 容器：13 Up(5d,含5 healthy) + 1 Up(8h) + 1 Created + 1 Exited 4mo；0 unhealthy
🟢 内存 avail **676M**（15:04 686M ↓10M，平稳，>500M 线 ✅）；used 3235M / total 3911M；swap 0；load 0.40/0.35/0.46（2 core ✅）
🟢 磁盘 77%（8.7G 可用）
🟢 GH：open 最新 #374 无新增；open PR 仅 #369；HEAD b87c47d8；未跟踪 memory/pm-patrol-2026-12-28-0700.md、-1400.md
判定：全绿、无新 Issue/PR、无新可启动任务 → **静默**。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s

---

---

## 15:04 — Heartbeat (Mon 12-28, 15:03)
🟢 三端全绿：backend :3000/api/health 200 (1.6ms) / admin :8080 200 (0.9ms) / portal :8081 200 (0.6ms)
🟢 容器：13 Up(5d,含5 healthy) + 1 Up(7h) + 1 Created + 1 Exited 4mo；0 unhealthy
🟢 内存 avail **686M**（14:04 593M ↑93M，回升脱离缓降趋势，>500M 线 ✅）；used 3225M / total 3911M；swap 0；load 0.42/0.36/0.37（2 core ✅，1min 从 2.11 回落）
　└ 大户：java kafka 941M、openclaw 534M、python3 140M、npm 135M
🟢 磁盘 77%（8.7G 可用）；uptime 5d 20h33m
🟢 GH：open 最新 #374 无新增；open PR 仅 #369；HEAD 62b58d70；未跟踪 memory/pm-patrol-2026-12-28-0700.md、-1400.md
判定：内存 583→686M 回升、load 回落 → 14:04 的观察项解除，全绿 **静默**。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s

---

---

## 14:04 — Heartbeat (Mon 12-28, 14:04)
🟢 三端全绿：backend :3000/api/health 200 (5.4ms) / admin :8080 200 (0.9ms) / portal :8081 200 (1.4ms)
🟢 容器：8 Up(5d) + 5 Up(5d, healthy) + 1 Up(6h) + 1 Created + 1 Exited 4mo；0 unhealthy
🟢 内存 avail **593M**（14:00 713M ↓120M，仍 > 500M 线但下降较快，**连续下降 747→713→593**）；used 3318M / total 3911M，buff/cache 817M；swap 0；load 2.11/0.95/0.57（2 core，1min 偏高 ⚠️）
　└ 大户：java kafka 962M、openclaw 521M、python3 141M、npm 135M
🟢 磁盘 77%（8.7G 可用）；uptime 5d 19h33m
🟢 GH：open 最新 #374 无新增；open PR 仅 #369；HEAD c5311d88；未跟踪 memory/pm-patrol-2026-12-28-0700.md、-1400.md
判定：功能面全绿，但内存 3 轮缓降（747→713→593）+ load 1min 2.11 偏高 → **观察不打扰**；若下轮 <500M 则升级上报。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s

---

---

## 14:00 — Heartbeat (Mon 12-28, 14:00)
🟢 三端全绿：backend :3000/api/health 200 (1.6ms) / admin :8080 200 (0.5ms) / portal :8081 200 (0.5ms)
🟢 容器：13 Up(5d，含 5 healthy) + 1 Up(6h) + 1 Created + 1 Exited 4mo；0 unhealthy
🟢 内存 avail **713M**（10:04 747M ↓34M，安全线以上）；used 3198M / total 3911M，buff/cache 913M；swap 0；load 0.36/0.36/0.36（2 core ✅）
🟢 磁盘 77%（8.7G 可用）；uptime 5d 19h29m
🟢 GH：open 55，最新 #374 无新增；open PR 仅 #369；HEAD c5311d88；未跟踪 memory/pm-patrol-2026-12-28-0700.md
判定：全绿、无新 Issue/PR、无新可启动任务 → **静默**。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s

---

---

## 12:04 — Heartbeat (Mon 12-28, 12:04)
🟢 三端全绿：backend :3000/api/health 200 (7.9ms) / admin :8080 200 (1.0ms) / portal :8081 200 (0.8ms)
🟢 容器：13 Up(5d) + 1 Up(4h) + 1 Created + 1 Exited；5 healthy；0 unhealthy
🟢 内存 avail **693M**（10:04 747M ↓54M，仍在 500M 线以上）；used 3217M / total 3911M；load 0.53/0.52/0.56
🟢 磁盘 77%（8.8G 可用）；uptime 5d 17h33m
🟢 backend 近 65m ERROR/FATAL = **0**
🟢 GH：open 最新 #374 无新增；open PR 仅 #369；HEAD c5311d88；未跟踪 memory/pm-patrol-2026-12-28-0700.md
判定：全绿，内存 693M 安全但呈缓降（747→693）观察 → **静默**。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 10s→30s ⑦ 内存趋势观察

---

---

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

---

## 21:00 — Heartbeat (Mon 12-28, 21:00)
🟢 三端全绿：backend :3000/api/health 200 (13.8ms) / admin :8080 200 (5.5ms) / portal :8081 200 (0.9ms)
🟢 容器：8 Up(6d) + 5 Up(6d,healthy) + 1 Up(13h) + 1 Created + 1 Exited 4mo；0 unhealthy
🔴 内存 avail **479M**（20:04 521M → 479M，**跌破 500M 线**；18:04 663M → 4h 内 -184M）；used 3431M / 3911M，buff/cache 681M；swap 0；load 1.92/0.84/0.52（2 core ⚠️ 1min 偏高）
　└ 大户：java kafka 941M、openclaw 592M、python3 143M、npm+mcp-postgres 134M+63M ← 新出现 npm npx mcp-server-postgres 约 200M（18:04 无此进程）
🟢 磁盘 77%（8.7G 可用）；uptime 6d 2h29m
🟢 GH：open 55，最新 #374 无新增；open PR 仅 #369；HEAD b87c47d8；未跟踪 memory/pm-patrol-2026-12-28-{0700,1400,1900}.md
判定：**触发升级上报** — 按 20:04 约定 avail <500M 即上报。无 swap，若继续下滑 OOM killer 可能杀 java/openclaw。
　建议动作：① 重启/停掉 npx mcp-server-postgres（~200M 疑似泄漏，非必需）② 或重启 openclaw gateway 回收内存 ③ kafka -Xmx1G 可评估降至 768M。
Blocker 未变：capabilities=none、仅 main、allowAny=false → 无法 spawn DEV/QA/DEVOPS，需人工处置。
Needs input（累积）：① #374 schema 漂移总修授权 ② PR #369 rebase/合并/关闭 ③ spawn 策略放宽 ④ 分支清理 ⑤ #365 处置 ⑥ kafka healthcheck Timeout 7 内存 <500M 处置
