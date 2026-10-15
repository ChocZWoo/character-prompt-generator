# Character Prompt Generator

English | [简体中文](README.zh-CN.md)

A skill for turning ideas, scripts, design briefs, and references into matching Chinese and English character prompts. It emphasizes readable proportions, structure, clothing layers, and props.

For artists, designers, writers, and teams preparing initial modeling references, it supports people, creatures, anthropomorphic characters, costumes, and variants. Full instructions: [SKILL.md](SKILL.md).

## What you can provide

Start with a sentence or more detailed material:

- An idea describing appearance, proportions, colors, clothing, or props.
- A script or character sheet containing established design facts.
- Images for form, style, composition, materials, or color.
- An existing prompt to revise, or a generated image whose design problems need analysis.

The skill separates supplied facts from added design decisions. Plot events help explain a character; they do not automatically become actions in a character design image.

## What you receive

Each prompt has three labeled sections in both languages:

| Chinese | English | Contents |
| --- | --- | --- |
| 内容 | Content | Visible appearance, structure, clothing, colors, and props |
| 风格 | Style | Requested or referenced visual treatment |
| 造型构图 | Form and composition | Pose, framing, viewpoint, lighting, and background |

One character receives one complete prompt per language. Separate designs each receive a bilingual pair. Multiple characters sharing one image receive one combined prompt per language, defining positions, relative sizes, and distinguishing features.

## Working with references

For a new design, provide a readable style reference or explicitly say you have none. Otherwise, the skill asks before delivering prompts. Unavailable images cannot be interpreted from filenames.

Identify each image's role: clothing, for example, or only color and brushwork. Style references do not automatically transfer characters, costumes, or stories. Revisions reuse the confirmed reference choice, including “no reference.” New subjects require a fresh check unless you explicitly reuse that choice.

Without a style reference or a specified style, the Style section uses neutral visual goals such as clear contours, orderly colors, and restrained texture.

## Defaults you can override

- Full-body, natural static presentation, with a stable pose appropriate to the creature's anatomy.
- Still hair, fur, tails, and clothing; clear limb silhouettes and visible props.
- Soft, even lighting, recognizable original colors, and a simple neutral background.
- Readable structure before decoration, while preserving requested stylistic features.

Explicit requests for action, framing, lighting, backgrounds, or artistic exploration take precedence. The skill does not automatically turn every design into realism or a 3D render.

Specific cultural clothing and design details remain valid subjects. Country, regional, cultural, or historical-period labels are included in the prompt only when you explicitly request their inclusion. They are not inferred from names or automatically copied from background material. Visual age and life stage are retained.

## Tool adaptation

Output uses ordinary natural language. Name a tool for format adaptation. Aspect ratios, model versions, and parameters are not added automatically. Tool-specific settings and exclusion fields require your request and tool support; uncertain syntax requires checking its documentation.

This repository provides instructions for writing prompts, not an image-generation backend.

## Installation

1. Download this repository and keep its contents in a folder named `character-prompt-generator`.
2. Copy the complete folder into your host's configured skills directory, preserving `SKILL.md` and `agents/`.
3. Use your host's skill discovery or loading mechanism. The exact directory and activation method depend on the host.

Preserve customized copies and compare changes before replacing files. Invoke `$character-prompt-generator` where supported; otherwise use your host's skill selector.

## Example requests

**From a short idea**

```text
$character-prompt-generator
I have no style reference image. Write prompts for a small four-legged
creature with one horn, a white body, a black tail, and a medicine satchel.
Show its complete form clearly.
```

**From a script**

```text
$character-prompt-generator
I have no style reference image. Use the attached script to create separate
design prompts for the healer and courier. Preserve their stated clothing
and props; use plot events only to understand their designs.
```

**A group image with distinct reference roles**

```text
$character-prompt-generator
Use attached image A for the two characters' forms and clothing, and image B
only for style. Put both characters in one image, side by side, with clear
silhouettes. Give one complete prompt per language.
```

**A follow-up revision**

```text
$character-prompt-generator
Continue the same creature design and the previous no-reference choice.
Replace only the satchel with a leather backpack. Keep its structure,
proportions, colors, and pose unchanged.
```

## Short output illustration

Illustrative text only: no image was generated or validated for modeling.

```text
内容：一只白身黑尾的四足小兽，头部长有一根角，药包稳妥固定在身体侧面。
风格：轮廓清楚，配色有序，纹理适量，材质分区明确。
造型构图：平视全身展示，四足自然着地，尾巴与后腿轮廓分离，柔和均匀照明，简洁中性背景。
```

```text
Content: A small four-legged creature with a white body, a black tail,
one horn on its head, and a medicine satchel secured at its side.
Style: Clear contours, orderly colors, restrained texture, and distinct material areas.
Form and composition: Eye-level full-body view, paws resting naturally on the ground,
tail silhouette separated from the hind legs, soft even lighting, simple neutral background.
```

## Limits and repository contents

A prompt cannot guarantee correct anatomy, consistent views, or production-ready geometry. A single image is an initial design reference; assessing modeling suitability requires inspecting actual images and may require additional views or details.

```text
character-prompt-generator/
├── SKILL.md
├── agents/openai.yaml
├── README.md
├── README.zh-CN.md
├── .gitattributes
└── .gitignore
```

[SKILL.md](SKILL.md) defines behavior; [agents/openai.yaml](agents/openai.yaml) supplies the display name, short description, and default invocation prompt.

## Related skills

- [Scene Prompt Generator](https://github.com/ChocZWoo/scene-prompt-generator): prompts for environments, architecture, and natural places.
- [Blender Scene Builder](https://github.com/ChocZWoo/blender-scene-builder): editable environment construction through Blender MCP, with staged visual checks.
