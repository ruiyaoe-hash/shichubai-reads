# 初白de小岛

中文精读的精神小岛。暖纸白底、暖褐墨字、一道细线；陶土色是唯一强调色，只留给品牌小字、传播语与关键入口。

> 让阅读产生思想，让思想成为作品。

这是「初白de小岛」的固定传播语，唯一来源是 `tools/build.py` 的 `TAGLINE`：首页报头、全站页脚、JSON-LD 与 `llms.txt` 都由它注入，模板只留占位符。不要在模板或生成物里另写一份，也不要随手改写措辞。

首页顶部是最新一期的门面，下面由新到旧列出往期；搜索与排序在收录多期后出现。门面标题按当期形态显示「最新精读」或「最新作品」。采用方案 B：门面那期不会在列表里重复出现，一旦搜索或切换为「由旧到新」，门面收起、列表恢复全部期数。首页只保留搜索与排序两件套：已收录的每一期都有正文，因此不再提供「全部 / 中文精读」这类没有第二取值的筛选。看过和收藏只记在这台浏览器里。

站点有两种**内容形态**，由 `tools/lex-master.json` 的 `kind` 字段一处驱动：`reading`（默认，中文精读）与 `original`（岛主原创作品）。它只决定展示口径，不代表版权审核状态；逐篇审核记录仍在 [COMPLIANCE.md](COMPLIANCE.md)。原创作品不输出 `isBasedOn`、不署名嘉宾、不写「精读约几万字」，官方视频页降级为「本期话题来源」，并在标题、标签、目录、Markdown、RSS、llms.txt 与说明页里如实标明。

站点：[https://ruiyaoe-hash.github.io/shichubai-reads/](https://ruiyaoe-hash.github.io/shichubai-reads/)

> **版权立场**：本站是**非官方中文精读站**，另收录岛主原创作品；不保存、不嵌入、不分发任何访谈音视频。精读期的完整内容只在权利人自行发布的官方渠道观看，各期页面只提供指向这些渠道的普通外链。完整的核查记录、法律依据说明与内容准入规则见 [COMPLIANCE.md](COMPLIANCE.md)，对外说明见站内「[版权与说明](/shichubai-reads/disclaimer/)」。

## 这一期

| 期 | 作者 / 嘉宾 | 形态 | 题目 | 页面 | 官方发布渠道 |
|---|---|---|---|---|---|
| 第拾壹期 | 时初白 | 中文精读 · 整理与评述 | 民主不止投票，还要公开讲理 | `/ep/011-amartya-sen/` | LSE · Voter education: the challenge of the century |
| 第拾期 | 时初白 | 中文精读 · 整理与评述 | 进步靠知识，增长靠换代 | `/ep/010-mokyr-aghion-howitt/` | 诺贝尔奖 · Nobel Prize lectures |
| 第玖期 | 时初白 | 中文精读 · 整理与评述 | 制度定穷富，技术听谁做主 | `/ep/009-daron-acemoglu/` | 诺贝尔奖 · Nobel Prize lecture |
| 第捌期 | 时初白 | 中文精读 · 整理与评述 | 科学发现可以提速，模型得先找对题 | `/ep/008-demis-hassabis/` | 诺贝尔奖 · Nobel Prize lecture |
| 第柒期 | 时初白 | 中文精读 · 整理与评述 | 数字智能一旦想夺权，我们大概拦不住 | `/ep/007-geoffrey-hinton/` | 牛津大学 · Romanes Lecture |
| 第陆期 | 时初白 | 中文精读 · 口语评述 | 把手里的牌打好，苦日子扛过去 | `/ep/006-charlie-munger/` | CNBC · Becky Quick 访谈 |
| 第伍期 | 时初白 | 中文精读 · 评述 | 世间本无敌手，唯有剑客与另一个自己 | `/ep/005-liang-qiwei-xia/` | 张小珺Jùn｜商业访谈录 · 小宇宙 |
| 第肆期 | Lauren Tan（@poteto）、Roman Ugarte | 中文精读 · 整理译文 | 先给它一个身份，再让它坐到工位上，它就开始成为同事 | `/ep/004-rise-of-ai-coworkers/` | Y Combinator · The Light Cone 官方视频 |
| 第叁期 | 时初白（岛主） | 原创作品 | 门口那盏灯 | `/ep/003-about-love/` | 抖音精选（本期话题来源） |
| 第贰期 | Lauren（@poteto） | 中文精读 · 整理译文 | 我如何在一个月内把 2,500 个 PR 合进生产环境 | `/ep/002-poteto-2500-prs/` | X · 讲者本人发布 |
| 第壹期 | 姜乘澜 | 中文精读 · 评论体 | 身在无间，心向桃园 | `/ep/001-jiang-chenglan/` | 抖音精选「创作阶梯计划」 |

第壹期封面仍保留上线时的旧中文题「三个名字，三幕人生」。

十一期写法并不相同：第壹期依据公开访谈与主办方、媒体的公开报道写成，以介绍与评述为主；第贰期、第肆期都是通读公开发布的视频或对谈后、重新组织结构的中文整理译文，附术语表与附录；第叁期《门口那盏灯》是岛主原创的叙事作品，不是对任何视频的整理或转述。精读期都不是官方文稿、不是逐字稿，完整内容以各期官方渠道为准。第贰期的授权边界见 [COMPLIANCE.md](COMPLIANCE.md) §五之一；第肆期再次采用整理译文，是站点所有者于 2026-11-17 / 18 重新作出的决定，记录见 §五之四，第贰期例外并不自动适用；第叁期的形态记录见 §五之三。

**为什么页内没有播放器**：权利人未开放音频直链或官方嵌入，嘉宾官方主页明确标注「全网同名，只此一号，没有小号。暂未授权切片」。因此本站不上传、不转存、不播放原片，只链接到官方页面。早期版本曾把整段访谈音频上传到 Release 并在页内播放，该做法已撤销。2026-11-25 复核：本仓库 Releases 为空，`audio-001` 已不存在（tag / Release 为 404，且没有任何 git tag），无需再手动删除。

## 第叁期：岛主原创作品《门口那盏灯》

2026-11-07 先登记入口与预告态，2026-11-08 正文交付并发布，形态定为 `kind: "original"`。正文是岛主（时初白）独立创作的叙事作品，题记「一个人用一生学习如何去爱」，全文约 1.1 万字；与所链视频的讲者、人物、论点均无对应关系，站内不把它标成「中文精读」，也不在结构化数据里输出 `isBasedOn`。

**形态差异不影响格式**：这一期的封面与站内标题区照样按每期统一格式走——封面用该期原作品题名「关于爱情，我终于想明白了几件事」、英文题名小字 `A Few Things I Finally Figured Out About Love`、人物署名「大麦哥」；单集页、首页门面、归档与 Markdown 同样带这行英文题名。该视频没有官方英文题名，这行是中文题名的**忠实译写、非官方原题**，也不译写《门口那盏灯》本身；「岛主原创」只在单集页文章区注明。

| 类型 | 页面 | 说明 |
|---|---|---|
| 本期话题来源 | [抖音 · 公开视频页](https://www.douyin.com/video/7697926023714737408) | 2026-11-07 核验 GET 200；页面标题「关于爱情，我终于想明白了几件事」、副句「爱情可以被解释，但永远无法被解释完。」；出镜人物名「大麦哥」由站点所有者提供，用于封面署名，发布账号仍待核。该视频只是话题来源，**不是正文的来源文本** |

正文片段在 `site/zh/003-about-love.html`，`slug` 已列入 `site/data/zh-index.json`；标题、题记、作者署名、形态标签、话题来源、Markdown 与 RSS 附注都由 `tools/lex-master.json` 与 `tools/translations.json` 一处驱动，重建即生效。来源核查与形态记录见 [COMPLIANCE.md](COMPLIANCE.md) §一、§五之三。

## 第壹期的官方外链

以下地址已核验可访问（GET 200）：抖音节目视频页于 2026-11-07 核验，主办方两个页面于 2026-11-04 核验。均由 `tools/lex-master.json` 的 `officialLinks` 驱动，自动出现在单集页顶部：

| 类型 | 页面 | 说明 |
|---|---|---|
| 节目官方视频页 | [抖音 · 第壹期节目视频页](https://www.douyin.com/video/7702304629450607887) | 第壹期节目本身的官方页面，2026-11-07 核验 GET 200；网页端受限时请在抖音 App 内观看（抖音号 `JCLjiangchenglan`） |
| 主办方预告 | [创作阶梯计划 · 对谈预告与观看指引](https://mp.weixin.qq.com/s?__biz=MzUxNTk5NjY4MQ==&mid=2247568636&idx=1&sn=861a6f7d6c446af0772a39ea8c1e1588) | 主办方自行发布的公开页面，写明发布渠道与上线时间 |
| 主办方通稿 | [创作阶梯计划 · 对谈内容官方通稿](https://mp.weixin.qq.com/s?__biz=MzUxNTk5NjY4MQ==&mid=2247568927&idx=1&sn=40ecdfb883333504f822240f13425c35) | 主办方发布的公开图文，含官方引语 |

第三方媒体报道（新浪新闻、网易新闻等）只放在 `reports` 里用于核对事实，不冒充原片入口。原 README 里那条 YouTube 链接无法核实为权利人授权发布，且与官方公告的发布渠道不符，已移除。

## 第贰期的官方外链

| 类型 | 页面 | 说明 |
|---|---|---|
| 讲者本人发布 | [X · @poteto 原视频分享](https://x.com/poteto/status/2102050467505430555) | 约 38 分钟，由讲者本人在 X 公开发布；本站不保存、不转存视频文件 |

该期正文末尾附注提到的英文 ASR 原文另存文件不在本仓库、不随站点发布；站内没有任何逐字稿文件。

## 第肆期的官方外链

| 类型 | 页面 | 说明 |
|---|---|---|
| 节目官方视频页 | [YouTube · Y Combinator《The Rise Of AI Coworkers》](https://www.youtube.com/watch?v=y1-9yeYLJUo) | The Light Cone 节目，Y Combinator 官方频道于 2026-11-14 发布，官方时长约 60 分 06 秒；嘉宾为 Lauren Tan 与 Roman Ugarte。完整内容在 YouTube 观看，本站不保存、不转存、不嵌入视频文件 |

本稿整理依据是第三方转载的约 55 分钟版本，官方完整版约 60 分 06 秒，开头约 5 分钟未进入正文；完整内容以这条官方视频为准。该转载帖以及 Lauren 同日另一场 AIE 演讲《All Code Is Slop (Except Mine)》都不是本期官方入口，也不写入 `officialLinks`。正文末尾附注提到的英文 ASR 原文另存文件不在本仓库、不随站点发布；站内没有任何逐字稿文件。

## 第伍期的官方外链

| 类型 | 页面 | 说明 |
|---|---|---|
| 节目官方单集页 | [小宇宙 · 第 156 期单集页](https://www.xiaoyuzhoufm.com/episode/6af5debf14d01a26f8a900ac) | 《张小珺Jùn｜商业访谈录》官方单集页（音频 + 视频），2026-11-13 发布，时长 6:27:27。本站不托管音视频。 |
| 官方视频版 | [YouTube · 官方视频版（中英字幕）](https://www.youtube.com/watch?v=4roDSFRJ1Aw) | 节目官方频道 Zhang Xiaojun Podcast（@xiaojunpodcast）发布，带可开关的中 / 英字幕，时长 6:27:27。 |
| 官方音频版 | [YouTube · 官方音频版（静态封面）](https://www.youtube.com/watch?v=uq7aHKfXlJI) | 同一官方频道发布的中文标题版本，画面为静态图，时长 6:27:27。正文开头所链即此版本。 |
| 官方视频版 | [Bilibili · 官方视频版](https://www.bilibili.com/video/BV1PNWD6LE5p) | 节目官方账号「张小珺商业访谈录」（UID 280780745，小宇宙节目简介中的 B 站链接即指向该账号）发布，带烧录中文字幕。 |

正文是时初白通读访谈后写成的评述文章（含一则武侠短篇），不是官方文稿、不是逐字稿，也未经讲者或发布方审阅。英文题 `Xia` 取自官方 YouTube 英文标题的题名部分。文中 Teahose 链接为第三方摘要站，不是官方纪要；游民星空报道只放在 `reports` 里用于核对，不冒充原片入口。本站不保存、不转存、不嵌入音视频文件。

## 第陆期的官方外链

| 类型 | 页面 | 说明 |
|---|---|---|
| 节目官方视频页 | [CNBC · 官方视频页](https://www.cnbc.com/video/2023/12/13/watch-legendary-investor-charlie-mungers-final-interview-with-cnbc.html) | CNBC 官方视频页，标题为 Watch legendary Investor Charlie Munger's final interview with CNBC，页面时长 01:42:24。本站不托管音视频。 |
| 官方频道 | [YouTube · CNBC 官方频道](https://www.youtube.com/watch?v=H5Oom5Rjp_Y) | CNBC 官方频道（@CNBC）上传的同一访谈，时长约 1:42:25。 |

正文是时初白通读访谈后写成的口语评述，不是官方文稿、不是逐字稿，也未经讲者或发布方审阅。英文题 `Charlie Munger's Final Interview` 与官方视频标题一致。本站不保存、不转存、不嵌入音视频文件。

## 第柒期的官方外链

| 类型 | 页面 | 说明 |
|---|---|---|
| 节目官方视频页 | [YouTube · 牛津大学官方频道](https://www.youtube.com/watch?v=N1TEjTeQeg0) | University of Oxford 官方频道上传，标题为 Prof. Geoffrey Hinton - "Will digital intelligence replace biological intelligence?" Romanes Lecture，时长 36:54，上传日 2024-02-29。本站不托管音视频。 |
| 牛津大学新闻稿 | [牛津大学新闻稿](https://www.ox.ac.uk/news/2024-02-20-romanes-lecture-godfather-ai-speaks-about-risks-artificial-intelligence) | 2024-02-20 牛津大学新闻：Romanes Lecture: ‘Godfather of AI’ speaks about the risks of artificial intelligence。 |
| 讲座介绍 | [Romanes Lecture 介绍](https://www.ox.ac.uk/news-and-events/The-University-Year/romanes-lecture) | 牛津大学 Romanes Lecture 年度公开讲座介绍页。 |

原讲座由牛津大学于 2024-02-19 在谢尔登剧院举行，官方 YouTube 频道于 2024-02-29 公开发布，时长约 36 分 54 秒。正文是初白de小岛通读讲座后写成的中文整理与评述，不是官方文稿、不是逐字稿，也未经讲者或发布方审阅。英文题 `Will digital intelligence replace biological intelligence?` 与官方视频标题中的引号题一致。本站不保存、不转存、不嵌入音视频文件。

## 第捌期的官方外链

| 类型 | 页面 | 说明 |
|---|---|---|
| 节目官方视频页 | [YouTube · 诺贝尔奖官方频道](https://www.youtube.com/watch?v=YtPaZsasmNA) | Nobel Prize 官方频道上传，标题为 Nobel Prize lecture: Demis Hassabis, Nobel Prize in Chemistry 2024，时长 29:02，上传日 2025-01-17。本站不托管音视频。 |
| NobelPrize.org 演讲页 | [NobelPrize.org 演讲页](https://www.nobelprize.org/prizes/chemistry/2024/hassabis/lecture/) | 官方演讲页，嵌入同一 YouTube 视频；演讲题 Accelerating scientific discovery with AI。 |
| 官方 PDF 文稿 | [官方 PDF 文稿](https://www.nobelprize.org/uploads/2024/12/hassabis-lecture.pdf) | Nobel Prize 发布的演讲 PDF（幻灯提纲性质），可用于核对专名与结构。 |

原演讲由德米斯·哈萨比斯于 2024-12-08 在斯德哥尔摩大学大礼堂（Aula Magna）发表，诺贝尔奖官方 YouTube 频道于 2025-01-17 公开发布，时长约 29 分 02 秒。正文是初白de小岛通读演讲后写成的中文整理与评述，不是官方文稿、不是逐字稿，也未经讲者或发布方审阅。英文题 `Accelerating scientific discovery with AI` 与官方演讲题一致。本站不保存、不转存、不嵌入音视频文件。

## 第玖期的官方外链

| 类型 | 页面 | 说明 |
|---|---|---|
| 节目官方视频页 | [YouTube · 诺贝尔奖官方频道](https://www.youtube.com/watch?v=RmVL30sS2yU) | Nobel Prize 官方频道上传，标题为 Prize lecture: Daron Acemoglu, prize in economic sciences 2024，时长 36:22，上传日 2025-02-07。本站不托管音视频。 |
| NobelPrize.org 演讲页 | [NobelPrize.org 演讲页](https://www.nobelprize.org/prizes/economic-sciences/2024/acemoglu/lecture/) | 官方演讲页，嵌入同一 YouTube 视频；演讲题 Institutions, Technology and Prosperity。 |
| 官方 PDF 文稿 | [官方 PDF 文稿](https://www.nobelprize.org/uploads/2025/01/acemoglu-lecture.pdf) | Nobel Prize 发布的演讲 PDF（幻灯提纲性质），可用于核对专名与结构。 |

原演讲由达龙·阿西莫格鲁于 2024-12-08 在斯德哥尔摩大学大礼堂（Aula Magna）发表，诺贝尔奖官方 YouTube 频道于 2025-02-07 公开发布，时长约 36 分 22 秒。正文是初白de小岛通读演讲后写成的中文整理与评述，不是官方文稿、不是逐字稿，也未经讲者或发布方审阅。英文题 `Institutions, Technology and Prosperity` 与官方演讲题一致。本站不保存、不转存、不嵌入音视频文件。

## 第拾期的官方外链

| 类型 | 页面 | 说明 |
|---|---|---|
| 节目官方视频页 | [YouTube · 合辑（主挂载）](https://www.youtube.com/watch?v=jQCkCcuSJ_U) | Nobel Prize 官方频道，标题 2025 prize lectures in economic sciences \| Joel Mokyr, Philippe Aghion and Peter Howitt，时长 1:46:17，上传日 2025-12-08。本站不托管音视频。 |
| Joel Mokyr 分讲 | [YouTube · Joel Mokyr 分讲](https://www.youtube.com/watch?v=tGFJUV7nQIE) | 31:52，上传 2026-02-22。演讲题 The Past and Future of Innovation: Can Progress be sustained? |
| Philippe Aghion 分讲 | [YouTube · Philippe Aghion 分讲](https://www.youtube.com/watch?v=-7SpvRrGOwY) | 40:48，上传 2026-06-28。演讲题 The Economics of Creative Destruction。 |
| Peter Howitt 分讲 | [YouTube · Peter Howitt 分讲](https://www.youtube.com/watch?v=9o9Zr4UQids) | 32:45，上传 2026-07-19。演讲题 Creative Destruction and Economic Growth。 |
| NobelPrize.org · Mokyr | [NobelPrize.org · Mokyr 演讲页](https://www.nobelprize.org/prizes/economic-sciences/2025/mokyr/lecture/) | 官方演讲页；幻灯 PDF https://www.nobelprize.org/uploads/2026/04/mokyr-lecture-slides.pdf |
| NobelPrize.org · Aghion | [NobelPrize.org · Aghion 演讲页](https://www.nobelprize.org/prizes/economic-sciences/2025/aghion/lecture/) | 官方演讲页；幻灯 PDF https://www.nobelprize.org/uploads/2025/12/lecture-aghion.pdf |
| NobelPrize.org · Howitt | [NobelPrize.org · Howitt 演讲页](https://www.nobelprize.org/prizes/economic-sciences/2025/howitt/lecture/) | 官方演讲页；截至 2026-12-16 未见可核验 lecture PDF。 |

原演讲由乔尔·莫基尔、菲利普·阿吉翁、彼得·豪伊特于 2025-12-08 在斯德哥尔摩大学大礼堂（Aula Magna）依次发表，诺贝尔奖官方 YouTube 频道于同日以合辑形式公开发布，时长约 1 小时 46 分 17 秒。正文是初白de小岛通读演讲后写成的中文整理与评述，不是官方文稿、不是逐字稿，也未经讲者或发布方审阅。英文题 `Innovation-Driven Growth` 为目录所记英文题。本站不保存、不转存、不嵌入音视频文件。

## 第拾壹期的官方外链

| 类型 | 页面 | 说明 |
|---|---|---|
| 活动官方页 | [LSE Player · 活动页（主挂载）](https://www.lse.ac.uk/lse-player/voter-education-the-challenge-of-the-century) | 官方活动页；写明 Sen talk: Democracy—Why, and Why Not?；Friday 4 October 2024；57 minutes 8 seconds。本站不托管音视频。 |
| 官方音频 | [LSE · 官方 MP3](https://richmedia.lse.ac.uk/publiclecturesandevents/20241004_1830_voterEducationTheChallengeOfTheCentury.mp3) | audio/mpeg，约 52.34MB；与活动页 Download File 一致。这是 LSE 自己的下载地址，本站不保存、不转存该文件。 |
| 官方录像 | [YouTube · LSE 官方频道](https://www.youtube.com/watch?v=px0eva_VKNo) | LSE 官方频道，标题 Voter education: the challenge of the century \| LSE Event，时长 58:19，上传日 2024-10-14。本站不托管音视频。站内不嵌入（`ytId` 为 null）。 |

原活动由伦敦政治经济学院于 2024-10-04 举办，题为 Voter education: the challenge of the century。官方页写明阿马蒂亚·森这一段的讲题为 Democracy—Why, and Why Not?。整场官方录音约 57 分 8 秒，官方录像约 58 分 19 秒。同场还有埃里克·马斯金、理查德·布拉德利、鲁道夫·法拉，主持拉里·克雷默。正文是初白de小岛通读森这一段后写成的中文整理与评述，不是官方文稿、不是逐字稿，也未经讲者或发布方审阅。英文题 `Democracy—Why, and Why Not?` 与官方页所记讲题一致。封面没有用现场录像帧，改用诺贝尔奖官网发布的阿马蒂亚·森肖像做铅笔素描。本站不保存、不转存、不嵌入音视频文件。

## 这台浏览器里的记录

阅读进度和收藏都写在这台浏览器的 localStorage 里，没有账号。

阅读进度用键 `lex-hist`（沿用上游壳层的键名，改动会让老读者丢记录，暂不迁移）；收藏用 `scb-fav`，每项 `{at: 时间戳}`。单集页标题下有「收藏 / 已收藏」，首页卡片显示收藏标记与阅读进度。首页不提供收藏筛选；旧链接里的 `?f=` 参数会被忽略并自动从地址栏清除。清除本站网站数据后两者一起消失。

## 本地构建

只需要 Python 3，无第三方依赖。所有文件读写固定 UTF-8，中文 Windows 的默认 cp936 环境也能直接跑。

```bash
python3 tools/build.py
```

发布根目录是构建后的 `site/`。链接带项目页前缀 `/shichubai-reads/`，这样在 GitHub Pages 项目站点上能直接打开。没有用 `<base>`：它会把文内目录的 `#` 锚点解析到站点根，侧栏会跳错页。

**`site/index.html` 是生成物。** 要改版式请改 `tools/index.template.html`：里面的 `{{DOMAIN}}` / `{{BASE}}` 由构建时注入，因此切换项目页与域名根路径都不会残留旧地址。`site/robots.txt`、`site/site.webmanifest` 同样由 `build.py` 生成，不要手改。

本地按将来的网址预览（Git Bash / macOS / Linux）：

```bash
python3 tools/build.py
rm -rf /tmp/gh-preview && mkdir -p /tmp/gh-preview/shichubai-reads
cp -a site/. /tmp/gh-preview/shichubai-reads/
python3 -m http.server 8123 -d /tmp/gh-preview
```

打开 [http://127.0.0.1:8123/shichubai-reads/](http://127.0.0.1:8123/shichubai-reads/)。Windows PowerShell 可用 `python -m http.server 8123 -d <目录>`，或直接在 `site/` 下起服务（此时相对链接按项目页前缀会失效，仅适合看样式）。

十一期封面**成套**，且**每期格式完全一致**（`assert_site()` 会逐期校验，缺一处就发不出站）。左侧自上而下固定为：`中文精读` 栏目标签 → 中文题名 → **一行英文题名小字** → **该期人物署名** → 左下页脚栏目名与日期；右侧为人物主图，右上角只留 `NO. 001` 到 `NO. 011` 小编号，不再出现汉字期号。人物署名一律用人物姓名或账号名（陈鲁豫 · 姜乘澜 / Lauren · @poteto / 大麦哥 / Lauren · @poteto、Roman Ugarte），**不用平台名或机构名**。英文题名优先用原作自带的英文题；原作没有英文题时（第叁期）填忠实译写并在 [COMPLIANCE.md](COMPLIANCE.md) 注明「译写、非官方原题」，不得冒充官方英文题。

这一串字段由 `tools/lex-master.json` 的 `enTitle` / `figure` 一处驱动，同时落到封面、单集页 `ep-title-en`、首页门面 `hero-en`、卡片 `card-title-en`、归档英文小字与 Markdown 头部；改一处即全站生效，不要在各处另写一份。正文是否为岛主原创**不进封面**，只在单集页文章区注明。第壹、叁期取自该期公开视频帧并做铅笔素描化（灰度反相除法、轮廓梯度增强），第贰期为站点所有者提供的 Lauren 常用卡通头像（浅蓝背景刷成精确纸色、轻降饱和）。第肆期主图沿用第贰期那张由站点所有者提供的 Lauren 常用卡通头像，不另绘 Roman 肖像。第伍期主图取自官方视频版的一帧公开画面并做铅笔素描化。2026-11-27 第伍期封面更新为彩色点绘风格，来源帧仍为 2:04:01，排版不变。第陆期封面现为铅笔素描。第柒期封面也是铅笔素描。第捌期封面也是铅笔素描。第玖期封面也是铅笔素描。第拾期封面也是铅笔素描。第拾壹期封面也是铅笔素描。整张 1280×720 暖纸底图一次编码、以 WebP data URI 内嵌 SVG，不需要外部资源：主图背景与纸色精确同色，四边用 smoothstep 软遮罩渐隐，源图裁切边落在 alpha=0 区，因此不设外框、对开分栏或光晕，也看不出贴图拼接线。日读为暖纸，夜读为压暗一档的暖纸，两版分别按各自纸色重渲染，按 `data-theme` 切换，不做灰度与放大。站内正文的「第壹期 / 第贰期」汉字期号仍由 `build.py` 的 `cn_num()` / `ep_label()` 与 `app.js` 的 `cnNum()` / `epLabel()` 两处同步生成，与封面编号互不影响。报头有一层极淡暖光，22 秒一次低幅度呼吸，`prefers-reduced-motion` 下静止。

### 自定义域名

站点挂到域名根时，只需构建前设置环境变量，**不要再手工改 `index.html`**：

```bash
SITE_DOMAIN=https://example.com BASE_PATH= python3 tools/build.py
```

模板方案保证这次构建与之后切回项目页都幂等。

## 加上新的一期

目录按**最新在前**排，和首页默认顺序一致。

1. 在 `tools/lex-master.json` 数组**最前面**加一条：`num`、`kind`（`reading` 可省略 / `original`）、`title`、`date`（`YYYY-MM-DD`）、`updated`（本次修订日）、`slug`、`sourceLabel`、`sourceUrl`、`rightsHolder`、`rightsNotice`、`officialLinks`、`cover`、`reports`。**每期必填 `enTitle`（英文题名）与 `figure`（人物署名）**：前者优先用原作自带英文题，没有就填忠实译写并注明非官方原题；后者填人物姓名或账号名，不填平台名。原创作品另填 `subtitle`（题记）与 `sourceTitle`（话题来源原题）。`ytId` 只有官方频道且确认允许嵌入时才填，否则 `null`。
2. **`officialLinks` 是合规红线**：每一项必须是 `https://` 开头、指向**权利人自行发布**的页面，或权利人自己的下载地址。第三方转载、搬运视频一律不填。本站不保存音视频文件；第拾壹期的 LSE 官方 MP3 只作为这种外链。没有核实的官方渠道就不填，页面会自动显示「暂无核实过的来源」。
3. 在 `tools/translations.json` 加同一 `slug`：`zh`、`guest`、`desc`。
4. 正文片段放 `site/zh/{slug}.html`（只要段落和 `h2` / `hr`，不要整页 HTML，也不要把题名与题记重复写进正文），把 `slug` 加进 `site/data/zh-index.json` 的 `slugs`。
5. 封面放 `site/covers/`，沿用十一期成套版式：左侧栏目标签 + 中文题名 + `enTitle` 英文小字 + `figure` 人物署名、右侧主人物图、右上 `NO. 00X` 小编号；四层文字缺一不可，英文小字与人物署名必须与 `lex-master.json` 一字不差，`assert_site()` 会逐张校验日读 / 夜读。整张 1280×720 暖纸底图一次编码，人物四边柔和渐隐、不留拼接边界，日读 / 夜读各一张。第壹、叁期主图取自该期公开视频帧并做铅笔素描化，第贰期为站点所有者提供的 Lauren 常用卡通头像。第肆期主图沿用第贰期那张由站点所有者提供的 Lauren 常用卡通头像，不另绘 Roman 肖像。第伍期主图取自官方视频版的一帧公开画面并做铅笔素描化。2026-11-27 第伍期封面更新为彩色点绘风格，来源帧仍为 2:04:01，排版不变。第陆期封面现为铅笔素描。第柒期封面也是铅笔素描。第捌期封面也是铅笔素描。第玖期封面也是铅笔素描。第拾期封面也是铅笔素描。第拾壹期封面也是铅笔素描。素材使用由站点所有者决定，记录见 [COMPLIANCE.md](COMPLIANCE.md) §五之二。
6. `python3 tools/build.py`。构建末尾的 `assert_site()` 会拦截：媒体文件、Release 直链、RSS enclosure、缺失的官方外链、路径前缀错误、精读全文进入 RSS、SVG 分享图、白名单外的文件、指向未登记期数的链接，以及本地路径与写作工坊材料。
7. 更新 [COMPLIANCE.md](COMPLIANCE.md) 的核查记录与外链清单。

**禁止**：任何 mp3/mp4/视频文件进仓库或 Pages；任何逐字稿；`audio-NNN` 形式的 Release 音频附件；RSS enclosure；把访谈原片做成 iframe 嵌入。

**内容形态**：`kind` 是构建器的分支开关，不是版权结论。评论体与整理译文都属于 `reading`；岛主独立创作的作品用 `original`。若某期采用覆盖整场分享的整理译文，须在 `COMPLIANCE.md`、本文件与站内《版权、来源与内容说明》中如实写明形态差异、授权状态与下架承诺；第贰期的决定记录不自动适用于后续期数。标成 `original` 时须同步写清：正文不是视频的整理或转述、视频页只作话题来源、作者署名时初白、结构化数据不含 `isBasedOn`，并在 [COMPLIANCE.md](COMPLIANCE.md) 留下逐篇记录。

## 校验与部署

- `.github/workflows/ci.yml`：PR 与非 main 分支推送时，分别在「项目页前缀」和「域名根」两种模式下构建，检查每期页面存在、输出无托管媒体、分享图不是 SVG、构建幂等，并运行 `tools/safety_test.py` 的三项发布安全测试。
- `.github/workflows/pages.yml`：推到 `main` 后**先调用 `ci.yml` 跑完全部检查**，通过才渲染分享图、构建并部署 Pages。`main` 开了分支保护，改动一律走分支与 PR，不直接推送。
- 分享图：`tools/render_og.py` 把已刊封面渲染成 `site/og/{slug}.jpg`（1280×720），依赖见 `tools/requirements-og.txt`，只在这一步安装。本地不装也能构建，分享图会退回站点图标；CI 与部署设 `REQUIRE_OG=1`，缺图即失败。
- 发布白名单：`tools/allowed_outputs.txt` 列出 `site/` 下允许公开的文件，`{slug}` 只展开为已登记的期数，其他文件一律让构建失败。新增一类公开文件时先改这份清单。
- RSS：岛主原创作品输出全文；中文精读只输出简介与网页链接，全文只在本站，撤稿时可以一并撤回。
- `tools/build.py` 的 `assert_site()` **只校验结构不变量**。它不检查任何一期的标题、来源措辞或封面文件名——内容级审阅属于人工流程，放进构建器会让改一句话就发不出站。

仓库设置里需要打开一次：

1. **Settings → Pages → Build and deployment → Source** 选 **GitHub Actions**。
2. 把带 `pages.yml` 的提交推进 `main`。
3. 打开 **Actions**，确认 "Deploy GitHub Pages" 成功。
4. 单集地址：`/shichubai-reads/ep/001-jiang-chenglan/`、`/shichubai-reads/ep/002-poteto-2500-prs/`、`/shichubai-reads/ep/004-rise-of-ai-coworkers/`。

## 代码从哪里来

页面壳层——`site/style.css`、`site/app.js`、`site/ep.js`、首页和单集页结构、`tools/build.py` 的构建方式——来自 [joeseesun/lexfridman-cn](https://github.com/joeseesun/lexfridman-cn)，以 [MIT](LICENSE) 许可使用，**许可只覆盖代码**。`LICENSE` 里的原作者版权声明按 MIT 要求原样保留，它不是「品牌残留」。

本仓库没有保留 Lex 的节目数据、追新脚本或统计。`lex-master.json`、`lex-hist` 等命名是壳层遗留，为避免打断老读者的本地记录暂未重命名。

## 内容与版权

- 中文正文不是 MIT 许可的一部分，除依法属于合理使用的情形外保留所有权利。原创作品由岛主（时初白）独立创作，权利完整归本站所有者。
- 「中文精读」依据已公开材料整理与评述，不是官方文稿、不是逐字稿，可能有偏差；原话与事实以原访谈及权利人发布的内容为准。「原创作品」不是任何视频的整理、转述或评述，页面所列视频只作话题来源。
- 本站不保存、不嵌入、不分发任何访谈音视频；仓库、Pages、Release、RSS 都不含原片文件。第拾壹期正文外链指向 LSE 自行发布的官方 MP3 地址，本站不保存该文件。
- 封面为本站自制版式：标题、细线网格与编号由本站排版；右侧主人物图，第壹、叁期取自该期公开视频帧并做铅笔素描化，第贰期为站点所有者提供的 Lauren 常用卡通头像。第肆期主图沿用第贰期那张由站点所有者提供的 Lauren 常用卡通头像，不另绘 Roman 肖像。第伍期主图取自官方视频版的一帧公开画面并做铅笔素描化。2026-11-27 第伍期封面更新为彩色点绘风格，来源帧仍为 2:04:01，排版不变。第陆期封面现为铅笔素描。第柒期封面也是铅笔素描。第捌期封面也是铅笔素描。第玖期封面也是铅笔素描。第拾期封面也是铅笔素描。第拾壹期封面也是铅笔素描。整张暖纸底图一次编码、四边柔和渐隐，不设外框与分栏；十一期成套，日读 / 夜读各一张。素材使用与相关授权由站点所有者决定并负责。
- 转载正文请署名「初白de小岛」并链接到对应页面，且不得删改版权说明。
- 权利人、嘉宾或其代理要求更正或下架：在[仓库开 Issue](https://github.com/ruiyaoe-hash/shichubai-reads/issues) 说明页面与理由，核实后更正、补出处或删页重建。
