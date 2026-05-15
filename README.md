# html-ppt-academic-skill

一个面向大学生、研究生和高校教师的 HTML PPT Skill，用于生成论文答辩、开题报告、中期答辩、预答辩、组会汇报和学术演讲风格的静态 HTML 幻灯片。

该项目适合基于 `html-ppt-skill` 二次开发：保留纯静态 HTML/CSS/JS、主题 token、布局模板、演讲者备注和键盘导航能力，并强化学术答辩场景。

## 适用场景

- 本科毕业设计答辩
- 硕士论文答辩
- 博士论文答辩
- 开题报告
- 中期答辩
- 预答辩
- 研究生组会
- 学术会议汇报
- 科研项目结题汇报

## 核心能力

- `thesis-defense` 完整答辩模板
- 蓝色、红色、极简、衬线论文风主题
- 答辩专用页面结构：研究背景、文献综述、技术路线、实验设计、结果分析、创新点、总结展望、Q&A
- 每页支持 `<aside class="notes">` 演讲者备注
- 支持 `T` 键切换主题、`S` 键打开备注窗口、`O` 键查看缩略总览
- 支持通过 `templates/style-presets/*.json` 定义风格和结构

## 快速开始

```bash
# 生成一个新的论文答辩 deck
./scripts/new-deck.sh my-defense thesis-defense

# 打开示例
open examples/my-defense/index.html
```

也可以直接打开示例：

```bash
open examples/thesis-defense-demo/index.html
```

## 示例图片

答辩封面页示例：

![论文答辩封面页示例](assets/example-thesis-cover.svg)

技术路线页示例：

![技术路线页示例](assets/example-method-roadmap.svg)

## 仓库结构

```text
html-ppt-academic-skill/
├── SKILL.md
├── README.md
├── assets/
│   ├── base.css
│   ├── runtime.js
│   └── themes/
├── templates/
│   ├── full-decks/thesis-defense/
│   ├── single-page/
│   └── style-presets/
├── references/
├── scripts/
└── examples/
```

## 生成逻辑

当用户提出论文答辩类需求时，Skill 应优先使用：

- 模板：`templates/full-decks/thesis-defense/`
- 默认主题：`assets/themes/thesis-defense-blue.css`
- 风格配置：`templates/style-presets/thesis-defense.json`

默认页面结构：

1. 封面
2. 目录
3. 研究背景与意义
4. 国内外研究现状与问题
5. 研究目标与研究问题
6. 技术路线或研究框架
7. 方法、模型或系统设计
8. 实验设计或案例设置
9. 结果分析
10. 创新点与贡献
11. 总结与展望
12. 致谢与 Q&A

## 自定义风格

通过 `templates/style-presets/thesis-defense.json` 可以配置：

- 学段：本科、硕士、博士
- 答辩类型：开题、中期、最终答辩、组会
- 学科类型：工科、计算机、医学、社科、人文
- 主题：蓝色、红色、极简、衬线
- 页数和节奏
- 是否生成讲稿
- 是否生成 Q&A 备份页

## 设计原则

- 学术答辩重在逻辑链条和证据表达。
- 每页只承载一个核心观点。
- 图表、流程图和表格优先于长段文字。
- 视觉风格保持正式、清晰、克制。
- 动画只用于帮助转场和强调。

## License

MIT
