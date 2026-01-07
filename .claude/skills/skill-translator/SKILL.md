---
name: skill-translator
description: 将英文Skill文档翻译成高质量的中文版本。用于翻译SKILL.md文件、references文档以及其他skill相关内容。提供专业的技术翻译指导，确保术语准确、表达自然、格式完整。当用户需要：(1) 将英文skill翻译成中文，(2) 本地化skill文档，(3) 创建skill的中文版本时使用。
---

# Skill Translator

本skill提供将英文skill文档翻译成高质量中文版本的专业指导。

## 概述

Skill Translator帮助你创建skill的中文版本，确保：
- **技术准确**：所有技术术语和概念翻译准确
- **表达自然**：使用地道的中文，避免生硬的直译
- **格式完整**：保持所有markdown格式和文档结构
- **专业一致**：术语翻译统一，符合业界标准

## 核心原则

### 不翻译的内容

**绝对保持原样**：
- 所有代码示例和代码块内容
- 命令行命令（如`python script.py`）
- 文件名和目录名（如`SKILL.md`、`scripts/`）
- 文件路径（如`./assets/template.html`）
- YAML frontmatter中的字段名（如`name:`、`description:`）
- API名称、方法名、变量名
- 技术标识符和占位符（如`<skill-name>`）
- URL和链接地址
- 版本号（如`v2.0.0`、`Python 3.8+`）

### 需要翻译的内容

- YAML frontmatter中的`description`字段的值
- 所有正文文字（段落、列表、说明）
- 标题和小标题
- 表格中的文字内容
- 链接的显示文字（URL保持不变）
- 说明性注释和警告文字

## 翻译工作流

### 第1步：阅读并理解原文

在开始翻译前：

1. **完整阅读SKILL.md**：理解skill的目的、功能和使用场景
2. **查看bundled resources**：了解是否有`references/`、`scripts/`、`assets/`等需要翻译
3. **识别技术术语**：标记关键术语，确保理解其含义
4. **理解文档结构**：把握整体层次和逻辑关系

### 第2步：翻译YAML Frontmatter

YAML frontmatter是skill被触发的关键，需要特别注意：

```yaml
---
name: skill-name        # 保持英文不变
description: 这里翻译成中文，包括所有"何时使用"的信息
---
```

**description翻译要点**：
- 完整翻译所有内容，这是触发skill的主要机制
- 保持description的完整性，包括所有使用场景
- 使用清晰、专业的中文表达
- 列举的使用场景（如"when to use"）必须完整翻译

**示例**：

原文：
```yaml
description: Comprehensive PDF manipulation toolkit for extracting text and tables, creating new PDFs, merging/splitting documents, and handling forms. Use when Claude needs to fill in a PDF form or programmatically process, generate, or analyze PDF documents at scale.
```

译文：
```yaml
description: 全面的PDF处理工具包，用于提取文本和表格、创建新PDF、合并/拆分文档以及处理表单。当Claude需要填写PDF表单或以编程方式大规模处理、生成或分析PDF文档时使用。
```

### 第3步：翻译正文内容

#### 标题翻译

保持标题层级不变，翻译标题文字：

```markdown
# Creating Effective Skills → # 创建高效的Skill
## Core Principles → ## 核心原则
### When to Use This Skill → ### 何时使用本Skill
```

#### 段落翻译

**原则**：
- 理解整个段落的含义，而不是逐句死译
- 使用符合中文习惯的句式结构
- 保持原文的语气和风格（说明、指导、警告等）
- 适当调整语序使其更自然

**示例**：

原文：
> Skills are modular, self-contained packages that extend Claude's capabilities by providing specialized knowledge, workflows, and tools.

译文：
> Skill是模块化的、自包含的软件包，通过提供专业知识、工作流和工具来扩展Claude的能力。

#### 列表翻译

保持列表格式（有序/无序），翻译列表项：

**原文**：
```markdown
The script will:
- Create the skill directory
- Generate a SKILL.md template
- Add example files
```

**译文**：
```markdown
该脚本将：
- 创建skill目录
- 生成SKILL.md模板
- 添加示例文件
```

#### 代码块处理

**关键规则**：代码块内容保持100%原样，只翻译前后的说明文字。

**原文**：
````markdown
To initialize a skill, run:

```bash
scripts/init_skill.py <skill-name> --path <output-directory>
```

This creates a template directory.
````

**译文**：
````markdown
要初始化skill，请运行：

```bash
scripts/init_skill.py <skill-name> --path <output-directory>
```

这将创建一个模板目录。
````

#### 表格翻译

翻译表格内容，保持表格结构：

**原文**：
```markdown
| Feature | Description |
|---------|-------------|
| Scripts | Executable code |
| Assets  | Output files |
```

**译文**：
```markdown
| 功能 | 描述 |
|------|------|
| Scripts | 可执行代码 |
| Assets  | 输出文件 |
```

#### 链接和引用

翻译链接显示文字，保持URL和文件路径不变：

**原文**：
```markdown
For more details, see [REFERENCE.md](references/REFERENCE.md).
```

**译文**：
```markdown
更多详情请参见 [REFERENCE.md](references/REFERENCE.md)。
```

### 第4步：翻译Bundled Resources

如果skill包含`references/`、`scripts/`、`assets/`等目录：

#### references/目录
- **完整翻译**所有`.md`文档
- 遵循相同的翻译原则
- 保持文件名不变（用中文创建新文件或替换原文件）

#### scripts/目录
- **不翻译**Python/Bash等脚本代码
- 可以翻译文档字符串（docstrings）和注释，但需谨慎
- 保持所有变量名、函数名、命令等原样

#### assets/目录
- 通常不需要翻译
- 如包含文档模板，根据需要翻译模板中的文字

### 第5步：质量检查

翻译完成后，进行全面检查：

**内容检查**：
- [ ] 所有段落都已翻译，没有遗漏
- [ ] 技术术语翻译准确且一致
- [ ] 逻辑关系清晰，没有歧义

**格式检查**：
- [ ] Markdown格式完整（标题、列表、代码块）
- [ ] YAML frontmatter格式正确
- [ ] 代码、命令、路径保持原样
- [ ] 链接正常工作

**语言检查**：
- [ ] 中文表达自然流畅，没有英文式表达
- [ ] 专业术语使用规范
- [ ] 同一概念的译法保持一致

## 详细翻译指南

本skill包含详细的翻译指南，涵盖：
- 翻译原则和流程
- 常见技术术语对照表
- 特殊情况处理方法
- 翻译示例和质量标准
- 常见错误及避免方法

**查看完整指南**：参见 [translation-guidelines.md](references/translation-guidelines.md)

该指南提供：
- **术语对照表**：Skill相关、文档结构、开发术语等常用词汇
- **翻译示例**：实际的翻译前后对比
- **质量标准**：优秀翻译应达到的标准
- **常见错误**：需要避免的典型问题

## 常用术语快速参考

### Skill体系
- Skill → Skill（保持）或"技能"
- bundled resources → 捆绑资源
- frontmatter → frontmatter（保持）
- context window → 上下文窗口
- token → token / 令牌

### 文档结构
- reference → 参考文档
- asset → 资源文件
- script → 脚本
- template → 模板
- example → 示例

### 指令性
- Use → 使用
- Create → 创建
- Run → 运行
- Ensure → 确保
- See → 参见 / 请参阅
- Note → 注意
- Important → 重要
- Warning → 警告

## 翻译示例

### 示例：完整的skill frontmatter和开头翻译

**原文**：
```markdown
---
name: pdf-editor
description: Comprehensive PDF manipulation toolkit for extracting text and tables, creating new PDFs, merging/splitting documents, and handling forms. Use when Claude needs to fill in a PDF form or programmatically process, generate, or analyze PDF documents at scale.
---

# PDF Editor

This skill provides tools and guidance for working with PDF documents.

## Overview

The PDF Editor skill enables Claude to:
- Extract text and tables from PDFs
- Create new PDF documents
- Merge and split PDF files
- Fill PDF forms programmatically
```

**译文**：
```markdown
---
name: pdf-editor
description: 全面的PDF处理工具包，用于提取文本和表格、创建新PDF、合并/拆分文档以及处理表单。当Claude需要填写PDF表单或以编程方式大规模处理、生成或分析PDF文档时使用。
---

# PDF编辑器

本skill提供处理PDF文档的工具和指导。

## 概述

PDF编辑器skill使Claude能够：
- 从PDF中提取文本和表格
- 创建新的PDF文档
- 合并和拆分PDF文件
- 以编程方式填写PDF表单
```

## 最佳实践总结

1. **先理解后翻译**：确保完全理解原文含义再开始翻译
2. **保持技术准确**：技术内容绝不可出错或模糊
3. **使用自然中文**：让读者感觉这是用中文原创的文档
4. **术语保持一致**：同一术语在整个文档中使用统一译法
5. **格式完整保留**：不破坏任何markdown格式和代码
6. **必做质量检查**：翻译后务必全面检查

## 注意事项

### 关于术语"Skill"

"Skill"这个词可以：
- 在技术上下文中保持英文："这个Skill提供..."
- 在解释性文本中翻译为"技能"："技能是模块化的软件包..."
- 在YAML frontmatter的name字段中始终保持英文

建议：在翻译中保持"Skill"不翻译，使其成为专有术语。

### 关于代码注释

Python脚本中的文档字符串（docstrings）和注释可以翻译，但需要：
- 确保不影响代码功能
- 保持技术准确性
- 谨慎处理，如不确定则保持原样

### 关于文件名

所有skill相关的文件名保持英文不变：
- `SKILL.md` → 保持不变
- `references/` → 保持不变
- `translation-guidelines.md` → 保持不变

这确保skill系统能够正确识别和加载文件。

## 总结

Skill Translator提供系统化的方法将英文skill翻译成高质量的中文版本。关键是平衡技术准确性和语言自然性，在保持所有技术内容不变的同时，让中文读者能够轻松理解和使用skill。

记住核心原则：
- **代码和技术标识符永远不翻译**
- **专业术语准确且一致**
- **中文表达自然流畅**
- **格式结构完整保持**

