# Spec-Driven Development 规格索引 (`specs/`)

本目录用于存放仓库内所有工程实验、手写框架、中间件编排与阶段八电商项目的 **GitHub Spec Kit** 规格文档（遵循 [项目宪章](../.specify/memory/constitution.md)）。

---

## 目录命名与结构规范

为兼容 `.specify/scripts/bash/create-new-feature.sh` 自动化脚本，特性目录与 Git 分支统一采用 **`NNN-<week-or-topic>`** 格式（推荐内嵌周次或阶段标识）：

```text
specs/
├── README.md
└── NNN-<week-or-topic>/        # 示例：001-w01-perf-tuning、011-w11-mini-spring-ioc
    ├── spec.md                 # /speckit-specify 生成：阶段/周次/Issue、场景与验收标准
    ├── plan.md                 # /speckit-plan 生成：技术方案、目录设计与 Constitution Check
    ├── tasks.md                # /speckit-tasks 生成：按依赖排序的可执行任务清单
    └── checklist.md            # (可选) /speckit-checklist 生成：需求/质量核对清单
```

> [!NOTE]
> 纯学习笔记（`notes/`）、课表勾选（`schedule/`）或文档排版修正无需创建 `specs/` 目录，可直接提交；所有独立可运行代码、手写框架、`infra/` 容器编排与阶段八微服务均须先经本目录立项。

---

## 标准 SDD 执行流

1. **定义规格**：`/speckit-specify` — 结合本周课表与 Weekly Issue 编写 `spec.md`。
2. **澄清边界** *(可选)*：`/speckit-clarify` — 消除架构、端口、依赖与测试边界歧义。
3. **技术规划**：`/speckit-plan` — 确定 JDK/Maven/Docker 方案，并通过宪章 7 项 Gate 检查。
4. **任务拆解**：`/speckit-tasks` — 生成粒度适中、带验证标准的 `tasks.md`。
5. **一致性检查** *(可选)*：`/speckit-analyze` — 校验 `spec.md` / `plan.md` / `tasks.md` 是否对齐。
6. **编码与验收**：`/speckit-implement` — 落地代码与 JUnit 5 测试，同步 `notes/` 与 `closes #<week>`。

---

## 规格总索引（Spec Index）

| 编号 | 阶段 / 周次 | 关联 Issue | 规格目录 | 对应代码 / 编排路径 | 状态 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `001` | 示例（待启动：S1 / W01） | `#1` | `001-w01-perf-tuning` *(待创建)* | `labs/01-java-advanced/...` | Planned |
