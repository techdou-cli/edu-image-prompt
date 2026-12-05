# Edu Image Prompt 🎨 | 教育配图 Prompt

<!-- techdou-show:begin -->

[English](README.en.md)

![Edu Image Prompt 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

把知识点拆成能画出来的内容，交付一份可直接复制的五段式生图提示词。适用于讲义、课件、知识卡片、信息图和流程图。交付物是提示词和简短的设计说明。

## 快速开始

在支持 Agent Skills 的宿主中加载 [SKILL.md](SKILL.md)，给出知识点、读者和用途。比如可以这样说：

> 把检索增强生成（RAG）讲给家长听，用一个生活类比，写成适合讲义的中文配图提示词。

默认用科技与 AI 风格、扁平界面、16:9 讲义画幅和 GPT Image 2。可以直接指定其他风格、比例或模型。查看[完整示例](references/examples.md)。

## 三步工作流

1. **定风格。** 根据用途选画幅、题材风格和模型。已有要求时沿用用户的设定。
2. **拆知识点。** 写出 3–4 个可以画出来的目标，配上短标签，从模块池选用 5–8 个教学模块。
3. **写提示词并检查。** 按五段模板组装，应用目标模型的写法。先交付完整提示词，再给设计说明。

可用模块包括定义、例子、步骤、对比、误区、类比、金句、评分、流程箭头、局部放大、警告和记忆口诀。抽象概念优先用类比说明。各类卡片的预设见[类型指南](references/type-guide.md)。

## 五段式提示词

~~~text
[1] CANVAS          尺寸、背景、主色
[2] HEADER          图上标题的准确文字
[3] CONTENT BLOCKS  5–8 个教学模块及短标签
[4] VISUAL          线条、图标、箭头与配色
[5] CONSTRAINTS     文字准确性与禁止项
~~~

按[提示词规则](references/prompt-rules.md)，采用其中引用的 OpenAI Cookbook 写法，将每段要出现在图上的中文写成 `THE TEXT READS: "..."`。图中文字总量控制在 60 个汉字以内，单个视觉目标的标签控制在 8 字以内，并指定至少三级字号。模型实际输出的文字仍需核对。

## 模型适配

| 目标模型 | 提示词写法 |
|---|---|
| GPT Image 2 | 默认目标，适用于需要中文标签的知识卡片和信息图。 |
| Nano Banana | 可用于系列卡片，保持布局和短标签一致。 |
| Midjourney v7 | 用于无中文图中文字的插画或背景，按需要设置 `--ar`。 |

各模型的写法见[模型指南](references/model-guide.md)。生成图像时需要另有相应工具，本技能只准备文案。

## 文档

- [风格、画幅与调色](references/style-config.md)
- [提示词交付格式](references/output-format.md)
- [验证清单](references/validation.md)和[常见问题](references/troubleshooting.md)
- [质量自评](REVIEW.md)和[版本记录](CHANGELOG.md)

## 许可证

[MIT](LICENSE)。
