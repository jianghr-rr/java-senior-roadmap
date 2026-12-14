# Java Senior Roadmap Constitution

本宪章为 `java-senior-roadmap`（33 周《高级 Java 工程师体系课 2023 版》公开学习与工程实践仓库，`2026-12-14` ～ `2027-08-01`）的最高工程与学习实践准则，统筹 8 大阶段 Milestones 与 Weekly Issues `#1`–`#33` 的规范落地。

## Core Principles

### I. 仓库定位与目录边界

`schedule/` 仅存放 33 周总课表（`schedule/java_study_schedule.md`）与每日进度勾选；`notes/01-java-advanced/` ～ `notes/08-ecommerce-project/` 仅存放各阶段源码剖析、架构图、排错记录与复盘笔记。阶段一～七所有可运行实验与手写框架统一按阶段组织在独立的代码目录 `labs/01-...` ～ `labs/07-...` 中，中间件编排独立于 `infra/<stack>/`，阶段八分布式电商实战项目独立成子工程 `projects/ecommerce/`，严禁笔记与代码混杂。各实验子工程 MUST 保持独立可编译运行，禁止跨阶段强耦合。

**Rationale**: 清晰的目录边界保证公开仓库具备良好的长期可读性，同时避免早期单个实验的依赖或环境调整拖垮后续阶段工程构建。

### II. Spec 驱动实践

凡是涉及手写框架（**RPC / Tomcat / Spring IoC / SpringMVC / MyBatis** 及自定义 Starter）、核心中间件实战工程（`infra/` 与阶段二/四/五/六/七实操）、或阶段八电商模块（`projects/ecommerce/`）开发，MUST 严格按照 `spec.md → plan.md → tasks.md → implement` 流程推进，规格产物统一沉淀在 `specs/NNN-<short-name>/` 下；每个模块 MUST 在规格与模块文档中明确**可量化的验收标准**与**可复现运行步骤**。纯学习笔记更新（`notes/`）、课表勾选（`schedule/`）或文档排版纠错允许轻量直出，不强加 SDD 流程负担。

**Rationale**: 分层 SDD 既能防止在复杂手写框架与微服务拆解中“边写边散”，又避免为纯笔记整理制造冗余文档。

### III. 代码与验证门槛

所有 Java 实验代码 MUST 可独立编译运行：默认以 **JDK 17**、UTF-8 编码与 Maven（显式锁定依赖版本、禁止无约束动态版本）为基线；若特定源码调试确需 JDK 8，MUST 在 `spec.md` 与模块 `README.md` 显式声明。手写框架核心模块 MUST NOT 引入目标框架本身作“套壳捷径”（仅允许 JDK 标准库与 `plan.md` 声明的最小基础工具库）。核心逻辑——尤其是**自定义类加载器、手写框架（RPC/Tomcat/IoC/MVC/MyBatis）、并发/锁实验、秒杀扣减**——MUST 附带最小可验证测试用例（推荐 JUnit 5）或可复现验证脚本，且验收前本地全部执行通过；压测/调优/排查类任务 MUST 留存可复现命令与优化前后量化指标对比。涉及中间件的实验 MUST 优先通过 `infra/<stack>/docker-compose.yml` 容器化编排（固定镜像版本、端口映射、内存限制、健康检查与 `docker compose down -v` 清理指令），保证环境可复现且不耗尽本机内存。

**Rationale**: 只有可独立编译、可测试验证、可容器复现的工程资产，才能真正沉淀为可展示、可复盘的能力证据。

### IV. GitHub 进度联动

每个 `specs/NNN-<short-name>/spec.md` 与对应任务清单 MUST 在头部显式标明所属**阶段（`S1`–`S8`）**、**学习周（`W01`–`W33`）**与 **GitHub Weekly Issue 编号（`#<week>`）**。代码与文档提交遵循 Conventional Commits（`type(scope): subject`），分支与目录命名兼容 `.specify/scripts/bash/` 的 `NNN-<short-name>` 规范。模块或周任务验收通过后，MUST 通过 commit（如 `closes #<week>`）或 PR 关联并关闭对应 Weekly Issue（`#1`–`#33`）以推进 Milestone 进度，同时 MUST 同步更新对应阶段的 `notes/0x-.../README.md`（补全完成日期、反链 `specs/` 与代码路径、勾选完成项；阶段收官时同步更新根 `README.md` 看板）。

**Rationale**: 将规格文档、代码提交、笔记索引与 GitHub Issues/Milestones 绑定，使 33 周学习路线具备可追溯的闭环证据链。

### V. 公开仓库安全规范

本仓库为 GitHub Public 公开仓库（`jianghr-rr/java-senior-roadmap`），MUST NOT 提交任何真实账号密码、API Key/AKSK、Token、私钥证书、内网配置/内网 IP 或**带个人隐私信息的课程链接/个人数据**。所有环境变量与敏感配置 MUST 统一使用脱敏占位文件 `.env.example`，真实 `.env`、容器数据卷（`data/`、`volumes/`、`logs/`）及大体积诊断/压测产物（`*.hprof`、`*.jfr`、`*.jtl`）一律通过 `.gitignore` 排除。严禁直接上传极客时间原版受版权保护的 PDF/PPT/视频/未经消化的原始课件包，所有笔记与代码 MUST 为个人消化后的原创总结、结构化架构图或独立重构实现。

**Rationale**: 从第一天起守住公开仓库的凭据脱敏、隐私保护与版权边界，杜绝事后清理 Git 历史的高风险返工。

## 技术基线与目录契约

| 顶层目录 | 职责定位 | 核心约束 |
| :--- | :--- | :--- |
| `schedule/` | 33 周 231 天每日学习课表 | 仅维护进度勾选与微调，不存放代码或规格文档 |
| `notes/` | 8 大阶段源码剖析、架构图与复盘 | `notes/0x-.../README.md` MUST 反链 `specs/` 与代码路径 |
| `specs/` | Spec Kit 特性规格目录（`NNN-<short-name>/`） | 存放 `spec.md`、`plan.md`、`tasks.md` 及可选 `checklist.md` |
| `labs/` | 阶段一～七独立实验与手写框架（`01-...` ～ `07-...`） | 默认 JDK 17 + Maven，子工程独立可编译、测试与运行 |
| `infra/` | 中间件按需容器编排栈（`infra/<stack>/`） | 含 `docker-compose.yml`、`.env.example`、`README.md`，不入库数据卷 |
| `projects/` | 阶段八分布式电商实战（`projects/ecommerce/`） | 多模块 Maven 微服务工程，遵循 SDD 逐模块迭代验收 |

## SDD 执行流与宪章门禁

仓库已配置 GitHub Spec Kit（兼容 Antigravity `.agents/skills/` 与 Claude Code `.claude/skills/`）：

1. `/speckit-specify` — 编写 `specs/NNN-<short-name>/spec.md`（标明阶段、周次、Issue `#<week>`、场景与可量化验收标准）；
2. `/speckit-clarify` *(可选)* — 澄清架构边界、端口分配、并发/事务语义或测试方案；
3. `/speckit-plan` — 结合本宪章生成 `plan.md`（技术选型、模块结构、容器编排、验证路径）并完成下方 **Constitution Check Gate**；
4. `/speckit-checklist` *(可选)* — 生成需求与质量核对清单；
5. `/speckit-tasks` — 拆解为按依赖排序的可执行任务清单 `tasks.md`；
6. `/speckit-analyze` *(可选)* — 校验 `spec.md` / `plan.md` / `tasks.md` 跨文档一致性；
7. `/speckit-implement` — 落地代码、最小可验证测试/复现脚本与 `README.md`，通过后同步更新 `notes/` 并以 commit/PR 关联 `closes #<week>`。

**Constitution Check Gate（`/speckit-plan` 必检门禁）**：

- [ ] **C1（目录边界）**：笔记、规格、实验代码（`labs/0x-.../`）、容器编排（`infra/<stack>/`）与阶段八工程（`projects/ecommerce/`）严格分离，阶段一～七保持独立可构建。
- [ ] **C2（Spec 驱动）**：手写框架、中间件实战或电商模块已具备 `spec.md`，且含清晰验收标准与可复现运行步骤。
- [ ] **C3（代码与验证）**：已锁定 JDK（默认 17）/Maven 依赖，核心逻辑（类加载器/手写框架/并发锁/秒杀扣减）已规划最小可验证测试或复现脚本；中间件已优先采用容器化编排。
- [ ] **C4（GitHub 联动）**：已标明学习周（`W01`–`W33`）与 Issue（`#<week>`），并规划验收后关联 commit/PR 及同步更新 `notes/0x-.../README.md`。
- [ ] **C5（公开安全）**：无硬编码真实账号密码、API Key、内网配置或隐私课程链接/数据，敏感配置统一走 `.env.example`。

## Governance

- **宪章效力**：本宪章优于具体特性的临时约定，所有纳入 SDD 范围的实验、手写框架、容器编排与阶段八工程均 MUST 遵循；若确需例外（如特定源码实验需使用 JDK 8），MUST 在对应 `plan.md` 的 `Complexity Tracking` 表格中显式记录理由。
- **修订与版本规则**：采用语义化版本号（`MAJOR.MINOR.PATCH`）：`MAJOR` 表示破坏性目录调整或核心原则移除/重定义；`MINOR` 表示新增/整合原则或实质性扩展门禁要求；`PATCH` 表示文字澄清、示例补充或纠错。所有修订须通过 `/speckit-constitution` 更新本文档并同步刷新 `Last Amended` 日期。
- **合规自查**：在 `/speckit-plan`、`/speckit-analyze` 及每个阶段 Milestone 收官前，对照本宪章核验目录结构、测试证据、公开脱敏与 Weekly Issue 联动状态。

**Version**: 1.1.0 | **Ratified**: 2026-12-14 | **Last Amended**: 2026-12-14
