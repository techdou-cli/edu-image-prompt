# Edu Image Prompt 🎨 | 教育配图 Prompt

<!-- techdou-show:begin -->

[简体中文](README.md)

![Edu Image Prompt project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Turn a topic into a five-part image-generation prompt with concrete, drawable teaching content. Use it for handouts, slides, knowledge cards, infographics, and process diagrams. The deliverables are a copy-ready prompt and short design notes.

## Quick start

Load [SKILL.md](SKILL.md) in an Agent Skills client and give the agent a topic, audience, and intended use. For example:

> Explain retrieval-augmented generation (RAG) to parents using an everyday analogy, and write a Chinese illustration prompt for a handout.

The defaults are a tech/AI aesthetic, flat UI styling, a 16:9 handout canvas, and GPT Image 2. Specify a different look, aspect ratio, or model when needed. See the [worked examples](references/examples.md).

## Three-step workflow

1. **Set the style.** Choose a format, look, and target model for the intended use. Follow any preferences the user has already given.
2. **Break down the topic.** Identify three or four things that can actually be drawn, give them short labels, and choose five to eight teaching modules.
3. **Assemble and check the prompt.** Follow the five-part template and adapt it to the target model. Put the complete prompt first, followed by the design notes.

Module options include definitions, examples, steps, comparisons, pitfalls, analogies, key lines, ratings, flow arrows, zoomed details, warnings, and mnemonics. Use an analogy for an abstract concept. See the [type guide](references/type-guide.md) for presets.

## Five-part prompt structure

~~~text
[1] CANVAS          Dimensions, background, dominant color
[2] HEADER          Exact title text for the image
[3] CONTENT BLOCKS  Five to eight named teaching modules and short labels
[4] VISUAL          Lines, icons, arrows, and palette
[5] CONSTRAINTS     Text accuracy rules and negative constraints
~~~

Use the OpenAI Cookbook technique cited in the [prompt rules](references/prompt-rules.md) and write every Chinese on-image label as `THE TEXT READS: "..."`. Keep the total on-image Chinese text to 60 characters or fewer, each visual-goal label to eight or fewer, and specify at least three levels of type size. Check the text in the generated image.

## Model guidance

| Target model | Prompt guidance |
|---|---|
| GPT Image 2 | The default for knowledge cards and infographics with Chinese labels. |
| Nano Banana | Suitable for card series with a consistent layout and short labels. |
| Midjourney v7 | Use for illustrations or backgrounds without Chinese on-image text. Set `--ar` when needed. |

See the [model guide](references/model-guide.md) for model-specific details. Run image generation separately with a tool for the chosen model.

## Documentation

- [Style, layout, and palette](references/style-config.md)
- [Output format](references/output-format.md)
- [Validation checklist](references/validation.md) and [troubleshooting](references/troubleshooting.md)
- [Self-review](REVIEW.md) and [changelog](CHANGELOG.md)

## License

[MIT](LICENSE).
