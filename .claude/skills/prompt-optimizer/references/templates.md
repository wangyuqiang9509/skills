# 提示模板

Claude Code的即用模板。替换[方括号]占位符。

## 核心TCRO模板

```
Task: [动作动词 + 具体目标]
Context: [适用位置，为什么需要]
Requirements:
1. [主要功能需求]
2. [技术约束或模式]
3. [质量标准或性能目标]
4. [边界情况或错误处理]
Output: [确切格式 - 语言、结构、附加内容]
```

## 功能开发

### 基础功能
```
Task: Implement [FEATURE] in [LOCATION].
Context: Adding to [MODULE] to enable [PURPOSE].
Requirements:
1. [核心功能]
2. Follow patterns in [EXAMPLE FILE]
3. Error handling for [SCENARIOS]
4. Integrate with [EXISTING SYSTEM]
Output: [LANGUAGE] with [tests/docs/types]
```

### API端点
```
Task: Create [METHOD] endpoint at [PATH].
Context: Part of [SERVICE] API, called by [CONSUMER].
Request: {field: type}
Response: {success: format, error: format}
Requirements:
1. Validate [FIELDS]
2. Check [AUTH TYPE]
3. Return [STATUS CODES]
4. Log [EVENTS]
Output: [FRAMEWORK] implementation with error handling
```

### React组件
```
Task: Create [COMPONENT] for [PURPOSE].
Context: Used in [PARENT] as part of [FEATURE].
Props: {propName: type - description}
Requirements:
1. Handle [INTERACTIONS]
2. Loading/error/empty states
3. Responsive: [BREAKPOINTS]
4. A11y: [ARIA/keyboard/focus]
Output: TypeScript with [STYLING]
```

## 调试

### 带错误信息
```
Task: Fix error in [LOCATION].
Context: Fails when [CONDITION] during [OPERATION].
Error: "[EXACT MESSAGE]"
Stack: [KEY LINES]
Requirements:
1. Find root cause
2. Fix without breaking [DEPENDENCIES]
3. Add guards to prevent recurrence
4. Preserve [EXISTING BEHAVIOR]
Output: Fixed code with explanation
```

### 性能问题
```
Task: Optimize [FUNCTION/QUERY] performance.
Context: Currently [TIME] for [SIZE]. Target: <[TARGET].
Bottleneck: [SUSPECTED]
Requirements:
1. Profile actual bottleneck
2. Maintain functionality
3. Document approach
4. Add performance tests
Output: Optimized code with before/after metrics
```

## 测试

### 单元测试
```
Task: Write tests for [FUNCTION] in [FILE].
Context: [PURPOSE OF CODE]
Requirements:
1. Happy path: [SCENARIO]
2. Edge cases: [LIST]
3. Error conditions: [LIST]
4. Coverage: [PERCENTAGE]
Framework: [JEST/PYTEST/etc]
Output: Complete test file with descriptive names
```

## 重构

### 代码清理
```
Task: Refactor [FILE] for [readability/performance/maintainability].
Context: Current issues: [PROBLEMS].
Requirements:
1. Maintain API compatibility
2. Improve [ASPECTS]
3. All tests must pass
4. Follow [STYLE GUIDE]
Output: Refactored code with change summary
```

## 多阶段（复杂任务）

用于超过500行代码或架构决策：

```
=== PHASE 1: ANALYZE ===
Task: Analyze [SYSTEM] implementation.
Focus: Architecture, patterns, dependencies.
Output: Summary of findings.

=== PHASE 2: DESIGN ===
Task: Design solution for [REQUIREMENT].
Constraints: [LIMITS]
Output: Detailed plan with trade-offs.

=== PHASE 3: IMPLEMENT ===
Task: Build according to approved design.
Priority: [CRITICAL PATH]
Output: Working implementation.

=== PHASE 4: VERIFY ===
Task: Test and document solution.
Output: Tests passing, docs complete.
```

## 约束模式

### 负面约束
```
DO NOT use [DEPRECATED]
AVOID [ANTI-PATTERN]
NEVER [SECURITY RISK]
MUST [REQUIREMENT]
ENSURE [STANDARD]
```

### 输出规范
```
Output: Python 3.11+ with type hints
Output: React + Tailwind CSS
Output: SQL optimized for PostgreSQL 15
Output: Working code only, no explanations
Output: Code with inline comments
```

### 上下文模式
```
Context: E-commerce checkout flow
Context: Microservice, 10K req/sec
Context: Legacy migration, backwards compatible
Context: MVP, prioritize speed
Context: Financial system, audit trail required
```

## 组合模板

用于综合解决方案的堆叠：

```
[Bug Fix Template]
+ "Also write regression tests"
+ "Update documentation"
= Complete fix with tests and docs
```