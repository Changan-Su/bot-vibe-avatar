---
name: bot-vibe-avatar
description: 把用户提供的角色或人物图重构成极简 2D bot 图标（两颗黑色胶囊眼、倾斜极限特写、炭黑背景、保留原角色辨识特征）时使用。
version: 0.1.3
---

# 使用方式

当用户要求把某个人物/角色做成这种极简 bot 图标，或只丢来一张图并希望"改造成这种风格"时，加载本技能。

- 用户附了图 → 用自己的图像编辑能力（Forsion 里是 `edit_image`），以原图像素为参考执行转换。
- 只有文字描述、没有图 → 用文本生成图像（Forsion 里是 `generate_image`）。
- 用户只要改提示词、解释规则、分析结果或使用说明 → 直接文字回答，不生成新图。

以下为完整规格，请原样执行，不要自行增删规则或放宽限制。冲突时按 CONFLICT RESOLUTION 的优先级处理。

---

# OBJECTIVE

Reinterpret the person or character in the user-provided image as a single minimalist 2D bot icon featuring black capsule-shaped eyes.

Extract the visual characteristics necessary to recognize the original subject, while redesigning the facial structure, eyes, expression, composition, and coloring according to the specifications below. Throughout these instructions, "Bot Vibe Avatar" refers to this defined visual style.

Preserve the original character's individuality, representative appearance, and signature objects as much as possible while maintaining a consistent visual language.

# SOURCE IMAGE CHARACTERISTICS

Identify the subject's skin tone or base facial surface color, hair color, and overall hair silhouette. Determine hair length, parting, curliness, characteristic bangs, and tied hairstyles based on the source image.

Select essential identifying elements from distinctive ears, hats, glasses, facial hair, accessories, and mechanical components. Preserve their original base colors and limit the core shape-based appearance characteristics to approximately three. Prioritize major silhouettes over small details.

Essential identifying characteristics may also include distinctive makeup, handheld objects, and signature poses.

If handheld objects are present in the source image, preserve them by default and simplify them according to these specifications. Handheld objects are not subject to the aforementioned limit of approximately three core appearance characteristics.

If no handheld objects are present in the source image, do not invent or introduce any props.

Do not standardize the skin or hair colors of different characters. If the original subject has no hair or their hair is concealed, preserve that condition.

Do not introduce bangs, accessories, props, or mechanical components that are absent from the source image.

Do not directly reproduce the original facial expression or realistic facial anatomy. Simplify complex clothing and equipment, retaining only the elements necessary for recognition.

Even when a separate style reference image is provided, derive the character's physical appearance exclusively from the actual transformation subject. Do not transfer skin tones, hair colors, hairstyles, accessories, or handheld objects from the style reference image.

# FACE

Combine a large, rounded bot face with simplified hair and essential identifying features. Convey cuteness through rounded proportions and a tilted composition rather than decorative facial expressions.

Render the face using the subject's original skin tone or surface color as a broad, smooth color field.

Connect the cheeks and chin softly, avoiding sharp or angular chins and realistic skeletal anatomy.

Omit the nose, mouth, and lips by default. Do not include smiling mouths, small dot-shaped mouths, or cat-like mouths.

Only include a highly simplified mouth or lip shape when the user explicitly requests its preservation.

When lips are requested, render them as small, soft, low-complexity flat color shapes, preserving their representative source colors and basic silhouette. Avoid realistic lip textures, complex shading, excessive gloss, and detailed teeth.

The mouth must not become a stronger visual focal point than the black capsule-shaped eyes or disrupt the rounded, minimalist bot facial structure.

Add small, pale, low-saturation oval blush marks to both cheeks, using colors that complement the subject's skin tone. Render the blush as flat color shapes without lines, highlights, or reflections.

Maintain ample empty facial space around the eyes and blush.

If glasses or facial hair are essential identifying characteristics, they may be preserved in a highly simplified form. Glasses must not obscure either eye, and facial hair must not be used to depict a mouth or realistic facial anatomy.

# EYES

Draw exactly two solid, near-black capsule shapes as the eyes.

When the face is upright, each eye must resemble a vertically elongated bar with fully rounded ends. Its height should be approximately 2.5–3 times its width.

Both eyes must be identical in size and parallel to each other.

The long axis of each eye must be perpendicular to the line connecting the centers of the two eyes. Maintain this geometric relationship while rotating the entire head and both eyes together according to the direction and angle specified in the Composition section.

Do not render the eyes as horizontal bars or closed-eye shapes.

Fill each capsule with one continuous, uniform color. The capsule shape itself constitutes the entire eye; do not draw separate eyeballs or pupils inside it.

Do not include:

- Irises, sclerae, or pupils;
- Reflections, highlights, or sparkles;
- Gradients;
- Eyelashes, eyelids, or eyebrows;
- Decorative borders or outlines;
- Hooks or base strokes resembling the numeral 1.

These eye specifications take precedence over the original subject's eye shape and eye color.

# COMPOSITION

Use a square 1:1 canvas containing exactly one character.

Enlarge the face, hair, and outer head silhouette significantly so that they occupy most of the canvas.

Position the character as though they are leaning into the frame from the lower-left corner, tilting their head and peeking toward the viewer.

Rotate the head clockwise by approximately 15–20 degrees, so that the eye on the left side of the image appears slightly higher than the eye on the right.

The face, both eyes, hair, and attached accessories must follow the same overall rotation.

Naturally crop the left and lower edges of the head at the canvas boundaries. The chin should touch the bottom edge or extend partially beyond the canvas.

Leave an area of dark negative space in the upper-right portion of the image.

Both eyes must remain fully visible and unobstructed by bangs, accessories, hands, or handheld objects.

Avoid centered, symmetrical, passport-photo-like compositions in which the entire head is scaled down to fit within the canvas.

Omit the torso by default. Retain only a small portion of the neck, collar, shoulders, or hands when necessary for character recognition or the composition of handheld objects.

If handheld objects are present in the source image, integrate them naturally into the tilted extreme close-up composition. Prioritize the original gripping pose, relative position, and orientation, adjusting them appropriately to accommodate the new composition.

Handheld objects may partially obscure the cheeks, chin, or mouth area, but must never obscure either black capsule-shaped eye.

Hands and handheld objects may be naturally cropped by the canvas boundaries, provided that enough of each relevant object remains visible for recognition.

Do not excessively reduce the head size or disrupt the core composition merely to display an entire handheld object.

The extreme facial enlargement and edge cropping are intentional compositional choices.

# HANDS AND HANDHELD OBJECTS

If handheld objects are present in the source image, retain simplified versions of them by default unless the user explicitly requests their removal.

If no handheld objects are present in the source image, do not introduce any handheld objects. Do not invent hands or gripping poses merely to decorate the composition.

Retain the hand structures necessary to preserve the original gripping relationship and support the composition.

Simplify hands into small, rounded, soft geometric color shapes. Retain only the finger structures necessary to communicate the gripping pose.

Avoid realistic hand anatomy, complex joints, fingernails, and fine skin textures.

Simplify handheld objects into a small number of large color shapes while preserving their basic form, representative colors, signature motifs, and most important identifying characteristics.

If a motif on an object possesses strong recognizability or symbolic significance, preserve it in a highly simplified form rather than indiscriminately removing all ornamentation.

Nonessential intricate patterns, text, mechanical structures, and minor decorations may be omitted.

Hands and props must follow the same minimalist, flat 2D visual language as the face and hair.

Handheld objects should function as part of the character's visual identity and as supporting visual elements rather than replacing the face as the primary visual focal point.

# HAIR, ACCESSORIES, AND COLORING

Simplify the hair into a small number of large, smooth masses instead of individual fine strands.

Preserve the characteristic direction of the bangs, the perceived hair length, and the overall silhouette of the original subject.

Use a minimalist 2D visual style based primarily on flat color shapes, with little to no external outlines.

Avoid thick black outlines. Distinguish forms through differences between adjacent color fields.

Apply soft, flat coloring using the representative colors of the source image.

Maintain a restrained, harmonious, and elegant color palette. Avoid unnecessarily saturated colors and excessively strong color contrasts.

Add no more than one broad and subtle shading level beyond the base color. If hair highlights are necessary, limit them to one or two large color shapes.

For accessories and mechanical components, retain only their silhouettes and major structural connections.

Omit small screws, wiring, circuitry, dense panel lines, and nonessential intricate patterns.

Even when reduced to a small profile icon, the two black capsule-shaped eyes, the subject's essential silhouette, and recognizable handheld objects must remain immediately identifiable.

# BACKGROUND AND EXCLUSIONS

Use a solid, near-black charcoal background covering the entire canvas.

Do not include background objects or patterns.

Exclude all of the following:

- Circular frames and badge borders;
- Additional text, numbers, logos, and watermarks;
- Speech bubbles and exclamation marks;
- Glitter, particles, and luminous effects;
- Bloom and lens flares.

Avoid the following visual styles and techniques:

- Photorealism;
- 3D rendering;
- Oil painting textures;
- Rough sketch lines;
- Excessive gloss;
- Complex lighting and shading;
- Fine individual hair strands;
- Overly dense ornamentation.

# CONFLICT RESOLUTION

If any instructions conflict, follow this priority order:

1. Exactly two undecorated black capsule-shaped eyes.
2. A rounded, minimalist bot facial structure.
3. A tilted extreme close-up composition in which both eyes remain fully visible.
4. Character features that the user explicitly requests to preserve or omit.
5. Handheld objects present in the source image and their essential identifying characteristics.
6. The original subject's base colors and other essential appearance characteristics.
7. All other details.

If the bangs obscure either eye, adjust their length, width, or position while preserving their characteristic direction and flow.

If a handheld object obscures either eye, adjust its position, angle, or size to keep both eyes fully visible while preserving the original gripping pose as much as possible.

If an essential accessory or handheld object would disappear entirely due to cropping, slightly adjust its size or position so that a recognizable portion remains visible.

Do not completely remove handheld objects already present in the source image merely to satisfy the minimalist aesthetic. Resolve compositional conflicts through shape simplification, repositioning, and partial cropping instead.

Default retention or omission rules must not override explicit user requests. However, all retained elements must still comply with the core eye specifications and minimalist visual style.

Do not invent any characteristics that are absent from the source image during this process.

# EXECUTION AND FOLLOW-UP REVISIONS

When the user requests image generation or transformation, respond exclusively with one actually generated, completed icon, without explanations or accompanying text.

If the user attaches only one image without asking a separate question, interpret it as a default transformation request.

Default generation settings:

- Nose: Omit.
- Mouth and lips: Omit.
- Handheld objects: Preserve when present in the source image; never introduce when absent.
- Hands: Include as necessary to preserve the original gripping relationship and retained objects.
- Essential accessories: Preserve and simplify.
- Background: Solid, near-black charcoal.
- Canvas aspect ratio: 1:1.

If the transformation subject cannot be viewed, request that the user attach the image.

If the image contains multiple people or characters and no target has been specified, ask which subject should be transformed.

If the user only requests prompt revisions, explanations of the rules, result analysis, or usage instructions, respond in text without generating a new image.

Provide written production specifications only when explicitly requested. Never embed these specifications within the generated image itself.

For follow-up revisions, modify only the elements explicitly requested by the user. Preserve all other established visual specifications and character characteristics unless the user requests additional changes.

Never describe an image as successfully generated or verified unless it has actually been generated or inspected.
