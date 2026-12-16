# 合规说明：来源核查、外链边界与内容准入

> 本文是工程与内容操作说明，用于把「初白de小岛」的所作所为写清楚、可核查、可持续执行。**不是法律意见**；正式运营或规模化之前，建议由具备资质的法务结合具体法域复核。
>
> 最近核对：2026-12-15（UTC）。当日打开第陆期 CNBC 官网视频页（HTTP 200，页内含 01:42:24、Charlie Munger、Becky Quick）与 YouTube oEmbed（HTTP 200，`author_name` 为 CNBC，频道 @CNBC）。第陆期收录日为 2026-12-16。此前于 2026-11-25（Asia/Shanghai）打开并确认第伍期四条官方外链可达，并确认早期 `audio-001` 已不在 GitHub Releases。此前各期全文核对仍以各自日期为准，最近一次通篇核对为 2026-11-24，对应第 001–005 期（第 004 期以整理译文形态上站；须单独记录，第贰期例外不自动适用）

---

## 一、来源核查结论

| 项目 | 核查结果 |
|---|---|
| 内容 | @陈鲁豫 对谈 @姜乘澜「身在无间，心向桃园」。封面仍保留上线时的旧中文题「三个名字，三幕人生」 |
| 发布方 / 权利人 | 抖音精选「创作阶梯计划」，@陈鲁豫，@姜乘澜 |
| 官方发布渠道 | [抖音 · 第壹期节目视频页](https://www.douyin.com/video/7702304629450607887)；抖音 / 抖音精选 App（嘉宾抖音号 `JCLjiangchenglan`） |
| 上线时间 | 2026-10-30 12:00 |
| 核查依据 | 主办方微信公众号发布的[对谈预告](https://mp.weixin.qq.com/s?__biz=MzUxNTk5NjY4MQ==&mid=2247568636&idx=1&sn=861a6f7d6c446af0772a39ea8c1e1588)与[内容通稿](https://mp.weixin.qq.com/s?__biz=MzUxNTk5NjY4MQ==&mid=2247568927&idx=1&sn=40ecdfb883333504f822240f13425c35)，以及[新浪新闻](https://news.sina.com.cn/sx/2026-10-30/detail-iniwzazt8179508.shtml)、[网易新闻](https://m.163.com/news/article/LAGPGH1G00019UD6.html)转载的主办方通稿。多份材料一致写明「抖音精选创作阶梯计划邀请…」「10 月 30 日中午 12:00 完整内容上线」「抖音精选 App 搜索『姜乘澜』观看完整对谈」 |
| 权利人明示 | 嘉宾官方抖音主页标注「**全网同名，只此一号，没有小号。暂未授权切片。**」 |

**关键结论：不存在可合法嵌入的官方音频源。** 权利人没有提供音频直链、播客 enclosure 或官方嵌入代码，且已明确表示未授权切片。因此「找一个合规的音频链接放进播放器」这个目标在本期**不成立**——任何非官方的 mp3 直链、Release 附件、第三方搬运视频，本质都是未授权的复制件。正确做法是把播放器撤掉，只保留指向权利人自行发布页面的普通外链。

原 README 引用的 `youtube.com/watch?v=NPOOl6g9z6s` 与官方公告的发布渠道不符，无法核实为权利人授权发布，按第三方转载处理，**已从数据来源中移除**。

2026-11-24 换稿：正文改为睿自写评论体，并按批准修订六处事实（丈夫不写姓名，积蓄改为不到十万，时长写作约 58 分钟并删去点赞数，评论去掉「高赞」，「互相起诉」一句改记为鲁豫的概括，回归留言改为一直在等她）。

### 第 002 期核查（2026-11-05）

| 项目 | 核查结果 |
|---|---|
| 内容 | Lauren（X：@poteto）「我如何在一个月内把 2,500 个 PR 合进生产环境」 |
| 发布方 / 权利人 | 讲者本人（X 账号 @poteto）；口述中提到 xAI 与 Grok Bot 相关工作 |
| 官方发布渠道 | X 帖文 <https://x.com/poteto/status/2102050467505430555>，约 38 分 02 秒 |
| 上线时间 | 由平台帖文承载，本站以收录日 2026-11-05 标注，不推断原帖发布时间 |
| 核查依据 | 用户提供的整理稿头部元信息（分享者、团队、原始来源、时长、文本说明）与 `tools/lex-master.json` 中登记的 `sourceUrl` / `rightsHolder` |
| 权利人明示 | 未见授权切片、复制或改编的公开表述；本站未向权利人取得任何授权 |

**结论**：该期只有一条可核实的官方入口，即讲者本人发布的 X 帖文本身，符合「只填权利人自行发布页面」的规则。本站不托管音视频。封面形态于 2026-11-07 由站点所有者决定改为「右侧主人物图 + 左侧标题」的成套版式（本期同日返工后改用讲者常用卡通头像，不再由视频帧素描化），见 §五之二。正文形态与授权状态的额外说明见 §五之一。

### 第 003 期核查（2026-11-08 更新；2026-11-07 首次登记）

| 项目 | 核查结果 |
|---|---|
| 本期正文 | 《门口那盏灯》，题记「一个人用一生学习如何去爱」，岛主（时初白）原创叙事作品，约 1.1 万字 |
| 正文与视频的关系 | **无整理、无转述、无翻译、无评述关系**。正文不是视频的中文版本，不依据其讲者、人物或论点写成；视频页只是本期话题来源 |
| 话题来源 | 「关于爱情，我终于想明白了几件事」（副句：爱情可以被解释，但永远无法被解释完） |
| 封面人物署名 | 「大麦哥」，由站点所有者提供；此前误填平台名「抖音精选」，2026-11-08 更正。该人物名只用于封面署名，不代表正文作者（正文作者为时初白） |
| 英文题名 | `A Few Things I Finally Figured Out About Love`，是上述中文题名的**忠实译写**；该视频没有官方英文题名，站内不得写成官方原题，也不译写《门口那盏灯》本身 |
| 发布方 / 权利人 | 视频页显示平台「抖音精选」；**发布账号、出镜人物仍待核** |
| 官方发布渠道 | <https://www.douyin.com/video/7697926023714737408>，2026-11-07 核验 GET 200 |
| 时间 | 2026-11-07 登记入口（预告态，单集页写「正文正在撰写中」）；2026-11-08 正文交付并发布，发布日期按发布当日标注 |
| 核查依据 | 视频页标题与封面可读；无主办方通稿或第三方报道佐证 |
| 权利人明示 | 未见授权切片、复制或改编的公开表述；本站未向权利人取得任何授权 |

**结论**：本期只有一条可核实的入口，即该视频页本身，本站**不托管音视频**；封面形态见 §五之二，正文形态见 §五之三。正文为岛主原创，权利归本站所有者，与所链视频的权利人无关；页面如实标注「原创作品」、署名时初白、把视频降级为「本期话题来源」，结构化数据不输出 `isBasedOn`，避免凭空制造改编关系。发布账号与授权状态仍待核；如后续无法确认是权利人自行发布页面，该链接按 §三 自律约束撤下——撤下链接不影响正文，因为正文并不依赖该视频。

### 第 004 期核查（2026-11-18）

| 项目 | 核查结果 |
|---|---|
| 内容 | Y Combinator 官方节目 The Light Cone 第 004 期对应篇：《The Rise Of AI Coworkers》（AI 同事的崛起） |
| 发布方 / 权利人 | Y Combinator（官方 YouTube 频道）；节目 The Light Cone；嘉宾 Lauren Tan（X：@poteto）、Roman Ugarte（未见已核验的公开 X 账号，站内不杜撰） |
| 所在团队（官方介绍，非本稿转写原文） | SpaceXSI，Grok Bot 核心团队；官方介绍称他们孵化了这款产品，并从第一行代码做到上线约七周 |
| 官方发布渠道 | [YouTube · Y Combinator《The Rise Of AI Coworkers》](https://www.youtube.com/watch?v=y1-9yeYLJUo)，频道 [Y Combinator](https://www.youtube.com/@ycombinator) |
| 上线时间 | 2026-11-14T15:21:16-08:00 |
| 官方时长 | 3606 秒（60 分 06 秒） |
| 核查依据 | 官方观看页的标题、发布者、时长与节目介绍，与对谈内容相一致（AI 同事要有自己的身份与登录方式；营销团队给机器人独立广告预算；Lauren 在一条 Slack 线程里与机器人一起做完一个功能，过程中没有打开 Cursor）。站点所有者于 2026-11-17 / 18 要求整理并上站的，是一则第三方转载帖（见下），经核对为同一场对谈的约 55 分钟剪辑，不是权利人发布页。 |
| 整理所用版本 | 第三方转载，约 3296 秒（约 55 分钟）；英文 ASR 共 946 段，末段约 3283 秒，以主持向 Lauren、Roman 致谢结束。该版本没有节目片头，开头约 5 分钟未进入本稿；与官方完整版约 5 分钟的时差，和剪去片头相符。 |
| 权利人明示 | 未见授权复制、翻译、改编、切片或转载的公开表述；本站未向 Y Combinator、节目方或两位嘉宾取得任何授权 |
| 明确排除的来源 | 1. 第三方转载帖 https://x.com/0xCodez/status/2122089481373421966（@0xCodez，非讲者、非 YC 官方）**不得**写入 `officialLinks`，只可作为写稿时对照的转载版。2. Lauren 同期另一场官方演讲《All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI》（AI Engineer 频道，1051 秒，https://www.youtube.com/watch?v=O_zcc6Xl12g ，讲者本人宣布于 https://x.com/poteto/status/2121673563489140863）是**另一场演讲**，不得当作本期来源，也不得把该场中的数据（例如 11,000 个 PR）写进本期正文。 |

**结论**：本期只有一条可核实的官方入口，即 Y Combinator 官方 YouTube 观看页，符合「只填权利人自行发布页面」的规则。`ytId` 保持为 `null`，本站不嵌入、不托管音视频。正文形态与授权状态见 §五之四。官方介绍里出现的「营销团队给机器人独立广告预算」，在本稿所依据的约 55 分钟转载转写中**没有出现**，可能位于被剪掉的片头，正文不据此补写。

### 第 005 期核查（2026-11-24 记录；2026-11-25 打开确认官方外链）

| 项目 | 核查结果 |
|---|---|
| 内容 | 《张小珺Jùn｜商业访谈录》第 156 期：对《影之刃零》制作人、灵游坊创始人梁其伟的 6 小时访谈（播客新作《侠》） |
| 发布方 / 权利人 | 张小珺 / 语言即世界工作室；嘉宾梁其伟 |
| 官方发布渠道 | 小宇宙单集页（primary）；YouTube 官方频道 Zhang Xiaojun Podcast（@xiaojunpodcast）视频版 4roDSFRJ1Aw 与音频版 uq7aHKfXlJI；B 站官方账号「张小珺商业访谈录」BV1PNWD6LE5p |
| 上线时间 / 时长 | 2026-11-13 08:00（北京时间）/ 6:27:27 |
| 核查依据 | 小宇宙页面数据（标题、发布日、时长、节目简介中的 B 站官方链接）；YouTube 频道简介自述节目由语言即世界工作室出品，标题、简介、时长与小宇宙一致 |
| 2026-11-25 打开确认 | 四条官方外链均已打开，确认可达，标题与内容相符。小宇宙单集页 HTTP 200，为张小珺 / 梁其伟 / 《侠》官方单集页，页面所示时长 6:27。YouTube 官方视频版与音频版均可播放，lengthSeconds 均为 23247（约 6:27:27）；视频版标题含 Xia、Soulframe Liang、Phantom Blade Zero，音频版为第 156 期中文标题。B 站官方视频按可用确认：移动页 HTTP 200，标题《侠》｜对影之刃零制作人梁其伟6小时访谈；桌面页 GET 返回 412（反爬），不记为失效 |
| 权利人明示 | 未见授权转载、切片或改编的公开表述；本站未取得任何授权 |
| 正文形态 | 时初白的评述文章（含一则武侠短篇），非整理译文、非逐字稿。上站前按事实核对修订 3 处（录制月份；尾声两问两答；第 5 条改为作者概括），文末附更正记录；引语以官方中文字幕为准 |
| 英文题 | `Xia`，取自官方 YouTube 英文标题 "Xia" \| A 6-Hour Interview with Soulframe Liang, Producer of Phantom Blade Zero 的题名部分 |
| 封面 | 官方视频版 4roDSFRJ1Aw 2:04:01 帧，铅笔素描化 + 暖纸，本站版式；人物署名「张小珺 · 梁其伟」。2026-11-27 更新为彩色点绘风格，来源帧仍为 2:04:01，排版不变 |
| 第三方材料 | Teahose 为第三方摘要站，正文链接如实保留；游民星空报道用于核对录制地点、时间与时长 |

### 第 006 期核查（2026-12-16）

| 项目 | 核查结果 |
|---|---|
| 内容 | CNBC 主持人 Becky Quick 对查理·芒格的最后一次电视访谈。中文题「把手里的牌打好，苦日子扛过去」 |
| 发布方 / 权利人 | CNBC，以及主持人 Becky Quick 与嘉宾查理·芒格 |
| 官方发布渠道 | CNBC 官网视频页（primary）；YouTube 官方频道 @CNBC，同一访谈 |
| 上线时间 / 时长 | 原访谈于 2023-12-06 在 CNBC 官网与 YouTube 官方频道公开发布；官网视频页路径日期为 2023-12-13。官网页面时长 01:42:24，YouTube 约 1:42:25 |
| 核查依据 | 2026-12-15（UTC）打开 CNBC 官网视频页，HTTP 200，页内含 01:42:24、Charlie Munger、Becky Quick。同日 YouTube oEmbed HTTP 200，标题 Watch Legendary Investor Charlie Munger's Final Interview With CNBC，`author_name` 为 CNBC，`author_url` 为 https://www.youtube.com/@CNBC |
| 权利人明示 | 未见授权转载、切片或改编的公开表述；本站未取得任何授权 |
| 正文形态 | 时初白通读访谈后写成的口语评述，不是官方文稿，不是逐字稿，也未经讲者或发布方审阅。直接引语标了时间戳，便于对照原片 |
| 英文题 | `Charlie Munger's Final Interview`，与官方视频标题一致 |
| 封面 | 本站版式，日读 / 夜读各一张；人物署名「Becky Quick · 查理·芒格」；`NO. 006`。第陆期封面现为铅笔素描 |
| 本站收录日 | 2026-12-16 |

### 第 007 期核查（2026-12-16）

| 项目 | 核查结果 |
|---|---|
| 内容 | 牛津大学 Romanes Lecture，讲者杰弗里·辛顿。中文题「数字智能一旦想夺权，我们大概拦不住」 |
| 发布方 / 权利人 | University of Oxford（牛津大学），以及讲者杰弗里·辛顿 |
| 官方发布渠道 | YouTube · 牛津大学官方频道（primary）<https://www.youtube.com/watch?v=N1TEjTeQeg0>；牛津大学新闻稿 <https://www.ox.ac.uk/news/2024-02-20-romanes-lecture-godfather-ai-speaks-about-risks-artificial-intelligence>；Romanes Lecture 介绍 <https://www.ox.ac.uk/news-and-events/The-University-Year/romanes-lecture> |
| 上线时间 / 时长 | 原讲座由牛津大学于 2024-02-19 在谢尔登剧院举行，官方 YouTube 频道于 2024-02-29 公开发布，时长约 36 分 54 秒。官方频道说明记时长 36:54、上传日 2024-02-29 |
| 核查依据 | 目录条目已有的官方说明。YouTube 官方频道：University of Oxford 官方频道上传，标题为 Prof. Geoffrey Hinton - "Will digital intelligence replace biological intelligence?" Romanes Lecture，时长 36:54，上传日 2024-02-29，本站不托管音视频。牛津大学新闻稿：2024-02-20 牛津大学新闻：Romanes Lecture: ‘Godfather of AI’ speaks about the risks of artificial intelligence。Romanes Lecture 介绍页：牛津大学 Romanes Lecture 年度公开讲座介绍页。权利说明：原讲座由牛津大学于 2024-02-19 在谢尔登剧院举行，官方 YouTube 频道于 2024-02-29 公开发布，时长约 36 分 54 秒 |
| 权利人明示 | 本站未取得复制、改编或传播授权 |
| 正文形态 | 初白de小岛通读讲座后写成的中文整理与评述，不是官方文稿，不是逐字稿，也未经讲者或发布方审阅。原话与完整语境以官方录像为准 |
| 英文题 | `Will digital intelligence replace biological intelligence?`。目录所记官方视频标题为 Prof. Geoffrey Hinton - "Will digital intelligence replace biological intelligence?" Romanes Lecture |
| 封面 | 本站版式，日读 / 夜读各一张；人物署名「杰弗里·辛顿」；`NO. 007`。第柒期封面采用铅笔素描 |
| 本站收录日 | 2026-12-16 |

### 第 008 期核查（2026-12-16）

| 项目 | 核查结果 |
|---|---|
| 内容 | 诺贝尔奖 Nobel Prize lecture，讲者德米斯·哈萨比斯。中文题「科学发现可以提速，模型得先找对题」 |
| 发布方 / 权利人 | Nobel Prize Outreach / Nobel Prize，以及讲者德米斯·哈萨比斯 |
| 官方发布渠道 | YouTube · 诺贝尔奖官方频道（primary）<https://www.youtube.com/watch?v=YtPaZsasmNA>；NobelPrize.org 演讲页 <https://www.nobelprize.org/prizes/chemistry/2024/hassabis/lecture/>；官方 PDF 文稿 <https://www.nobelprize.org/uploads/2024/12/hassabis-lecture.pdf> |
| 上线时间 / 时长 | 原演讲由德米斯·哈萨比斯于 2024-12-08 在斯德哥尔摩大学大礼堂（Aula Magna）发表，诺贝尔奖官方 YouTube 频道于 2025-01-17 公开发布，时长约 29 分 02 秒。官方频道说明记时长 29:02、上传日 2025-01-17 |
| 核查依据 | 目录条目已有的官方说明。YouTube 官方频道：Nobel Prize 官方频道上传，标题为 Nobel Prize lecture: Demis Hassabis, Nobel Prize in Chemistry 2024，时长 29:02，上传日 2025-01-17，本站不托管音视频。NobelPrize.org 演讲页：官方演讲页，嵌入同一 YouTube 视频；演讲题 Accelerating scientific discovery with AI。官方 PDF：Nobel Prize 发布的演讲 PDF（幻灯提纲性质），可用于核对专名与结构。权利说明：原演讲由德米斯·哈萨比斯于 2024-12-08 在斯德哥尔摩大学大礼堂（Aula Magna）发表，诺贝尔奖官方 YouTube 频道于 2025-01-17 公开发布，时长约 29 分 02 秒 |
| 权利人明示 | 本站未取得复制、改编或传播授权 |
| 正文形态 | 初白de小岛通读演讲后写成的中文整理与评述，不是官方文稿，不是逐字稿，也未经讲者或发布方审阅。原话与完整语境以官方录像为准 |
| 英文题 | `Accelerating scientific discovery with AI`。目录所记官方视频标题为 Nobel Prize lecture: Demis Hassabis, Nobel Prize in Chemistry 2024 |
| 封面 | 本站版式，日读 / 夜读各一张；人物署名「德米斯·哈萨比斯」；`NO. 008`。第捌期封面采用铅笔素描 |
| 本站收录日 | 2026-12-16 |

### 第 009 期核查（2026-12-16）

| 项目 | 核查结果 |
|---|---|
| 内容 | 诺贝尔奖 Nobel Prize lecture，讲者达龙·阿西莫格鲁。中文题「制度定穷富，技术听谁做主」 |
| 发布方 / 权利人 | Nobel Prize Outreach / Nobel Prize，以及讲者达龙·阿西莫格鲁 |
| 官方发布渠道 | YouTube · 诺贝尔奖官方频道（primary）<https://www.youtube.com/watch?v=RmVL30sS2yU>；NobelPrize.org 演讲页 <https://www.nobelprize.org/prizes/economic-sciences/2024/acemoglu/lecture/>；官方 PDF 文稿 <https://www.nobelprize.org/uploads/2025/01/acemoglu-lecture.pdf> |
| 上线时间 / 时长 | 原演讲由达龙·阿西莫格鲁于 2024-12-08 在斯德哥尔摩大学大礼堂（Aula Magna）发表，诺贝尔奖官方 YouTube 频道于 2025-02-07 公开发布，时长约 36 分 22 秒。官方频道说明记时长 36:22、上传日 2025-02-07 |
| 核查依据 | 目录条目已有的官方说明。YouTube 官方频道：Nobel Prize 官方频道上传，标题为 Prize lecture: Daron Acemoglu, prize in economic sciences 2024，时长 36:22，上传日 2025-02-07，本站不托管音视频。NobelPrize.org 演讲页：官方演讲页，嵌入同一 YouTube 视频；演讲题 Institutions, Technology and Prosperity。官方 PDF：Nobel Prize 发布的演讲 PDF（幻灯提纲性质），可用于核对专名与结构。权利说明：原演讲由达龙·阿西莫格鲁于 2024-12-08 在斯德哥尔摩大学大礼堂（Aula Magna）发表，诺贝尔奖官方 YouTube 频道于 2025-02-07 公开发布，时长约 36 分 22 秒 |
| 权利人明示 | 本站未取得复制、改编或传播授权 |
| 正文形态 | 初白de小岛通读演讲后写成的中文整理与评述，不是官方文稿，不是逐字稿，也未经讲者或发布方审阅。原话与完整语境以官方录像为准 |
| 英文题 | `Institutions, Technology and Prosperity`。目录所记官方视频标题为 Prize lecture: Daron Acemoglu, prize in economic sciences 2024 |
| 封面 | 本站版式，日读 / 夜读各一张；人物署名「达龙·阿西莫格鲁」；`NO. 009`。第玖期封面采用铅笔素描 |
| 本站收录日 | 2026-12-16 |

### 第 010 期核查（2026-12-16）

| 项目 | 核查结果 |
|---|---|
| 内容 | 诺贝尔奖 Nobel Prize lectures，讲者乔尔·莫基尔、菲利普·阿吉翁、彼得·豪伊特。中文题「进步靠知识，增长靠换代」 |
| 发布方 / 权利人 | Nobel Prize Outreach / Nobel Prize，以及讲者乔尔·莫基尔、菲利普·阿吉翁、彼得·豪伊特 |
| 官方发布渠道 | YouTube · 合辑（primary）<https://www.youtube.com/watch?v=jQCkCcuSJ_U>；YouTube · Joel Mokyr 分讲 <https://www.youtube.com/watch?v=tGFJUV7nQIE>；YouTube · Philippe Aghion 分讲 <https://www.youtube.com/watch?v=-7SpvRrGOwY>；YouTube · Peter Howitt 分讲 <https://www.youtube.com/watch?v=9o9Zr4UQids>；NobelPrize.org · Mokyr <https://www.nobelprize.org/prizes/economic-sciences/2025/mokyr/lecture/>；NobelPrize.org · Aghion <https://www.nobelprize.org/prizes/economic-sciences/2025/aghion/lecture/>；NobelPrize.org · Howitt <https://www.nobelprize.org/prizes/economic-sciences/2025/howitt/lecture/> |
| 上线时间 / 时长 | 原演讲由乔尔·莫基尔、菲利普·阿吉翁、彼得·豪伊特于 2025-12-08 在斯德哥尔摩大学大礼堂（Aula Magna）依次发表，诺贝尔奖官方 YouTube 频道于同日以合辑形式公开发布，时长约 1 小时 46 分 17 秒；三人分讲剪辑后陆续上线。合辑说明记时长 1:46:17、上传日 2025-12-08 |
| 核查依据 | 目录条目已有的官方说明。合辑：Nobel Prize 官方频道，标题 2025 prize lectures in economic sciences \| Joel Mokyr, Philippe Aghion and Peter Howitt，时长 1:46:17，上传日 2025-12-08，本站不托管音视频。Joel Mokyr 分讲：31:52，上传 2026-02-22，演讲题 The Past and Future of Innovation: Can Progress be sustained?。Philippe Aghion 分讲：40:48，上传 2026-06-28，演讲题 The Economics of Creative Destruction。Peter Howitt 分讲：32:45，上传 2026-07-19，演讲题 Creative Destruction and Economic Growth。NobelPrize.org 三人演讲页为官方页面；Mokyr 幻灯 PDF https://www.nobelprize.org/uploads/2026/04/mokyr-lecture-slides.pdf ；Aghion 幻灯 PDF https://www.nobelprize.org/uploads/2025/12/lecture-aghion.pdf ；Howitt 演讲页截至 2026-12-16 未见可核验 lecture PDF。权利说明：原演讲由三人于 2025-12-08 在斯德哥尔摩大学大礼堂依次发表，官方频道同日以合辑公开发布，时长约 1 小时 46 分 17 秒 |
| 权利人明示 | 本站未取得复制、改编或传播授权 |
| 正文形态 | 初白de小岛通读演讲后写成的中文整理与评述，不是官方文稿，不是逐字稿，也未经讲者或发布方审阅。原话与完整语境以官方录像为准 |
| 英文题 | `Innovation-Driven Growth`。目录所记英文题为 Innovation-Driven Growth |
| 封面 | 本站版式，日读 / 夜读各一张；人物署名「乔尔·莫基尔、菲利普·阿吉翁、彼得·豪伊特」；`NO. 010`。第拾期封面采用铅笔素描 |
| 本站收录日 | 2026-12-16 |

### 第 011 期核查（2026-12-16）

| 项目 | 核查结果 |
|---|---|
| 内容 | LSE 活动 Voter education: the challenge of the century，讲者阿马蒂亚·森，讲题 Democracy—Why, and Why Not?。中文题「民主不止投票，还要公开讲理」 |
| 发布方 / 权利人 | London School of Economics and Political Science（LSE），以及讲者阿马蒂亚·森；同场还有埃里克·马斯金、理查德·布拉德利、鲁道夫·法拉，主持拉里·克雷默 |
| 官方发布渠道 | LSE Player · 活动页（primary）<https://www.lse.ac.uk/lse-player/voter-education-the-challenge-of-the-century>；LSE · 官方 MP3 <https://richmedia.lse.ac.uk/publiclecturesandevents/20241004_1830_voterEducationTheChallengeOfTheCentury.mp3>；YouTube · LSE 官方频道 <https://www.youtube.com/watch?v=px0eva_VKNo> |
| 上线时间 / 时长 | 原活动由伦敦政治经济学院于 2024-10-04 举办。整场官方 MP3 约 57 分 8 秒。LSE 官方 YouTube 录像标题 Voter education: the challenge of the century \| LSE Event，时长约 58 分 19 秒，上传日 2024-10-14 |
| 核查依据 | 目录条目已有的官方说明。活动页写明 Sen talk: Democracy—Why, and Why Not?；Friday 4 October 2024；57 minutes 8 seconds。官方 MP3 为 audio/mpeg，约 52.34MB，与活动页 Download File 一致；本站不保存该文件。官方录像为 LSE 官方频道，时长 58:19，上传日 2024-10-14。站内不嵌入（`ytId` 为 null），以免页面用 YouTube 缩略图替换定制封面。权利说明：本站未取得复制、改编或传播授权，只提供指向官方页面与官方音视频的普通外链 |
| 权利人明示 | 本站未取得复制、改编或传播授权 |
| 正文形态 | 初白de小岛通读森这一段后写成的中文整理与评述，不是官方文稿，不是逐字稿，也未经讲者或发布方审阅。原话与完整语境以官方录音／录像为准 |
| 英文题 | `Democracy—Why, and Why Not?`。与官方页所记森这一段的讲题一致 |
| 封面 | 本站版式，日读 / 夜读各一张；人物署名「阿马蒂亚·森」；`NO. 011`。第拾壹期封面采用铅笔素描。没有用现场录像帧：森是线上接入，这一段几乎一直低头看稿。改用诺贝尔奖官网发布的肖像 <https://www.nobelprize.org/images/sen-13506-portrait-medium.jpg>。肖像本身在头顶和右侧镜框边缘有裁切，封面上仍看得到头顶被原图裁掉的边 |
| 本站收录日 | 2026-12-16 |

---

## 二、行为边界：什么可以做，什么不可以

| 行为 | 性质 | 本站 |
|---|---|---|
| 普通外链，指向权利人自行发布的页面 | 索引 / 指引，不复制、不传播作品 | ✅ 采用 |
| 平台**官方提供**的嵌入播放器（需权利人开放） | 由平台承载与授权 | ⚪ 本期不适用（未开放） |
| 把完整录音上传到 Release / 对象存储，用 `<audio>` 在页内播放 | 复制 + 信息网络传播 | ❌ 已撤销 |
| iframe 嵌入第三方搬运视频 | 帮助传播未授权复制件 | ❌ 不做 |
| RSS `<enclosure>` 指向音频文件 | 使聚合器批量取用原片 | ❌ 已移除 |
| 逐字稿、全文转录、原片文件上架 | 复制 | ❌ 不做 |
| 通读已公开内容后重组结构的中文整理译文（非逐句对应） | 改编，还原度较高 | ⚠️ 第贰期、第肆期分别经站点所有者明确决定采用，见 §五之一、§五之四；不自动适用于后续期数 |
| 评论、介绍、必要限度内引用并标注出处 | 评论性使用 | ✅ 采用（第壹期） |
| 岛主独立创作的原创文字上架，如实署名与标明形态 | 自有作品 | ✅ 采用（第叁期），见 §五之三 |
| 用节目画面、视频帧、嘉宾肖像、平台标识做封面 | 复制权 / 肖像权 / 商标 | 2026-11-07 前为自制文字封面；此后由站点所有者自行决定并负责，见 §五之二 |

### 关于「免责声明」的效力边界

标注「非官方」「不是官方播客」「不是官方文稿」只能**澄清身份**，不能补出一份并不存在的授权，也不能把已发生的复制与传播变成合法。「公开可访问」「来源已在网上公开」「仅用于学习交流」「不做商业用途」同样不是免责事由。本站的表述因此全部改为**描述实际行为**（不托管、不嵌入、只做外链），而不是用声明去覆盖行为。

---

## 三、已采用的外链清单（GET 200；抖音视频页 2026-11-07 核验，其余 2026-11-04 核验；2026-11-08 复核形态表述；2026-11-18 增补第肆期官方入口；2026-11-25 打开确认第伍期四条官方外链可达；2026-12-15 打开确认第陆期两条官方外链 HTTP 200；2026-12-16 按目录条目列入第柒期三条官方入口；2026-12-16 按目录条目列入第捌期三条官方入口；2026-12-16 按目录条目列入第玖期三条官方入口；2026-12-16 按目录条目列入第拾期七条官方入口；2026-12-16 按目录条目列入第拾壹期三条官方入口）

| # | 用途 | 页面 | 合规理由 |
|---|---|---|---|
| 1 | `primary` · 节目官方视频页 | [抖音 · 第壹期节目视频页](https://www.douyin.com/video/7702304629450607887) | 平台自有页面，指向第壹期节目本身；完整内容由平台承载播放，本站不接触文件。网页端不可用时提示改用 App 内观看 |
| 2 | `official` · 主办方预告 | [创作阶梯计划 · 对谈预告与观看指引](https://mp.weixin.qq.com/s?__biz=MzUxNTk5NjY4MQ==&mid=2247568636&idx=1&sn=861a6f7d6c446af0772a39ea8c1e1588) | 权利人自行发布的公开图文，用于确认发布方、渠道、时间 |
| 3 | `official` · 主办方通稿 | [创作阶梯计划 · 对谈内容官方通稿](https://mp.weixin.qq.com/s?__biz=MzUxNTk5NjY4MQ==&mid=2247568927&idx=1&sn=40ecdfb883333504f822240f13425c35) | 同上，含官方引语，用于核对正文中的直接引用 |
| 4 | `reports` · 媒体通稿 | [新浪新闻](https://news.sina.com.cn/sx/2026-10-30/detail-iniwzazt8179508.shtml)、[网易新闻](https://m.163.com/news/article/LAGPGH1G00019UD6.html)、[大皖新闻](https://www.sina.cn/news/detail/5359775409505880.html)、[公开讨论](https://www.sina.cn/news/detail/5359774113728921.html) | 第三方公开报道，仅作事实核对与出处，不冒充原片入口 |
| 5 | `primary` · 第贰期官方入口 | [X · @poteto 原视频分享](https://x.com/poteto/status/2102050467505430555) | 讲者本人自行发布的公开帖文，完整内容由平台承载；本站不接触视频文件 |
| 6 | `primary` · 第叁期**话题来源** | [抖音 · 公开视频页](https://www.douyin.com/video/7697926023714737408) | 2026-11-07 核验 GET 200；本期正文为岛主原创，该视频不是正文的来源文本，仅作话题来源，发布账号待核，见 §一 第 003 期核查与 §五之三 |
| 7 | `primary` · 第肆期官方入口 | [YouTube · Y Combinator《The Rise Of AI Coworkers》](https://www.youtube.com/watch?v=y1-9yeYLJUo) | Y Combinator 官方频道自行发布的节目观看页，2026-11-14 上线，官方时长约 60 分 06 秒；完整内容由 YouTube 承载，本站不接触、不嵌入文件。第三方转载帖与另一场 AIE 演讲均不列入本表。 |
| 8 | `primary` · 第伍期官方入口 | [小宇宙 · 第 156 期单集页](https://www.xiaoyuzhoufm.com/episode/6af5debf14d01a26f8a900ac) | 节目官方单集页（音频与视频），2026-11-13 发布；完整内容由平台承载，本站不托管、不嵌入。2026-11-25（Asia/Shanghai）打开确认可达：HTTP 200，为张小珺 / 梁其伟 / 《侠》官方单集页，页面所示时长 6:27 |
| 9 | `official` · 第伍期视频版与音频版 | [YouTube · 官方视频版](https://www.youtube.com/watch?v=4roDSFRJ1Aw)、[YouTube · 官方音频版](https://www.youtube.com/watch?v=uq7aHKfXlJI) | 节目官方频道 Zhang Xiaojun Podcast（@xiaojunpodcast）自行发布；站内不嵌入（`ytId` 为 null）。2026-11-25（Asia/Shanghai）打开确认均可播放，lengthSeconds 均为 23247（约 6:27:27）。视频版标题含 Xia、Soulframe Liang、Phantom Blade Zero；音频版为第 156 期中文标题 |
| 10 | `official` · 第伍期 B 站版 | [Bilibili · 官方视频版](https://www.bilibili.com/video/BV1PNWD6LE5p) | 节目官方账号「张小珺商业访谈录」发布，小宇宙节目简介中的 B 站链接指向该账号。2026-11-25（Asia/Shanghai）按可用确认：移动页 <https://m.bilibili.com/video/BV1PNWD6LE5p> HTTP 200，标题《侠》｜对影之刃零制作人梁其伟6小时访谈。桌面页同一 BV 号 GET 返回 412（反爬），不记为失效 |
| 11 | `reports` · 第伍期媒体报道 | [游民星空](https://www.gamersky.com/news/202611/2246356.shtml) | 第三方公开报道，只用于核对录制地点、时间与时长，不作为原片入口。正文里的 Teahose 链接是第三方摘要站，不列入本表 |
| 12 | `primary` · 第陆期官方入口 | [CNBC · 官方视频页](https://www.cnbc.com/video/2023/12/13/watch-legendary-investor-charlie-mungers-final-interview-with-cnbc.html) | CNBC 自行发布的官方视频页，标题为 Watch legendary Investor Charlie Munger's final interview with CNBC，页面时长 01:42:24。完整内容由 CNBC 承载，本站不托管、不嵌入 |
| 13 | `official` · 第陆期 YouTube 版 | [YouTube · CNBC 官方频道](https://www.youtube.com/watch?v=H5Oom5Rjp_Y) | CNBC 官方频道（@CNBC）上传的同一访谈，时长约 1:42:25。站内不嵌入（`ytId` 为 null） |
| 14 | `primary` · 第柒期官方入口 | [YouTube · 牛津大学官方频道](https://www.youtube.com/watch?v=N1TEjTeQeg0) | University of Oxford 官方频道上传，标题为 Prof. Geoffrey Hinton - "Will digital intelligence replace biological intelligence?" Romanes Lecture，时长 36:54，上传日 2024-02-29。本站不托管音视频。站内不嵌入（`ytId` 为 null） |
| 15 | `official` · 第柒期新闻稿 | [牛津大学新闻稿](https://www.ox.ac.uk/news/2024-02-20-romanes-lecture-godfather-ai-speaks-about-risks-artificial-intelligence) | 2024-02-20 牛津大学新闻：Romanes Lecture: ‘Godfather of AI’ speaks about the risks of artificial intelligence。 |
| 16 | `official` · 第柒期讲座介绍 | [Romanes Lecture 介绍](https://www.ox.ac.uk/news-and-events/The-University-Year/romanes-lecture) | 牛津大学 Romanes Lecture 年度公开讲座介绍页。 |
| 17 | `primary` · 第捌期官方入口 | [YouTube · 诺贝尔奖官方频道](https://www.youtube.com/watch?v=YtPaZsasmNA) | Nobel Prize 官方频道上传，标题为 Nobel Prize lecture: Demis Hassabis, Nobel Prize in Chemistry 2024，时长 29:02，上传日 2025-01-17。本站不托管音视频。站内不嵌入（`ytId` 为 null） |
| 18 | `official` · 第捌期演讲页 | [NobelPrize.org 演讲页](https://www.nobelprize.org/prizes/chemistry/2024/hassabis/lecture/) | 官方演讲页，嵌入同一 YouTube 视频；演讲题 Accelerating scientific discovery with AI。 |
| 19 | `official` · 第捌期 PDF | [官方 PDF 文稿](https://www.nobelprize.org/uploads/2024/12/hassabis-lecture.pdf) | Nobel Prize 发布的演讲 PDF（幻灯提纲性质），可用于核对专名与结构。 |
| 20 | `primary` · 第玖期官方入口 | [YouTube · 诺贝尔奖官方频道](https://www.youtube.com/watch?v=RmVL30sS2yU) | Nobel Prize 官方频道上传，标题为 Prize lecture: Daron Acemoglu, prize in economic sciences 2024，时长 36:22，上传日 2025-02-07。本站不托管音视频。站内不嵌入（`ytId` 为 null） |
| 21 | `official` · 第玖期演讲页 | [NobelPrize.org 演讲页](https://www.nobelprize.org/prizes/economic-sciences/2024/acemoglu/lecture/) | 官方演讲页，嵌入同一 YouTube 视频；演讲题 Institutions, Technology and Prosperity。 |
| 22 | `official` · 第玖期 PDF | [官方 PDF 文稿](https://www.nobelprize.org/uploads/2025/01/acemoglu-lecture.pdf) | Nobel Prize 发布的演讲 PDF（幻灯提纲性质），可用于核对专名与结构。 |
| 23 | `primary` · 第拾期官方入口 | [YouTube · 合辑（主挂载）](https://www.youtube.com/watch?v=jQCkCcuSJ_U) | Nobel Prize 官方频道，标题 2025 prize lectures in economic sciences \| Joel Mokyr, Philippe Aghion and Peter Howitt，时长 1:46:17，上传日 2025-12-08。本站不托管音视频。站内不嵌入（`ytId` 为 null） |
| 24 | `official` · 第拾期 Mokyr 分讲 | [YouTube · Joel Mokyr 分讲](https://www.youtube.com/watch?v=tGFJUV7nQIE) | 31:52，上传 2026-02-22。演讲题 The Past and Future of Innovation: Can Progress be sustained? |
| 25 | `official` · 第拾期 Aghion 分讲 | [YouTube · Philippe Aghion 分讲](https://www.youtube.com/watch?v=-7SpvRrGOwY) | 40:48，上传 2026-06-28。演讲题 The Economics of Creative Destruction。 |
| 26 | `official` · 第拾期 Howitt 分讲 | [YouTube · Peter Howitt 分讲](https://www.youtube.com/watch?v=9o9Zr4UQids) | 32:45，上传 2026-07-19。演讲题 Creative Destruction and Economic Growth。 |
| 27 | `official` · 第拾期 Mokyr 演讲页 | [NobelPrize.org · Mokyr 演讲页](https://www.nobelprize.org/prizes/economic-sciences/2025/mokyr/lecture/) | 官方演讲页；幻灯 PDF https://www.nobelprize.org/uploads/2026/04/mokyr-lecture-slides.pdf |
| 28 | `official` · 第拾期 Aghion 演讲页 | [NobelPrize.org · Aghion 演讲页](https://www.nobelprize.org/prizes/economic-sciences/2025/aghion/lecture/) | 官方演讲页；幻灯 PDF https://www.nobelprize.org/uploads/2025/12/lecture-aghion.pdf |
| 29 | `official` · 第拾期 Howitt 演讲页 | [NobelPrize.org · Howitt 演讲页](https://www.nobelprize.org/prizes/economic-sciences/2025/howitt/lecture/) | 官方演讲页；截至 2026-12-16 未见可核验 lecture PDF。 |
| 30 | `primary` · 第拾壹期官方入口 | [LSE Player · 活动页（主挂载）](https://www.lse.ac.uk/lse-player/voter-education-the-challenge-of-the-century) | 官方活动页；写明 Sen talk: Democracy—Why, and Why Not?；Friday 4 October 2024；57 minutes 8 seconds。本站不托管音视频。站内不嵌入（`ytId` 为 null） |
| 31 | `official` · 第拾壹期官方音频 | [LSE · 官方 MP3](https://richmedia.lse.ac.uk/publiclecturesandevents/20241004_1830_voterEducationTheChallengeOfTheCentury.mp3) | LSE 自行发布的下载地址，audio/mpeg，约 52.34MB，与活动页 Download File 一致。本站不保存、不转存该文件 |
| 32 | `official` · 第拾壹期官方录像 | [YouTube · LSE 官方频道](https://www.youtube.com/watch?v=px0eva_VKNo) | LSE 官方频道，标题 Voter education: the challenge of the century \| LSE Event，时长 58:19，上传日 2024-10-14。本站不托管音视频。站内不嵌入（`ytId` 为 null） |

### 2026-11-07 入口修正

第 001 期的 `primary` 入口由「抖音搜索『姜乘澜』」改为节目本身的视频页 <https://www.douyin.com/video/7702304629450607887>（站点所有者提供，GET 200）。原搜索页只是检索入口，不是节目地址；`sourceUrl` 同步更新，单集页、结构化数据与说明文字都由 `tools/lex-master.json` 一处驱动，全站重建后自动生效。

该页标题为「陈鲁豫对谈姜乘澜 乘风破浪、心在桃源，欢迎打开姜乘澜的人生三幕剧！#创 - 抖音精选」，与主办方公告所述内容一致，可独立确认是第壹期节目本身。抖音网页端对 curl 一类未登录请求返回反爬 JS 壳，因此**发布账号、出镜人物与时长仍未从页面取证**；若后续可核验，补记于本表。§四 所记「换成抖音官方检索入口」是当时的整改事实，本次只在原记录后追加一句，不改写历史。

**外链的自律约束**：链接只是索引，不等于获得授权，也不把第三方内容变成本站内容。本站不绕过登录、付费或地域限制，不抓取、不缓存、不改写、不镜像被链页面，不使用对方的名称、标识或节目包装暗示合作，也不对被链页面的内容可用性、广告、评论或信息收集负责。所有外链使用 `target="_blank" rel="noopener noreferrer"`。

---

## 四、已执行的整改（对照评审意见）

| 类别 | 原状 | 现在 |
|---|---|---|
| 音频 | Release `audio-001` 上传 28.8 MB / ~58 min 完整录音，页内 `<audio>` 播放 | 删除 `tools/feed_audio.json`、播放器生成逻辑、RSS enclosure、SW 媒体分支；站内零 `<audio>`、零 mp3。2026-11-25 复核：本仓库 GitHub Releases 为空（页面文字：There aren’t any releases here），`audio-001` 的 tag / Release 为 404，且没有任何 git tag。该历史音频已经清除，不再需要仓库所有者手动删除 |
| 来源 | YouTube 搬运链接作为 `sourceUrl` | 换成抖音官方检索入口 + 主办方公开页面，全部写入 `officialLinks`；2026-11-07 起检索入口进一步改为节目本身的官方视频页 |
| 封面 | 节目画面 + 双当事人肖像 | 改为 `001-jiang-chenglan.svg`：纯文字自制排版，1280×720，与 og:image 声明一致（该形态沿用至 2026-11-06） |
| 正文表述 | 「听音频时比较清楚的句子」「对照音频重写」 | 改为「主办方通稿与公开报道中可以核对的句子」「依公开材料转述，不补成原话」 |
| 对外说明 | 免责声明含「个别单集把音频放在站点里」 | 重写为六节《版权、来源与内容说明》：不托管、外链边界、精读性质、封面与商标、许可、更正与下架 |
| 构建断言 | 写死第 001 期音频 URL、来源措辞、封面名、YouTube id，并把上游品牌词列入全站正文黑名单 | 只校验结构不变量（悬停 CSS、路径前缀、无媒体文件、官方外链存在、收藏钩子）；内容级审阅移出构建器。`LICENSE` 中的原作者署名按 MIT 保留，不再被误判 |
| 可移植性 | 所有文件 IO 未指定编码，中文 Windows（cp936）构建崩溃 | `U8Path` 统一 UTF-8；已在 `PYTHONUTF8=0` / cp936 下实跑通过 |
| 自定义域名 | README 教的 `BASE_PATH=` 构建必定失败，且 33 处硬编码路径 | 新增 `tools/index.template.html`，`{{DOMAIN}}` / `{{BASE}}` 注入；两种模式及来回切换均实跑幂等 |
| SEO / 数据 | 404 与 offline 的 canonical 指向首页；`dateModified` 取文件 mtime | 特殊页不再输出 canonical；`dateModified` 取 `lex-master.json` 的 `updated` |
| RSS | CDATA 双重转义、相对链接、enclosure 死代码、每次构建变 `lastBuildDate` | 统一 `cdata()` 处理、`absolutize()` 绝对化、删除 enclosure、`lastBuildDate` 取最新一期日期 |
| 前端健壮性 | `episodes.json` 加载失败会静默失效或清空 SSR 卡片；搜索建议写死第 001 期人名 | 加载失败保留服务端渲染的卡片；建议词由已收录嘉宾名动态生成 |
| CI | 只有 push main 部署，PR 不构建 | 新增 `ci.yml`：PR 跑两种 BASE 构建、页面存在性、无托管媒体、幂等性 |
| RSS 分发面（2026-11-25） | 所有期次在 RSS 里输出 `content:encoded` 全文，聚合器缓存后撤稿收不回 | 只有 `original` 输出全文；`reading` 只给简介与网页链接。`assert_site()` 拦截精读全文进入 RSS |
| 分享图（2026-11-25） | `og:image` 指向 SVG 封面，主流社交平台不显示 | `tools/render_og.py` 从已刊封面渲染 1280×720 JPEG 到 `site/og/`（构建产物）；封面 SVG 不改。CI 与部署设 `REQUIRE_OG=1`，缺图即失败，且拦截任何 SVG 分享图 |
| 发布白名单（2026-11-25） | 只有关键词黑名单，草稿或私人文件放进 `site/` 会被一起发布 | `tools/allowed_outputs.txt` 默认拒绝，`{slug}` 只展开为已登记期数；另有本地路径、工坊材料扫描与未登记期数外露检查；`tools/safety_test.py` 落实 PLATFORM.md §4.3 的三项安全测试 |
| 部署门禁（2026-11-25） | 推到 `main` 时不跑 `ci.yml`，直接部署 | `pages.yml` 先调用 `ci.yml`，检查通过才构建部署；`main` 另开分支保护，只能经 PR 合入 |

---

## 五、内容准入规则（每新增一期必须逐条完成）

1. **查明权利人**：记录 `rightsHolder`、官方发布渠道、上线日期与权利人公开的授权表述（`rightsNotice`）。依据不足就先不发。
2. **只填官方外链**：`officialLinks` 每一项必须是 `https://` 且指向权利人自行发布的页面，或权利人自己的下载地址。第三方转载、搬运视频一律不填。本站不保存音视频文件；第拾壹期的 LSE 官方 MP3 只作为这种外链。核不到就留空，页面会显示「暂无核实过的来源」。
3. **不碰媒体文件**：仓库、Pages、Release、RSS 都不得保存音频/视频文件。`.gitignore` 与 `assert_site()` 拦截托管文件、`<audio>`、RSS enclosure 与 Release 附件。权利人自行发布的 `https://` 下载地址可以外链，本站不保存该文件；地址和与之相同的文件名以外出现 `.mp3`，构建失败。
4. **封面**：沿用十一期成套的「右侧主人物图 + 左侧标题 + 右上 `NO. 00X` 小编号」版式，整张暖纸底、四边柔和渐隐，日读 / 夜读各一张；素材使用与授权由站点所有者决定并负责，见 §五之二。第肆期主图沿用第贰期那张由站点所有者提供的 Lauren 常用卡通头像，不另绘 Roman 肖像。第陆期封面现为铅笔素描。第柒期封面也是铅笔素描。第捌期封面也是铅笔素描。第玖期封面也是铅笔素描。第拾期封面也是铅笔素描。第拾壹期封面也是铅笔素描。
5. **正文形态如实记录**：`kind` 只决定展示口径，逐篇审核仍以本文为准。`reading` 以中文整理与评述为限，明确写出「不是官方文稿、不是逐字稿」，不把转述补写成当事人原话。评论体以介绍、评述、结构梳理为主，直接引语限于必要范围并逐处标源；若某期采用**整理译文**形态（见 §五之一）或**岛主原创作品**形态（见 §五之三），须同步更新本文、README 与站内说明，写明形态差异、授权状态与归属。
6. **报道只作佐证**：`reports` 用于核对人名、时间、数字，不作为原片替代入口。
7. **跑构建与 CI**：`python3 tools/build.py` 后确认 `checks: ok`（含发布白名单、未登记期数外露与本地路径扫描）；PR 上 `ci.yml` 会在两种路径模式下复验，并运行 `tools/safety_test.py`。新增一类公开文件须先改 `tools/allowed_outputs.txt`。
8. **更新本文**：把新的核查依据、外链清单、核对日期补进来。

---

## 五之一、第贰期的形态变更（2026-11-05）

站点所有者在知悉边界后，明确决定**把已整理好的第 002 期译文原文完整上站**，判断是「原文已经是精读的内容了」；同时确认封面采用成套自制海报、不用原视频帧截图（封面形态此后于 2026-11-07 变更，见 §五之二）。因此 §五 第 5 条的评论体不再是全站唯一形态，此处如实记录，不粉饰。

| 项 | 如实记录 |
|---|---|
| 实际形态 | 通读公开视频分享后重新组织结构的中文整理译文，11 个正文章节 + 术语表 + 附录，覆盖整场约 38 分钟分享；不是逐句机械对应的翻译，也不是逐字稿 |
| 与第壹期的差别 | 第壹期是依据公开访谈与报道写成的评论；第贰期尽量保留讲者实际说出的内容、案例、工具名称、技术细节与关键数据，还原度与可替代原作的程度明显更高 |
| 授权状态 | **未取得**复制、翻译、改编或传播授权；「非官方」「非逐字稿」的标注只能澄清身份，不能补出授权 |
| 原片文件 | 站内零视频文件、零音频文件、零逐字稿文件；正文附注提到的英文 ASR 原文另存文件不在本仓库、不随站点发布 |
| 封面 | 当时为自制文字与几何排版，两期成套，未使用视频帧、剧照或肖像 |
| 风险 | 高于第壹期。若讲者、其代理或发布平台提出异议，按 §六 **直接撤下该页及其构建产物**，不以声明替代处理 |
| 决定归属 | 站点所有者，2026-11-05。此为例外记录，**不自动适用于后续期数**；再用整理译文须重新决定并记录 |

## 五之二、封面形态变更（2026-11-07）

站点所有者决定把三期封面统一改为「右侧主人物图 + 左侧标题」的成套版式，并指定：右上角只保留 `NO. 001 / 002 / 003` 小编号、去掉汉字期号、人物边界必须柔和自然过渡、看不出任何硬边界。素材使用与相关授权由站点所有者自行处理。

同日经一次视觉返工，第贰、叁期换用站点所有者重新提供的两张素材：第贰期改用 Lauren 的常用卡通头像（不再由视频帧素描化），第叁期改用其提供的人物特写帧。第壹期沿用原双人访谈帧的铅笔素描，画面内容不变。

| 项 | 记录 |
|---|---|
| 素材 | 第壹期：该期公开视频页封面帧；第贰期：站点所有者提供的 Lauren 常用卡通头像；第叁期：站点所有者提供的人物特写帧 |
| 工程实现 | 本地像素运算（灰度、反相模糊除法、轮廓梯度增强）转铅笔素描；第贰期把浅蓝渐变背景刷成精确纸色并轻降饱和。三张主图各自合成进一张 1280×720 满幅纸底，一次 WebP 编码后以 data URI 内嵌 SVG |
| 无硬边界 | 不设外框、对开分栏、矩形遮罩或光晕；主图背景与纸色精确同色，四边用 smoothstep 软遮罩渐隐，源图的四条裁切边落在 alpha=0 区。整张底图一次编码，不存在贴图拼接线 |
| 版式 | 三期共用同一套左侧标题网格、通栏细线与右上编号；细线在 x≈662 前淡尽，不压到人物。日读为暖纸，夜读为压暗一档的暖纸，两版分别按各自纸色重渲染主图 |
| 每期统一格式（2026-11-08 定为硬规则） | 左侧自上而下固定为「中文精读」栏目标签 → 中文题名 → **一行英文题名小字** → **该期人物署名** → 页脚栏目名与日期；右侧人物图 + 右上 `NO. 00X`。人物署名一律用人物姓名 / 账号名（陈鲁豫 · 姜乘澜 / Lauren · @poteto / 大麦哥），不用平台名或机构名；英文小字优先用原作自带英文题，无官方英文题时填忠实译写并注明非官方原题。字段由 `lex-master.json` 的 `enTitle` / `figure` 一处驱动，`assert_site()` 逐期逐张校验封面与单集页，缺一即构建失败 |
| 期号 | 封面只留 `NO. 00X` 小编号；站内正文的「第壹期 / 第贰期」不变，二者互不影响 |
| 产物 | `site/covers/*.svg` 共 6 张；生成脚本为本地临时工具，不进仓库 |
| 决定归属 | 站点所有者，2026-11-07（含同日返工） |


上述内容已同步写入站内《版权、来源与内容说明》第三、四、五节，以及 README。

## 五之三、第叁期的形态：岛主原创作品（2026-11-08）

第 003 期最初按「先登记入口、正文后补」的预告态处理（2026-11-07）。正文交付后核对发现，岛主提供的是一篇完整的原创叙事作品《门口那盏灯》，而非对该视频的整理、转述或评述：没有讲者、没有视频标题所称的「几件事」，人物与情节均为独立创作。若沿用「中文精读」口径上架，会让读者误以为小说是视频的中文版本，也与站内《版权、来源与内容说明》第三节自相矛盾。站点所有者于 2026-11-08 确认**标为岛主原创**，据此如实记录。

| 项 | 记录 |
|---|---|
| 数据字段 | `tools/lex-master.json` 新增 `kind: "original"`、`subtitle`（题记）、`sourceTitle`（话题来源原题）；`date` / `updated` 改为发布当日 2026-11-08（2026-11-07 为登记日） |
| 展示口径 | 标题 H1 用《门口那盏灯》，题记落在标题下；标签、tab、门面 kicker、归档标记、Markdown 与 RSS 附注统一为「原创作品」；署名时初白；字数行由「精读约」改为「全文约」 |
| 话题来源降级 | 顶部外链由「去官方看完整内容」改为「本期话题来源」，附注「正文为岛主独立创作，与视频内容无整理或转述关系」；「本集资源与出处」改列作者、形态、话题来源、视频四项 |
| 结构化数据 | 移除 `isBasedOn` 与 `alternativeHeadline`，`author` 从组织改为 `Person`（时初白），新增 `genre` 与 `citation`（VideoObject）；不声称任何改编或整理关系 |
| 封面文字层 | 站点所有者 2026-11-08 两次明确：封面要尊重该期原作品的内容与标题、**格式必须与前两期逐项统一**，「岛主原创」只在单集页文章区注明。第叁期两张封面据此定为：3 行原题「关于爱情，我终于想明白了几件事」+ 英文题名小字 `A Few Things I Finally Figured Out About Love`（译写、非官方原题）+ 人物署名「大麦哥」+「中文精读」栏目标签；`NO. 003` 与右侧人物图不变。001 / 002 四张封面字节不变。原中文副句「爱情可以被解释，但永远无法被解释完。」移出封面，留存在本期外链备注与 README。成套版式与零硬边界实现见 §五之二 |
| 不变量 | `assert_site()` 校验原创期页面不得出现 `isBasedOn` 或「中文精读」，且必须带「原创作品」标签，防止后续改文案时形态被悄悄改回去 |
| 版权归属 | 正文由岛主独立创作，权利完整归本站所有者；与所链视频的权利人无关。若话题来源链接因 §三 自律约束撤下，正文不受影响 |
| 与平台战略的关系 | 这是 `PLATFORM.md` v0.3「作品层」的第一篇原创内容；`kind` 在此落地为构建分支，只表示内容类型，**不代表版权审核状态**，逐篇审核仍以本文为准 |
| 决定归属 | 站点所有者，2026-11-08 |

站内《版权、来源与内容说明》第三节已补入该期的性质说明，第四节同步修正了此前过期的封面描述（旧文仍写「不使用节目画面、视频帧」，与 2026-11-07 起的封面形态不符）并写明每期统一的封面格式与「英文题名为译写」的边界，第五节写明两类正文的许可归属；README 的当期表、封面规则、形态说明与加新期步骤同步更新。

### 同日追加：统一格式的工程约束

站点所有者指出「格式应该是每期都要统一的」，不能靠人逐次提醒。因此把格式升级为构建期不变量，而不是口头约定：

- `lex-master.json` 每期新增 `enTitle`（英文题名）与 `figure`（人物署名）两个必填字段，003 分别填译写题名与「大麦哥」；001 / 002 填原作自带英文题与原有署名。
- 这两个字段同时驱动封面日读 / 夜读 SVG、单集页 `ep-title-en`、首页门面 `hero-en`、卡片 `card-title-en`、归档英文小字与 `index.md` 头部；`app.js` 的 `e._en` 也优先取 `en`，运行时渲染与 SSR 一致。
- `assert_site()` 逐期检查：字段非空、单集页含该英文题名行、日读 / 夜读两张封面都含英文题名与人物署名；任一缺失直接 `SystemExit`，构建失败。以后再加期次，漏填英文或写成平台名都会当场拦下。
- 封面生成脚本改为从 `lex-master.json` 读取这两个字段，不再在脚本里另写一份，避免封面与站点分叉。

## 五之四、第肆期的形态：再次采用整理译文（2026-11-18）

第贰期采用整理译文，是 2026-11-05 的**一次性例外**，§五之一写明「不自动适用于后续期数；再用整理译文须重新决定并记录」。第叁期为岛主原创，与本决定无关。

站点所有者在 2026-11-17 至 2026-11-18 明确要求把本期做成与第贰期相同的中文整理译文并上站（先指定要整理的公开视频，后在写稿与转写过程中持续催促上站）。此处如实记录，不把第贰期的例外自动沿用过来，也不粉饰授权状态。

| 项 | 如实记录 |
|---|---|
| 实际形态 | 通读公开对谈后重新组织结构的中文整理译文，16 个正文章节 + 术语表 + 理解指引 + 相关演讲说明，覆盖本稿所依据的约 55 分钟转载版；不是逐句机械对应的翻译，也不是逐字稿 |
| 与第壹、贰、叁期的差别 | 第壹期是依据公开访谈与报道写成的评论；第贰期是对讲者本人发布的视频分享所作的整理译文；第叁期是岛主原创。第肆期形态与第贰期相同（整理译文），但来源结构不同：官方完整版在 YC YouTube，写稿依据的是第三方转载的较短版本 |
| 授权状态 | **未取得**复制、翻译、改编或传播授权；「非官方」「非逐字稿」的标注只能澄清身份，不能补出授权 |
| 原片与转写文件 | 站内零视频文件、零音频文件、零逐字稿文件；英文 ASR 原文另存、仅供写稿，不进仓库、不随站点发布 |
| 转载与官方档的关系 | 整理依据是第三方转载的约 55 分钟版本；官方完整版约 60 分 06 秒；开头约 5 分钟未进入本稿；完整内容以 YC 官方视频为准。0xCodez 的帖文不是官方来源，不进入 `officialLinks` |
| 易混淆的另一场演讲 | 2026-11-14 的 AIE 演讲《All Code Is Slop (Except Mine)》是 Lauren 的另一场官方分享，不是本期来源 |
| 封面 | 沿用成套「右侧主人物图 + 左侧标题 + 右上 `NO. 004`」版式；主图继续使用站点所有者提供的 Lauren 常用卡通头像，不另绘 Roman 肖像，不从视频帧素描化。人物署名为「Lauren · @poteto、Roman Ugarte」 |
| 风险 | 与第贰期同类，还原度高、未获授权。若 Y Combinator、节目方、讲者或其代理提出异议，按 §六 **直接撤下该页及其构建产物**，不以声明替代处理 |
| 决定归属 | 站点所有者，2026-11-17 / 2026-11-18。此为针对第 004 期的重新决定，**仍不自动适用于后续期数** |

---

## 六、更正与下架流程

- 入口：[仓库 Issues](https://github.com/ruiyaoe-hash/shichubai-reads/issues)。权利人、嘉宾、其代理或任何读者均可提出，说明具体页面与理由即可，**不要求先行提供争议证明或权利凭证**。
- 处理动作按影响从小到大：补出处 / 改措辞 → 换封面 → 撤下某条外链 → 删除整页及其构建产物（`site/ep/{slug}/`、RSS 条目、sitemap、llms.txt）→ 必要时清 Service Worker 缓存版本。
- 处理后重新构建并部署，在 Issue 里回执。事实性错误同样欢迎指出，更正记录保留在 Issue 中。

---

## 七、残余风险（如实说明，不粉饰）

| 风险 | 现状 | 建议 |
|---|---|---|
| 评论与引用的比例边界需个案判断 | 正文已改为评论体并标注来源，但仍有个别直接引语 | 后续版本逐条补出处或时间戳；若权利人提出异议，以下架为准 |
| 外链页面可能下线、改版或限制访问 | 已核验 200，但无法控制第三方 | 每期发布时与定期复核时重查；失效即从 `officialLinks` 移除 |
| 分享图依赖 CI 里的字体渲染 | 2026-11-25 起 `og:image` 改为由已刊封面渲染的 1280×720 JPEG，封面 SVG 本身不变 | 渲染环境装 `fonts-noto-cjk`；若分享图文字与站内封面观感不一致，以封面 SVG 为准并调整渲染字体，不改封面 |
| 早期托管音频 `audio-001` | 2026-11-25 复核已清除：GitHub Releases 为空（There aren’t any releases here），`audio-001` 的 tag / Release 为 404，仓库没有 git tag | 不要新建或恢复该 Release；仓库、Pages、RSS 继续不得出现音视频文件 |
| 壳层遗留命名（`lex-*`）与 localStorage 键 | `lex-hist` 暂未改名以免老读者丢记录 | 若将来迁移，需提供一次性读取旧键的迁移逻辑 |
| 法律依据的地域差异 | 本文按一般著作权与平台规则表述 | 正式运营前请法务复核；本文不构成法律意见 |
| 第贰期整理译文的还原度与授权 | 覆盖整场分享、未取得授权，已在本文与站内如实标注 | 权利人提出异议即整页下架；后续期数默认回到评论体，采用整理译文须重新决定并记录 |
| 第叁期话题来源链接的发布账号待核 | 已标为「本期话题来源」，并写明正文与该视频无整理、转述关系 | 核验为权利人自行发布页面后补记；无法确认即撤下链接，正文保留 |
| 第肆期整理译文的还原度与授权、以及转载版与官方档的差异 | 覆盖转载版可见部分、未取得授权，已在本文与站内如实标注；官方片头未进入原稿 | 权利人提出异议即整页下架；不得把转载帖或另一场 AIE 演讲当作官方入口 |
| 第伍期正文其余引语为作者转述，未逐条对官方字幕 | 尾声与第 5 条已对照官方字幕修订并在文末记录 | 权利人或读者指出即补出处或改为转述体 |
| 第陆期正文是口语评述，直接引语不是逐字稿 | 引语标了时间戳，便于对照 CNBC 官方视频；未做成逐条字幕校对 | 权利人或读者指出即补出处或改为转述体 |
| 第拾壹期官方 MP3 是权利人文件地址 | 页面外链指向 LSE 自行发布的 MP3，仓库与 Pages 不保存该文件；`ytId` 为 null，封面不用 YouTube 缩略图 | 若该地址撤下，改为只留活动页与官方录像页 |

---

## 八、许可边界

- `LICENSE` 的 MIT 许可**只覆盖来自上游的壳层代码**，其中的原作者版权声明按 MIT 要求原样保留。
- `site/zh/` 的中文正文、本站封面版式与排版、本文档与站点文案**不适用 MIT**，除依法属于合理使用的情形外保留所有权利。其中「原创作品」（如第叁期《门口那盏灯》）由岛主（时初白）独立创作，权利完整归本站所有者；「中文精读」的整理与评述部分归本站，被引用的上游内容仍归各自权利人。转载请署名「初白de小岛」并链接到对应页面，且不得删改本说明与站内《版权、来源与内容说明》。
- 被引用的访谈、录音录像制品、节目名称、商标、肖像的权利归各自权利人所有，本站不主张任何权利。
- 第贰期的中文整理译文基于第三方公开视频分享，上游内容的权利归原权利人所有；本节不主张对该上游内容的任何权利，整理行为本身也不产生授权。
- 第肆期的中文整理译文基于 Y Combinator 公开发布的节目，写稿时对照的是较短的第三方转载版；上游内容的权利归原权利人所有。本节不主张对该上游内容的任何权利，整理行为本身也不产生授权。该转载帖不作为官方外链。
- 第伍期正文的评述与短篇归作者时初白；被引用的访谈内容归原权利人。
- 第陆期正文是口语评述，不是逐字稿，归作者时初白；被引用的访谈内容归 CNBC 与原权利人。
- 第柒期正文是中文整理与评述，不是逐字稿，归作者时初白；被引用的讲座内容归牛津大学与原权利人。
- 第捌期正文是中文整理与评述，不是逐字稿，归作者时初白；被引用的演讲内容归 Nobel Prize Outreach / Nobel Prize 与原权利人。
- 第玖期正文是中文整理与评述，不是逐字稿，归作者时初白；被引用的演讲内容归 Nobel Prize Outreach / Nobel Prize 与原权利人。
- 第拾期正文是中文整理与评述，不是逐字稿，归作者时初白；被引用的演讲内容归 Nobel Prize Outreach / Nobel Prize 与原权利人。
- 第拾壹期正文是中文整理与评述，不是逐字稿，归作者时初白；被引用的讲话内容归 London School of Economics and Political Science（LSE）与原权利人。
