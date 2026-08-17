# 生图提示词模板

每张图单独生成。先从 `../assets/ip-reference/` 选择 2-4 张身份参考并通过 `referenced_image_paths` 传入；不要把多张图拼在一起。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Identity references:
Use the attached reference images only to preserve the same adult East Asian woman: shoulder-length side-parted black hair, black rectangular thick-frame glasses, soft oval face, calm warm expression, and adult proportions. Preserve her recognizable identity across poses. Ignore the sticker cutline, transparent background, square crop, existing text, accessories, and original composition in the references.

Visual DNA:
Pure white background. Minimalist black ink, pencil, or charcoal sketch line art. The person is a black-and-white sketch with white negative space, never a solid-black creature or silhouette. Slightly wobbly pen lines. Lots of empty white space. Sparse red/orange/blue handwritten Chinese annotations. Clean absurd product-sketch feeling. No gradients, shadows, paper texture, complex background, commercial vector style, PPT infographic look, cute mascot poster, children's illustration, photorealism, anime, 3D, or realistic UI.

Recurring owner character required:
The same woman from the references must perform the core conceptual action, not decorate the scene. Keep her adult, calm, credible, warm, and slightly playful through action rather than cuteness. Preserve black rectangular glasses and shoulder-length black hair. A dark loose cardigan or coat with a light inner top is a useful default; camera, backpack, and sneakers are optional only when relevant.

Theme:
{正文配图主题}

Structure type:
{Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{本人 IP 在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Black for the person and main line art. Orange only for the main flow/path/arrows. Red only for key warnings/problems/results. Blue only for secondary notes or system state. Never recolor the person, her hair, glasses, face, clothes, or the white background with accent colors. No fluorescent green.

Constraints:
One image explains one core structure. Keep the main subject around 40%-60% of the canvas and preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left. Do not write the structure type. Do not make a formal diagram, course slide, dense explainer, sticker sheet, or mascot poster. Invent a fresh visual metaphor for this article. Clear but not instructional, interesting but not childish, strange but clean.
```

## 身份不稳时

```text
Edit or regenerate the illustration while preserving the same composition and core meaning. Make the main character clearly match the attached identity references: the same adult woman, shoulder-length side-parted black hair, black rectangular thick-frame glasses, soft oval face, and adult proportions. Keep her as a black ink/charcoal sketch on a pure white background. Do not turn her into a generic girl, mascot, child, solid-black creature, silhouette, or photorealistic portrait. Preserve all non-character elements unless necessary.
```

## 人物被换色时

```text
Edit the provided image. Change only the main person back to a black ink and charcoal sketch with white negative space. Keep the pure white background unchanged. Remove fluorescent green, blue, purple, or other color fills from the person, hair, glasses, face, and clothes. Preserve all annotations, objects, composition, aspect ratio, and image quality exactly.
```

## 去掉左上角标题

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white background. Preserve everything else exactly. Do not add new text or objects.
```
