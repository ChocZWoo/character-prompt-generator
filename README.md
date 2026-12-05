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

- **Original character image.** By default, the skill writes a Midjourney text-to-image prompt. Short visual descriptions bring together the character’s appearance, style, pose, and framing.
- **Character sheet.** By default, the skill writes a Nano Banana 2 edit prompt for a selected character image. The sheet shows the full body from the front on the left, the full body from behind in the center, and a front-facing facial close-up on the right. The two standing figures use the same scale and ground line. [Bilingual character sheet template](references/character-board.md)

Each requested image gets a Chinese prompt and a matching English prompt. If you request both an original and a sheet, use the first prompt to generate the character, then use the selected image with the sheet prompt. Separate character designs each get their own pair. A group image gets one pair describing the characters together.

## Working with references

For a new design, provide a readable style reference or explicitly say you have none. Otherwise, the skill asks before delivering prompts. Unavailable images cannot be interpreted from filenames.

Identify each image's role: clothing, for example, or only color and brushwork. Style references do not automatically transfer characters, costumes, or stories. Revisions reuse the confirmed reference choice, including “no reference.” New subjects require a fresh check unless you explicitly reuse that choice.

Without a style reference or a specified style, the prompt describes clear contours, an orderly palette, and restrained texture.

## Character design images

- The character stands naturally, with the full body in frame and the feet grounded according to its anatomy.
- Still hair, fur, tails, and clothing; clear limb silhouettes and visible props.
- A solid cream-white background and soft, even ambient lighting keep the original colors visible.
- Readable structure before decoration, while preserving requested stylistic features.

For a story illustration, specify the action and framing you want. Design images and sheets preserve the requested visual style.

Specific cultural clothing and design details remain valid subjects. Country, regional, cultural, or historical-period labels are included in the prompt only when you explicitly request their inclusion. They are not inferred from names or automatically copied from background material. Visual age and life stage are retained.

## Tool adaptation

Name a platform for a particular step to use its prompt format. A reference used only for style still counts as a new image. Each prompt is titled by character and purpose, with a separate language heading. The default output omits platform labels, aspect-ratio parameters, and ratio recommendations.

This repository provides instructions for writing prompts, not an image-generation backend.

## Installation

1. Download this repository and keep its contents in a folder named `character-prompt-generator`.
2. Copy the complete folder into your host's configured skills directory, including `SKILL.md`, `agents/`, and `references/`.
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

```text
一只白身黑尾的四足小兽自然站立，头上长着一根角，侧腹系着药包。尾巴与后腿的轮廓彼此分开。平视全身，四足着地。纯色奶油白背景，柔和均匀的环境光照，皮毛与药包的纹理清楚可辨。
```

```text
A small white creature with a black tail and a single horn stands naturally on all four feet. A medicine satchel is fastened at its flank. The tail falls clear of the hind legs. Frame the full body at eye level against a solid cream-white background. Soft, even ambient lighting reveals the textures of the fur and the satchel.
```

## Limits and repository contents

A prompt cannot guarantee correct anatomy, consistent views, or production-ready geometry. A single image is an initial design reference; assessing modeling suitability requires inspecting actual images and may require additional views or details.

```text
character-prompt-generator/
├── SKILL.md
├── agents/openai.yaml
├── references/character-board.md
├── README.md
├── README.zh-CN.md
├── .gitattributes
└── .gitignore
```

[SKILL.md](SKILL.md) defines behavior; [agents/openai.yaml](agents/openai.yaml) supplies the display name, short description, and default invocation prompt.

## Related skills

- [Scene Prompt Generator](https://github.com/ChocZWoo/scene-prompt-generator): prompts for environments, architecture, and natural places.
- [Blender Scene Builder](https://github.com/ChocZWoo/blender-scene-builder): editable environment construction through Blender MCP, with staged visual checks.
