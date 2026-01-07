---
name: prompt-optimizer
description: Claude Code的提示工程框架。将模糊请求转换为精确的TCRO结构化提示。当需要：为代码生成编写提示、改进未获得预期结果的提示、构建多步骤工作流、调试模式偏移时使用。触发词：optimize prompt, improve prompt, create prompt, prompt engineering, TCRO, prompt template, better prompt。
---

# 提示优化器

使用TCRO结构将模糊请求转换为精确、可操作的提示。

**模板：**应用结构或按任务类型选择模板时，请参见 @.claude/skills/prompt-optimizer/references/templates.md。

## 流程

**识别 → 结构化 → 增强 → 验证**

## 第1步：识别模式

确定单一模式（混合使用会降低质量15-30%）：

| 模式 | 意图 | 指示词 |
|------|--------|------------|
| Build | 创建新的 | "implement", "create", "add" |
| Debug | 修复问题 | "fix", "error", "broken" |
| Refactor | 改进现有 | "improve", "optimize", "clean" |
| Learn | 理解 | "explain", "how does", "why" |

**规则：**一个提示 = 一个模式。如有混合则拆分。

## 第2步：应用TCRO结构

将任何提示转换为：

```
Task: [祈使动词 + 具体目标]
Context: [系统、依赖关系、为什么需要]
Requirements:
1. [功能需求]
2. [技术约束]
3. [质量标准]
4. [边界情况]
Output: [期望的确切格式]
```

根据任务类型从 @.claude/skills/prompt-optimizer/references/templates.md 中选择特定模板。

## 第3步：增强

### 添加负面约束
```
DO NOT use deprecated APIs
AVOID complexity > O(n²)
NEVER expose secrets in logs
```

### 添加阶段分离
用于超过500行或需要架构决策的任务：
```
Phase 1: Analyze current implementation
Phase 2: Create detailed plan
Phase 3: Implement according to plan
Phase 4: Verify and test
```

### 指定指标
用具体值替换模糊术语：
- "fast" → "<100ms for 1000 records"
- "scalable" → "handle 10K concurrent users"
- "secure" → "OWASP Top 10 compliant"

## 第4步：验证

交付前检查：

- [ ] 单一模式（非混合目标）
- [ ] 祈使动词开头Task
- [ ] 可衡量需求（无"good", "nice"等模糊词）
- [ ] 指定技术栈
- [ ] 输出格式明确
- [ ] 约束条件明确

## 决策规则

### 模板选择

| 任务类型 | 模板 |
|-----------|----------|
| 新功能 | Feature Development |
| API工作 | API Endpoint |
| UI工作 | React Component |
| 错误修复 | Debugging |
| 慢代码 | Performance |
| 测试 | Testing |
| 代码清理 | Refactoring |
| 大范围（>500 LOC） | Multi-Phase |

### 复杂度升级

- 简单任务 → 基础TCRO
- 多重关注点 → 添加约束
- 大范围 → 多阶段模板
- 架构决策 → 第1阶段 = 仅分析

## 示例

### 优化前
"Create a login form that works well"

### 优化后
```
Task: Implement React login form with email/password authentication.
Context: Next.js 14 App Router, part of auth flow.
Requirements:
1. Email validation (RFC 5322)
2. Password min 8 chars with complexity
3. Inline validation errors
4. Loading/error/success states
5. Tailwind CSS, responsive
Output: TypeScript component with ARIA labels
```

## 使用方法

优化提示时：

1. 识别模式和复杂度
2. 从参考文档中选择模板
3. 应用TCRO结构
4. 添加约束和上下文
5. 根据检查清单验证
6. 解释关键改进