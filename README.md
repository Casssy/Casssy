<div align="center">

<img src="./hero-sakura.svg" alt="Yuechao Dou · AI Product Manager — PRODUCT, engineered." width="100%" />

# 窦月超 · Yuechao Dou

### AI 产品经理｜技术底色 × 产品判断

从物联网工程出发，在利兹大学补计算机科学，在极睿科技做 AI 产品。  
把技术翻译成产品，把判断落到结果。

<a href="https://personal-portfolio-phi-vert.vercel.app/">个人作品集</a>
&nbsp;&nbsp;·&nbsp;&nbsp;
<a href="https://casssy.github.io/ai-image-workbench-demo/">AI 文生图工作台 Demo</a>
&nbsp;&nbsp;·&nbsp;&nbsp;
<a href="mailto:yc_Dou28@163.com">Email</a>

</div>

<p align="center">
  <a href="https://personal-portfolio-phi-vert.vercel.app/">
    <img src="./portfolio-button-sakura.svg" alt="打开窦月超的个人作品集" width="280" />
  </a>
</p>

---

## 关于我 / About

我是窦月超，一名 AI 产品经理。本科读物联网工程，2027 年秋将赴利兹大学攻读 Advanced Computer Science 硕士；目前在找 AI 产品 / 产品经理方向的实习机会，可实习 6 个月。

我关心的是「模型能力怎样变成用户真的会用的产品」：先从真实场景里拆需求，把流程、规则、Prompt 与评测方式设计清楚，再尽量用原型把它做出来。做过电商 AIGC 的模型评测与场景模板，也规划过多模态内容再创作平台；最近独立完成了一个可交互的 **AI 文生图工作台** Demo。

## 我在做什么 / What I Do

| 方向 | 我在做什么 |
| --- | --- |
| **AI 产品与工作流** | 把模糊需求拆成可验证的任务，规划功能、流程与可用性测试；用评测样本和 Bad Case 迭代，而不是凭感觉。 |
| **AIGC 视觉生产** | 在电商场景中梳理品类差异，评测图像生成模型的主体还原、边缘融合与光影表现，设计可配置的场景模板。 |
| **多模态内容再创作** | 围绕图文、视频、音频的解析与多平台适配，组合文本、视觉与语音模型，设计可编辑、可审核的生成链路。 |
| **AI Coding 与原型** | 用 Cursor、Claude Code 等工具把想法做成能点开的原型；能读接口、调数据，也能和研发对齐实现边界。 |

## 代表项目 / Selected Work

### 01 · AI 文生图工作台：一个人把产品链路跑通

一个纯静态的 A 方案演示：输入商品词、选择模型与生图场景，一次得到 4 张不同风格的结果；可以「全部换一批」，也可以只改某一张图的提示词后单独重新生成。

- **真实运行**：xlsx 词库（10 个一级 / 35 个二级场景、700 个风格词、350 个质量词）、场景联动、抽词、提示词拼接、批量生成、单张重绘、历史记录与键盘交互。
- **本地模拟**：模型调用与图片生成。模型下拉只改变标签与措辞，图片来自本地 8 张样张或程序化 SVG 占位图；不调用真实 API，不产生费用，运行时不发起外部请求。
- **一个设计取舍**：「单张重绘」只更新那一张卡，另外 3 张保持不变；批量生成用 token 防止旧请求覆盖新状态。

→ [体验在线 Demo](https://casssy.github.io/ai-image-workbench-demo/)&nbsp;&nbsp;·&nbsp;&nbsp;[查看公开镜像](https://github.com/Casssy/ai-image-workbench-demo)&nbsp;&nbsp;·&nbsp;&nbsp;[阅读产品手记](https://github.com/Casssy/product-notes/blob/main/cases/03-ai-image-workbench.md)

### 02 · RIDGE 电商全链路 AIGC：把模型接进真实视觉生产

在北京极睿科技担任 AI 产品经理实习期间，参与 RIDGE 电商全链路 AIGC 内容生成引擎。面向时尚、美妆、家居 3 大品类，梳理虚拟拍摄、商品场景图与详情页排版需求。

- 评测图像生成模型在**主体还原、边缘融合、光影匹配、背景适配**上的表现；通过参考图控制、Prompt 优化与局部重绘改善商品轮廓失真、光影不协调等问题。
- 设计「商品上传—品类识别—场景模板—风格调整—多版本生成—预览筛选—多平台规格导出」的生成流程，让非设计背景的商家也能自助产出素材。
- 沉淀 **30+ 细分场景模板、200+ 组商品图评测样本、100+ 组 Prompt 方案**，并参与建立商品保真、边缘融合与光影匹配的评测标准。

→ [在作品集里看完整复盘](https://personal-portfolio-phi-vert.vercel.app/)&nbsp;&nbsp;·&nbsp;&nbsp;[阅读产品手记](https://github.com/Casssy/product-notes/blob/main/cases/01-ridge-aigc.md)

### 03 · 数字内容再创作平台：一次素材输入，多平台内容生成

全国大学生电子商务「三创」挑战赛项目，担任产品经理 / 项目负责人。面向自媒体创作者、品牌营销团队与内容运营，解决多平台内容重复加工、适配效率低的问题。

- 规划**素材管理、智能解析、内容生成、渠道适配** 4 大模块；支持文章、图片、视频、音频输入，并面向抖音、小红书、公众号生成差异化文案、短视频脚本、图文笔记与封面。
- 组合 GPT-4.1、Qwen2.5-VL、FunASR、Wan2.1 等模型，用 Prompt Engineering 与 Workflow 串联「素材解析—内容结构化—多形态生成—打包导出」链路。
- 完成核心功能规划与交互原型，推动多类型素材从导入到多平台分发跑通。

→ [在作品集里看完整复盘](https://personal-portfolio-phi-vert.vercel.app/)&nbsp;&nbsp;·&nbsp;&nbsp;[阅读产品手记](https://github.com/Casssy/product-notes/blob/main/cases/02-content-remix.md)

## 我的产品方法 / How I Work

```text
真实问题  →  拆解约束  →  设计流程  →  用评测验证  →  做成能点开的原型
   用户       业务 / 技术       体验          证据              作品
```

我习惯把用户、业务和技术放在同一张桌子上看问题：先分清哪些是真正的问题、哪些只是表面诉求；再把模型能力当作变量而不是答案；最后用评测、原型和复盘，把想法推进到可以被使用、被讨论、被迭代的状态。

## 工具箱 / Toolbox

- **产品与设计**：`PRD` `用户访谈` `流程图` `原型设计` `Figma` `Axure` `XMind`
- **AI 与评测**：`Prompt Engineering` `Agent Workflow` `RAG` `LLM 评测` `A/B Test`
- **AI Coding**：`Cursor` `Claude Code` `Vibe Coding` `前后端原型` `接口联调`
- **数据**：`SQL` `Python` `数据清洗` `漏斗分析`

## 教育与经历 / Education & Experience

- **北京极睿科技**｜AI 产品经理实习｜2026.01–2026.06
- **全国大学生电子商务「三创」挑战赛**｜产品经理 / 项目负责人｜2025.03–2025.06
- **利兹大学 University of Leeds**｜MSc Advanced Computer Science｜2027.09–2028.09（2027 秋入学）
- **大连民族大学**｜物联网工程｜2022.09–2026.06
- **语言**：IELTS 6.5，可阅读英文技术文档与海外产品资料

## 现在 / Now

- 可实习 **6 个月**，方向：AI 产品 / AIGC / 多模态内容。
- 2027 秋赴利兹大学读 Advanced Computer Science。
- 正在继续整理产品手记；如果你对 AI 文生图工作台、电商 AIGC 或多模态内容平台感兴趣，欢迎来聊。

> 说明：这里与产品手记里的内容只代表个人参与部分的公开复盘，不包含任何公司内部数据、客户信息或未公开资料。

## 联系 / Let's Connect

- 邮箱：[yc_Dou28@163.com](mailto:yc_Dou28@163.com)
- 作品集：[personal-portfolio-phi-vert.vercel.app](https://personal-portfolio-phi-vert.vercel.app/)
- 产品手记：[github.com/Casssy/product-notes](https://github.com/Casssy/product-notes)

<div align="center">

**把技术翻译成产品，把判断落到结果。**

如果你也在思考如何让复杂的 AI 变得更清楚、更好用，欢迎来聊聊。

</div>
