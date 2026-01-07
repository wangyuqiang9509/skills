# Skill翻译指南

本文档提供将英文Skill翻译成中文的详细指南，确保翻译质量、技术准确性和自然的中文表达。

## 翻译原则

### 1. 准确性优先
- 技术术语必须准确，不可模糊或误导
- 保持原文的技术含义和逻辑关系
- 代码示例、命令、文件路径等**必须保持原样**，不翻译

### 2. 自然流畅
- 使用地道的中文表达，避免直译造成的生硬感
- 句式结构符合中文习惯，不要过度保留英文句式
- 适当调整语序使其更符合中文阅读习惯

### 3. 专业一致
- 同一术语在整个文档中保持一致的翻译
- 参考业界通用译法，避免自创术语
- 保持专业性和权威感

### 4. 格式保持
- 保留所有markdown格式（标题、列表、代码块等）
- 保持原有的文档结构和层次
- YAML frontmatter中的字段名不翻译，但description的值需要翻译

## 翻译流程

### 第一步：理解原文
1. **完整阅读**：先完整阅读整个skill文档，理解其目的、适用场景和核心功能
2. **识别关键术语**：标记技术术语、产品名称、命令等不应翻译的内容
3. **理解上下文**：把握文档的语气、目标受众和使用场景

### 第二步：翻译YAML Frontmatter
```yaml
---
name: skill-name  # 保持不变
description: 翻译成中文，包括所有"何时使用"的信息
license: 如有则翻译
---
```

**重要**：
- `name`字段：保持英文不变
- `description`字段：完整翻译，这是skill被触发的主要机制
- 其他字段：根据内容决定是否翻译（如license可翻译）

### 第三步：翻译正文内容

#### 标题翻译
- 一级标题（#）：翻译主要概念
- 二级及以下标题：翻译，但保持简洁

示例：
```
# Creating Effective Skills → # 创建高效的Skill
## Core Principles → ## 核心原则
### Set Appropriate Degrees of Freedom → ### 设置适当的自由度
```

#### 段落翻译
- 保持段落结构不变
- 翻译时考虑整个段落的含义，不要逐句死译
- 保持原文的语气（说明性、指导性、警告性等）

#### 列表翻译
- 保持列表格式（有序、无序）
- 翻译列表项时保持平行结构
- 列表前的引导语要翻译得自然

#### 代码块和技术内容
**绝对不翻译**：
- 代码示例中的所有内容
- 命令行命令
- 文件路径和文件名
- API名称和方法名
- 配置键名
- 环境变量名
- 占位符（如`<skill-name>`）
- 正则表达式
- URL和链接

**可以翻译**：
- 代码块前后的说明文字
- 代码注释（谨慎，保持技术准确性）
- 命令输出中的提示信息（如适用）

示例：
````
使用以下命令初始化skill：

```bash
scripts/init_skill.py <skill-name> --path <output-directory>
```

该脚本会：
- 创建skill目录
- 生成SKILL.md模板
````

#### 链接和引用
- 内部文档引用：翻译说明文字，保持路径不变
  - `See [FORMS.md](FORMS.md)` → `参见 [FORMS.md](FORMS.md)`
- 如果引用的文档也被翻译，保持文件名不变，但可以更新链接文字
- 外部链接：保持URL不变，翻译链接文本

### 第四步：翻译references/和其他资源文件

如果skill包含references/、scripts/、assets/等目录：
- **references/中的.md文件**：完整翻译，遵循相同的翻译原则
- **scripts/中的脚本**：不翻译代码，但可以翻译文档字符串和注释
- **assets/中的文件**：通常不需翻译，除非是文档或模板

### 第五步：质量检查

翻译完成后，检查以下方面：

**内容准确性**：
- [ ] 所有技术术语翻译正确且一致
- [ ] 没有遗漏重要信息
- [ ] 逻辑关系清晰准确

**格式完整性**：
- [ ] Markdown格式正确（标题、列表、代码块等）
- [ ] YAML frontmatter格式正确
- [ ] 代码块、命令、路径等保持原样

**语言质量**：
- [ ] 中文表达自然流畅
- [ ] 没有英文式的生硬翻译
- [ ] 术语使用专业且一致

**功能性**：
- [ ] 文档结构清晰易懂
- [ ] 指令明确可执行
- [ ] 示例容易理解

## 常见技术术语对照表

### Skill相关术语
- Skill → Skill（保持英文）或"技能"（在解释性文本中）
- agent → AI代理 / 智能体
- context window → 上下文窗口
- token → token / 令牌
- tool → 工具
- workflow → 工作流
- procedural knowledge → 程序性知识
- domain expertise → 领域专业知识

### 文档结构术语
- frontmatter → frontmatter（保持英文）或"前置元数据"
- metadata → 元数据
- YAML → YAML（保持英文）
- Markdown → Markdown（保持英文）
- bundled resources → 捆绑资源
- reference → 参考文档 / 引用
- asset → 资源文件

### 开发术语
- script → 脚本
- template → 模板
- boilerplate → 样板代码
- API → API（保持英文）
- schema → 架构 / 模式
- endpoint → 端点
- configuration → 配置
- parameter → 参数
- variable → 变量

### 指导性术语
- best practice → 最佳实践
- guideline → 指南
- principle → 原则
- pattern → 模式
- workflow → 工作流
- step-by-step → 逐步 / 分步
- checklist → 检查清单

### 程度和限定词
- always → 始终 / 总是
- never → 绝不 / 从不
- must → 必须
- should → 应该
- may → 可以 / 可能
- required → 必需的
- optional → 可选的
- recommended → 推荐的

## 特殊注意事项

### 1. 祈使句和指令
英文skill文档通常使用祈使句（imperative mood），中文翻译时可以：
- 保持祈使语气："创建..."、"使用..."、"确保..."
- 或使用"需要..."、"应该..."等表达
- 保持指令的直接性和明确性

示例：
- "Create a new file" → "创建一个新文件"
- "Ensure all tests pass" → "确保所有测试通过"
- "Use Python 3.8+" → "使用Python 3.8或更高版本"

### 2. 示例和场景描述
在翻译"Example:"、"For instance:"等标记时：
- Example → 示例 / 例如
- For example → 例如
- For instance → 例如
- Use case → 用例 / 使用场景
- Scenario → 场景

### 3. 警告和提示
保持警告和提示的显著性：
- **Important** → **重要**
- **Note** → **注意**
- **Warning** → **警告**
- **Tip** → **提示**
- **Best practice** → **最佳实践**

### 4. 版本和兼容性信息
保持技术精确性：
- "Python 3.8+" → "Python 3.8或更高版本"
- "Node.js 14.x" → "Node.js 14.x"
- "v2.0.0" → "v2.0.0"（保持原样）

### 5. 文件名和目录结构
**绝对不翻译**：
- 文件名（如SKILL.md、README.md、setup.py）
- 目录名（如scripts/、references/、assets/）
- 文件扩展名（.md、.py、.js）

但可以翻译对这些文件的描述：
- "The SKILL.md file contains..." → "SKILL.md文件包含..."
- "Store scripts in the scripts/ directory" → "将脚本存储在scripts/目录中"

## 翻译示例

### 示例1：简单段落翻译

**原文**：
> Skills are modular, self-contained packages that extend Claude's capabilities by providing specialized knowledge, workflows, and tools.

**翻译**：
> Skill是模块化的、自包含的软件包，通过提供专业知识、工作流和工具来扩展Claude的能力。

### 示例2：包含代码的段落

**原文**：
> To create a new skill, run the following command:
> ```bash
> scripts/init_skill.py my-skill --path ./skills
> ```
> This will generate a template skill directory.

**翻译**：
> 要创建新的skill，请运行以下命令：
> ```bash
> scripts/init_skill.py my-skill --path ./skills
> ```
> 这将生成一个skill模板目录。

### 示例3：列表翻译

**原文**：
> The script will:
> - Create the skill directory
> - Generate a SKILL.md template
> - Add example files
> - Set up proper frontmatter

**翻译**：
> 该脚本将：
> - 创建skill目录
> - 生成SKILL.md模板
> - 添加示例文件
> - 设置正确的frontmatter

### 示例4：YAML Frontmatter翻译

**原文**：
```yaml
---
name: pdf-editor
description: Comprehensive PDF manipulation toolkit for extracting text and tables, creating new PDFs, merging/splitting documents, and handling forms. Use when Claude needs to fill in a PDF form or programmatically process, generate, or analyze PDF documents at scale.
---
```

**翻译**：
```yaml
---
name: pdf-editor
description: 全面的PDF处理工具包，用于提取文本和表格、创建新PDF、合并/拆分文档以及处理表单。当Claude需要填写PDF表单或以编程方式大规模处理、生成或分析PDF文档时使用。
---
```

## 质量标准

优秀的skill翻译应该：

1. **技术准确**：所有技术概念和术语翻译准确无误
2. **表达自然**：读起来像是用中文原创的文档，而不是翻译稿
3. **格式完整**：保持所有markdown格式和文档结构
4. **指令清晰**：操作步骤和指令明确易懂
5. **术语一致**：同一概念在整个文档中使用一致的译法
6. **专业规范**：使用业界标准的专业术语

## 常见错误避免

### ❌ 错误做法

1. **翻译代码或命令**
   - 错误：`创建-技能.py 我的技能 --路径 ./技能`
   - 正确：`create-skill.py my-skill --path ./skills`

2. **翻译文件名**
   - 错误：`技能.md文件`
   - 正确：`SKILL.md文件`

3. **生硬的直译**
   - 错误：`这个技能提供指导为了创建有效的技能`
   - 正确：`本skill提供创建高效skill的指导`

4. **术语不一致**
   - 错误：在文档中同时使用"工作流"、"工作流程"、"流程"指代同一概念
   - 正确：统一使用"工作流"

5. **遗漏重要信息**
   - 错误：跳过某些看似次要的说明
   - 正确：完整翻译所有内容，保持信息完整性

### ✅ 正确做法

1. 保持所有技术内容的原样
2. 使用地道的中文表达
3. 保持术语的一致性
4. 完整保留文档结构和格式
5. 翻译前理解整个上下文
6. 翻译后进行质量检查

## 总结

翻译skill是一项需要技术理解和语言功底的工作。关键是要在保持技术准确性的同时，让中文读者感觉自然流畅。记住：
- 代码和技术标识符永远不翻译
- 专业术语要准确且一致
- 中文表达要自然流畅
- 格式结构要完整保持
- 翻译后务必检查质量

