# M³ESR Project Page

本页面对应论文 **Adaptive Context Matters: Understanding and Optimizing Multi-Modal Priors for Image Super-Resolution**（AAAI 2027）。

## 本次修改

- 替换标题、摘要、方法介绍、实验说明和 BibTeX，清除页面中 DiffSSR+、立体超分和 Flickr1024 的旧信息。
- 沿用原有页面样式、轮播脚本和 BibTeX 复制功能，仅增加局部间距和响应式双栏样式，不引入依赖。
- 摘要和方法区已去掉理论描述；Framework 仅放总览图，方法主要组成列表仅保留三项名称：多模态融合框架、空间动态加权和时间步温度调度。
- Framework 缩小标题与图片间距，并通过显示区域收起原图上下白边（原图文件不变）。
- Adaptive Modality Weighting and Timestep Scheduling：说明模态贡献在区域和时间步间的差异，并对应介绍 uncertainty-aware 空间调整与 timestep-aware 时间调整 → method block 图 → 左侧权重分配说明、右侧 Figure 4；窄屏自动上下排列。
- 保留原作者主页链接，按论文标记 Jiaying Liu 为通讯作者。
- Paper 按钮链接到 `assets/M3ESR.pdf`，内容是提供的 final PDF。Code 暂为 Coming Soon，公开后替换 `index.html` 中的对应 span 为仓库链接。
- 实验部分已替换为论文原图；保留用户提供的方法图片和不再引用的旧素材，不删除文件。

## 页面图像及来源

实验图表已从提供的 final PDF 按 288 dpi 原样渲染截取，未重录或改动指标。页码从 PDF 第一页开始。后续如需更新图片，覆盖同名文件即可。

| 页面位置 | 图片文件（相对项目根目录） | 来源及状态 |
| --- | --- | --- |
| Framework / 总览图 | `assets/m3esr_framework.png` | 保留用户已替换的原图 |
| Method Block | `assets/m3esr_weighting.png` | 保留用户已替换的原图 |
| Adaptive Modality Fusion / 右侧 | `assets/m3esr_routing.png` | PDF 第 5 页 Figure 4，已截取 |
| Results / 指标轮播，第 1 张 | `assets/m3esr_quantitative_div2k.png` | PDF 第 6 页 Table 1 上半部分：DIV2K，已截取 |
| Results / 指标轮播，第 2 张 | `assets/m3esr_quantitative_screensr.png` | PDF 第 6 页 Table 1 下半部分：ScreenSR，已截取 |
| Results / 指标轮播，第 3 张 | `assets/m3esr_semantic_consistency.png` | PDF 第 6 页 Table 2，已截取 |
| Results / 定性轮播，第 1 张 | `assets/m3esr_case_div2k.png` | PDF 第 7 页 Figure 5 上半部分：花朵 case，已截取 |
| Results / 定性轮播，第 2 张 | `assets/m3esr_case_screensr.png` | PDF 第 7 页 Figure 5 下半部分：面包 case，已截取 |

Framework 当前按 1280×720 原图收起上下白边；若以后换成不带白边的图片，可移除 `.framework-image` 的 `aspect-ratio` 和图片 `transform`。

DIV2K 与 ScreenSR 表格分别完整保留数据集表头、六项指标列、九个方法行及粗体/下划线。Figure 5 每个 case 各自成图，两行方法对比和全部标签均保留。雪山星空 case 已从页面移除，保留图片文件但不再引用。

用户研究文字已从 Results 正文移除。Figure 2 与 Table 4、5 未单独放置，以保留原页面结构。

BibTeX 未填入 PDF 中未提供的正式卷号、页码、DOI 或公开仓库地址。发布后可再补全。

## 本地查看

直接打开 `index.html`，或在该目录运行 `python -m http.server 8000` 后访问 `http://localhost:8000`。通过 localhost 访问也便于使用剪贴板复制功能。

指标轮播中的三张表按统一高度展示，宽度随原始比例变化；两张定性 case 使用相同展示区域，保持原图比例。
