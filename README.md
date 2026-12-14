# 你好，我是余立辉（Lihui Yu）

**云计算测试开发工程师（SDET）** —— 专注 **IaaS / SDN 云网络测试、异步状态与故障恢复验证、CI/Nightly 自动化排障、以及可工程落地的 AI 辅助测试门禁**。

---

## 我把日常测开痛点做成了哪两个可运行公开作品？

> 下面两个项目全部使用 **Python 3.10+ 标准库** 编写，**零外部依赖、`git clone` 后一条命令即可在本地跑通**，并已接入 GitHub Actions 自动测试（不含任何公司源码、内部地址或敏感数据）。

### 1. [sdet-ci-diag-toolkit](https://github.com/lihui88-A11Y/sdet-ci-diag-toolkit) — 测开高频排障与质量防呆工具箱（Public）
解决测开工程中最常见的 4 类“浪费时间”和“假通过”问题：
- **CI 首错定位（`ci_diag/`）**：防止后置步骤（如上传 JUnit 报告 502）掩盖前面真正的业务断言失败；证据不足时返回 `unknown`，拒绝瞎猜。
- **Diff 影响面与假绿检测（`change_impact/`）**：根据 `git diff` 精准映射回归范围（改文档不乱跑数据库回归），并抓出“删断言 / 加 `@skip` / 吞异常”的假绿提交。
- **异步必清理示范（`tests/test_async_fixture_cleanup.py`）**：用本地 HTTP 服务演示有界轮询与 `try...finally` 异常必清理，杜绝测试脏数据残留。
- **证据完整度报告门禁（`ui_reporter/`）**：含本地交互靶场 `/ui` 与 Playwright 探针，缺终态强制降级为 `PARTIAL` / `UNKNOWN`，不允许强写 `PASS`。
- **约束组合测试矩阵（`matrix_designer/`）**：Pairwise 两两组合覆盖 + 非法业务状态自动剪枝，压缩用例数量。

### 2. [qa-agent-workflow-portfolio](https://github.com/lihui88-A11Y/qa-agent-workflow-portfolio) — 防 AI 谎报通过的证据门禁系统（Private 预览，可按需开放）
解决用 AI 辅助跑长周期云平台测试时“上下文遗忘、只看 HTTP 202 就报成功、拿过期评审交差”的问题：
- **本地合成异步 IaaS 靶场**：模拟创建虚拟机 `202`、任务卡在 `Pending`、清理超时查实重试等 7 个正反例。
- **业务终态与哈希门禁**：校验创建/清理双侧终态，并校验评审与证据 SHA-256 指纹绑定。
- **直接入账 vs 发布授权隔离账本**：支持日常测试快速入账（`direct_recorded`），但绝不把未独立复核的记录当成可发版 `PASS`。
- **Skill 防污染治理 & 断点续跑模拟**：`governance_demo/` 演示未审批/篡改拒装，`deploy_sim/` 演示中断续跑与设备安全预检。

### 3. [chrome-translate-plugin](https://github.com/lihui88-A11Y/chrome-translate-plugin) — 轻量 Chrome MV3 划词翻译扩展（Public）
面向个人日常研发阅读英文文档的 Chrome Manifest V3 右键翻译小扩展。

---

## 核心技术方向

- **云平台与网络测试**：异步任务状态机、控制面与数据面一致性校验、硬件直通资源生命周期（分配/预留/释放）、HA 故障切换与恢复。
- **测试开发与 CI 治理**：Python（`unittest` / `pytest`）、API/Web 自动化、异常恢复与清理机制、Jenkins/GitLab CI 首错诊断。
- **AI 工程可靠性**：用结构化契约、内容摘要和确定性门禁约束 AI 输出，而不是只写 Prompt。
