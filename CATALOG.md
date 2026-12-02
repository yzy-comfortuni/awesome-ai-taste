# 资源目录

[返回首页](README.md)。按任务查阅；每项包含用途、具体规则和原文出处。[使用说明](USAGE.md)、[示例](examples/README.md)和[勘误](ERRATA.md)按需查阅。

[界面设计](#界面设计) · [文字表达](#文字表达) · [软件工程文档](#软件工程文档) · [专利写作](#专利写作) · [技术报告](#技术报告) · [学术论文](#学术论文) · [科研项目申请](#科研项目申请) · [小说写作](#小说写作) · [诗歌写作](#诗歌写作) · [歌词写作](#歌词写作) · [剧本写作](#剧本写作) · [图表与图解](#图表与图解) · [动画与视频](#动画与视频) · [演示文稿](#演示文稿) · [学术海报](#学术海报)

## 界面设计

- [UI Skills](https://github.com/ibelick/ui-skills) — 产品界面的排版、间距、配色与交互规则。[手册](https://www.ui-skills.com/playbook) · [React / Tailwind 技能](https://github.com/ibelick/ui-skills/blob/main/skills/baseline-ui/SKILL.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/ibelick/ui-skills?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/ibelick/ui-skills/stargazers) · [副本](vendor/ibelick/ui-skills)<!-- /source-meta -->

  **规则：** 空状态要给出一个明确的下一步操作，不只显示“暂无数据”。[出处](https://github.com/ibelick/ui-skills/blob/main/skills/baseline-ui/SKILL.md)

- [Frontend Design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) — Anthropic 的前端设计指南，从主题与受众确定视觉方向。[正文](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/anthropics/skills?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/anthropics/skills/stargazers) · [副本](vendor/anthropics/skills)<!-- /source-meta -->

  **规则：** 只有内容确有先后顺序时才加 01／02／03 编号，不把编号当装饰。[出处](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md)

- [Impeccable](https://github.com/pbakaus/impeccable) — 界面设计反例图鉴，拆解卡片堆叠、装饰过量和模板文案。[图鉴](https://impeccable.style/slop/) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/pbakaus/impeccable?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/pbakaus/impeccable/stargazers) · [副本](vendor/pbakaus/impeccable)<!-- /source-meta -->

  **规则：** 检查页面换成无关产品后是否仍能原样成立；若能，重新考虑构图和视觉语言与产品的关系。[出处](https://github.com/pbakaus/impeccable/blob/main/skill/reference/critique.md)

- [Taste Skill](https://github.com/Leonxlnx/taste-skill) — 落地页与作品集的设计技能，调整布局变化、动效强度和信息密度。[正文](https://github.com/Leonxlnx/taste-skill/blob/main/skills/taste-skill/SKILL.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/Leonxlnx/taste-skill?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/Leonxlnx/taste-skill/stargazers) · [副本](vendor/leonxlnx/taste-skill)<!-- /source-meta -->

  **规则：** 设计落地页时，先按受众分别确定布局变化、动效强度与信息密度，不直接套默认风格。[出处](https://github.com/Leonxlnx/taste-skill/blob/main/skills/taste-skill/SKILL.md)

- [Web Interface Guidelines](https://github.com/vercel-labs/web-interface-guidelines) — Vercel 的网页细节清单，涵盖键盘操作、焦点、表单反馈和视觉对齐。[规则](https://github.com/vercel-labs/web-interface-guidelines/blob/main/README.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/vercel-labs/web-interface-guidelines?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/vercel-labs/web-interface-guidelines/stargazers) · [副本](vendor/vercel-labs/web-interface-guidelines)<!-- /source-meta -->

  **规则：** 表单报错就贴着对应字段显示，提交失败后把焦点移到第一个错误处。[出处](https://github.com/vercel-labs/web-interface-guidelines/blob/main/README.md)

- [Interfaces](https://github.com/jakubkrehel/skills) — Jakub Krehel 的界面修整规则，处理圆角嵌套、光学对齐、字体层级与文本换行。[界面](https://github.com/jakubkrehel/skills/blob/main/skills/better-ui/SKILL.md) · [排版](https://github.com/jakubkrehel/skills/blob/main/skills/better-typography/SKILL.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/jakubkrehel/skills?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/jakubkrehel/skills/stargazers) · [副本](vendor/jakubkrehel/skills)<!-- /source-meta -->

  **规则：** 圆角容器等距嵌套且内边距不超过 24 px 时，按“外圆角＝内圆角＋内边距＋边框宽度”对齐曲线。[出处](https://github.com/jakubkrehel/skills/blob/main/skills/better-ui/SKILL.md)

- [Emil Design Engineering](https://github.com/emilkowalski/skills) — 按使用频率选择动效，细化按钮、弹窗和抽屉的缓动、时长与反馈。[动效规则](https://github.com/emilkowalski/skills/blob/main/skills/emil-design-eng/SKILL.md#the-animation-decision-framework) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/emilkowalski/skills?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/emilkowalski/skills/stargazers) · [副本](vendor/emilkowalski/skills)<!-- /source-meta -->

  **规则：** 高频操作优先即时反馈，减少或取消反复出现的动效，把明显动效留给低频场景。[出处](https://github.com/emilkowalski/skills/blob/main/skills/emil-design-eng/SKILL.md)

- [Visual Design Foundations](https://github.com/wshobson/agents/tree/main/plugins/ui-design/skills/visual-design-foundations) — 用设计变量统一字号、间距、颜色和图标尺寸；适合设计系统与既有界面，不负责品牌风格。[正文](https://github.com/wshobson/agents/blob/main/plugins/ui-design/skills/visual-design-foundations/SKILL.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/wshobson/agents?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/wshobson/agents/stargazers) · [副本](vendor/wshobson/agents)<!-- /source-meta -->

  **规则：** 把字号、间距和状态颜色定义为可复用的设计变量，同类组件引用同一套值，不逐处随手取数。[出处](https://github.com/wshobson/agents/blob/main/plugins/ui-design/skills/visual-design-foundations/SKILL.md)

- [Design for Driving — Writing Principles](https://developers.google.com/cars/design/design-foundations/writing-principles) — Google 的车载界面文案指南，用驾驶、驻车及紧急状态的正反例指导消息措辞；面向 Android for Cars，不代替整车安全或法规合规审查。[正文](https://developers.google.com/cars/design/design-foundations/writing-principles) <!-- article-copy --> · [Markdown 正文](vendor/articles/design-for-driving-writing.md)<!-- /article-copy -->

  **规则：** 检查车载通知：行驶中非紧急状态用平静的陈述，不用感叹号制造警报；只有确需立即行动的安全危险才改为直接指令。[出处](https://developers.google.com/cars/design/design-foundations/writing-principles#tone)

## 文字表达

- [Stop Slop](https://github.com/hardikpandya/stop-slop) — 英文写作短清单，处理空泛开场、冗余修饰和格言式收尾。[规则](https://github.com/hardikpandya/stop-slop/blob/main/SKILL.md#core-rules) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/hardikpandya/stop-slop?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/hardikpandya/stop-slop/stargazers) · [副本](vendor/hardikpandya/stop-slop)<!-- /source-meta -->

  **规则：** 遇到“影响深远”这类空泛判断，改写为具体影响；没有事实可补时就删去空话。[出处](https://github.com/hardikpandya/stop-slop/blob/main/SKILL.md)

- [Humanizer](https://github.com/blader/humanizer) — 英文稿件的句式、节奏与语气校订，附修改示例。[正文](https://github.com/blader/humanizer/blob/main/SKILL.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/blader/humanizer?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/blader/humanizer/stargazers) · [副本](vendor/blader/humanizer)<!-- /source-meta -->

  **规则：** 删掉只重复上一段的格言式收尾；收尾短句若带来新事实或新后果，再予以保留。[出处](https://github.com/blader/humanizer/blob/main/SKILL.md)

- [Humanizer-zh](https://github.com/op7418/Humanizer-zh) — 中文文章与文档的编辑指南，删套话、理长句，保留原意和作者语气。[正文](https://github.com/op7418/Humanizer-zh/blob/main/SKILL.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/op7418/Humanizer-zh?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/op7418/Humanizer-zh/stargazers) · [副本](vendor/op7418/humanizer-zh)<!-- /source-meta -->

  **规则：** 润色时保留“可能、仅、计划”等限定，不把相关改成因果，也不把尚未完成改成已经完成。[出处](https://github.com/op7418/Humanizer-zh/blob/main/SKILL.md)

- [中文技术文档写作规范](https://github.com/ruanyf/document-style-guide) — 中文技术文档的标题、文本、段落、数值与标点规范。[文本](https://github.com/ruanyf/document-style-guide/blob/master/docs/text.md) · [段落](https://github.com/ruanyf/document-style-guide/blob/master/docs/paragraph.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/ruanyf/document-style-guide?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/ruanyf/document-style-guide/stargazers) · [副本](vendor/ruanyf/document-style-guide)<!-- /source-meta -->

  **规则：** 一个段落只讲一个中心，把中心句放在段首，其余句子解释或支持它。[出处](https://github.com/ruanyf/document-style-guide/blob/master/docs/paragraph.md)

- [中文文案排版指北](https://github.com/sparanoid/chinese-copywriting-guidelines) — 中英文混排中的空格、标点、全半角与专有名词写法。[正文](https://github.com/sparanoid/chinese-copywriting-guidelines/blob/master/README.zh-Hans.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/sparanoid/chinese-copywriting-guidelines?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/sparanoid/chinese-copywriting-guidelines/stargazers) · [副本](vendor/sparanoid/chinese-copywriting-guidelines)<!-- /source-meta -->

  **规则：** 中文与英文单词之间加空格；“豆瓣FM”等官方固定名称保持原写法。[出处](https://github.com/sparanoid/chinese-copywriting-guidelines/blob/master/README.zh-Hans.md)

- [Google Developer Documentation Style Guide](https://developers.google.com/style/) — 英文技术文档的语气、操作步骤、链接与格式规范。[要点](https://developers.google.com/style/highlights) <!-- article-copy --> · [Markdown 正文](vendor/articles/google-style-highlights.md)<!-- /article-copy -->

  **规则：** 操作说明先写适用条件，再写动作，避免读者执行后才看到限制。[出处](https://developers.google.com/style/highlights)

- [Organizing Large Documents](https://developers.google.com/tech-writing/two/large-docs) — Google 的长技术文档组织课程，附提纲、导语和标题的修改练习；适合教程与概念说明，不是通用报告格式。[正文](https://developers.google.com/tech-writing/two/large-docs) <!-- article-copy --> · [Markdown 正文](vendor/articles/organizing-large-documents.md)<!-- /article-copy -->

  **规则：** 在长文档开头交代读者需要的前提、本文覆盖什么及不覆盖什么，再对照成稿检查是否兑现。[出处](https://developers.google.com/tech-writing/two/large-docs)

- [README Checklist](https://github.com/ddbeck/readme-checklist) — Daniel D. Beck 的 README 检查表，帮助读者判断用途并完成首次使用；不是固定栏目模板，进阶文档不必挤进首页。[正文](https://github.com/ddbeck/readme-checklist/blob/main/checklist.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/ddbeck/readme-checklist?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/ddbeck/readme-checklist/stargazers) · [副本](vendor/ddbeck/readme-checklist)<!-- /source-meta -->

  **规则：** README 的上手说明写到读者能完成第一次使用就停，进阶用法移到专门文档。[出处](https://github.com/ddbeck/readme-checklist/blob/main/checklist.md)

- [Diátaxis](https://github.com/evildmp/diataxis-documentation-framework) — 按读者任务区分教程、操作指南、参考与解释；这里选读操作指南章节，适合技术产品文档，不是统一文风模板。[正文](https://github.com/evildmp/diataxis-documentation-framework/blob/main/source/how-to-guides.rst) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/evildmp/diataxis-documentation-framework?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/evildmp/diataxis-documentation-framework/stargazers) · [副本](vendor/evildmp/diataxis-documentation-framework)<!-- /source-meta -->

  **规则：** 面向熟练用户的操作指南只保留完成目标所需的动作；原理说明和完整参数另页链接，不夹进步骤。[出处](https://github.com/evildmp/diataxis-documentation-framework/blob/main/source/how-to-guides.rst)

- [Ten simple rules for writing a technical book](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011305) — Haberman 与 Wilson 的技术教学图书写作指南，用试讲反馈核对前置知识与章节次序；主要针对编程及英文技术教程，不是一般软件 README 模板。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011305) <!-- article-copy --> · [Markdown 正文](vendor/articles/technical-book-writing.md)<!-- /article-copy -->

  **规则：** 写完整章节之前，先向目标读者试讲其中的核心内容，记录他们缺少哪些前置知识，再据反馈调整讲解顺序与例子，不只凭作者直觉排列章节。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011305)

- [Error Message Style Guide — GitHub Agentic Workflows](https://github.com/github/gh-aw) — GitHub 的命令行与配置校验错误文案指南，以正反例说明如何告知预期格式与修复方式；面向英文 CLI/YAML，不是所有产品提示的通用模板。[正文](https://github.com/github/gh-aw/blob/main/docs/src/content/docs/troubleshooting/error-messages.md)

  **规则：** 写输入校验错误时，同时交代无效值、预期格式及可照填的正确例子；不要只报 `invalid repo format`，而应指出需要 `owner/repo` 并给出示例。[出处](https://github.com/github/gh-aw/blob/main/docs/src/content/docs/troubleshooting/error-messages.md)

## 软件工程文档

- [arc42 — 架构说明](https://github.com/arc42/arc42-template) — 架构文档的边界、运行、部署和质量要求，选读官方中文章节；按项目需要取舍，不把十二章当填空配额。[上下文](https://github.com/arc42/arc42-template/blob/main/ZH/adoc/03_context_and_scope.adoc) · [运行](https://github.com/arc42/arc42-template/blob/main/ZH/adoc/06_runtime_view.adoc) · [部署](https://github.com/arc42/arc42-template/blob/main/ZH/adoc/07_deployment_view.adoc) · [质量](https://github.com/arc42/arc42-template/blob/main/ZH/adoc/10_quality_requirements.adoc) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/arc42/arc42-template?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/arc42/arc42-template/stargazers) · [副本](vendor/arc42/arc42-template)<!-- /source-meta -->

  **规则：** 把质量要求写成具体场景，交代发生条件、触发事件和可衡量的响应，不只写“高性能、易扩展”。[出处](https://github.com/arc42/arc42-template/blob/main/ZH/adoc/10_quality_requirements.adoc)

- [ARCHITECTURE.md — 代码导览](https://github.com/matklad/matklad.github.io) — matklad 给开源项目维护者的架构短文，说明代码地图、依赖边界与不变量；面向接手代码，不代替完整设计说明。[正文](https://github.com/matklad/matklad.github.io/blob/master/content/posts/2021-02-06-ARCHITECTURE.md.dj) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/matklad/matklad.github.io?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/matklad/matklad.github.io/stargazers) · [副本](vendor/matklad/matklad.github.io)<!-- /source-meta -->

  **规则：** 把不能违反的依赖关系写明，例如模型层不依赖视图层，不让接手者从代码里猜这些边界。[出处](https://github.com/matklad/matklad.github.io/blob/master/content/posts/2021-02-06-ARCHITECTURE.md.dj)

- [C4 — 架构图检查](https://github.com/simonbrowndotje/c4model) — Simon Brown 的架构图阅读检查表，检查范围、元素类型和关系；不限定绘图工具，也不验证架构本身正确。[正文](https://github.com/simonbrowndotje/c4model/blob/master/diagrams/12-checklist.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/simonbrowndotje/c4model?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/simonbrowndotje/c4model/stargazers) · [副本](vendor/simonbrowndotje/c4model)<!-- /source-meta -->

  **规则：** 检查每个框能否读出名称、类型和职责，区分系统、容器与组件，不只放技术名或图标。[出处](https://github.com/simonbrowndotje/c4model/blob/master/diagrams/12-checklist.md)

- [Rust RFC — 技术提案](https://github.com/rust-lang/rfcs) — Rust 官方提案模板，用使用示例连接详细设计、替代方案和未决问题；可借鉴写法，不照搬社区审批流程。[正文](https://github.com/rust-lang/rfcs/blob/main/0000-template.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/rust-lang/rfcs?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/rust-lang/rfcs/stargazers) · [副本](vendor/rust-lang/rfcs)<!-- /source-meta -->

  **规则：** 用同一组例子先说明使用者会看到什么，再在详细设计中解释这些例子如何实现及其边界情况。[出处](https://github.com/rust-lang/rfcs/blob/main/0000-template.md)

- [Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) — 用简短记录说明架构选择的背景、决定、状态和后果；适合技术决策记录，不代替完整设计文档或验证报告。[正文](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) <!-- article-copy --> · [Markdown 正文](vendor/articles/documenting-architecture-decisions.md)<!-- /article-copy -->

  **规则：** 在决策记录的后果部分同时写收益、代价和新增约束，不只列支持所选方案的理由。[出处](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

- [Kubernetes KEP — 发布与回滚设计](https://github.com/kubernetes/enhancements) — 选读功能启停、升级兼容和回滚问题，补足变更设计中的运行后果；主要面向 Kubernetes，不要求其他项目照填全部流程。[正文](https://github.com/kubernetes/enhancements/blob/master/keps/NNNN-kep-template/README.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/kubernetes/enhancements?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/kubernetes/enhancements/stargazers) · [副本](vendor/kubernetes/enhancements)<!-- /source-meta -->

  **规则：** 回滚设计写清关闭功能后已有工作负载和带新增字段的数据会怎样处理，不只写“关闭开关”。[出处](https://github.com/kubernetes/enhancements/blob/master/keps/NNNN-kep-template/README.md)

- [Run Book Template — 运维手册](https://github.com/SkeltonThatcher/run-book-template) — Skelton Thatcher 的运维文档提问模板，覆盖依赖、恢复与故障处理；仅借鉴文档结构，旧技术和安全示例不作实施建议。[正文](https://github.com/SkeltonThatcher/run-book-template/blob/master/run-book-template.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/SkeltonThatcher/run-book-template?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/SkeltonThatcher/run-book-template/stargazers) · [副本](vendor/skeltonthatcher/run-book-template)<!-- /source-meta -->

  **规则：** 恢复步骤同时写明是否需要先停用服务、哪些业务会受影响，不只给出恢复命令。[出处](https://github.com/SkeltonThatcher/run-book-template/blob/master/run-book-template.md)

- [Ten simple rules for documenting scientific software](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006561) — Benjamin D. Lee 的科研软件文档指南，涉及版本匹配、示例与 API 说明；主要面向科研软件，不替代代码测试。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006561) <!-- article-copy --> · [Markdown 正文](vendor/articles/scientific-software-documentation.md)<!-- /article-copy -->

  **规则：** 发布软件新版本时，将文档标明为该版本适用，并保留旧版文档入口；默认设置发生变化后，旧版本用户仍应能查到与其安装版本一致的说明。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006561)

- [Blameless Incident Postmortem](https://github.com/k3rt4s/security-program-templates) — 用于严重安全事件或重大险情的事后复盘，区分检测盲点和对应整改；是安全事件文档模板，不是通用监管或审批标准。[正文](https://github.com/k3rt4s/security-program-templates/blob/main/incident-response/blameless-postmortem-template.md)

  **规则：** 写检测失效时，先区分“没有采集信号、采集了但未报警、报警了却被忽略”；针对所属情形写具体修复动作，缺少日志证据不能写成“已排除”。[出处](https://github.com/k3rt4s/security-program-templates/blob/main/incident-response/blameless-postmortem-template.md)

- [Writing good CL descriptions](https://github.com/google/eng-practices) — Google 的代码变更说明写作指南，以差例和实例如实交代改了什么、为什么改；可借鉴于 PR 描述，原仓库已归档且命令式标题只是其惯例。[正文](https://github.com/google/eng-practices/blob/master/review/developer/cl-descriptions.md)

  **规则：** 提交代码变更说明前，检查首行能否独立说明具体改动，并在正文写明修改原因和关键取舍；不要让“Fix bug”一类笼统标题代替说明。[出处](https://github.com/google/eng-practices/blob/master/review/developer/cl-descriptions.md)

- [Productskills — PRD Writing](https://github.com/assimovt/productskills) — Tair Asim 的软件产品需求文档写作 skill，给出证据、目标和优先级的正反例；主要面向英文轻量 PRD，固定字数和 P0 数量是作者偏好。[正文](https://github.com/assimovt/productskills/blob/main/skills/prd-writing/SKILL.md)

  **规则：** 给 PRD 的每个核心成功指标配一条防止副作用的反向约束；例如提高新用户激活率时同时监测留存，不把示例数字直接当作真实目标。[出处](https://github.com/assimovt/productskills/blob/main/skills/prd-writing/SKILL.md)

- [Google AIP-192 — Documentation](https://google.aip.dev/192) — Google API Improvement Proposals 对 Protocol Buffers 公共接口注释的写作要求，聚焦默认值与行为边界；适用于 proto API 参考文档，不是所有 REST 接口的强制规范。[正文](https://github.com/aip-dev/google.aip.dev/blob/master/aip/general/0192.md)

  **规则：** 为带默认行为的请求字段写清“未传时会怎样”，不能只列字段类型；例如 `page_size` 省略时默认 50，就应在字段注释中写明。[出处](https://github.com/aip-dev/google.aip.dev/blob/master/aip/general/0192.md)

- [Keep a Changelog 2.0](https://github.com/olivierlacan/keep-a-changelog) — Olivier Lacan 的软件变更日志写作约定，按用户影响整理六类变更，并区分持续记录与单次发布说明；适用于软件项目 CHANGELOG，不是发布公告模板。[正文](https://github.com/olivierlacan/keep-a-changelog/blob/main/source/en/2.0.0/index.html.md) · [MIT 许可](https://github.com/olivierlacan/keep-a-changelog/blob/main/LICENSE)

  **规则：** 功能计划移除时，先在一个版本的 `Deprecated` 项中写明预计移除的版本；只在后续版本真正删除时列为 `Removed`，让用户有时间迁移。[出处](https://keepachangelog.com/en/2.0.0/#ignoring-deprecations)

## 技术报告

- [GB/T 7713.3-2014《科技报告编写规则》](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=E2BA32B0F5E570E5844A9E7E2D42393F) — 现行中国国家标准，规范科技报告的组成、编写与编排；适用于中国科技报告，不替代学科细则、项目要求与保密审查。[正文](https://openstd.samr.gov.cn/bzgk/std/newGbInfo?hcno=E2BA32B0F5E570E5844A9E7E2D42393F) · [科技部说明](https://www.most.cn/ztzl/jlkjbg/kjbgxxjl/201409/t20140915_115564.html)

  **规则：** 先把科技报告拆成前置、正文、结尾三部分；正文自拟标题并分章、节，按“引言—主体—结论与建议—参考文献”组织，摘要和目次留在前置部分。[出处](https://www.most.cn/ztzl/jlkjbg/kjbgxxjl/201409/t20140915_115564.html)

- [Drafting Technical Reports: practical guidance](https://www.iso.org/files/live/sites/isoorg/files/developing_standards/Drafting/Drafting-Technical-Reports-Practical-Guidance.pdf) — ISO Technical Report（TR）起草指南，区分信息性报告与规范性文件；仅适用于 ISO 标准交付物，不是一般研发报告或中国科技报告的通用模板。[正文](https://www.iso.org/files/live/sites/isoorg/files/developing_standards/Drafting/Drafting-Technical-Reports-Practical-Guidance.pdf)

  **规则：** 起草 ISO TR 时逐句检查：不要把 `shall`、`should`、`may` 或命令式指令写成报告自身规定；引用其他标准时精确交叉引用，并说明要求来自被引用标准。[出处](https://www.iso.org/files/live/sites/isoorg/files/developing_standards/Drafting/Drafting-Technical-Reports-Practical-Guidance.pdf#page=2)

## 专利写作

- [WIPO Patent Drafting Manual](https://www.wipo.int/publications/en/details.jsp?id=4706) — 世界知识产权组织的专利撰写手册，用实例讲权利要求层次、术语、说明书支持与附图；适合跨法域起草训练，具体申请仍须核对目标专利局现行规则。[说明书支持（第六单元第 10 节）](https://www.wipo.int/edocs/pubdocs/zh/wipo-pub-867-23-zh-wipo-patent-drafting-manual.pdf#page=108) <!-- article-copy --> · [Markdown 阅读索引](vendor/articles/wipo-patent-drafting-manual.md)<!-- /article-copy -->

  **规则：** 起草时逐项检查权利要求的概括范围是否有说明书依据，不把单个实施例扩写成未经支持的全部情形。[出处](https://www.wipo.int/edocs/pubdocs/zh/wipo-pub-867-23-zh-wipo-patent-drafting-manual.pdf#page=108)

- [EPO Guidelines F-IV, 3.4 — Independent and Dependent Claims](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_3_4.html) — 欧洲专利局 2026 年审查指南中的独立与从属权利要求；适用 EPC 审查，不构成其他法域的法律意见或授权保证。[正文](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_3_4.html) <!-- article-copy --> · [Markdown 摘要](vendor/articles/epo-dependent-claims.md)<!-- /article-copy -->

  **规则：** 把从属权利要求的引用链展开，确认它保留被引用权利要求的全部特征，再加入进一步限定。[出处](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_3_4.html)

- [MPEP 2173.05(e) — Lack of Antecedent Basis](https://www.uspto.gov/web/offices/pac/mpep/s2173.html) — 美国 MPEP 2173.05(e) 的术语指代审查，节内标为 R-01.2024；缺少显式先行词不当然等于不清楚。[正文](https://www.uspto.gov/web/offices/pac/mpep/s2173.html) <!-- article-copy --> · [Markdown 摘要](vendor/articles/uspto-antecedent-basis.md)<!-- /article-copy -->

  **规则：** 逐个核对“该／所述”的指代；前文有两个同名部件时，把后续指称写到能唯一确定对象。[出处](https://www.uspto.gov/web/offices/pac/mpep/s2173.html)

- [中国专利.skill — 申请文件对照](https://github.com/handsomestWei/patent-disclosure-skill) — 中国发明／实用新型申请稿的权利要求、说明书与附图对照；仅选读起草检查，不代替专业审查。[正文](https://github.com/handsomestWei/patent-disclosure-skill/blob/main/skills/patent-application/prompts/consistency.md) · [专利法（2020 修正）](https://www.cnipa.gov.cn/art/2020/11/23/art_97_155167.html) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/handsomestWei/patent-disclosure-skill?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/handsomestWei/patent-disclosure-skill/stargazers) · [副本](vendor/handsomestwei/patent-disclosure-skill)<!-- /source-meta -->

  **规则：** 给每项权利要求列出对应的说明书内容、实施方式和必要附图；对不上时先修文稿，不把脚本通过当作充分公开。[出处](https://github.com/handsomestWei/patent-disclosure-skill/blob/main/skills/patent-application/prompts/consistency.md)

- [CN Patent Disclosure — 技术方案展开](https://github.com/cycloneha/cn-patent-disclosure-writing-skill) — 中文技术交底书的步骤、公式与实施例表达；用于中国发明专利起草，须按现行指南复核，不保证授权。[正文](https://github.com/cycloneha/cn-patent-disclosure-writing-skill/blob/main/skills/cn-patent-disclosure-docx/references/03-technical-solution.md) · [2026 施行修订说明](https://www.cnipa.gov.cn/art/2025/11/13/art_66_202561.html) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/cycloneha/cn-patent-disclosure-writing-skill?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/cycloneha/cn-patent-disclosure-writing-skill/stargazers) · [副本](vendor/cycloneha/cn-patent-disclosure-writing-skill)<!-- /source-meta -->

  **规则：** 写完每个核心步骤，说明产出的中间量是什么意思、如何进入下一步，不只列公式和定义。[出处](https://github.com/cycloneha/cn-patent-disclosure-writing-skill/blob/main/skills/cn-patent-disclosure-docx/references/03-technical-solution.md)

- [EPO Guidelines F-IV, 2.2 — Two-part Form](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_2_2.html) — 欧洲专利局 2026 年指南的两段式权利要求写法，附快门示例；仅用于 EPC 审查中适当情形下的独立权利要求，不是法律意见或授权保证。[正文](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_2_2.html) <!-- article-copy --> · [Markdown 摘要](vendor/articles/epo-two-part-form.md)<!-- /article-copy -->

  **规则：** 起草两段式独立权利要求时，前序只需列出界定主题所需、与发明有关的已知特征；若改进仅在快门，不必再罗列镜头和取景器。[出处](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_2_2.html)

- [EPO Guidelines F-IV, 4.4 — General Statements and Claim-like Clauses](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_4_4.html) — 欧洲专利局 2026 年指南对说明书中扩张保护范围的兜底句和类权利要求条款的处理；适用于 EPC 审查，不是其他法域的起草准则或法律意见。[正文](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_4_4.html) <!-- article-copy --> · [Markdown 摘要](vendor/articles/epo-general-statements.md)<!-- /article-copy -->

  **规则：** 复核欧洲专利申请说明书时，删除声称保护范围涵盖“发明精神”或“所有等同物”的兜底句；需要说明范围时，准确指向正式权利要求。[出处](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_4_4.html)

- [EPO Guidelines F-IV, 4.20 — "Comprising" vs "Consisting of"](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_4_20.html) — 欧洲专利局 2026 年审查指南对开放式与封闭式权利要求用语的解释；限 EPC 审查，不是其他法域的通用写法或授权保证。[正文](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_4_20.html)

  **规则：** 核对英文权利要求的“comprising”与“consisting of”：允许不妨碍方案工作的附加特征时用前者；只有确实排除附加特征才用后者，并核对原申请依据。[出处](https://www.epo.org/en/legal/guidelines-epc/2026/f_iv_4_20.html)

- [EPO G 1/25 — Claims and Description (Notice, 2026-11-10)](https://www.epo.org/en/legal/official-journal/notice-10-november-2026) — EPO 依据 2026 年 9 月 G 1/25 判决解释权利要求与说明书应在何种条件下协调，附必备／附加特征正反例；限 EPC 审查、异议，11 月 10 日网页为拟刊 OJ 预览，后续正式版为准。[正文](https://www.epo.org/en/legal/official-journal/notice-10-november-2026)

  **规则：** 修改欧洲专利独立权利要求后，若特征 C 已列为必备，检查说明书是否仍称 C 为 `may` 或 `optional`；使 C 看似可选的冲突表述须修正，不能仅因实施例含额外特征就删去实施例。[出处](https://www.epo.org/en/legal/official-journal/notice-10-november-2026)

- [EPO Guidelines A-IX, 7.5.5 — Consistent Reference Signs in Drawings](https://www.epo.org/en/legal/guidelines-epc/2026/a_ix_7_5_5.html) — 欧洲专利局 2026 年审查指南对跨图附图标记及多实施例编号例外的说明；限 EPC 申请附图，不是其他法域的标准或授权保证。[正文](https://www.epo.org/en/legal/guidelines-epc/2026/a_ix_7_5_5.html)

  **规则：** 校对同一技术特征在各张附图中的标记：原则上同号；若不同实施例用 `115`、`215` 表示图 1、图 2 的对应特征，须在说明书解释编号前缀，避免读者误认为是无关部件。[出处](https://www.epo.org/en/legal/guidelines-epc/2026/a_ix_7_5_5.html)

- [CNIPA《专利审查指南》2026 修订：AI 模型披露](https://www.cnipa.gov.cn/art/2025/11/13/art_74_202560.html) — 国家知识产权局令第84号（2026年1月1日起施行）对 AI／算法发明说明书的模型构建、训练参数及场景输入输出披露要求；限中国发明专利审查，不是法律意见或授权保证。[正文](https://www.cnipa.gov.cn/art/2025/11/13/art_74_202560.html)

  **规则：** 若方案涉及模型构建或训练，说明书一般应写清必要模块、层级／连接、训练步骤和参数；若模型用于具体领域或场景，还应说明场景结合方式及输入、输出数据的设置关系，不能只写“使用模型得到结果”。[出处](https://www.cnipa.gov.cn/art/2025/11/13/art_74_202560.html)

## 学术论文

- [Ten Simple Rules for Structuring Papers](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005619) — 围绕中心贡献，用“背景—内容—结论”组织科学论文；适合研究论文的结构修改，仍须遵守学科和期刊规范。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005619) <!-- article-copy --> · [Markdown 正文](vendor/articles/ten-simple-rules-structuring-papers.md)<!-- /article-copy -->

  **规则：** 按逐步支持中心贡献的逻辑组织结果小节，为各项判断配数据和图表，而不是照实验日期排列。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005619)

- [Organizing Literature Reviews: The Basics](https://writingcenter.gmu.edu/writing-resources/research-based-writing/organizing-literature-reviews-the-basics) — 乔治梅森大学写作中心的综述指南：围绕研究问题比较文献，把提纲写成有证据支持的判断；不替代系统综述的方法规范。[正文](https://writingcenter.gmu.edu/writing-resources/research-based-writing/organizing-literature-reviews-the-basics) <!-- article-copy --> · [Markdown 摘要](vendor/articles/organizing-literature-reviews.md)<!-- /article-copy -->

  **规则：** 按研究问题把不同文献的观点归组，再把主题标签改写成由该组证据支持的判断句。[出处](https://writingcenter.gmu.edu/writing-resources/research-based-writing/organizing-literature-reviews-the-basics)

- [Ten Simple Rules for Writing a Response to Reviewers](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005730) — 英文期刊返修的逐点回复指南，区分审稿意见、回应和稿件改动；仍须遵守目标期刊要求，不得虚构补做的实验。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005730) <!-- article-copy --> · [Markdown 正文](vendor/articles/response-to-reviewers.md)<!-- /article-copy -->

  **规则：** 保留审稿意见原文，逐点回应；一条意见含两个独立问题时，拆开分别回答。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1005730)

- [Ten Simple Rules for Writing a Paper about Scientific Software](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008390) — 科学软件论文的写作指南，区分研究贡献、使用教程和版本文档；主要面向计算研究，不替代软件评测或复现证据。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008390) <!-- article-copy --> · [Markdown 正文](vendor/articles/scientific-software-papers.md)<!-- /article-copy -->

  **规则：** 论文正文写研究问题、算法创新和结果；超过几句的使用教程移到附录或与论文版本对应的文档。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008390)

- [Reviewing Academic Papers](https://github.com/jtleek/reviews) — Jeff Leek 的审稿写作指南，区分主要问题、次要问题和笔误；源于研究组惯例，评审标准仍以目标期刊为准。[正文](https://github.com/jtleek/reviews/blob/master/README.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/jtleek/reviews?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/jtleek/reviews/stargazers) · [副本](vendor/jtleek/reviews)<!-- /source-meta -->

  **规则：** 每条主要批评都指向具体图表、段落或结果，写清问题所在，不只说“论证不充分”。[出处](https://github.com/jtleek/reviews/blob/master/README.md)

- [Ten Simple Rules for Designing Graphical Abstracts](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011789) — 以科研图形摘要为对象，说明图符、阅读方向和箭头语义，附对照图；主要用于论文的视觉概览，不能替代正文摘要与结果证据。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011789)

  **规则：** 同一张图形摘要若用箭头分别表示处理流程和指标上升，应把两种箭头画成明显不同的样式，并标明各自含义。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011789)

- [Ten Simple Rules for Typographically Appealing Scientific Texts](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008458) — 科研文本的字体、公式和表格排版指南，附正反例；主要面向美式英语，须服从目标期刊规范。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008458) <!-- article-copy --> · [Markdown 正文](vendor/articles/scientific-text-typography.md)<!-- /article-copy -->

  **规则：** 科研结果表的文字列左对齐，数值列右对齐并使用等宽数字，让不同位数的结果便于比较。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008458)

- [Ten Simple Rules for Reducing Overoptimistic Reporting in Methodological Computational Research](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004191) — 计算方法论文的性能比较与结果报告指南，提醒作者避免只展示有利数据；以计算生物学为主要语境，不代替独立评估。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004191) <!-- article-copy --> · [Markdown 正文](vendor/articles/overoptimistic-method-reporting.md)<!-- /article-copy -->

  **规则：** 撰写方法比较结果时，先写清数据集纳入标准，再报告所有符合标准的数据集结果；不能只挑让新方法表现更好的样本。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004191)

- [Ten Simple Rules for writing algorithmic bioinformatics conference papers](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007742) — 算法型生物信息学会议论文的方法描述与评测写法，来自作者的审稿经验；主要适用 RECOMB、WABI 等算法论文，不是会议官方录用标准。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007742) <!-- article-copy --> · [Markdown 正文](vendor/articles/algorithmic-bioinformatics-conference-papers.md)<!-- /article-copy -->

  **规则：** 写算法方法节时，先分别定义输入及其假设、目标输出，再用伪代码或公式说明算法如何完成转换，不让操作流水账取代算法定义。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007742)

- [Ten simple rules for writing a Registered Report](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1010571) — Henderson 与 Chambers 的注册报告写作指南，区分研究前的批准方案与研究后的探索性分析；仅适用于 Registered Reports 的两阶段稿件。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1010571) <!-- article-copy --> · [Markdown 正文](vendor/articles/registered-report-writing.md)<!-- /article-copy -->

  **规则：** 在注册报告第二阶段论文中，将第1阶段批准方案之外的数据依赖型分析单列为“探索性分析”，说明它用于提出待验证的假设，不写成预先计划的确认性检验。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1010571)

- [Ten simple rules for carrying out and writing meta-analyses](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006922) — 定量系统综述的异质性检查与结果论证；以生物医学研究为例，2019 年方法建议须结合 PRISMA 2020 和具体学科规范。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006922)

  **规则：** 研究间效应差异较大时，不要只改用随机效应模型；还应报告 I² 等异质性指标，研究数量足够时分析亚组或元回归能否解释差异，并注明未解释的部分。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1006922)

- [Ten Simple Rules for Writing a Reply Paper](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004536) — 公开回应已发表科研论文的反驳文章写作方法，侧重核对原论文的判据和证据；不同于返修时给审稿人的回复，案例偏生物学，仍须遵守目标期刊要求。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004536)

  **规则：** 写公开的论文回应时，先按原作者自己的判断标准复核其结论；若原文证据与其标准矛盾，就列出标准、对应结果和推论问题，而不是另换一套评价标准。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004536)

- [Ten Simple (Empirical) Rules for Writing Science](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004205) — Weinberger 等对八个学科逾百万篇科研摘要的文风与被引关联分析，提醒改写英文摘要时不要盲目删掉具体研究信息；被引数不是写作质量，也不能据相关性推断因果。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004205)

  **规则：** 精简英文论文摘要时，先标出研究对象、方法和关键结果等可检索的具体信息，只删重复套话，不为缩短字数而抹掉这些内容；原文观察到的被引关联不等于“加字就会增引”。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1004205)

- [Limited by our limitations](https://pmc.ncbi.nlm.nih.gov/articles/PMC6684501/) — Paula T. Ross 与 Nikki L. Bibler Zaidi 用具体研究示例拆解局限讨论，区分研究设计、数据收集、分析与结果效度，并给出从识别、解释影响到替代方案和减轻措施的写法；案例主要来自医学教育研究，不是期刊通用格式。[正文](https://pmc.ncbi.nlm.nih.gov/articles/PMC6684501/)

  **规则：** 对每项重要局限，写明其来源、对结果或结论的影响、可考虑的替代方法，以及已采取的减轻措施；不要只罗列“小样本”等标签。[出处](https://pmc.ncbi.nlm.nih.gov/articles/PMC6684501/)

## 科研项目申请

- [Ten simple rules to leverage large language models for getting grants](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011863) — Elizabeth Seckel、Brandi Y. Stephens 与 Fatima Rodriguez 的英文科研资助申请 AI 辅助指南，涵盖政策核对、隐私、初稿、逐节反馈与事实核验；资助方政策示例截至 2024 年，实际申请须以当期公告为准。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011863) · [CC BY 4.0](https://journals.plos.org/ploscompbiol/s/licenses-and-copyright)

  **规则：** 按作者建议，先由申请人自己写出每节初稿，再让模型针对该节给修改建议；不要从几句想法直接让模型代写申请书。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1011863)

## 小说写作

- [Steering the Craft](https://www.ursulakleguin.com/steering-the-craft) — Le Guin 的英语叙事写作练习，训练句子节奏、视角和叙述距离；适合小说与叙事散文，不套固定情节公式。[第一章节选](https://lithub.com/a-writing-lesson-from-ursula-k-leguin/) <!-- article-copy --> · [Markdown 摘要](vendor/articles/steering-the-craft.md)<!-- /article-copy -->

  **规则：** 把叙事段落大声读出来，检查句子的声音和节奏是否推动阅读，再修改绊住耳朵的地方。[出处](https://lithub.com/a-writing-lesson-from-ursula-k-leguin/)

- [Fiction Writing Basics](https://owl.purdue.edu/owl/subject_specific_writing/creative_writing/writers/fiction_writing_basics/index.html) — 小说入门讲义，从人物行动、对白和因果关系组织故事；以英语叙事为主，保留概述与实验性写法的空间。[正文](https://owl.purdue.edu/owl/subject_specific_writing/creative_writing/writers/fiction_writing_basics/index.html) <!-- article-copy --> · [Markdown 摘要](vendor/articles/fiction-writing-basics.md)<!-- /article-copy -->

  **规则：** 把人物标签落实为场景里的选择、行动或对白，让读者据此判断性格；必要的概述仍可保留。[出处](https://owl.purdue.edu/owl/subject_specific_writing/creative_writing/writers/fiction_writing_basics/index.html)

- [Ping-Pong Dialogue](https://emmadarwin.substack.com/p/ping-pong-dialogue) — 用改写示例把轮流报台词的对白放回小说场景；主要面向英语叙事，不要求每句台词都配动作。[正文](https://emmadarwin.substack.com/p/ping-pong-dialogue) <!-- article-copy --> · [Markdown 摘要](vendor/articles/ping-pong-dialogue.md)<!-- /article-copy -->

  **规则：** 对话像轮流报台词时，把无关寒暄压成叙述，把有作用的动作、目光或未说出的想法放回场景。[出处](https://emmadarwin.substack.com/p/ping-pong-dialogue)

- [Creative Writing Skills — 限知视角与修订](https://github.com/haowjy/creative-writing-skills) — 选读人物视角与修订规则及反例；主要面向英语小说，不采用整套多代理流程或把作者的标点偏好当通则。[正文](https://github.com/haowjy/creative-writing-skills/blob/main/skills/writing-principles/SKILL.md) · [反例](https://github.com/haowjy/creative-writing-skills/blob/main/skills/writing-principles/resources/failure-modes.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/haowjy/creative-writing-skills?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/haowjy/creative-writing-skills/stargazers) · [副本](vendor/haowjy/creative-writing-skills)<!-- /source-meta -->

  **规则：** 采用人物限知视角时，逐句核对人物此刻实际知道什么，不把大纲中的真相直接写进人物的认知。[出处](https://github.com/haowjy/creative-writing-skills/blob/main/skills/writing-principles/SKILL.md)

- [Chinese Novelist — 对话指南](https://github.com/PenglongHuang/chinese-novelist-skill) — 中文小说对白的潜台词、节奏和角色区分，附正反例；仅选读对话指南，不把章数、字数或章末钩子当通用要求。[正文](https://github.com/PenglongHuang/chinese-novelist-skill/blob/master/references/guides/dialogue-writing.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/PenglongHuang/chinese-novelist-skill?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/PenglongHuang/chinese-novelist-skill/stargazers) · [副本](vendor/penglonghuang/chinese-novelist-skill)<!-- /source-meta -->

  **规则：** 暂时遮住说话人标签，检查能否从用词、句式和语气识别人物；无法区分时，先改各自的说话方式。[出处](https://github.com/PenglongHuang/chinese-novelist-skill/blob/master/references/guides/dialogue-writing.md)

- [On the Many Different Engines That Power a Short Story](https://lithub.com/on-the-many-different-engines-that-power-a-short-story/) — Lincoln Michel 的英语短篇创作讲义，用词语联想推动故事，附试写与修改示例；不是通用情节公式。[正文](https://lithub.com/on-the-many-different-engines-that-power-a-short-story/) <!-- article-copy --> · [Markdown 摘要](vendor/articles/short-story-engines.md)<!-- /article-copy -->

  **规则：** 从首句圈出两三个关键词，列出 10–20 个联想词；试写时每句用到其中一个，修改时撤去限制，删改生硬重复。[出处](https://lithub.com/on-the-many-different-engines-that-power-a-short-story/)

- [Black Finnegan — Joyce Voice](https://lithub.com/black-finnegan-on-william-melvin-kelley-james-joyce-and-the-avant-garde-of-the-subaltern/) — Benjamin Hale 记录 Kelley 以叙述人称切换训练小说的外部行动与人物内心；主要用于英语小说试写，不是通用结构配方。[正文](https://lithub.com/black-finnegan-on-william-melvin-kelley-james-joyce-and-the-avant-garde-of-the-subaltern/) <!-- article-copy --> · [Markdown 摘要](vendor/articles/black-finnegan-joyce-voice.md)<!-- /article-copy -->

  **规则：** 试写英语小说段落时，先用第三人称过去时写一句外部行动，再用第一人称现在时写两句人物内心；改稿时不必保留固定句数。[出处](https://lithub.com/black-finnegan-on-william-melvin-kelley-james-joyce-and-the-avant-garde-of-the-subaltern/)

- [Psychic Distance in Creative Writing](https://www.unr.edu/writing-speaking-center/writing-speaking-resources/psychic-distance-in-creative-writing) — 内华达大学里诺分校写作中心用同一场景的五级改写说明叙事距离；适用于英语小说与叙事散文，五级是分析工具而非固定写作公式。[正文](https://www.unr.edu/writing-speaking-center/writing-speaking-resources/psychic-distance-in-creative-writing) <!-- article-copy --> · [Markdown 摘要](vendor/articles/psychic-distance-in-creative-writing.md)<!-- /article-copy -->

  **规则：** 修改人物焦点段落时，标出远景交代与人物感官、措辞的切换；若从外部背景突然跳进内心让读者失去定位，就用人物偏好或即时反应作过渡。[出处](https://www.unr.edu/writing-speaking-center/writing-speaking-resources/psychic-distance-in-creative-writing)

- [Structuring Your Story’s Scenes, Pt. 10 — Scene Sequel Decisions](https://www.helpingwritersbecomeauthors.com/structuring-your-storys-sequels-pt-10/) — K.M. Weiland 以《傲慢与偏见》等例子解释场景后续（sequel）中何时明写人物的决定；适用于英语小说的场景衔接修订，不把 Swain 模型当作通用情节公式。[正文](https://www.helpingwritersbecomeauthors.com/structuring-your-storys-sequels-pt-10/)

  **规则：** 修订相邻场景时，先写出人物面对的两难与选择；若下一场的行动已说明其决定，就删去重复的内心宣告，只有决定本身构成人物转折或必要衔接时才明写。[出处](https://www.helpingwritersbecomeauthors.com/structuring-your-storys-sequels-pt-10/)

- [Subtext You Can Build](https://www.notmfa.com/craft/form-not-formula-subtext-design) — Matthew Cricchio 以原创场景说明潜台词的“说出／未说／不可说”层次，并将人物目标、隐瞒代价、动作物件与风险升级连成修订方法；适用于英语小说场景，不是 AI 原生 skill 或通用情节公式。原站未确认全文转载许可，仅收录独立中文编辑摘要。[正文](https://www.notmfa.com/craft/form-not-formula-subtext-design)

  **规则：** 为每位说话人标一个即时目标动词，再写出直说的私人代价；用一个动作或物件泄露压力，并在五轮交流内至少让风险升级一次。[出处](https://www.notmfa.com/craft/form-not-formula-subtext-design)

## 诗歌写作

- [Some Thoughts on the Integrity of the Single Line in Poetry](https://poets.org/text/some-thoughts-integrity-single-line-poetry) — Alberto Ríos 用分行对照讨论停顿、跨行和诗行的独立意味；主要谈英语抒情诗，代表作者的一种诗学观点。[正文](https://poets.org/text/some-thoughts-integrity-single-line-poetry) <!-- article-copy --> · [Markdown 摘要](vendor/articles/integrity-of-the-poetic-line.md)<!-- /article-copy -->

  **规则：** 逐一比较断行前后：若只是拖延信息，没有必要的停顿或意义变化，就考虑合并诗行。[出处](https://poets.org/text/some-thoughts-integrity-single-line-poetry)

- [Image in Poetry — Exercises](https://owl.purdue.edu/owl/subject_specific_writing/writing_in_literature/image_in_poetry/exercises.html) — 从具体观察练习诗歌意象，让物象与观察者的情绪发生联系；以英语诗歌教学为主，不代替中文格律规范。[正文](https://owl.purdue.edu/owl/subject_specific_writing/writing_in_literature/image_in_poetry/exercises.html) <!-- article-copy --> · [Markdown 摘要](vendor/articles/poetic-image-exercises.md)<!-- /article-copy -->

  **规则：** 从一个物体的具体观察出发，让细节带出观察者的想法或情绪，检查写下的是意象而不只是物品说明。[出处](https://owl.purdue.edu/owl/subject_specific_writing/writing_in_literature/image_in_poetry/exercises.html)

- [Flying Revision’s Flag](https://poets.org/text/flying-revisions-flag) — 诗人 Donald Hall 谈修改如何改变诗的结构、声音和内容；是英语诗人的创作经验，不是固定修改次数或形式要求。[正文](https://poets.org/text/flying-revisions-flag) <!-- article-copy --> · [Markdown 摘要](vendor/articles/flying-revisions-flag.md)<!-- /article-copy -->

  **规则：** 修改卡住时，试把同一首诗改成另一种分节或节律安排，再比较新形式带出的内容，不只替换同义词。[出处](https://poets.org/text/flying-revisions-flag)

- [More than the Birds, Bees, and Trees: A Closer Look at Writing Haibun](https://poets.org/text/more-birds-bees-and-trees-closer-look-writing-haibun) — Aimee Nezhukumatathil 的英语俳文写作讲义，说明散文与俳句如何相互照应；允许结构实验，不把五七五当跨语言通则。[正文](https://poets.org/text/more-birds-bees-and-trees-closer-look-writing-haibun) <!-- article-copy --> · [Markdown 摘要](vendor/articles/writing-haibun.md)<!-- /article-copy -->

  **规则：** 将散文与俳句合读，检查短诗的意象是否因前文交代的经历而获得更具体的意味。[出处](https://poets.org/text/more-birds-bees-and-trees-closer-look-writing-haibun)

- [The 'Technique' of Rereading](https://poets.org/text/technique-rereading) — Marvin Bell 的英语诗歌创作讲座，用逐句重读追踪换词、意象和语气怎样推进一首诗；适合诗稿修改，不是通用情节或诗体公式。[正文](https://poets.org/text/technique-rereading) <!-- article-copy --> · [Markdown 摘要](vendor/articles/poetry-technique-rereading.md)<!-- /article-copy -->

  **规则：** 重读诗稿时，挑出一句里偏离日常说法的关键词，沿后文追踪它引出的意象与意义变化，检查诗节有没有推进，而不只评判单行是否漂亮。[出处](https://poets.org/text/technique-rereading)

- [The Peril of the Poetry Reading: The Page Versus the Performance](https://poets.org/text/peril-poetry-reading-page-versus-performance) — David Groff 讨论纸面诗与现场朗读的不同，并提醒声音表演可能遮掩纸面文字问题；针对英语纸面诗，不是表演诗的通用评判。[正文](https://poets.org/text/peril-poetry-reading-page-versus-performance)

  **规则：** 对主要供纸面阅读的诗稿，朗读后再让读者静默阅读；标出只能靠朗诵语速和语气才能读顺的诗句，优先修改文字或分行，不用表演遮掩稿面缺陷。[出处](https://poets.org/text/peril-poetry-reading-page-versus-performance)

- [June Jordan’s Guidelines for Critiquing a Poem](https://poets.org/june-jordans-guidelines-critiquing-poem) — June Jordan 的诗稿评议讲义，先辨表达目的与成败，再检查语言和节奏；2026 年书籍选摘，主要面向英语诗歌，不将作者对系动词、标点的偏好当通则。[正文](https://poets.org/june-jordans-guidelines-critiquing-poem)

  **规则：** 给诗稿写评语时，先用一句话说明作品想完成的表达，再各指出一处奏效与一处受阻的具体诗句，最后检查动词、分行和节奏是否支持这个目的。[出处](https://poets.org/june-jordans-guidelines-critiquing-poem)

- [Where It Breaks: Drama, Silence, Speed, and Accrual](https://poets.org/text/where-it-breaks-drama-silence-speed-and-accrual) — Dana Levin 的英语诗歌随笔，讨论分行如何安排情绪停顿、阅读速度与逐步累积；聚焦自由诗的节奏，不是通用分行公式。[正文](https://poets.org/text/where-it-breaks-drama-silence-speed-and-accrual) <!-- article-copy --> · [Markdown 摘要](vendor/articles/where-it-breaks-drama-silence-speed-accrual.md)<!-- /article-copy -->

  **规则：** 朗读时逐处读出分行的停顿，再检查它是否对应情绪、思路或速度变化；需要先积累再加速时，可让短行逐步收束后接一条长行，让阅读速度随场景变化。[出处](https://poets.org/text/where-it-breaks-drama-silence-speed-and-accrual)

## 歌词写作

- [Berklee Riffs: Natural Music in Language](https://www.berklee.edu/berklee-now/news/berklee-riffs-natural-music-in-language) — Berklee 对 Keppie Coutts 作词课堂的记录：让英语口语重音与旋律安排相互照应；适用于英语歌曲，不是中文声调或所有曲风的通则。[正文](https://www.berklee.edu/berklee-now/news/berklee-riffs-natural-music-in-language) <!-- article-copy --> · [Markdown 摘要](vendor/articles/berklee-natural-stress-lyrics.md)<!-- /article-copy -->

  **规则：** 给英语歌词标出自然朗读时的重读音节，对照旋律强调的位置；若无意中突出弱读词，就尝试调整词或旋律，刻意制造语气错位的情形除外。[出处](https://www.berklee.edu/berklee-now/news/berklee-riffs-natural-music-in-language)

- [Music Composition — Lyric Writing](https://github.com/SJY051/music-composition) — 音乐创作 skill 的英语歌词参考页，重点检查副歌高音、延音的发音是否顺畅；不替代歌手试唱，也不直接套用于中文声调歌曲。[正文](https://github.com/SJY051/music-composition/blob/main/references/songwriting/lyric-writing.md)

  **规则：** 把副歌唱在实际旋律上，逐个检查高音与长音；若延音卡在 `-st`、`-nch` 等辅音连缀上，尝试更适合持续发声的元音或调整音符落点，同时保留歌词原意。[出处](https://github.com/SJY051/music-composition/blob/main/references/songwriting/lyric-writing.md)

## 剧本写作

- [How to Write a Scene](https://johnaugust.com/2007/write-scene) — John August 的英语影视剧本指南，帮助判断一场戏是否必要，以及如何安排人物、地点和开场。[正文](https://johnaugust.com/2007/write-scene) <!-- article-copy --> · [Markdown 摘要](vendor/articles/how-to-write-a-scene.md)<!-- /article-copy -->

  **规则：** 先做删场测试：如果去掉这场戏，故事仍能成立，就重新审视它存在的必要。[出处](https://johnaugust.com/2007/write-scene)

- [How to Write Dialogue](https://johnaugust.com/2007/how-to-write-dialogue) — 影视对白的动机和回应方式，附同一信息的台词对照；主要面向英语剧本，不以自然闲聊代替戏剧目的。[正文](https://johnaugust.com/2007/how-to-write-dialogue) <!-- article-copy --> · [Markdown 摘要](vendor/articles/writing-screen-dialogue.md)<!-- /article-copy -->

  **规则：** 写解释背景的台词前，先明确说话人想让对方怎样反应，再按这个目的安排信息，而不是直接向观众报事实。[出处](https://johnaugust.com/2007/how-to-write-dialogue)

- [Writing Fight Scenes](https://johnaugust.com/2011/writing-fight-scenes) — 通过剧本片段讨论动作场面的取舍，让人物、场地和利害关系进入动作；不把剧本写成逐招编排表。[正文](https://johnaugust.com/2011/writing-fight-scenes) <!-- article-copy --> · [Markdown 摘要](vendor/articles/writing-fight-scenes.md)<!-- /article-copy -->

  **规则：** 挑出由人物、场地和利害关系决定的关键动作，让打斗属于这场戏，不逐拳记录流水账。[出处](https://johnaugust.com/2011/writing-fight-scenes)

- [Avoid CUT TO’s in a Busy Sequence](https://johnaugust.com/2004/avoid-cut-tos-in-a-busy-sequence) — John August 用电影剧本示例说明连续动作场面如何在多处地点间切换焦点；适合英语影视剧本，不是拍摄分镜或通用场景标题规范。[正文](https://johnaugust.com/2004/avoid-cut-tos-in-a-busy-sequence) <!-- article-copy --> · [Markdown 摘要](vendor/articles/screenplay-busy-sequence.md)<!-- /article-copy -->

  **规则：** 同一段连续动作频繁切至不同地点时，用简短的全大写位置提示标明每次叙述焦点，不必反复写完整场景标题或 `CUT TO`。[出处](https://johnaugust.com/2004/avoid-cut-tos-in-a-busy-sequence)

- [Formatting a montage sequence](https://johnaugust.com/2004/formatting-a-montage-sequence) — John August 对比同一场地与跨地点的蒙太奇写法，说明怎样用短场景压缩一段时间；适用于英语影视剧本，不是拍摄分镜或统一强制格式。[正文](https://johnaugust.com/2004/formatting-a-montage-sequence)

  **规则：** 跨地点蒙太奇先用连续短场景呈现：每次换地点只写场景标题和一两句动作；读者能看出这段快剪时，不必再加 `MONTAGE` 标记。[出处](https://johnaugust.com/2004/formatting-a-montage-sequence)

- [Form(at) and Function 3: Stage Directions](https://www.playwrightsrealm.org/aspiring-playwrights-articles/format-and-function-3-stage-directions) — Corey Atkins 以正反例讨论舞台剧舞台指示的取舍，涉及布景、演员表演与调度；主要适用于英语舞台剧，不是影视剧本格式规范。[正文](https://www.playwrightsrealm.org/aspiring-playwrights-articles/format-and-function-3-stage-directions)

  **规则：** 逐条检查舞台指示：若它只替导演规定走位、替设计师指定无关细节，或替演员规定不影响理解的语气，就改写为人物欲望、障碍或动作骨架；保留读者理解场景所必需的信息，并给合作者留下诠释空间。[出处](https://www.playwrightsrealm.org/aspiring-playwrights-articles/format-and-function-3-stage-directions#what-not-to-include-in-your-stage-directions)

## 图表与图解

- [Write helpful alt text](https://developers.google.com/tech-writing/accessibility/self-study/write-alt-text) — Google 技术写作课程用同图不同语境及过短／过长的正反例指导图片替代文本；适用于网页、技术文档和图表，不等于完整的无障碍合规测试。[正文](https://developers.google.com/tech-writing/accessibility/self-study/write-alt-text)

  **规则：** 遇到复杂图表或流程图，先用简短的 alt 文本概括它的用途或主要信息，再在正文提供读者需要核对的数据表或流程说明；不要把整张图的细节塞进 alt。[出处](https://developers.google.com/tech-writing/accessibility/self-study/write-alt-text)

- [FT Visual Vocabulary](https://github.com/Financial-Times/chart-doctor/tree/main/visual-vocabulary) — 《金融时报》的图表选型手册，按偏差、相关、排序、分布等表达目的组织。[正文](https://github.com/Financial-Times/chart-doctor/blob/main/visual-vocabulary/README.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/Financial-Times/chart-doctor?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/Financial-Times/chart-doctor/stargazers) · [副本](vendor/financial-times/chart-doctor)<!-- /source-meta -->

  **规则：** 要表达高于或低于目标的偏差，先标出共同参考线，再用两侧延伸的条形呈现正负变化。[出处](https://github.com/Financial-Times/chart-doctor/blob/main/visual-vocabulary/README.md)

- [AntV Chart Visualization](https://github.com/antvis/chart-visualization-skills) — 按趋势、比较、占比与关系选图；完整流程会将输入数据发送至远程 AntV API。[选型规则](https://github.com/antvis/chart-visualization-skills/blob/master/skills/chart-visualization/SKILL.md#图表选择指南) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/antvis/chart-visualization-skills?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/antvis/chart-visualization-skills/stargazers) · [副本](vendor/antvis/chart-visualization-skills)<!-- /source-meta -->

  **规则：** 先按表达任务选图：时间变化用折线、分类比较用条形，不以现成模板代替选型。[出处](https://github.com/antvis/chart-visualization-skills/blob/master/skills/chart-visualization/SKILL.md)

- [Scientific Visualization](https://github.com/K-Dense-AI/scientific-agent-skills/tree/main/skills/scientific-visualization) — 科研图表的坐标、误差线、配色和多面板布局规范，附 Python 绘图示例。[正文](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-visualization/SKILL.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/K-Dense-AI/scientific-agent-skills?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/K-Dense-AI/scientific-agent-skills/stargazers) · [副本](vendor/k-dense-ai/scientific-agent-skills)<!-- /source-meta -->

  **规则：** 画误差线时写明它表示标准差、标准误还是置信区间，并交代样本量及独立重复单位。[出处](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-visualization/SKILL.md)

- [Visual Explainer](https://github.com/nicobailon/visual-explainer) — 所选 v0.12.0 默认单文件 HTML 与手写 SVG，Mermaid 按需使用；组织机制图并标明箭头动作，须在浏览器检查。[图解规则](https://github.com/nicobailon/visual-explainer/blob/main/plugins/visual-explainer/SKILL.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/nicobailon/visual-explainer?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/nicobailon/visual-explainer/stargazers) · [副本](vendor/nicobailon/visual-explainer)<!-- /source-meta -->

  **规则：** 给图解箭头标明“写入、失效、轮询”等动作，让读者知道连线代表什么。[出处](https://github.com/nicobailon/visual-explainer/blob/main/plugins/visual-explainer/SKILL.md)

- [Baoyu Infographic](https://github.com/JimLiu/baoyu-skills/tree/main/skills/baoyu-infographic) — 信息图的结构与画风分开选择，覆盖时间线、对比、层级、循环等布局。[布局](https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-infographic/SKILL.md#layout-gallery-21) · [风格](https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-infographic/SKILL.md#style-gallery-22) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/JimLiu/baoyu-skills?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/JimLiu/baoyu-skills/stargazers) · [副本](vendor/jimliu/baoyu-skills)<!-- /source-meta -->

  **规则：** 先按信息关系选布局，再选画风；比较、层级、时间线等结构不因换画风而改变。[出处](https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-infographic/SKILL.md)

- [Dashboard Design Guidebook](https://www.digital.go.jp/resources/dashboard-guidebook) — 日本数字厅的仪表盘设计指南，用正反例说明布局、配色和图表；面向决策与概览页面，Power BI 模板是配套工具。[正文](https://www.digital.go.jp/assets/contents/node/basic_page/field_ref_resources/1948e3cd-736a-4378-9e31-039b08d11106/2a3a0ebc/20260331_resources_dashboard-guidebook_guidebook_02.pdf) <!-- article-copy --> · [Markdown 正文](vendor/articles/dashboard-design-guidebook.md)<!-- /article-copy -->

  **规则：** 把仪表盘图表对齐到统一布局网格，用共同的边线和间距组织整页，而不是逐块随意定位。[出处](https://www.digital.go.jp/resources/dashboard-guidebook)

- [Chartability](https://github.com/Chartability/POUR-CAF) — 图表无障碍检查清单，检查对比度、脱离颜色能否辨认类别、键盘操作和屏幕阅读器支持；适合图表与交互界面，不等同于合规审计。[工作簿](https://github.com/Chartability/POUR-CAF/blob/main/workbook.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/Chartability/POUR-CAF?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/Chartability/POUR-CAF/stargazers) · [副本](vendor/chartability/pour-caf)<!-- /source-meta -->

  **规则：** 分类图表不能只靠颜色区分，同时用纹理、形状或线型编码，让类别在不辨颜色时仍可识别。[出处](https://github.com/Chartability/POUR-CAF/blob/main/workbook.md)

- [Ten Simple Rules to Create Biological Network Figures for Communication](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007244) — 生物网络静态图的布局、标注与视觉层级指南，附同一数据的对照示例；面向论文发表，不直接适用于交互探索工具。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007244) <!-- article-copy --> · [Markdown 正文](vendor/articles/biological-network-figures.md)<!-- /article-copy -->

  **规则：** 当节点连线过密、难以辨认节点簇时，试用邻接矩阵，并调整行列顺序以突出聚类关系。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1007244)

- [Ten simple rules to colorize biological data visualization](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008259) — Hattab 等人的科研数据配色指南，用热图正反例区分顺序与发散色带；主要适用于静态科学数据图，不替代色觉无障碍检查。原论文 Fig 1 于 2021 年更正。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008259)

  **规则：** 画没有有意义中点的 0–1 相似度热图时，用明度有序的顺序色带，不套正负变化用的发散色带；只有零变化等分界确有意义时才选发散色带。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1008259)

## 动画与视频

- [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) — 给编程助手的艺术动画指南：先画关键帧，再安排动作、转场和节拍；适合代码生成的动画与解说片，人物示范素材另有使用限制。[正文](https://github.com/alchaincyf/huashu-art-motion/blob/main/SKILL.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/alchaincyf/huashu-art-motion?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/alchaincyf/huashu-art-motion/stargazers) · [副本](vendor/alchaincyf/huashu-art-motion)<!-- /source-meta -->

  **规则：** 按作者的方法，每幕至少安排一个主要动作和两个体现画风的循环动作，不只切换静态画面。[出处](https://github.com/alchaincyf/huashu-art-motion/blob/main/SKILL.md)

- [Staging — The 12 Basic Principles of Animation](https://www.animationmentor.com/blog/staging-the-12-basic-principles-of-animation/) — 叙事动画的注意力安排与镜头空间关系，附场面调度示例；用于分镜检查，不是不可打破的摄影定律。[正文](https://www.animationmentor.com/blog/staging-the-12-basic-principles-of-animation/) <!-- article-copy --> · [Markdown 摘要](vendor/articles/animation-staging.md)<!-- /article-copy -->

  **规则：** 连续对话镜头中保持人物的画面左右关系，切到近景也不无故对调，让观众能跟住空间关系。[出处](https://www.animationmentor.com/blog/staging-the-12-basic-principles-of-animation/)

- [Anticipation — The 12 Basic Principles of Animation](https://www.animationmentor.com/blog/anticipation-the-12-basic-principles-of-animation/) — 角色动画的预备动作与力度检查，附跳跃、步行和表情示例；预备动作不只限于先向反方向移动。[正文](https://www.animationmentor.com/blog/anticipation-the-12-basic-principles-of-animation/) <!-- article-copy --> · [Markdown 摘要](vendor/articles/animation-anticipation.md)<!-- /article-copy -->

  **规则：** 让预备动作的幅度和时长配合紧随其后的主动作；跳跃前的下蹲不能与跳跃力度脱节。[出处](https://www.animationmentor.com/blog/anticipation-the-12-basic-principles-of-animation/)

- [Manim Composer](https://github.com/adithya-s-k/manim_skill) — 数学与科学解说动画的分镜、视觉连续性与节奏；选读规划方法，ManimCE 与 ManimGL 示例须分别核对。[正文](https://github.com/adithya-s-k/manim_skill/blob/main/skills/manim-composer/references/visual-techniques.md) · [分镜示例](https://github.com/adithya-s-k/manim_skill/blob/main/skills/manim-composer/references/scene-examples.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/adithya-s-k/manim_skill?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/adithya-s-k/manim_skill/stargazers) · [副本](vendor/adithya-s-k/manim_skill)<!-- /source-meta -->

  **规则：** 演示公式变形时，尽量让对应符号连续变换到下一式，而不是整式淡出后换一张，保留两步的视觉关系。[出处](https://github.com/adithya-s-k/manim_skill/blob/main/skills/manim-composer/references/visual-techniques.md)

- [Motion Design Skills — 动效主次](https://github.com/iart-ai/motion-design-skills) — 品牌动画与解说片的动效层级，附逐镜头示例；仅选读艺术指导，预设时长和风格不是通则。[正文](https://github.com/iart-ai/motion-design-skills/blob/main/skills/motion-art-direction/SKILL.md) · [镜头示例](https://github.com/iart-ai/motion-design-skills/blob/main/skills/motion-art-direction/references/direction-playbook.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/iart-ai/motion-design-skills?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/iart-ai/motion-design-skills/stargazers) · [副本](vendor/iart-ai/motion-design-skills)<!-- /source-meta -->

  **规则：** 同一镜头先指定主要运动对象，让辅助动作更小、背景更弱，避免多个元素同时争夺注意力。[出处](https://github.com/iart-ai/motion-design-skills/blob/main/skills/motion-art-direction/SKILL.md)

- [Data Animation Skills — 动态图表](https://github.com/iart-ai/data-animation-skills) — Remotion 动态排行与数值动画的读数节奏、标签和逐帧检查；时长按数据密度调整，平滑插值不等于新增观测。[正文](https://github.com/iart-ai/data-animation-skills/blob/main/skills/chart-animation/SKILL.md) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/iart-ai/data-animation-skills?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/iart-ai/data-animation-skills/stargazers) · [副本](vendor/iart-ai/data-animation-skills)<!-- /source-meta -->

  **规则：** 数据开始变化前，先停留让观众读清坐标与单位；结尾定格最终状态，不让结果一闪而过。[出处](https://github.com/iart-ai/data-animation-skills/blob/main/skills/chart-animation/SKILL.md)

## 演示文稿

- [Frontend Slides](https://github.com/zarazhangrui/frontend-slides) — HTML 幻灯片的版式与视觉指南，区分演讲型和阅读型内容密度。[设计规则](https://github.com/zarazhangrui/frontend-slides/blob/main/SKILL.md#design-aesthetics) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/zarazhangrui/frontend-slides?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/zarazhangrui/frontend-slides/stargazers) · [副本](vendor/zarazhangrui/frontend-slides)<!-- /source-meta -->

  **规则：** 先区分演讲型与阅读型；内容超过选定密度时拆页，不靠缩小字号把所有内容塞进一页。[出处](https://github.com/zarazhangrui/frontend-slides/blob/main/SKILL.md)

- [Baoyu Slide Deck](https://github.com/JimLiu/baoyu-skills/tree/main/skills/baoyu-slide-deck) — 面向阅读与分享的逐页图片演示稿，从背景材质、配色、字体和内容密度组合风格。[风格指南](https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-slide-deck/SKILL.md#style-system) <!-- source-meta -->[![Stars](https://img.shields.io/github/stars/JimLiu/baoyu-skills?style=flat&label=Stars&cacheSeconds=3600)](https://github.com/JimLiu/baoyu-skills/stargazers) · [副本](vendor/jimliu/baoyu-skills)<!-- /source-meta -->

  **规则：** 面向阅读与分享的幻灯片，要让每页脱离口头讲解也能说清主要信息。[出处](https://github.com/JimLiu/baoyu-skills/blob/main/skills/baoyu-slide-deck/SKILL.md)

- [Assertion-Evidence](https://www.assertion-evidence.com/) — 科研与技术演示的逐页表达方法：标题直接说结论，图形呈现证据，次要细节放入备注；适合现场讲解。[教程](https://www.craftscicom.org/ae_tutorial.html) <!-- article-copy --> · [Markdown 摘要](vendor/articles/assertion-evidence-tutorial.md)<!-- /article-copy -->

  **规则：** 每页标题写成完整结论句，用视觉证据支撑，把次要细节移到备注。[出处](https://www.craftscicom.org/ae_tutorial.html)

- [Ten Simple Rules for Effective Presentation Slides](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1009554) — 科研演讲的逐页信息安排与排练检查，附复杂图形的拆解示例；偏向现场讲解，不套用到所有阅读型报告。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1009554) <!-- article-copy --> · [Markdown 正文](vendor/articles/effective-presentation-slides.md)<!-- /article-copy -->

  **规则：** 把复杂流程图拆成逐步增加信息的连续页，最后给出全图，不在开头一次展示所有细节。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1009554)

## 学术海报

- [Ten Simple Rules for a Good Poster Presentation](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.0030102) — 科研会议海报的内容取舍、阅读路径与现场沟通指南；面向实体或展板式学术海报，不直接套用于论文或逐页幻灯片。[正文](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.0030102) <!-- article-copy --> · [Markdown 正文](vendor/articles/scientific-poster-presentation.md)<!-- /article-copy -->

  **规则：** 学术海报不能假定读者按论文顺序阅读：将问题、证据和结论排成连贯的信息块，再用编号或箭头标明推荐的阅读路径。[出处](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.0030102)

- [Academic Poster — General Academic Poster Design](https://github.com/ChenYvhang/academic-poster) — Yuhang Chen 的学术海报设计参考，处理各栏内容与视觉重心失衡；面向会议展板，优先遵守主办方尺寸和字号要求。[正文](https://github.com/ChenYvhang/academic-poster/blob/main/references/general-poster-design.md)

  **规则：** 一栏拥挤而另一栏留空时，先移动完整的内容块、放大关键结果图或压缩次要内容，再考虑缩小字号；不要用无关解释填满空栏。[出处](https://github.com/ChenYvhang/academic-poster/blob/main/references/general-poster-design.md)

## 获取副本

[副本状态](vendor/README.md) · [网页 Markdown 状态](vendor/articles/README.md) · [使用与更新说明](SYNC.md)

副本保留原许可，集合仓库只复制选定范围。同步状态、Stars 数和文件入口见上方状态页。

---

[补充条目](https://github.com/yzy-comfortuni/awesome-ai-taste/issues/new) · [参与整理](CONTRIBUTING.md)
