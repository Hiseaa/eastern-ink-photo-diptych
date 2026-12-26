# 东方水墨摄影二分画 / Eastern Ink Photo Diptych

将一张风景、建筑、园林、旅行或安静纪实照片，制作成一张竖版画册海报：上半部忠实保留摄影，下半部将同一场景提炼为克制、留白充足的东方极简水墨构成。

Transform a landscape, architecture, garden, travel, or quiet documentary photograph into a vertical editorial poster: preserve the photograph faithfully above and distill the same scene into restrained Eastern minimalist ink-and-wash abstraction below.

## 功能特点 / Features

- 上实景、下水墨的竖向二分构图 / Vertical photographic-and-ink diptych
- 忠实保留原图主体、比例、轮廓与空间关系 / Preserves the source subjects, proportions, silhouettes, and spatial relationships
- 根据原图提取低饱和自然色，不随意增加新颜色 / Derives a subdued natural palette from the source without arbitrary new colors
- 将复杂景物压缩为少量几何块、柔和墨迹与大面积留白 / Reduces complex scenery to a few geometric masses, soft washes, and generous negative space
- 自动拟定简短英文标题，并采用小字号细衬线排版 / Creates a short English title in small refined serif typography
- 生成后检查摄影保真度、水墨简洁度、文字拼写和版面节奏 / Checks photographic fidelity, abstraction, spelling, and layout rhythm

## 适用场景 / Best For

- 山水、湖泊、海岸、森林和乡村风景 / Mountains, lakes, coasts, forests, and rural landscapes
- 园林、亭台、门楼、桥梁和传统建筑 / Gardens, pavilions, gates, bridges, and traditional architecture
- 旅行与安静纪实摄影 / Travel and quiet documentary photography
- 东方画册、明信片、展览页和极简海报 / Eastern editorial pages, postcards, exhibition graphics, and minimal posters

不适合需要精确文字复刻、工程制图、复杂人物肖像，或要求完全可编辑矢量输出的任务。

Not intended for exact text reproduction, technical drafting, complex portrait work, or fully editable vector output.

## 安装 / Installation

从仓库复制 [eastern-ink-photo-diptych](./eastern-ink-photo-diptych/) 文件夹，或解压 [eastern-ink-photo-diptych.zip](./eastern-ink-photo-diptych.zip) 取得同名文件夹。将整个文件夹放进目标项目的 `.agents/skills/` 中。只需安装一份。

Copy the [skill folder](./eastern-ink-photo-diptych/) from this repository or extract [the skill ZIP](./eastern-ink-photo-diptych.zip). Place the folder containing `SKILL.md` under `.agents/skills/` in your project. Install just one copy.

检查入口路径 / Check the entry point:

```text
.agents/skills/eastern-ink-photo-diptych/SKILL.md
```

在项目中打开 Codex，输入 `$` 查找技能。若未显示，请检查是否多套了一层文件夹，然后重启 Codex。制作海报需要支持参考图编辑的图像工具。

Open the project in Codex and type `$` to find the skill. If it is missing, check for a nested folder and restart Codex. The workflow requires an image editor that accepts the source photo as input.

## 使用方法 / Usage

先附加一张源照片，再调用 Skill：

Attach one source photograph, then invoke the Skill:

```text
使用 $eastern-ink-photo-diptych 把这张照片制作成上实景、下水墨的竖版画册海报。
```

```text
Use $eastern-ink-photo-diptych to transform this photo into a vertical poster with faithful photography above and minimalist Eastern ink abstraction below.
```

可以继续补充画幅比例、标题、语言或色彩要求：

You may also specify aspect ratio, title, language, or color preferences:

```text
使用 $eastern-ink-photo-diptych 制作 3:5 竖版海报，标题用 “MISTY GARDEN”，保持原图灰绿和暖褐色。
```

```text
Use $eastern-ink-photo-diptych to create a 3:5 poster titled “MISTY GARDEN,” retaining the source grey-green and warm-brown palette.
```

## 默认视觉规范 / Default Visual Specification

- 画幅：竖版 3:5 / Canvas: vertical 3:5
- 纸张：暖米白、哑光艺术纸 / Paper: matte warm ivory art paper
- 上部摄影：约占可用高度的 38–48% / Upper photograph: about 38–48% of usable height
- 下部水墨：约占可用高度的 38–48% / Lower ink abstraction: about 38–48% of usable height
- 标题：底部居中、小字号细衬线英文 / Title: small centered English thin serif in the bottom margin
- 构成：少层次、大留白、低饱和、柔和边缘 / Composition: few layers, generous negative space, low saturation, soft edges

## 工作流程 / Workflow

1. 检查源图的主体、地平线、空间分区、关键轮廓与色彩。
2. 将源图作为编辑目标，而不是仅用文字重新构造。
3. 生成完整竖版二分海报。
4. 检查上半部是否改变原始场景，下半部是否过于写实或繁杂。
5. 检查标题拼写、色彩来源、留白和上下呼应关系。
6. 保存并交付最终位图。

1. Inspect the source subjects, horizon, spatial divisions, key silhouettes, and palette.
2. Use the source as the edit target rather than reconstructing it from text alone.
3. Generate the complete vertical diptych poster.
4. Check whether the upper scene drifted or the lower panel became too literal or busy.
5. Verify title spelling, source-derived color, negative space, and correspondence between panels.
6. Save and deliver the final raster image.

## 设计约束 / Design Constraints

- 不移动、增加或删除原图中的重要主体 / Do not move, add, or delete meaningful source subjects
- 不虚构天气、戏剧性光线或装饰物 / Do not invent weather, dramatic lighting, or decoration
- 水墨部分不完整描绘树叶、瓦片、道路、纹理或人物五官 / Do not fully render leaves, tiles, roads, textures, or facial features in the ink panel
- 不添加无关强调色、边框、印章、水印或徽章 / Do not add unrelated accent colors, borders, seals, watermarks, or badges
- 文字无法可靠生成时，宁可保留干净标题区，也不输出乱码 / If text cannot be rendered reliably, keep a clean title area rather than producing garbled text

## 输出说明 / Output Notes

结果为生成式位图。Skill 会尽量保持上半部摄影真实与空间一致，但生成工具可能产生轻微重绘，因此不应将结果视为像素级无损拼版。

The result is a generated raster image. The Skill preserves photographic realism and spatial fidelity as closely as possible, but the image tool may introduce slight redraws; the output should not be treated as a pixel-perfect lossless composite.

## Skill 文件 / Skill Files

```text
eastern-ink-photo-diptych/
├── SKILL.md
└── agents/
    └── openai.yaml
```
