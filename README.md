# 高级 Java 工程师体系课 2023 版 · 33 周系统学习计划

> **课程来源**：极客时间 [高级 Java 工程师体系课 2023 版](https://u.geekbang.org/lesson/551)
> **学习周期**：`2026-12-14` ～ `2027-08-01`（共 33 周 · 231 天）
> **投入节奏**：每周 `10.5 – 12h`（工作日 `1–1.5h/天` + 周末 `2.5h/天`）
> **进度追踪**：[📋 完整 33 周每日课表](schedule/java_study_schedule.md) ｜ [🎯 Milestones (8 大阶段)](https://github.com/jianghr-rr/java-senior-roadmap/milestones) ｜ [✅ Weekly Issues (W01–W33)](https://github.com/jianghr-rr/java-senior-roadmap/issues) ｜ [📝 学习笔记目录](notes/README.md)

---

## 学习路线图

```mermaid
flowchart LR
    S1["阶段一：Java进阶必备 (W01-W06前半 · 刘亚雄)"] --> S2["阶段二：海量数据存储 (W06后半-W10 · 刘亚雄)"]
    S2 --> S3["阶段三：开发框架源码 (W11-W15 · 李振东)"]
    S3 --> S4["阶段四：缓存与搜索 (W16-W18 · 史亚风)"]
    S4 --> S5["阶段五：微服务前沿 (W19-W22前半 · 何辉)"]
    S5 --> S6["阶段六：消息队列 (W22后半-W26前半 · 何辉)"]
    S6 --> S7["阶段七：CI/CD与容器化 (W26后半-W28 · 张实秋)"]
    S7 --> S8["阶段八：电商项目实战 (W29-W33 · 知一)"]
```

---

## 八大阶段总看板

| 阶段 | 核心专题 | 讲师 | 课表周次 | 日期区间 | 笔记目录 | GitHub Milestone | 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **一** | Java 进阶必备技术栈（性能优化 / JVM / 并发 / 网络） | 刘亚雄 | W01 – W06 前半 | 2026-12-14 ~ 2027-01-24 | [01-java-advanced](notes/01-java-advanced/README.md) | [Milestone 1](https://github.com/jianghr-rr/java-senior-roadmap/milestone/1) | [ ] |
| **二** | 海量数据存储专题（MySQL 进阶 / 分库分表 / MongoDB / FastDFS） | 刘亚雄 | W06 后半 – W10 | 2027-01-25 ~ 2027-02-21 | [02-storage](notes/02-storage/README.md) | [Milestone 2](https://github.com/jianghr-rr/java-senior-roadmap/milestone/2) | [ ] |
| **三** | 常用开发框架解读（Spring / MVC / Boot / MyBatis / Tomcat / Nginx） | 李振东 | W11 – W15 | 2027-02-22 ~ 2027-03-28 | [03-frameworks](notes/03-frameworks/README.md) | [Milestone 3](https://github.com/jianghr-rr/java-senior-roadmap/milestone/3) | [ ] |
| **四** | 分布式缓存 & 搜索专题（Elasticsearch / Redis） | 史亚风 | W16 – W18 | 2027-03-29 ~ 2027-04-18 | [04-cache-search](notes/04-cache-search/README.md) | [Milestone 4](https://github.com/jianghr-rr/java-senior-roadmap/milestone/4) | [ ] |
| **五** | 微服务前沿技术栈专题（SCA / Nacos / Feign / Gateway / Sentinel / Dubbo） | 何辉 | W19 – W22 前半 | 2027-04-19 ~ 2027-05-16 | [05-microservices](notes/05-microservices/README.md) | [Milestone 5](https://github.com/jianghr-rr/java-senior-roadmap/milestone/5) | [ ] |
| **六** | 消息队列专题（RocketMQ / Kafka） | 何辉 | W22 后半 – W26 前半 | 2027-05-17 ~ 2027-06-06 | [06-mq](notes/06-mq/README.md) | [Milestone 6](https://github.com/jianghr-rr/java-senior-roadmap/milestone/6) | [ ] |
| **七** | 持续集成与容器化专题（Jenkins / Docker / Kubernetes） | 张实秋 | W26 后半 – W28 | 2027-06-07 ~ 2027-06-27 | [07-devops](notes/07-devops/README.md) | [Milestone 7](https://github.com/jianghr-rr/java-senior-roadmap/milestone/7) | [ ] |
| **八** | 互联网电商项目实战（需求 / 架构 / 核心模块 / 秒杀与部署） | 知一 | W29 – W33 | 2027-06-28 ~ 2027-08-01 | [08-ecommerce-project](notes/08-ecommerce-project/README.md) | [Milestone 8](https://github.com/jianghr-rr/java-senior-roadmap/milestone/8) | [ ] |

---

## 仓库目录结构

```text
java-senior-roadmap/
├── README.md                        # 8 大阶段总看板、打卡与 SDD 工作流指南
├── schedule/
│   └── java_study_schedule.md       # 33 周完整每日打卡课表（含 231 天细化安排）
├── notes/                           # 按 8 大阶段沉淀源码剖析、架构图与实操复盘
│   ├── README.md
│   ├── 01-java-advanced/README.md
│   ├── 02-storage/README.md
│   ├── 03-frameworks/README.md
│   ├── 04-cache-search/README.md
│   ├── 05-microservices/README.md
│   ├── 06-mq/README.md
│   ├── 07-devops/README.md
│   └── 08-ecommerce-project/README.md
├── .specify/                        # GitHub Spec Kit 基础设施、模板与项目宪章
│   └── memory/constitution.md       # 本仓库工程规范与 SDD 宪章
├── .agents/skills/                  # Antigravity Spec Kit 技能集（/speckit-*）
├── .claude/skills/                  # Claude Code Spec Kit 技能集（/speckit-*）
├── specs/                           # 特性规格目录（NNN-<week-or-topic>/）
│   └── README.md                    # SDD 规格索引与命名说明
├── labs/                            # (按阶段随做随建) 阶段一～七实验工程与手写框架
├── infra/                           # (按需编排) 中间件 Docker Compose 栈
└── projects/ecommerce/              # (阶段八创建) 仿淘宝分布式电商实战工程
```

---

## Spec-Driven Development（Spec Kit）工作流

本项目引入 **GitHub Spec Kit** 规范工程代码、手写框架、容器编排与阶段八项目实战（详见 [项目宪章](.specify/memory/constitution.md) 与 [规格索引](specs/README.md)）：

- **分级适用**：独立实验工程、手写框架（IoC/MVC/MyBatis/Tomcat）、`infra/` 容器编排与 `projects/ecommerce/` 微服务走完整 `Constitution → Specify → Plan → Tasks → Implement` 流程；纯学习笔记（`notes/`）与课表打卡（`schedule/`）可直接提交。
- **常用命令**：
  1. `/speckit-specify` — 在 `specs/NNN-<short-name>/` 生成关联阶段、周次与 Weekly Issue 的 `spec.md`
  2. `/speckit-clarify` *(可选)* — 澄清架构、端口与边界条件
  3. `/speckit-plan` — 制定技术方案并通过宪章 7 项 Gate 检查
  4. `/speckit-tasks` — 拆解可执行任务清单 `tasks.md`
  5. `/speckit-implement` — 落地代码、JUnit 5 测试与可复现验证，同步更新 `notes/`

---

## 每周打卡与提交工作流

1. **每日打卡**：在 [Issues](https://github.com/jianghr-rr/java-senior-roadmap/issues) 中打开本周对应的 Weekly Issue（`#1` = `W01` ～ `#33` = `W33`），完成当天任务后勾选对应复选框。
2. **沉淀笔记与代码**：将本周核心原理总结、架构图或调试笔记写入对应阶段的 `notes/0x-.../` 目录中。
3. **提交关单**：周末完成本周全部任务后，通过 commit 自动关闭对应的 Weekly Issue，同步推进 Milestone 进度条：
   ```bash
   git add .
   git commit -m "docs(w01): complete performance tuning notes & lab, closes #1"
   git push origin main
   ```
