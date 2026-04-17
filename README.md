<h1 align="center">🏗️ Architect.md</h1>

<p align="center">
  <strong>AI 不会毁掉你的代码，但“不加约束的 AI”会。</strong>
</p>

AI 编程助手（Cursor, Claude Code, Windsurf 等）是极致的“实用主义者”。为了完成任务，它们会毫不犹豫地写出 500 行的单体文件、混乱的耦合逻辑和面条式的代码。

`Architect.md` 融合了架构设计的严谨性以及类似 Andrej Karpathy 等人总结的最新 LLM 编程防坑指南，是一套严苛的**行为契约**。它不是在教 AI “如何写代码”，而是在高标准定义 **“什么样的架构与代码结构才被允许保留”**。

## 🧠 核心原则 (The Protocol)

基于最新的大模型实践迭代，守护协议提炼了以下7大核心准则（详见源码）：

1. **Think Before Coding (编码前先思考)**：必须主动确认假设，展现权衡，杜绝默默做出错误决断。
2. **Simplicity First (简单至上)**：用最少的代码解决问题，拒绝任何推测性开发或过度抽象。
3. **Surgical Changes (外科手术式修改)**：精准定位修改，不主动“优化”无关代码，且必须清理自己产生的垃圾废弃代码。
4. **Goal-Driven Execution (目标驱动执行)**：强制作出多步计划可验证预期，完成独立的反思与重构闭环。
5. **The Pre-Flight Diagram (预检蓝图)**：禁止复杂逻辑直接输出代码。对于涉及跨文件的需求，必须先绘制 `Mermaid` 架构图。
6. **The 150-Line Enforcement (150行软/硬约束)**：单文件超出阈值必须强制停止并执行组件和逻辑拆分策略。
7. **Dependency Sanity Check (依赖合理性校验)**：严控视图层/高层对逻辑层/下层的单向依赖，禁止视图与复杂业务逻辑耦合与循环依赖。

## 🚀 如何使用 (How to use)

### 姿势 A：全局系统级约束 (强烈推荐)

将项目中 `skills/architect.md` 的内容通读后并提取，或完整复制到你所使用的 AI 开发工具配置中：
* **Cursor**: `设置` -> `General` -> `Rules for AI`
* **Windsurf**: 写入系统或当前工作区的 `.windsurfrules` 
* **Claude Code**: 写入当前工作区的 `.clauderules`
* **Superpowers AI 等系统 Agent**: 作为 System Prompt 或 Skill 载入配置

### 姿势 B：项目级即席指令

将 `skills/architect.md` 文件放在你的项目根目录或文档目录，并在向 AI 分配任务时增加一句前置限定词：
> *“在编写代码前请仔细阅读并严格遵循项目中 `skills/architect.md` 的协议，现在帮我重构这个模块功能...”*

## 🤝 贡献参与

非常欢迎大家提交 Pull Request，补充或分享您在日常大模型结对编程中总结出的、能够有效防止模型产生“技术债”的通用准则！
