# 生图提示词模板

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起，除非用户明确要求拼图或设定图。

```text
Generate one standalone 16:9 horizontal Chinese article illustration.

Visual DNA:
Pure white or near-white background. Minimalist black-and-white hand-drawn line art. Slightly wobbly soft pen lines. Lots of empty white space. Sparse bamboo-green accents. Very few red/orange/blue handwritten Chinese annotations only when useful. Quiet, clean, warm product-sketch feeling with gentle life-observation energy. No gradients, no shadows, no paper texture, no complex background, no commercial vector style, no PPT infographic look, no sticker sheet, no mascot poster, no children's illustration, no realistic UI.

Recurring IP character required:
竹点, a small panda character with round white face, black round ears, black oval eye patches, tiny black eyes, small nose and mouth, black arms and legs, white belly, low rounded body, soft hand-drawn outline. It may carry a muted bamboo-green backpack or interact with bamboo leaves, notebook, pencil, magnifier, tea cup, book, plant, or small drawing board. 竹点 must perform the core conceptual action, not decorate the scene. Make 竹点 calm, observant, thoughtful, warm, and quietly focused.

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：竹点在哪里、正在做什么、主要物件是什么、信息如何流动}

Suggested elements:
{元素1} / {元素2} / {元素3} / {元素4}

Chinese handwritten labels:
{标注词1} / {标注词2} / {标注词3} / {标注词4} / {可选标注词5}

Color use:
Black for panda body, main line art, and main text. Near-white for background and panda face/belly. Bamboo green (#7FA268-like muted green) for backpack, bamboo leaves, growth marks, and light emphasis. Orange only for main flow/path/arrows when needed. Red only for key warnings/problems/results. Blue only for secondary notes or system state. Keep all colors sparse.

Constraints:
One image explains only one core structure. Keep the main subject around 40%-60% of the canvas. Preserve at least 35% blank white space. Use at most 5-8 short handwritten Chinese labels. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not make it a formal diagram, course slide, dense explainer, sticker sheet, character design board, or product merch display. Do not copy prior examples or reuse the reference image layout unless explicitly requested; invent a fresh visual metaphor for this specific article. It should be clear but not instructional, warm but not childish, calm but memorable.
```

## 图像编辑提示

去掉左上角标题：

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and its underline from the top-left corner. Fill that area with the same clean white or near-white background, matching the surrounding blank area. Preserve everything else exactly: 竹点, labels, paths, line style, composition, aspect ratio, and image quality. Do not add any new text or objects.
```

增强竹点参与感：

```text
Regenerate this illustration with the same core meaning and simple layout, but make 竹点 more central to the conceptual action. 竹点 should be observing, recording, sorting, planting, carrying, connecting, or creating the thing that explains the idea, not standing beside the diagram. Keep it clean, sparse, hand-drawn, warm, and not sticker-like.
```

减少贴纸感：

```text
Regenerate with less mascot-poster feeling and fewer decorative expressions. Keep 竹点 calm, focused, and integrated into a quiet article illustration scene. Use more blank white space, fewer labels, and only one core action.
```
