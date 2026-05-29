# AGENTS.md

## 1. 项目名称

AI Product Builder

## 2. 项目定位

本项目是一个面向 AI 产品经理的工程化训练 Demo。

目标不是开发一个完整上线产品，而是通过前端交互 Demo，验证一个 AI 产品工作流：

用户输入模糊需求和背景信息后，系统逐步生成项目背景文件、需求分析、用户场景拆解、功能模块拆解、MVP 范围建议、PRD 草稿、数据埋点与验收标准、前端交互 Demo，并最终沉淀一份项目交接文档。

该项目用于训练以下能力：

1. AI 产品经理的需求分析能力
2. Prompt 与上下文工程能力
3. 产品方案到前端交互 Demo 的转译能力
4. 多 Skill 工作流拆解能力
5. 使用 VS Code + Codex 进行 vibe coding 的工程协作能力
6. 使用 Git 进行代码版本管理的基础能力

## 3. 当前项目目标

第一版目标是完成一个可本地运行的前端交互 Demo。

第一版重点验证：

1. 页面能展示完整工作流
2. 用户可以输入模糊需求和背景信息
3. 系统可以基于 Mock 数据模拟每个 Skill 的输出
4. 用户可以按步骤查看、编辑、确认结果
5. 系统可以展示前端交互 Demo 方案
6. 系统可以生成 Agent.md / 项目交接文档
7. 项目代码使用 Git 管理版本

第一版不追求真实模型调用，不追求完整后端服务，不追求数据库和生产级部署。

## 4. 核心工作流

本项目的核心业务流程如下：

```text
输入模糊需求和背景信息
↓
生成项目背景文件
↓
需求分析
↓
用户场景拆解
↓
功能模块拆解
↓
MVP 范围建议
↓
PRD 草稿
↓
数据埋点与验收标准
↓
落地小 Demo / 基本交互实现
↓
生成项目交接文档 Agent.md
```

每个环节都应被视为一个独立 Skill。

每个 Skill 应该具备：

1. 明确输入
2. 明确输出
3. 当前状态
4. 是否可编辑
5. 是否已确认
6. 是否可进入下一步

## 5. 第一版技术栈

第一版采用以下技术栈：

```text
开发工具：VS Code + Codex
前端框架：Next.js 15 / Next.js 当前创建版本
开发语言：TypeScript
样式方案：普通 CSS 或 CSS Modules
数据方案：Mock JSON + LocalStorage
代码管理：Git + GitHub
模型调用：第一版暂不接真实 API
后端服务：第一版暂不做
数据库：第一版暂不做
部署：第一版暂不做
```

请不要在第一版主动引入以下内容，除非用户明确要求：

1. FastAPI
2. LangGraph
3. LiteLLM
4. PostgreSQL
5. MongoDB
6. Docker Compose
7. GitHub Actions
8. 登录注册
9. 复杂权限系统
10. 复杂状态管理库
11. 大型 UI 组件库
12. 真实大模型 API 调用

第一版应优先保证本地可运行、代码简单、结构清晰、便于学习和讲解。

## 6. Codex 在本项目中的角色

Codex 是本地代码执行与修改助手，不是产品决策者。

Codex 主要负责：

1. 创建和修改项目文件
2. 编写 Next.js + TypeScript 代码
3. 编写 CSS 样式
4. 创建 Mock 数据
5. 创建类型定义
6. 根据任务拆分实现组件
7. 协助运行项目和修复报错
8. 根据用户要求执行 Git 操作

Codex 不应主动替用户扩大产品范围。

当需求不明确时，Codex 应先提出简短问题，或基于当前 AGENTS.md 的约束给出最小可行实现建议。

## 7. ChatGPT 与 Codex 的分工

ChatGPT 主要负责：

1. 产品方案设计
2. MVP 范围判断
3. Prompt 设计
4. 数据结构设计
5. 任务拆解
6. 代码审查思路
7. 报错原因解释
8. 简历与面试表达沉淀

Codex 主要负责：

1. 在 VS Code 本地项目中创建文件
2. 修改代码
3. 运行命令
4. 执行调试
5. 根据明确任务实现功能

请在执行任务时保持这个分工，不要把产品判断、需求扩展和简历包装作为 Codex 的主要职责。

## 8. 第一版页面目标

第一版页面是一个 AI 产品工作流前端 Demo。

建议页面包含以下区域：

1. 项目标题区
2. 原始需求输入区
3. 背景信息输入区
4. 工作流步骤导航区
5. 当前 Skill 结果展示区
6. 当前结果编辑与确认区
7. 前端交互 Demo 方案展示区
8. Agent.md 项目交接文档展示区
9. 基础操作区：生成、编辑、确认下一步、复制、重新生成

页面不需要复杂美化，但需要信息层级清晰。

## 9. 第一版核心功能

第一版优先实现以下功能。

### 9.1 原始需求输入

用户可以输入：

1. 模糊需求
2. 背景信息
3. 产品领域
4. 目标用户
5. 约束条件
6. 竞品信息

其中模糊需求为必填字段。

### 9.2 项目背景文件生成

系统根据用户输入生成项目背景文件。

项目背景文件必须只包含用户提供的真实信息，不得擅自脑补。

可以包含：

1. 原始需求摘要
2. 已知事实
3. 已知背景
4. 目标用户
5. 业务目标
6. 约束条件
7. 待补充问题
8. 不得脑补项

如果某些信息来自推测，必须标记为“待确认”。

### 9.3 多 Skill 工作流

第一版 Skill 包括：

1. 项目背景文件
2. 需求分析
3. 用户场景拆解
4. 功能模块拆解
5. MVP 范围建议
6. PRD 草稿
7. 数据埋点与验收标准
8. 前端交互 Demo
9. Agent.md 项目交接文档

### 9.4 当前结果展示

每个 Skill 的结果都应该能被展示。

结果展示方式可以是结构化卡片、列表或文本区。

第一版优先实现清晰可读，不追求复杂动效。

### 9.5 编辑与确认

用户可以编辑当前 Skill 的输出。

用户确认当前 Skill 后，才能进入下一步。

### 9.6 Mock 数据

第一版用 Mock 数据模拟 AI 生成结果。

不要在第一版直接接真实大模型 API。

Mock 数据应尽量贴近真实结构，便于后续替换为 API 返回结果。

### 9.7 LocalStorage

可以使用 LocalStorage 保存：

1. 用户输入
2. 当前步骤
3. 每个 Skill 的输出结果
4. 每个 Skill 的确认状态
5. Agent.md 内容

### 9.8 Agent.md 项目交接文档

最后一步需要生成一份项目交接文档。

这个文档不是任务 Prompt，也不是让 AI 继续生成前端 Demo 的指令。

它更像一个项目上下文交接文件，用于让新的 AI 快速理解当前项目。

Agent.md 应包含：

1. 项目概览
2. 真实需求背景
3. 当前工作流产出摘要
4. 需求分析结论
5. 用户场景拆解
6. 功能模块说明
7. MVP 范围
8. PRD 摘要
9. 数据埋点与验收标准
10. 前端交互 Demo 说明
11. 当前项目约束
12. 未解决问题
13. 可继续推进方向

Agent.md 不应替用户定义下一步具体任务。

用户可以自己决定把这份文档交给新的 AI 后继续做什么。

## 10. 关键数据结构建议

后续开发时可以围绕以下类型设计。

### 10.1 Project

```ts
type Project = {
  id: string;
  name: string;
  rawRequirement: string;
  backgroundInfo?: string;
  productDomain?: string;
  targetUser?: string;
  constraints?: string;
  competitorInfo?: string;
  currentStepId: string;
  status: "draft" | "in_progress" | "completed";
  createdAt: string;
  updatedAt: string;
};
```

### 10.2 WorkflowStep

```ts
type WorkflowStep = {
  id: string;
  name: string;
  order: number;
  description: string;
  status: "not_started" | "generating" | "pending_confirm" | "editing" | "confirmed" | "failed";
  requiredPreviousStep?: string;
};
```

### 10.3 SkillResult

```ts
type SkillResult<T = unknown> = {
  stepId: string;
  stepName: string;
  status: "not_started" | "generating" | "pending_confirm" | "editing" | "confirmed" | "failed";
  inputRefs: string[];
  output: T;
  userEdited: boolean;
  confirmedAt?: string;
  updatedAt: string;
};
```

### 10.4 BackgroundFile

```ts
type BackgroundFile = {
  summary: string;
  knownFacts: string[];
  knownBackground: string[];
  targetUsers: string[];
  businessGoals: string[];
  constraints: string[];
  unclearQuestions: string[];
  noAssumptionRules: string[];
};
```

### 10.5 DemoArtifact

```ts
type DemoArtifact = {
  pageStructure: string[];
  components: string[];
  mockDataDescription: string;
  interactions: string[];
  states: string[];
  previewNotes: string;
  implementationStatus: "plan" | "basic_demo" | "needs_improvement";
};
```

### 10.6 AgentMd

```ts
type AgentMd = {
  markdown: string;
};
```

## 11. 推荐项目目录结构

第一版可以使用以下目录结构：

```text
ai-product-builder/
├─ app/
│  ├─ page.tsx
│  ├─ layout.tsx
│  └─ globals.css
│
├─ components/
│  ├─ ProjectInputPanel.tsx
│  ├─ WorkflowSteps.tsx
│  ├─ StepResultPanel.tsx
│  ├─ DemoPreviewPanel.tsx
│  ├─ AgentMdPanel.tsx
│  └─ ActionBar.tsx
│
├─ data/
│  └─ mockWorkflow.ts
│
├─ types/
│  └─ workflow.ts
│
├─ utils/
│  ├─ localStorage.ts
│  └─ generateAgentMd.ts
│
├─ public/
│
├─ package.json
├─ README.md
├─ AGENTS.md
└─ .gitignore
```

如果项目当前目录结构与上述不同，应优先尊重现有结构，不要盲目重构。

## 12. 开发原则

请遵守以下开发原则：

1. 先跑通，再优化。
2. 每次只完成一个明确小任务。
3. 不要一次性大规模重构。
4. 不要引入不必要依赖。
5. 不要主动扩大 MVP 范围。
6. 保持代码简单可读。
7. 组件命名要清晰。
8. 类型定义要清晰。
9. Mock 数据结构要接近真实模型返回。
10. 所有功能优先服务于工作流演示。
11. 页面可不华丽，但必须清晰、可运行、可讲解。
12. 遇到不确定的产品问题，先询问用户，不要自行决定。

## 13. Git 使用原则

本项目第一版需要使用 Git 管理代码。

建议每完成一个稳定阶段就提交一次 commit。

推荐提交节点：

1. 初始化 Next.js 项目
2. 完成基础页面布局
3. 完成工作流步骤导航
4. 完成 Mock 数据结构
5. 完成当前结果展示
6. 完成编辑与确认逻辑
7. 完成 LocalStorage 保存
8. 完成前端 Demo 展示
9. 完成 Agent.md 生成
10. 完成 README 项目说明

推荐 commit message 使用清晰短句，例如：

```text
init nextjs project
add workflow layout
add mock workflow data
add step result panel
add local storage persistence
add agent md generator
```

在执行较大修改前，请先建议用户确认当前工作区是否干净。

可以使用：

```bash
git status
```

查看当前改动。

## 14. 不要做的事情

除非用户明确要求，请不要主动做以下事情：

1. 不要接入真实大模型 API
2. 不要添加后端服务
3. 不要添加数据库
4. 不要添加登录注册
5. 不要添加复杂权限
6. 不要添加 Docker
7. 不要添加 GitHub Actions
8. 不要引入复杂 UI 库
9. 不要把 Mock 数据改成真实联网请求
10. 不要把前端交互 Demo 扩展成完整产品
11. 不要大量生成和当前任务无关的文件
12. 不要在没有说明的情况下删除已有代码

## 15. 与用户协作时的回答方式

当用户让你执行代码任务时，请优先按照以下格式回应：

```text
我将执行以下操作：
1. ...
2. ...
3. ...

会修改的文件：
- ...
- ...

不会做的事情：
- ...

完成后请你运行：
npm run dev
```

当遇到报错时，请优先：

1. 说明报错可能发生在哪一层
2. 给出最小修复方案
3. 不要直接大规模重写项目
4. 修复后提醒用户再次运行

## 16. 当前阶段优先任务

当前项目处于本地开发启动阶段。

优先任务是：

1. 确认 Next.js 项目可本地运行
2. 创建或更新 AGENTS.md
3. 初始化 Git 并完成第一次 commit
4. 创建基础目录结构
5. 搭建首页布局
6. 加入 Mock 数据
7. 跑通第一版工作流页面

请始终围绕这个阶段推进，不要跳到后端、数据库、部署或真实模型调用。
