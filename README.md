<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="lennonover — AI Agent & Financial Systems Console" src="./assets/hero-light.svg" width="100%" />
  </picture>
</p>

<br/>

> **揣歪** · AI Agent / AI 全栈工程师 · 上海
> 把 Agent 做成可治理的生产系统，并用 AI Native 链路交付真实金融业务。
>
> 🔍 最近在做：[**Oryx**](https://github.com/lennonover/Oryx) — Agent 沙箱与团队控制面：三阶段容器隔离、凭据分离、租约与断点续跑。
> 🔬 同期推进：[**Meerkat**](https://github.com/lennonover/Meerkat) — Agent Eval 的可信度层：确定性评测 + 判分器自审。
>
> 📝 博客：[chuaiwai.vercel.app](https://chuaiwai.vercel.app/) · 💻 GitHub：[@lennonover](https://github.com/lennonover)

---

### ⚡ Featured Engineering · 核心工程实践

| Project | Focus | Stack |
| :--- | :--- | :--- |
| [**`Oryx`**](https://github.com/lennonover/Oryx) | AI Coding Agent 的隔离执行基座与团队控制面：build / agent / push 三阶段一次性 Docker 沙箱，凭据与出口白名单分离；SQLite 队列 + 会话租约 / fencing + checkpoint 续跑，结果以 PR 交回人类 | `TypeScript` · `Docker` · `pnpm` |
| [**`Meerkat`**](https://github.com/lennonover/Meerkat) | 面向 Agent 行为的确定性 Eval：消费 JSONL 执行事件流，按事前契约评测 action / failure / claim / cost 四维；审计判分器自身误差（假通过 / 假误杀 / 偏差方向），输出误差校准区间而非单点成功率 | `TypeScript` · `pnpm` · `CLI` |
| **资金对账处理 Agent** | 生产级资金问题分析 Agent：流式调用 → Tool Call 解析 → 调用前校验 → 工具执行 → 结果回注；Schema / 权限 / 策略三层校验与预算、幂等、熔断置于 LLM 外部，高风险操作强制人工审批 | `Java` · `Spring Boot` · `LLM` |
| **企业知识图谱与智能检索** | 前置 LLM 意图路由 + BM25 / 向量 / RRF 融合；文档级导航循环精读，答案可溯源到文件，消除全路并行 Top-K 的 25s 超时 | `RAG` · `KAG` · `Graph` |
| **AI Native 全栈研发链路** | Research–Planning–Compounding 工作流；规格 → 实现 → 回归验收，hooks 强制验证与记忆写回，AI 辅助交付占比 96%–99% | `Claude Code` · `Codex` · `React` |
| **AICR 与多 Agent 质量门禁** | 基于调用图的结构化审查与分域派发，多 Agent 并行门禁接入 CI；误报率 40% → <10%，三域金融业务 MR 覆盖 100% | `Multi-Agent` · `CI` |

---

### 🧩 Runtime Blueprint · 当前演进蓝图

```text
lennonover/
├─ [▶] Oryx · Agent Sandbox & Control Plane ── 三阶段隔离 · 租约/fencing · 断点续跑
├─ [▶] Meerkat · Agent Eval Trust Layer   ── 事件流 · 确定性契约 · 判分器自审
├─ [✓] Tool Contract & Governance        ── Schema / 权限 / 预算 / 幂等 / 熔断 / 审批
├─ [✓] Knowledge Retrieval (RAG + KAG)   ── 意图路由 · BM25+向量+RRF · 文档级精读
├─ [✓] AI-Native Delivery & AICR         ── Spec 驱动 · 多 Agent 质量门禁
└─ [ ] Distributed Backend 101           ── 高并发防线 · 分布式锁 · 最终一致性 · 对账不变式
```

---

### 🛠️ Tech Stack · 技术栈

![React](https://img.shields.io/badge/React-1e293b?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-1e293b?style=flat-square&logo=typescript&logoColor=3178C6)
![Next.js](https://img.shields.io/badge/Next.js-1e293b?style=flat-square&logo=nextdotjs&logoColor=ffffff)
![SSR](https://img.shields.io/badge/SSR-1e293b?style=flat-square&logo=vercel&logoColor=ffffff)
![pnpm](https://img.shields.io/badge/pnpm-1e293b?style=flat-square&logo=pnpm&logoColor=F69220)
![Java](https://img.shields.io/badge/Java-1e293b?style=flat-square&logo=openjdk&logoColor=ED8B00)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-1e293b?style=flat-square&logo=springboot&logoColor=6DB33F)
![Redis](https://img.shields.io/badge/Redis-1e293b?style=flat-square&logo=redis&logoColor=DC382D)
![Kafka](https://img.shields.io/badge/Kafka-1e293b?style=flat-square&logo=apachekafka&logoColor=231F20)
![Docker](https://img.shields.io/badge/Docker-1e293b?style=flat-square&logo=docker&logoColor=2496ED)
![SQLite](https://img.shields.io/badge/SQLite-1e293b?style=flat-square&logo=sqlite&logoColor=003B57)
![Claude Code](https://img.shields.io/badge/Claude%20Code-1e293b?style=flat-square&logo=claude&logoColor=D97757)

---

### 📡 Runtime Telemetry · 持续构建脉搏

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=lennonover&background=0b1120&border=1e293b&ring=38bdf8&fire=818cf8&currStreakLabel=38bdf8&sideLabels=94a3b8&currStreakNum=f8fafc&sideNums=e2e8f0&dates=64748b&stroke=1e293b&border_radius=12" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=lennonover&background=ffffff&border=e2e8f0&ring=0284c7&fire=4f46e5&currStreakLabel=0284c7&sideLabels=475569&currStreakNum=0f172a&sideNums=1e293b&dates=64748b&stroke=e2e8f0&border_radius=12" />
    <img alt="GitHub Streak Stats" src="https://streak-stats.demolab.com/?user=lennonover&background=ffffff&border=e2e8f0&ring=0284c7&fire=4f46e5&currStreakLabel=0284c7&sideLabels=475569&currStreakNum=0f172a&sideNums=1e293b&dates=64748b&stroke=e2e8f0&border_radius=12" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/lennonover/lennonover/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/lennonover/lennonover/output/github-snake.svg" />
    <img alt="GitHub Contribution Grid Snake Animation" src="https://raw.githubusercontent.com/lennonover/lennonover/output/github-snake.svg" width="100%" />
  </picture>
</p>

---

<p align="center">
  <sub>Built with ☕, TypeScript, Java &amp; Agents · 双主题自适应 · 贡献蛇由 GitHub Actions 每 12 小时自动更新</sub>
</p>
