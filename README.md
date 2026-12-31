# 看视频指南：全球直播与热播短剧导航 / Video Watch Guide

> 不用打开网站，在 GitHub 上也能查：中文版 **136 个全球官方直播入口**、**80 部热播短剧分类导航**、**90 个官方视频平台目录**、**32 个频道百科**与 **16 篇观看指南**；英文版为独立内容体系，收录 **96 个英语官方直播入口**、**14 个国际英文短剧官方平台**、**16 个英语频道百科**与 **16 篇英文观看指南**。

本仓是 [TVCN](https://tvcn.org/) 的开源内容/数据仓之一，只对应看视频站：

- 看视频站：<https://watch.tvcn.org/>（[全球直播](https://watch.tvcn.org/live/) · [热播短剧](https://watch.tvcn.org/shorts/) · [观看指南](https://watch.tvcn.org/guides/) · [English edition](https://watch.tvcn.org/en/)）
- 姊妹内容仓：
  - 学视频：[video-production-course](https://github.com/tvcn/video-production-course)
  - AI 做视频：[local-ai-video-production](https://github.com/tvcn/local-ai-video-production)
  - 影像史：[visual-media-history](https://github.com/tvcn/visual-media-history)
  - 素材：[free-video-resources](https://github.com/tvcn/free-video-resources)
- 完整机读目录：[CATALOG.md](CATALOG.md)
- 数据文件：`live.json`、`shorts.json`、`guides.json`、`platforms.json`、`platform-wiki.json`、`platform-wiki.en.json`、`channels.json`、`channels.en.json`、`home-live.json`、`live.en.json`、`shorts.en.json`、`guides.en.json`
- 更新日期：2026-12-31

## 这里有什么

| 数据 | 条目 | 说明 |
| --- | ---: | --- |
| 全球直播 `live.json` | 136 | 11 类中文版官方直播入口：央视直播、地方卫视、看电视、新闻资讯、体育、财经、科技太空、自然探索、文化演出、纪录科教、少儿亲子 |
| 热播短剧 `shorts.json` | 80 | 10 类：奇幻脑洞 19、玄幻仙侠 8、古装权谋 8、情感恋爱 10、女性成长 7、家庭温情 10、年代奋斗 4、职场逆袭 5、悬疑动作 4、甜宠萌宝 5；另有 10 个短剧平台入口 |
| 官方平台目录 `platforms.json` | 90 | 18 类内容、9 个地区可筛选；30 个头部平台附百科页 |
| 平台百科 `platform-wiki.json` / `platform-wiki.en.json` | 30 / 30 | 中英各 30 篇：看点、门槛、登录、地区、FAQ、相关指南与可核来源 |
| 频道百科 `channels.json` / `channels.en.json` | 32 / 16 | 中文 18 个央视频道品牌 + 14 家头部卫视；英文 16 个新闻/公共/体育频道 |
| 首页顶部直播 `home-live.json` | 8 + 8 | 中英首页各 8 个最常看直播入口，按 live/live.en 的 id 引用 |
| 中文观看指南 `guides.json` | 16 | 全球直播怎么看：入口、时区与排期指南；热播短剧怎么看：榜单口径、十类题材与选剧方法；体育直播怎么找官方入口：时区、排期与版权边界；全球新闻直播怎么按地区与语言找；演出与博物馆直播怎么看：官方排期、票务与免费边界；短剧十类题材怎么看：套路、看点与避雷；竖屏短剧术语表：钩子、反转、投流、HE/BE；短剧官方平台怎么选：应用、网页与观看边界；央视与卫视直播观看指南：官方入口、节目单与回看；地方卫视与广电官网怎么用：直播、回看与本地新闻；免费 FAST 电视怎么选：广告支持频道与公共点播；体育赛事正版直播平台指南：项目、版权与地区；免费公开课与知识视频平台指南：先选课再学习；少儿动画与英语启蒙视频指南：年龄、语言与家长控制；纪录片与纪实平台指南：官方片库、频道与字幕；综合视频平台怎么选：长视频、短视频与官方入口 |
| 英文版直播 `live.en.json` | 96 | 9 类英语官方入口：US & World News、Live TV & Streaming、Sports & Esports、Business & Markets、Science & Space、Nature & Wildlife、Music & Performance、Documentary & Learning、Kids & Family |
| 国际短剧平台 `shorts.en.json` | 14 | 英语官网的国际短剧官方平台（字母序，非排名）：DramaBox、DramaWave、DreameShort、FlareFlow、FlexTV、FlickReels、GoodShort、JoyReels、Kalos TV、MoboReels、NetShort、ReelShort、ShortMax、Stardust TV |
| 英文观看指南 `guides.en.json` | 16 | 英语直播、国际新闻/体育/演出、竖屏短剧入门/题材/术语/平台对比 |

## 中文版

- **全球官方直播入口**：只收录官方公开直播页面，不托管、不转播任何直播流；观看请前往官方来源。分类：📺 央视直播（20）、🛰️ 地方卫视（33）、📡 看电视（10）、📰 新闻资讯（28）、⚽ 体育（7）、📈 财经（6）、🚀 科技太空（11）、🌿 自然探索（11）、🎭 文化演出（12）、🎬 纪录科教（8）、🧸 少儿亲子（7）。完整列表见 [CATALOG.md](CATALOG.md#全球直播入口)。
- **热播短剧推荐**：整理自红果短剧官网公开榜单与分类页（2026-12-31 当日展示值），本站不播放、不托管任何短剧，全部跳转官方来源；封面与剧集版权归原平台及权利人。分类：奇幻脑洞（19）、玄幻仙侠（8）、古装权谋（8）、情感恋爱（10）、女性成长（7）、家庭温情（10）、年代奋斗（4）、职场逆袭（5）、悬疑动作（4）、甜宠萌宝（5）。完整列表见 [CATALOG.md](CATALOG.md#热播短剧推荐)。
- **中文观看指南**：[全球直播怎么看：入口、时区与排期指南](https://watch.tvcn.org/guides/live-guide/)、[热播短剧怎么看：榜单口径、十类题材与选剧方法](https://watch.tvcn.org/guides/short-drama-guide/)、[体育直播怎么找官方入口：时区、排期与版权边界](https://watch.tvcn.org/guides/sports-live-guide/)、[全球新闻直播怎么按地区与语言找](https://watch.tvcn.org/guides/world-news-live-guide/)、[演出与博物馆直播怎么看：官方排期、票务与免费边界](https://watch.tvcn.org/guides/culture-live-guide/)、[短剧十类题材怎么看：套路、看点与避雷](https://watch.tvcn.org/guides/short-drama-genres-guide/)、[竖屏短剧术语表：钩子、反转、投流、HE/BE](https://watch.tvcn.org/guides/short-drama-glossary/)、[短剧官方平台怎么选：应用、网页与观看边界](https://watch.tvcn.org/guides/short-drama-platform-guide/)、[央视与卫视直播观看指南：官方入口、节目单与回看](https://watch.tvcn.org/guides/cctv-satellite-live-guide/)、[地方卫视与广电官网怎么用：直播、回看与本地新闻](https://watch.tvcn.org/guides/local-tv-website-guide/)、[免费 FAST 电视怎么选：广告支持频道与公共点播](https://watch.tvcn.org/guides/free-fast-tv-guide/)、[体育赛事正版直播平台指南：项目、版权与地区](https://watch.tvcn.org/guides/sports-live-platform-guide/)、[免费公开课与知识视频平台指南：先选课再学习](https://watch.tvcn.org/guides/learning-video-guide/)、[少儿动画与英语启蒙视频指南：年龄、语言与家长控制](https://watch.tvcn.org/guides/kids-video-guide/)、[纪录片与纪实平台指南：官方片库、频道与字幕](https://watch.tvcn.org/guides/documentary-platform-guide/)、[综合视频平台怎么选：长视频、短视频与官方入口](https://watch.tvcn.org/guides/video-platform-guide/)。

## 英文版（English edition）

英文版为独立内容体系，不是中文版的翻译镜像：

- **英语官方直播**（96 条，9 类）：仅收录英语官方直播或官方网台，入口见 [CATALOG.md](CATALOG.md#英语官方直播)；包含US & World News、Live TV & Streaming、Sports & Esports、Business & Markets、Science & Space、Nature & Wildlife、Music & Performance、Documentary & Learning、Kids & Family。
- **国际英文短剧官方平台**（14 个，字母序、非排名）：[DramaBox](https://www.dramabox.com/)、[DramaWave](https://mydramawave.com/)、[DreameShort](https://www.dreameshort.com/)、[FlareFlow](https://flareflow.tv/)、[FlexTV](https://flextv.cc/)、[FlickReels](https://flickreels.net/)、[GoodShort](https://www.goodshort.com/)、[JoyReels](https://www.joyreels.com/)、[Kalos TV](https://www.kalostv.com/)、[MoboReels](https://www.moboreels.com/)、[NetShort](https://netshort.com/)、[ReelShort](https://www.reelshort.com/)、[ShortMax](https://www.shorttv.live/)、[Stardust TV](https://www.stardusttv.cc/)。每个平台均附官网核对、语言/字幕提示、地区与付费提醒，列表见 [CATALOG.md](CATALOG.md#国际英文短剧官方平台)。
- **英文观看指南**（16 篇）：How to watch English live TV: official entries, time zones and geo-blocks；How to follow world news live across regions and time zones；How to watch sports live legally: official rights, blackouts and schedules；How to watch concerts and performances online: official streams and schedules；What are vertical short dramas? A spoiler-free guide for English viewers；Vertical short-drama genres explained: romance, revenge, werewolf and more；Short-drama glossary: 26 terms English viewers actually see；Where to watch English short dramas: 14 official platforms compared；Free TV and FAST channels in English: official entries and limits；US news live streams: free networks, apps and context；International news in English: global broadcasters and region limits；Live sports in English: official platforms, rights and schedules；Public broadcasters and archives: PBS, BBC, CBC, ABC and more；Learning video platforms in English: courses, lectures and official channels；Kids video and English learning: safe official entries and age notes；Documentaries and official YouTube channels: how to verify sources。

> 中英文版都只指向官方来源；不托管、不转播、不嵌入任何视频，也不把中文榜单/中文频道直接翻译给英语读者。

## 目录结构

```text
video-watch-guide/
├─ live.json                136 个全球官方直播入口（11 类，中文版）
├─ shorts.json              80 部热播短剧导航（10 类，中文版）
├─ guides.json              16 篇中文观看指南
├─ platforms.json           90 个官方视频平台目录
├─ platform-wiki.json       30 篇中文平台百科
├─ platform-wiki.en.json    30 篇英文平台百科
├─ channels.json            32 个中文频道百科
├─ channels.en.json         16 个英文频道百科
├─ home-live.json           首页顶部直播 id（中英各 8 个）
├─ live.en.json             96 个英语官方直播入口（9 类）
├─ shorts.en.json           14 个国际英文短剧官方平台（字母序）
├─ guides.en.json           16 篇英文观看指南
├─ README.md                本文件（自动生成）
├─ CATALOG.md               完整 Markdown 目录（自动生成）
└─ LICENSE                  数据整理许可与免责声明
```

## 如何贡献

1. 发现失效、改期或误标的条目：请同时给出官方页面与核对日期，并注明需要更正的具体字段。
2. 修改 JSON 时保持字段完整：中文直播与短剧条目需要官方 `url`/`sourceUrl` 与 `verifiedAt`；中文指南需要 `slug`、`title`、步骤、清单与可核对来源；英文直播 `live.en.json` 需要 `language: "English"`、`verifiedAt`、`lastStatus`；英文短剧平台 `shorts.en.json` 需要官方 `url`、`org`、`languageNote`、`paymentNote` 与 `sources`；英文指南 `guides.en.json` 需写明步骤、清单与可核对来源。
3. `README.md` 与 `CATALOG.md` 由 TVCN 构建脚本 `generator/v5/make-watch-markdown.mjs` 生成，请勿手工改数量；改 `*.json` 后重新生成即可。

## 许可与免责声明

- 本仓的数据整理、分类结构与文字说明采用 **CC BY-SA 4.0**（见 [LICENSE](LICENSE)）。
- 直播流、短剧封面、剧集、角色与简介版权归原平台与权利人，按其官方条款执行；本仓不授予任何第三方内容的额外权利。
- 若你是权利人，希望下架、更正或补充某条信息，请通过 [GitHub Issues](https://github.com/tvcn/video-watch-guide/issues) 联系我们，并附条目链接与具体依据。
- 本仓内容为编辑整理，**不构成法律意见**。
