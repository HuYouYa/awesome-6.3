# GPT‑6.3 Astra 社区案例集 · 第二辑（100 例）

[English](cases-community-2.md) | **简体中文**

[首页](../README.zh-CN.md) · [分类画廊](../README.zh-CN.md#gallery) · [社区第一辑 91](cases-community.zh-CN.md) · [提示词索引](prompts.md#community-2) · [社区案例 · 第三辑 (189)](cases-community-3.zh-CN.md) · [社区案例 · 第四辑 (123)](cases-community-4.zh-CN.md) · [社区案例 · 第五辑 (110)](cases-community-5.zh-CN.md) · [社区案例 · 第六辑 (183)](cases-community-6.zh-CN.md) · [社区案例 · 第七辑 (228)](cases-community-7.zh-CN.md) · [社区案例 · 第八辑 (258)](cases-community-8.zh-CN.md) · [社区案例 · 第九辑 (336)](cases-community-9.zh-CN.md)

[城市与风景 15](#worlds) · [驾驶与飞行 13](#motion) · [游戏与叙事 20](#games) · [交互与创作 18](#interactive) · [代码与短片 18](#films) · [科学与实验 16](#science)

小以（Dot）在 2026 年 12 月 25 日收集的 100 个案例。其中 22 个附静音实录，点击动图可播放 MP4，文字链接通往原作、源码或制作记录。开发用时、规模和模型分工来自作者或所引资料。26 条引用作者公开的提示词、任务描述或使用示例，其余 74 条附反推提示词。

<a name="dec25-evening"></a>

**12 月 25 日晚更新 18 例** · [1915 旧金山巴拿马太平洋万国博览会](#case-fair-1915) · [Office Printer · 办公室打印机](#case-office-printer) · [Going Quiet / Fading Past · 声音展览](#case-going-quiet) · [Whitefall · 雪地摩托](#case-whitefall)

<details>
<summary>查看本轮全部 18 例</summary>

**城市与风景**　[1915 旧金山巴拿马太平洋万国博览会](#case-fair-1915) · [Hollywick · 1843 年圣诞村](#case-hollywick) · [1900 年的旧金山 YC 大楼](#case-yc-1900) · [1873 年维也纳世博会圆形大厅](#case-vienna-rotunda)

**驾驶与飞行**　[Whitefall · 雪地摩托](#case-whitefall)

**游戏与叙事**　[Office Printer · 办公室打印机](#case-office-printer) · [Sirens Lie](#case-sirens-lie) · [冥界遊園地 · 日语课堂逃脱游戏](#case-underworld-park)

**交互与创作**　[用 OpenMontage 剪辑 DV 日记](#case-openmontage-vlog) · [Going Quiet / Fading Past · 声音展览](#case-going-quiet) · [The Trading House · 代理决策练习](#case-trading-house) · [Explore My Universe · 文章星图](#case-wood-universe) · [Nagi / Hellbent / Woolly](#case-nagi-hellbent-woolly) · [Hologram Character Studio](#case-hologram-studio)

**代码与短片**　[佛罗伦萨大教堂穹顶建造史](#case-florence-dome) · [《彼岸》](#case-other-shore) · [North Pole Sleigh Ride · 北极雪橇之旅](#case-north-pole-sleigh)

**科学与实验**　[旅行者 1 号 · 两分钟星际之旅](#case-voyager-vulkan)

</details>

<a name="worlds"></a>

## 城市与风景 · 15 例

| 作品 | 演示 | 看点与资料 |
| --- | --- | --- |
| <a name="case-fair-1915"></a>**1915 旧金山巴拿马太平洋万国博览会** · Jared Friedman | [![1915 旧金山巴拿马太平洋万国博览会 · 从今天的艺术宫回到 1915 年世博会](../demos/fair-1915.webp)](../demos/fair-1915.mp4)<br>[影片与漫游](https://sanfrancisco1915.com/)<br>[分镜选看](https://sanfrancisco1915.com/clips.html) | 从今天的艺术宫回到 1915 年。Astra 用历史全景照和影像搭建 Blender 场景，作者约九轮修订后交付 90 秒影片与漫游。首次加载 3D 约需 300 MB。 [作者原帖](https://x.com/snowmaker/status/2133667529038168225) · [制作流程与提示词](https://astra-games.ycombinator.com/g/san-francisco-world-s-fair-1915-y) · [作者提示词](prompts.md#prompt-fair-1915) |
| <a name="case-hollywick"></a>**Hollywick · 1843 年圣诞村** · Kevin Bolander | [![Hollywick · 1843 年圣诞村 · 加速穿行雪夜市集](../demos/hollywick.webp)](../demos/hollywick.mp4) 加速实录<br>[漫游](https://hollywick.place/) | 沿雪街跟着点灯人走，把 Nell 的信带到桥边。地图还标出了车站和藏在书店楼上的观星台。 [作者原帖](https://x.com/kbo4sho/status/2133325182475665679) · [技术说明](https://x.com/kbo4sho/status/2133676878711992666) · [反推提示词](prompts.md#prompt-hollywick) |
| <a name="case-yc-1900"></a>**1900 年的旧金山 YC 大楼** · Eli Mernit | [作者影片与讨论](https://x.com/mernit/status/2131518653451669635) | 从铺轨街道进入联合钢铁厂的制图室，再看向海湾。Blender 场景参考 1899 年 Sanborn 地图和原始平面图。作者公布的约 15 分钟仅指渲染。 [作品页](https://astra-games.ycombinator.com/g/yc-building-in-1900-k4) · [作者任务描述](prompts.md#prompt-yc-1900) |
| <a name="case-vienna-rotunda"></a>**1873 年维也纳世博会圆形大厅** · Thomas Ilk | [作者预告](https://x.com/ThomasIlk/status/2134426871970545856) | 将原始图纸与历史照片对齐，复原圆形大厅和周边环境。当前公开的是预告，完整园区仍在制作。 [反推提示词](prompts.md#prompt-vienna-rotunda) |
| <a name="case-suzhou-garden"></a>**苏州拙政园 3D 漫游** · 清华小禾说AI | [抖音原片](https://www.douyin.com/video/7721617539038647241) | 沿荷塘穿行于亭台和湖石之间。作者报告场景搭建耗时约 15 小时。 抖音可能需在应用内打开。 [反推提示词](prompts.md#prompt-suzhou-garden) |
| <a name="case-nightfall-city"></a>**Nightfall** · UnderJim | [YouTube 原视频 01:00](https://www.youtube.com/watch?v=Q-fTzc60H-g&t=60s) | 雨夜微缩城市里火车和船只同时运行。作者报告离线 HTML 仅 64,697 字节。 [反推提示词](prompts.md#prompt-nightfall-city) |
| <a name="case-wanling-sky"></a>**《天空之城·万灵巡游》** · 逸尘 | [![《天空之城·万灵巡游》 · 跟随发光生物穿过浮岛](../demos/wanling-sky.webp)](../demos/wanling-sky.mp4)<br>[交互入口](https://wanling-sky.pages.dev/) | 在 20 座浮岛间巡游。Astra 搭建场景，Meshy 提供部分生物和减面处理。原帖含推广。 [成片与制作说明](https://x.com/gengdaJ/status/2132773288107782496) · [反推提示词](prompts.md#prompt-wanling-sky) |
| <a name="case-submerged-jinsha"></a>**《沉海金沙》** · 海辛 Hyacinth × Simon 阿文 | [B站制作教程](https://www.bilibili.com/video/BV16FUYzwEHD/)<br>[在线入口](https://simonxxooxxoo.github.io/jinsha-submerged-sun/) | 探索水下古蜀遗迹，查看文物并化身神兽。Astra 参与 Three.js 交互，Tripo H3.5 生成资产。 网页加载较慢，可先看制作视频。 [发布文件](https://github.com/simonxxooxxoo/jinsha-submerged-sun) · [作者 X 原帖](https://x.com/ring_hyacinth/status/2133825599965909496) · [反推提示词](prompts.md#prompt-submerged-jinsha) |
| <a name="case-grand-view"></a>**《红楼梦》大观园三维实验** · APPSO | [作者实验及对比图](https://www.ifanr.com/1703201) | 以沁芳亭和竹林为场景草模，对照 Tripo 的香炉、钟表和鹦鹉细模。文章含推广，仅展示建模实验。 [反推提示词](prompts.md#prompt-grand-view) |
| <a name="case-brighton-palace"></a>**布莱顿皇家行宫** · Sermad | [项目入口](https://brighton-pavilion-at-dawn.sermad767290.chatgpt.site/) | 用 38 个视角对照实拍与 Cycles 渲染，附平面图和 Blender 室内工程。缺少照片的空间标为推测。 [X 原帖](https://x.com/sermad/status/2131549140966691207) · [反推提示词](prompts.md#prompt-brighton-palace) |
| <a name="case-dilbar-concept"></a>**Dilbar 概念漫游** · Responsible_Elk_2002 | [原帖与演示](https://www.reddit.com/r/OpenAI/comments/1yoa6tk/i_am_so_in_awe_of_what_gpt63_astra_built_for_me/) | 近五千个网格组成游艇概念漫游。室内为虚构设计，原帖仅有影片。 [反推提示词](prompts.md#prompt-dilbar-concept) |
| <a name="case-afterrain"></a>**夜の果て（AfterRain）** · Keijiro Takahashi | [X 原帖](https://x.com/_kzr/status/2133435857340375356) | 四张概念图合成一个 Unity 街区。C# 导入器生成网格与灯光，四个固定机位检查反射。 [源码及原始提示词](https://github.com/keijiro/astra-cp-street) · [作者提示词](prompts.md#prompt-afterrain) |
| <a name="case-shuiyue-garden"></a>**《水月间·姑苏园林》** · skynet_tiantian | [![《水月间·姑苏园林》 · 看月光与水灯在池面上摇曳](../demos/shuiyue-garden.webp)](../demos/shuiyue-garden.mp4)<br>[试玩](https://skynet2000.github.io/shuiyue-garden/) | 秋日姑苏园林设七个视角，可放灯、喂鱼、听雨和切换晨昏。JavaScript 建模，GLSL 着色。 [源码](https://github.com/skynet2000/shuiyue-garden) · [X 原帖](https://x.com/skynet_tiantian/status/2131724497103556907) · [反推提示词](prompts.md#prompt-shuiyue-garden) |
| <a name="case-kowloon-timeline"></a>**九龙城寨：1950–1995** · danyiimp | [试玩](https://danyiimp.github.io/astra-worlds-2026-kowloon-1989/r3/?walk)<br>[两分钟漫游](https://github.com/danyiimp/astra-worlds-2026-kowloon-1989/blob/main/demo/kowloon-1989-walkthrough.mp4) | 在同一组 352 个地块上，从村落走到密集街区再到公园。影片和步行模式共享场景，属艺术复原。 [源码](https://github.com/danyiimp/astra-worlds-2026-kowloon-1989) · [作者原文](https://astra-games.ycombinator.com/g/the-story-of-kowloon-walled-city-1950-1995-zq) · [作者提示词](prompts.md#prompt-kowloon-timeline) |
| <a name="case-undertow-ruins"></a>**Undertow：水域废墟探索游戏** · Aravind Srinivas / Perplexity | [X 原帖](https://x.com/AravSrinivas/status/2136358465413234784)<br>[试玩](https://undertow.pplx.app/) | Astra 与 Opus 共同用 C++ 和 CUDA 离线烘焙 4K 光照贴图，Three.js 在浏览器展示十处相连的水域废墟。 若场景停在加载页，可看作者原帖演示。 [反推提示词](prompts.md#prompt-undertow-ruins) |

<a name="motion"></a>

## 驾驶与飞行 · 13 例

| 作品 | 演示 | 看点与资料 |
| --- | --- | --- |
| <a name="case-whitefall"></a>**Whitefall · 雪地摩托** · Aravind Srinivas / Perplexity | [![Whitefall · 雪地摩托 · 驾驶雪地摩托越过山脊](../demos/whitefall.webp)](../demos/whitefall.mp4)<br>[试玩](https://snowmobile.pplx.app/) | 在阿拉斯加山地压雪、起跳和落地。Fable 5.2 协调 Astra 6.3，作者称采用 USGS 五米地形数据和 120 Hz 物理模拟。 [作者演示](https://x.com/AravSrinivas/status/2134703724790702179) · [反推提示词](prompts.md#prompt-whitefall) |
| <a name="case-downhill"></a>**Downhill** · Ethan+ | [X 原帖](https://x.com/ethanplusai/status/2135755670200762853)<br>[实机动图](https://github.com/ethanplusai/downhill/blob/main/docs/gameplay.gif) | 单板滑雪引擎以 120 Hz 计算雪面物理。Astra 负责集成、优化与测试，Opus 5.6 处理渲染。 [源码](https://github.com/ethanplusai/downhill) · [作者复盘](https://www.reddit.com/r/vibecoding/comments/1yrvpih/i_had_astra_63_and_opus_56_work_together_to_build/) · [反推提示词](prompts.md#prompt-downhill) |
| <a name="case-cloud-airship"></a>**云海飞艇** · Hallphas | [实机演示及技术说明](https://www.reddit.com/r/aigamedev/comments/1yq3i4w/i_wanted_a_sea_of_clouds_you_could_actually_sail/) | Unity 6 URP 的一分钟连续镜头把体积云、云内闪电与帆绳风场连在一起。 [反推提示词](prompts.md#prompt-cloud-airship) |
| <a name="case-last-trace"></a>**LAST TRACE** · Avenox | [作者演示](https://x.com/Avenoxai/status/2131502600424149452) | 首圈滑出一条发光的线，第二圈它就成了唯一的赛道。项目提供离线版和回放。 [源码与离线版](https://github.com/avenoxai/subway-game) · [原始提示词](https://x.com/Avenoxai/status/2131506593590116819) · [作者提示词](prompts.md#prompt-last-trace) |
| <a name="case-christmas-rail"></a>**圣诞列车** · Letta Corporation / Marco Paoletta | [作者演示](https://www.youtube.com/watch?v=EeHQtWa-350) | 驾驶蒸汽列车穿越四季，途中修理机车。Astra 在 Meshy Agent 中开发 Godot 游戏，Meshy 提供资产。含推广。 [反推提示词](prompts.md#prompt-christmas-rail) |
| <a name="case-cdmx-eagle"></a>**CDMX Eagle** · nim | [试玩](https://nim442.github.io/cdmx-eagle/) | 在想象中的 1519 年特诺奇蒂特兰上空滑翔、贴水、回看航迹。需 WebGPU。 [源码及制作资料](https://github.com/nim442/cdmx-eagle) · [X 原帖](https://x.com/eminimnim/status/2132952592451829777) · [作者提示词](prompts.md#prompt-cdmx-eagle) |
| <a name="case-son-vapur"></a>**Son Vapur · 云端末班渡轮** · Avenox | [YouTube 原视频](https://www.youtube.com/watch?v=wNthLgTE8xk) | 驾驶云海渡轮靠岸。Three.js 工程附本地运行方法，作者还制作了 48 秒预告。 [项目与源码](https://github.com/avenoxai/gpt-6.3-astra-benchmarks/tree/main/testler/20-son-vapur) · [反推提示词](prompts.md#prompt-son-vapur) |
| <a name="case-lowtrace"></a>**Lowtrace** · ammosu | [![Lowtrace · 从雪峰跃下再展开降落伞](../demos/lowtrace.webp)](../demos/lowtrace.mp4)<br>[试玩](https://ammosu.github.io/lowtrace/) | 沿山谷低空飞行并开伞。开发日志记录如何根据模拟新手的撞山结果修改地形。 [源码](https://github.com/ammosu/lowtrace) · [开发日志](https://github.com/ammosu/lowtrace/blob/main/JOURNAL.md) · [作者提示词](prompts.md#prompt-lowtrace) |
| <a name="case-dustwake"></a>**Dustwake** · ammosu | [![Dustwake · 骑下木台冲上荒漠山脊](../demos/dustwake.webp)](../demos/dustwake.mp4)<br>[试玩](https://ammosu.github.io/dustwake/) | 程序化山地车道串起腾跃、特技和回放。Claude 后续协助调整触屏画质。 [源码及制作记录](https://github.com/ammosu/dustwake) · [作者提示词](prompts.md#prompt-dustwake) |
| <a name="case-rimefall"></a>**Rimefall** · ammosu | [![Rimefall · 沿着雪坡加速下滑](../demos/rimefall.webp)](../demos/rimefall.mp4)<br>[试玩](https://ammosu.github.io/rimefall/) | 单板和双板两轮竞速，上一轮的滑痕仍留在雪面。附离线 HTML 与测试。 [源码](https://github.com/ammosu/rimefall) · [作者提示词](prompts.md#prompt-rimefall) |
| <a name="case-potomac-skies"></a>**Potomac Skies** · Shashank Joshi | [![Potomac Skies · 双翼机掠过倒影池](../demos/potomac-skies.webp)](../demos/potomac-skies.mp4)<br>[体验入口](https://potomac-skies-dc.shashankjoshi547742.chatgpt.site/) | 利用 GIS、LiDAR 和 USGS 地形沿波托马克河飞行，可切换四季和电影式游览。 [作者原帖](https://x.com/shashj/status/2131581851349467377) · [反推提示词](prompts.md#prompt-potomac-skies) |
| <a name="case-stillbreak"></a>**STILLBREAK · Riptide** · Jason Michalas | [![STILLBREAK · Riptide · 骑车从屋顶跃向巨浪](../demos/stillbreak.webp)](../demos/stillbreak.mp4)<br>[试玩](https://jasonmichalas.github.io/stillbreak/) | 在凝固巨浪上骑 BMX，穿越七个城区或挑战无尽模式。浪面采用程序化几何。 [源码](https://github.com/JasonMichalas/stillbreak) · [提示词](https://github.com/JasonMichalas/stillbreak/blob/main/PROMPT.md) · [X 原帖](https://x.com/JasonMichalas/status/2135569721194082539) · [作者提示词](prompts.md#prompt-stillbreak) |
| <a name="case-bay-works"></a>**How the Bay Works** · Jared Friedman | [六款游戏合集](https://howthebayworks.com/) | 缆车、吊机等六款湾区职业模拟。缆车仓库公开十轮提示词和两次美术任务，玩法作了简化。 [X 原帖](https://x.com/snowmaker/status/2135866761631392004) · [缆车源码及完整提示词](https://github.com/snowmaker/grip-school) · [港口吊机源码](https://github.com/snowmaker/cargo-crane-operator) · [缆车试玩](https://cablecardriver.com/) · [作者提示词](prompts.md#prompt-bay-works) |

<a name="games"></a>

## 游戏与叙事 · 20 例

| 作品 | 演示 | 看点与资料 |
| --- | --- | --- |
| <a name="case-office-printer"></a>**Office Printer · 办公室打印机** · Katherine Bernstein | [试玩](https://katherinebernstein.github.io/office-printer/) | 赶在同事伸手时吞回纸张，等 IT 来检查时又得表现正常。三种结局、十四项隐藏发现。MIT 许可覆盖代码，作者另行保留美术及音频权利。 [源码与离线版](https://github.com/katherinebernstein/office-printer) · [作者原帖](https://x.com/WhatKindOfKat/status/2133688450440380871) · [模型说明](https://x.com/snowmaker/status/2133748595191054545) · [反推提示词](prompts.md#prompt-office-printer) |
| <a name="case-sirens-lie"></a>**Sirens Lie** · JohnyLambo Games | [v270 实机](https://www.reddit.com/r/aigamedev/comments/1ytgpq4/sirens_lie_threejs_chatgpt_astra_6_survival_horror/)<br>[早期试玩 · Greyhaven](https://conyrob161-cloud.github.io/johnylambo-games/games/greyhaven-demo/) | 用 Three.js 场景、像素角色和自制编辑器搭建 Greyhaven。作者混用 Astra 6 与 6.3，视频展示 v270。试玩是早期版本，部分剧情未完成。 [作者游戏目录](https://conyrob161-cloud.github.io/johnylambo-games/) · [反推提示词](prompts.md#prompt-sirens-lie) |
| <a name="case-underworld-park"></a>**冥界遊園地 · 日语课堂逃脱游戏** · Mika.S | [作者原帖](https://x.com/buhi21_ms/status/2134982356511699315)<br>[演示视频](https://top101.site/media/underworld-amusement-park-escape-game.mp4) | 把文字辨认和词汇配对融入游乐园逃脱谜题。作者称通宵完成原型，次日用于实际日语课堂。暂未发现公开试玩。 [演示资料](https://top101.site/gpt-6-3-astra/underworld-amusement-park-escape-game/) · [反推提示词](prompts.md#prompt-underworld-park) |
| <a name="case-agency-stars"></a>**Agency of Stars** · dhotlo2 / Meerkat | [试玩入口](https://player3.gg/game/agency-of-stars-1b86f6) | 从空间站接任务，采矿备战，再与匹配到的玩家交火。作者称开发历时五天。 [作者原帖](https://www.reddit.com/r/aigamedev/comments/1yrbx8s/i_built_a_fully_multiplayer_space_combat_game_in/) · [特效迭代](https://x.com/JanOrszulik/status/2135378575822102870) · [反推提示词](prompts.md#prompt-agency-stars) |
| <a name="case-last-sands"></a>**The Last Sands：绿洲场景** · DarthOrganism | [原帖及演示](https://www.reddit.com/r/aigamedev/comments/1ysjv0f/gpt63_astra_helped_me_build_an_oasis_in_my/) | 车辆穿过荒漠驶入绿洲。Astra 为已有的 Godot RPG 增建场景并优化车体和建筑。 [反推提示词](prompts.md#prompt-last-sands) |
| <a name="case-bloomrise"></a>**Bloomrise** · anstap | [YouTube 介绍](https://www.youtube.com/watch?v=Bacj9E2Zsz8) | 滑翔收集种子，让冰谷复苏。复盘记录了 17 轮 UE5.9 迭代与实机输入测试。 [技术复盘](https://teapawt.org/anstapnever/article/2132463829544222974) · [X 原帖](https://x.com/anstapnever/status/2132123402274238706) · [作者模板](prompts.md#prompt-bloomrise) |
| <a name="case-nightshoal"></a>**Nightshoal** · RUSuper / ProFactor | [实机与作者说明](https://www.reddit.com/r/aigamedev/comments/1ypjxzy/astra_63_did_a_complete_graphical_overhaul_of/) | 已有 Godot 钓鱼游戏的海面、天气和光照升级。原帖展示的版本比公开下载版新。 [反推提示词](prompts.md#prompt-nightshoal) |
| <a name="case-miosokai"></a>**Miosokai** · AI Jitan Lab | [YouTube 原视频，05:05 起](https://www.youtube.com/watch?v=Pk_teNeOJ1s&t=305s) | 同题对照中，Astra 版用 OpenGL、声呐素材和鱼群塑造深海。宣传片另由 Claude 与 Muse Video 2 制作。 [反推提示词](prompts.md#prompt-miosokai) |
| <a name="case-steam-mystery"></a>**蒸汽朋克悬疑游戏** · ShelterSpirited4162 | [原帖及实机](https://www.reddit.com/r/vibecoding/comments/1yrqc2i/i_gave_gpt63_astra_and_claude_opus_56_the_same/)<br>[双版本对照](https://www.youtube.com/watch?v=SJ1J_uXme-I) | 同题限时十小时。Astra 版有三种结局，LuxTTS 配音。作者还记录了自动测试漏掉的碰撞问题。 [反推提示词](prompts.md#prompt-steam-mystery) |
| <a name="case-taiji-defense"></a>**《太极》塔防** · 阿扬看AI | [原视频](https://www.douyin.com/video/7718804343381626127) | 作者亲自试玩阴阳主题塔防原型，报告 Codex 用时约 25 分钟。 抖音可能需在应用内打开。 [反推提示词](prompts.md#prompt-taiji-defense) |
| <a name="case-pip-pet"></a>**Pip Virtual Pet** · Weston Beecroft | [![Pip Virtual Pet · 看 Pip 在暖灯下好奇地张望](../demos/pip-pet.webp)](../demos/pip-pet.mp4)<br>[体验](https://westoncb.github.io/pip_virtual_pet/) | 在居室里喂食、抚摸和抛球，日常照料逐渐触发故事。 [作者 Show HN](https://news.ycombinator.com/item?id=50983436) · [演示视频](https://youtu.be/rsefSxRh0P0) · [反推提示词](prompts.md#prompt-pip-pet) |
| <a name="case-growing-problem"></a>**A Growing Problem** · kstrll | [作者实机与迭代说明](https://www.reddit.com/r/aigamedev/comments/1yqykug/a_growing_problem_showcase_of_a_game_that_mixes/) | 角色从草莓中孵化。Astra 参考 6.1 原型重建 Godot v0.9，接入 Blender 模型。仅有实机展示。 [反推提示词](prompts.md#prompt-growing-problem) |
| <a name="case-platform-seven"></a>**PLATFORM7** · Max7 | [第九天实机](https://x.com/max7dev/status/2135442767740547314) | 带宠物伙伴的生存恐怖游戏。Astra 与 Opus 5.6 编程，Tripo 和 Mixamo 分别提供部分模型与动作。 [模型分工说明](https://x.com/max7dev/status/2135799844862079436) · [反推提示词](prompts.md#prompt-platform-seven) |
| <a name="case-museum-guard"></a>**博物馆夜班守卫** · Nafay 3D | [YouTube 原视频](https://www.youtube.com/watch?v=wHLB2S4Sjk8) | 视线移开时展品会移动。同一 Unity 工程分别交给 Astra 与 Opus，是一次带推广的对照试玩。 [反推提示词](prompts.md#prompt-museum-guard) |
| <a name="case-whisker-bay"></a>**Whisker Bay** · BLCNYY | [![Whisker Bay · 沿海港奔跑跳跃](../demos/whisker-bay.webp)](../demos/whisker-bay.mp4)<br>[试玩](https://play.blcnyy.dev/whisker-bay) | 以猫的视角在海港和屋顶之间穿行，结识海滨小镇的其他猫。需 WebGL 2。 [X 原帖](https://x.com/BLCNYY/status/2131511491702518091) · [反推提示词](prompts.md#prompt-whisker-bay) |
| <a name="case-echo-corridor"></a>**ECHO：记忆的回廊** · futsalOORer | [![ECHO：记忆的回廊 · 踏上机关后倒回时间](../demos/echo-corridor.webp)](../demos/echo-corridor.mp4)<br>[试玩](https://futsalife24-bot.github.io/echo-play/) | 记录 60 秒行动，回到起点后与过去的自己协作解谜。单文件网页，后续扩至 20 个房间。 [源码](https://github.com/futsalife24-bot/echo-play) · [X 原帖](https://x.com/futsalOORer/status/2131525983291478266) · [反推提示词](prompts.md#prompt-echo-corridor) |
| <a name="case-shanhai-yao"></a>**《山海爻变》** · QuanQuan | [抖音原视频](https://www.douyin.com/video/7718290801079405839) | 用 LÖVE 2D 将五行、八卦和山海异兽组合为生存肉鸽。原视频附作者提示词。 抖音可能需在应用内打开。 [作者提示词](prompts.md#prompt-shanhai-yao) |
| <a name="case-santa-korea"></a>**Find Santa in Korea** · ystory84 | [![Find Santa in Korea · 在首尔清溪川寻找目标](../demos/santa-korea.webp)](../demos/santa-korea.mp4)<br>[试玩](https://santa.ystory.co/) | 在韩国 22 处景点联机寻宝。作者记录了对 792 个候选藏身点的浏览器点击测试，另用外部音频工具。 [X 原帖](https://x.com/ystory84/status/2136594771519143959) · [详细制作说明](https://astra-games.ycombinator.com/g/find-santa-in-korea-1wp) · [作者提示词](prompts.md#prompt-santa-korea) |
| <a name="case-core-breach"></a>**Core Breach** · Tiantian Xiao | [![Core Breach · 操纵钻机钻入体素地层](../demos/core-breach.webp)](../demos/core-breach.mp4)<br>[试玩](https://core-breach-hanshou101s-projects.vercel.app/) | 在体素星球向下挖掘，地块按需加载，光照随深度变化。作者称单次提示生成单文件页面。 [X 原帖](https://x.com/UName_114_514/status/2136598106632495183) · [创作说明](https://astra-games.ycombinator.com/g/core-breach-1wq) · [作者提示词](prompts.md#prompt-core-breach) |
| <a name="case-halloumi-run"></a>**Halloumi Run** · Mike Russell | [X 演示](https://x.com/imikerussell/status/2131562212359581898) | 让奶酪滑向海边，一路收集橄榄、避开猫和锅。作者还让 Astra 测试并录制 20 秒预告。 [制作过程](https://creatormagic.ai/blog/gpt-6-3-astra-persistent-mode/#can-gpt-63-astra-make-a-game) · [作者提示词](prompts.md#prompt-halloumi-run) |

<a name="interactive"></a>

## 交互与创作 · 18 例

| 作品 | 演示 | 看点与资料 |
| --- | --- | --- |
| <a name="case-openmontage-vlog"></a>**用 OpenMontage 剪辑 DV 日记** · 意面大王 | [抖音教程](https://www.douyin.com/video/7723224820678233371) | 作者提供 DV 素材和参考片，Astra 借助现有的 OpenMontage 完成剪辑、字体修改和封面。介绍这套流程的教程也用它剪成。 [工具源码](https://github.com/OpenMontageInc/OpenMontage) · [反推提示词](prompts.md#prompt-openmontage-vlog) |
| <a name="case-going-quiet"></a>**Going Quiet / Fading Past · 声音展览** · Liam Wright / CryptoSlate | [作者复盘与演示](https://cryptoslate.com/gpt-6-3-astra-just-proved-to-me-that-humans-are-still-relevant/) | 作者重复同一任务 20 次，认为其中 18 版桌面布局相似。后续让访客先猜声音来源，再看抽象线条变成实物。结果仅反映这次设计实验。 [作者提示词](prompts.md#prompt-going-quiet) |
| <a name="case-trading-house"></a>**The Trading House · 代理决策练习** · Tony Wood | [![The Trading House · 代理决策练习 · 核对码头传来的两份消息](../demos/trading-house.webp)](../demos/trading-house.mp4)<br>[互动练习](https://www.tonywood.org/trading-house/) | 在虚构的 1745 年伦敦核对单据、判断委托范围。四个场景共十二次选择，可重试并比较后果，全程使用预设情节。 [作者说明](https://www.tonywood.org/writing/two-things-i-built-with-gpt-6-3-astra/) · [反推提示词](prompts.md#prompt-trading-house) |
| <a name="case-wood-universe"></a>**Explore My Universe · 文章星图** · Tony Wood | [![Explore My Universe · 文章星图 · 缩放星图，沿主题寻找文章](../demos/wood-universe.webp)](../demos/wood-universe.mp4)<br>[探索星图](https://www.tonywood.org/galaxy/) | 把网站文章按主题放入三维星图，缩放后查看关联内容，也可切换列表或搜索。同一作者的独立阅读界面。 [创作说明](https://www.tonywood.org/writing/two-things-i-built-with-gpt-6-3-astra/) · [反推提示词](prompts.md#prompt-wood-universe) |
| <a name="case-nagi-hellbent-woolly"></a>**Nagi / Hellbent / Woolly** · Nikita Pyrkh | [演示与四份模板](https://nexfield.academy/en/knowledge/gpt-astra-interactive-websites/) | 划独木舟浏览作品集、和会变表情的吉祥物互动、在针织小店试选商品。作者给出四份适配模板，涵盖三站及角色素材。商店仅模拟结账。 [作者模板](prompts.md#prompt-nagi-hellbent-woolly) |
| <a name="case-hologram-studio"></a>**Hologram Character Studio** · ArmandiElaion | [作者演示](https://x.com/ArmandiElaion/status/2134848735842840980) | 在 Apple Vision Pro 中用手势抓取虚拟相机，改变场景光照并围绕全息角色取景。仅见演示，未找到安装包。 [反推提示词](prompts.md#prompt-hologram-studio) |
| <a name="case-hoho-call"></a>**HoHo Call** · MacXou34 | [原帖与视频](https://www.reddit.com/r/aigamedev/comments/1ys8810/astra_63_is_on_another_level_at_3d_modeling/) | Astra 在 Blender 中重做圣诞老人模型，并操作已有应用录制宣传片。 [应用入口](https://cartouche.gg/g/hoho-call/) · [反推提示词](prompts.md#prompt-hoho-call) |
| <a name="case-codeclip"></a>**Codeclip** · koochi10 / sidhantchadda | [作者原帖](https://www.reddit.com/r/codex/comments/1yoi1tg/astra_63_helped_me_build_this_code_to_video_tool/) | 给仓库提一个问题，工具用可点击的 HTML 动画讲解，点图中节点跳到源码。 [源码与作者演示](https://github.com/sidhantchadda/codeclip#codeclip) · [反推提示词](prompts.md#prompt-codeclip) |
| <a name="case-codex-on-crack"></a>**Codex on Crack** · Ethan+ | [原帖与演示](https://www.reddit.com/r/vibecoding/comments/1ykak9q/gpt_63_astra_built_me_a_tool_so_i_could_control/)<br>[操作动图](https://github.com/ethanplusai/codex-on-crack/blob/main/docs/media/panel-demo.gif) | 把已有开发工具扩展为跨项目看板，汇总 Codex 和 Claude Code 的任务与反馈。 [源码](https://github.com/ethanplusai/codex-on-crack) · [反推提示词](prompts.md#prompt-codex-on-crack) |
| <a name="case-forest-models"></a>**写实森林生物模型** · RowOptimal1877 | [原帖及图片](https://www.reddit.com/r/OpenAI/comments/1yq4110/astra_63_is_insane_with_blender/) | Blender 蜜蜂、跳蛛、狐狸与翠鸟的建模静帧。Claude 辅助绑定，动画尚未完成。 [反推提示词](prompts.md#prompt-forest-models) |
| <a name="case-unity-foliage"></a>**Unity 单图生成植被插件** · Stefan 3D AI | [作者原帖与完整工作流](https://x.com/Stefan_3D_AI/status/2132073866931712415) | Astra 把植被流程做成 Unity 插件，贴图来自 Nano Banana 3，低模来自 Meshy T3。 [反推提示词](prompts.md#prompt-unity-foliage) |
| <a name="case-popjson"></a>**PopJSON 交互式架构讲解** · 图拉鼎 | [![PopJSON 交互式架构讲解 · 跟随同一段 JSON 走过两套解析流程](../demos/popjson.webp)](../demos/popjson.mp4)<br>[交互入口](https://tutu-studio.github.io/PopJSON/) | 交互图解比较 Swift 原生 JSON 解析与 swift-yyjson。Astra 的贡献限于讲解网页。 [作者原帖](https://x.com/tualatrix/status/2132657241379750054) · [HTML 源码](https://github.com/tutu-studio/PopJSON/blob/main/docs/architecture.html) · [反推提示词](prompts.md#prompt-popjson) |
| <a name="case-freefall-desktop"></a>**Freefall** · Walid Boulanouar | [官网](https://freefall.run/)<br>[操作动图](https://github.com/walidboulanouar/freefall/blob/main/assets/freefall-hook-talk-small.gif) | 屏幕和语音驱动的桌面助手。Astra 与 Fable 5.2 合作开发早期原型，后续由社区扩展。 [源码](https://github.com/walidboulanouar/freefall) · [X 原帖](https://x.com/WalidBou07/status/2132636600739778992) · [反推提示词](prompts.md#prompt-freefall-desktop) |
| <a name="case-trace-cloud"></a>**Trace：视频转三维点云** · Amir Mušić | [在线工具及说明](https://amirmushich.com/lab/trace/) | 从视频帧间位移估计相对深度，在 WebGL 中旋转点云并导出视频。无绝对测距能力。 [X 原帖](https://x.com/AmirMushich/status/2131752179845546132) · [反推提示词](prompts.md#prompt-trace-cloud) |
| <a name="case-expo-creator"></a>**移动创作工作台** · Codesistency | [原视频](https://www.youtube.com/watch?v=vBtKoAYNdh4) | 约 66 分钟的 React Native 与 Expo 开发演示，涵盖生成任务队列、后台作业、错误监控。 [反推提示词](prompts.md#prompt-expo-creator) |
| <a name="case-robot-rig"></a>**高精度人形机器人建模与动作绑定** · 歸藏 | [X 原帖](https://x.com/op7418/status/2136314128528740462) | 参考图与环拍视频辅助 Blender 建模、绑定与动作调整。作者报告 167 根骨骼，GPT Image 用于 UV 贴图。 [原文存档](https://aidukey.uk/post/2136314128528740462) · [反推提示词](prompts.md#prompt-robot-rig) |
| <a name="case-archie-edit"></a>**Astra 全流程视频剪辑实验** · Archie在摸鱼 | [B站原视频](https://www.bilibili.com/video/BV1upC1zTEL5/) | 从口播粗剪、产品片到《千里江山图》Blender 实验。教程本身也使用 Astra 辅助剪辑。 [抖音原视频](https://www.douyin.com/video/7718808703964613939) · [反推提示词](prompts.md#prompt-archie-edit) |
| <a name="case-canvas-strokes"></a>**《笔自己在画画么？》** · crsyyds2号 | [B站原视频](https://www.bilibili.com/video/BV1fDyczAE6a/) | GPT Image 提供参考图，Astra 在 Canvas 中安排笔画形状、粗细和顺序，逐笔绘制四分多钟。 [制作资料](https://amusehall.com/videos/alt-canvas-drawing/) · [反推提示词](prompts.md#prompt-canvas-strokes) |

<a name="films"></a>

## 代码与短片 · 18 例

| 作品 | 演示 | 看点与资料 |
| --- | --- | --- |
| <a name="case-florence-dome"></a>**佛罗伦萨大教堂穹顶建造史** · Perplexity | [作者影片](https://x.com/AravSrinivas/status/2135875670882570513) | 90 秒呈现 1418 至 1471 年间的穹顶变化。Fable 5.2 协调九个 Astra 智能体。公开影片未附完整史料清单。 [反推提示词](prompts.md#prompt-florence-dome) |
| <a name="case-other-shore"></a>**《彼岸》** · 烟花叁月 | [抖音原片 · 00:37](https://www.douyin.com/video/7719025371001610131) | 飞船信号灯在黑洞旁闪烁，代码同时控制画面和提示音。作者要求禁用视频生成模型，正片从 00:37 开始。 [作者提问](prompts.md#prompt-other-shore) |
| <a name="case-north-pole-sleigh"></a>**North Pole Sleigh Ride · 北极雪橇之旅** · JDizzy | [作者影片](https://x.com/the_real_jdizzy/status/2134116916948279739) | 乘雪橇穿过北极圣诞景观。作者明确列出 Astra 6.3、Higgsfield 和 Meta Muse Video 2，未公布逐镜分工。 [反推提示词](prompts.md#prompt-north-pole-sleigh) |
| <a name="case-cosmic-evolution"></a>**纯代码宇宙演化短片** · 幻之小草 | [B站原视频](https://www.bilibili.com/video/BV1M6yNz4Eo6/) | 代码镜头从宇宙初生推向恒星、生命和文明。作者称以 4K60 连续渲染。 [作者提示词](prompts.md#prompt-cosmic-evolution) |
| <a name="case-sideways-city"></a>**重力旋转 90° 的城市** · Robin | [X 原帖与制作拆解](https://x.com/Robin_QQQ/status/2132773975566717093) | 16 个街区的重力转向，车辆来自 Meshy。视频 00:15 起拆解 Blender 流程。 [反推提示词](prompts.md#prompt-sideways-city) |
| <a name="case-almost-short"></a>**《差一点》** · 冯骥 | [B站转载](https://www.bilibili.com/video/BV1LJCQzYEY4/) | 据作者披露，Astra Ultra 编写脚本并调用 Blender，约 53 分钟完成 96 秒短片。附转载和报道。 [微博视频](https://weibo.com/tv/show/1034:5375324699951132) · [报道核验](https://www.cnstock.com/commonDetail/842134) · [反推提示词](prompts.md#prompt-almost-short) |
| <a name="case-beyond-render"></a>**Beyond the Render** · Avenox | [作者视频](https://www.youtube.com/watch?v=wNthLgTE8xk) | 乌鸦穿过森林的 19 镜头短片。EEVEE 与 Cycles 混用，附制作脚本，完整 Blender 工程未公开。 [源码与制作说明](https://github.com/avenoxai/gpt-6.3-astra-benchmarks/tree/main/testler/19-beyond-the-render) · [反推提示词](prompts.md#prompt-beyond-render) |
| <a name="case-mercury-lane"></a>**Mercury Lane · 赛博朋克夜市** · highsierralabs | [完整项目](https://github.com/highsierralabs/Cyberpunk_alleyway_market)<br>[成片 MP4](https://github.com/highsierralabs/Cyberpunk_alleyway_market/blob/main/delivery/Mercury%20Lane.mp4) | 十个机位穿过 14 个摊位与 57 位人物。Astra 分工制作，Opus 5.5 审查，附可编辑工程与验证报告。 [制作及验证过程](https://github.com/highsierralabs/Cyberpunk_alleyway_market/blob/main/docs/BUILD.md) · [反推提示词](prompts.md#prompt-mercury-lane) |
| <a name="case-prosperous-suzhou"></a>**《姑苏繁华图》** · 太平洋科技 | [作者实测及成片](https://m.itouchtv.cn/article/25930192a6115e3fc7209ade5e426705) | 把徐扬长卷搭成可复拍的 Blender 街景。正片使用 8 个机位，另留 13 个补拍点。复盘记录人工续跑与穿模修正。 [反推提示词](prompts.md#prompt-prosperous-suzhou) |
| <a name="case-zhengzhou-film"></a>**《郑州，天地之间》** · 达栈工坊 / 达同学 | [抖音成片](https://www.douyin.com/video/7718682730216590628) | 人机协作的城市短片。Astra 参与脚本、素材、部分建模、配音和渲染，作者复盘人物与转场问题。 抖音可能需在应用内打开。 [作者复盘](https://juejin.cn/post/7719083493406326826) · [反推提示词](prompts.md#prompt-zhengzhou-film) |
| <a name="case-harbin-rain"></a>**《北三道街·雨歇前》** · 鼠标酱-CursorChan | [原视频](https://www.bilibili.com/video/BV1d1CCzkE63/) | 参考历史照片重建 2001 年哈尔滨。40 个机位共用 WebGPU 街区，181 个汇水点驱动涟漪。 [制作资料索引](https://amusehall.com/videos/alt-harbin-rain/) · [反推提示词](prompts.md#prompt-harbin-rain) |
| <a name="case-half-beat"></a>**《慢半拍》** · 浙大猫学长 | [抖音原片](https://www.douyin.com/video/7718270960121482539) | 用一条跟不上鱼群节奏的鱼串起 38 条年度视频，结合 Vibe Motion 动画与 Fish Audio 旁白。 抖音可能需在应用内打开。 [反推提示词](prompts.md#prompt-half-beat) |
| <a name="case-rally-rain"></a>**Rally in the Rain** · 陈玉康团队 / NVlabs | [X 原帖](https://x.com/yukangchen_/status/2136144236978610311) | 40 秒 4K 拉力片包含轮胎、悬挂和泥水效果。日志披露混用 Fable 5.2、人工纠正与重渲，开源框架仅覆盖部分流程。 [开源框架](https://github.com/NVlabs/nanolize) · [详细运行记录](https://github.com/NVlabs/nanolize/blob/main/nano-code2video/harness/docs/RESULTS.md) · [反推提示词](prompts.md#prompt-rally-rain) |
| <a name="case-beyond-imagination"></a>**Beyond Imagination** · 寂静_领主 | [B站原片](https://www.bilibili.com/video/BV1TaCfzBEAa/) | 85 秒自述短片。Astra 编写 Objective-C++ 与 Metal 渲染器，结合 Blender 模型、Qwen3-TTS 与 FFmpeg。 [制作资料索引](https://amusehall.com/videos/alt-astra-introduction/) · [作者提示词](prompts.md#prompt-beyond-imagination) |
| <a name="case-whiteout-previz"></a>**WHITEOUT · C++ 动画预演** · Chase Hannegan | [成片 13:41](https://www.youtube.com/watch?v=ezoixH2YtUQ&t=821s) | Astra 编写 C++ 渲染器预演镜头，再交给 HappyWan 生成成片。仓库附 Metal 和 D3D11 模板。 [源码](https://github.com/cth9191/cpp-motion-guide) · [完整提示词](https://github.com/cth9191/cpp-motion-guide/blob/main/WHITEOUT.md) · [作者复盘](https://chaseai.io/blog/gpt-6-3-astra-cpp-ai-video-workflow) · [作者提示词](prompts.md#prompt-whiteout-previz) |
| <a name="case-cyprus-day"></a>**One Day in Cyprus** · Mike Russell | [X 成片](https://x.com/imikerussell/status/2131531998074138720) | 用自写渲染器串起塞浦路斯的一天。作者记录 2,700 帧、三版迭代与四次重启后的恢复过程。 [完整提示词与迭代复盘](https://creatormagic.ai/blog/gpt-6-3-astra-persistent-mode/) · [作者提示词](prompts.md#prompt-cyprus-day) |
| <a name="case-blue-fish"></a>**蓝色大肥鱼 3D 建模与短片** · 泠然official | [原视频](https://www.bilibili.com/video/BV17hCZzJEgy/) | 依据已有设定在 Blender 5.2 建模并剪辑。作者报告两轮对话完成 62 秒展示。 [制作资料](https://amusehall.com/videos/alt-astra-fish/) · [反推提示词](prompts.md#prompt-blue-fish) |
| <a name="case-pelican-eras"></a>**《一骑万年》** · qwe凑斗光 | [原视频](https://www.bilibili.com/video/BV1K9yFzGEkA/) | 一辆鹈鹕汽车穿越 24 个时代。约四分钟的程序化动画，时代变化靠沿途景物呈现。 [制作资料](https://amusehall.com/videos/alt-pelican/) · [反推提示词](prompts.md#prompt-pelican-eras) |

<a name="science"></a>

## 科学与实验 · 16 例

| 作品 | 演示 | 看点与资料 |
| --- | --- | --- |
| <a name="case-voyager-vulkan"></a>**旅行者 1 号 · 两分钟星际之旅** · Aravind Srinivas / Perplexity | [作者影片](https://x.com/AravSrinivas/status/2135773775983702097) | 从 1977 年发射到星际空间。Astra 与 Opus 5.6 合写 C++ / Vulkan 光追渲染器，以程序化探测器、土星环粒子和 NASA 图像呈现旅程。 [反推提示词](prompts.md#prompt-voyager-vulkan) |
| <a name="case-imago-mundi"></a>**Imago Mundi** · Denis Shiryaev | [![Imago Mundi · 点选古地图上的不同区域](../demos/imago-mundi.webp)](../demos/imago-mundi.mp4)<br>[在线体验](https://imago-mundi-atlas.denis-shiryaev.chatgpt.site/) | 点击巴比伦泥板上的符号，对照约 2600 年前的世界地图与现代释读。 [X 原帖](https://x.com/literallydenis/status/2136061724084388076) · [反推提示词](prompts.md#prompt-imago-mundi) |
| <a name="case-orbit-to-atom"></a>**跨尺度宇宙探索** · Standard-Front9955 | [作者演示及工作流](https://www.reddit.com/r/codex/comments/1ypaf11/i_used_gpt63_astra_in_codex_persistent_mode_to/) | 从地球轨道缩到草叶、细胞和原子，再进入虚构宇宙。Astra 持续调试，Claude 协助审查。 [反推提示词](prompts.md#prompt-orbit-to-atom) |
| <a name="case-aerolab-genx"></a>**AeroLab GEnx-1B** · AI超元域 | [![AeroLab GEnx-1B · 从完整机匣切到发动机剖面](../demos/aerolab-genx.webp)](../demos/aerolab-genx.mp4)<br>[项目入口](https://aerolab-genx-1b.jefrey.chatgpt.site/) | 从整机切换到剖面和爆炸图，配合标签查阅民航涡扇的部件资料。 [X 原帖](https://x.com/AISuperDomain/status/2131670142006251831) · [反推提示词](prompts.md#prompt-aerolab-genx) |
| <a name="case-fireworks-crowd"></a>**After the Fireworks** · UnderJim | [YouTube 原视频 07:53](https://www.youtube.com/watch?v=Q-fTzc60H-g&t=473s) | 烟花散场，约 600 名游客要赶末班车。改变人员调度，比较清场时间。 [反推提示词](prompts.md#prompt-fireworks-crowd) |
| <a name="case-vayu"></a>**VĀYU** · Saurabh Arora | [体验入口](https://playtime.sh/vayu) | 调节气息、唇部张力和阀键，观察透明人体内的气流和小号声压。作者称应用内附提示词与研究笔记。 [作者原帖及复盘](https://x.com/tanish2k/status/2132007247123267902) · [作者提示词](prompts.md#prompt-vayu) |
| <a name="case-aha-three"></a>**AHA-3D 1.1** · Congrong Xu / Siyuan Bian / Jun Gao | [作者原帖](https://x.com/CongrongX/status/2132255337067729078) | 从照片和相机参数重建可编辑房间。6.3 用于 1.1 配置中的几何、布局和材质，早期论文实验采用旧版。 [源码](https://github.com/KevinXu02/aha-3d) · [6.3 配置](https://github.com/KevinXu02/aha-3d/blob/1.1/configs/run.gpt-6.3-astra.example.json) · [作者使用示例](prompts.md#prompt-aha-three) |
| <a name="case-entangled-light"></a>**量子纠缠科普动画** · 路扬 | [抖音原片](https://www.douyin.com/video/7718245275484456435) | Python、Skia 和 NumPy 绘制光子、偏振与概率曲线，TTS 解说，FFmpeg 合成。 抖音可能需在应用内打开。 [反推提示词](prompts.md#prompt-entangled-light) |
| <a name="case-soundings-museum"></a>**Soundings · 阿波罗 11 号** · Muratcan Koylan | [![Soundings · 阿波罗 11 号 · 穿行于阿波罗 11 号照片展厅](../demos/soundings-museum.webp)](../demos/soundings-museum.mp4)<br>[交互博物馆](https://muratcankoylan.github.io/soundings/museum/)<br>[博物馆影片](https://github.com/muratcankoylan/soundings/releases/download/v0.3.0/Soundings.mp4) | 在 1,361 张任务照片间漫游并检索录音和文本。Astra 负责博物馆，后续月面与登月模拟由 Claude 完成。 [源码](https://github.com/muratcankoylan/soundings) · [作者研究复盘](https://muratcankoylan.com/writing/soundings/) · [反推提示词](prompts.md#prompt-soundings-museum) |
| <a name="case-chornobyl-archive"></a>**切尔诺贝利 3D 档案** · Ryota Toyoda | [![切尔诺贝利 3D 档案 · 同一视角对照三个时期](../demos/chornobyl-archive.webp)](../demos/chornobyl-archive.mp4)<br>[项目](https://chornobyl-spatial-archive.flowyadage8.chatgpt.site/) | 用地图和时间线对照事故前、石棺建成和新防护罩三个阶段。教学示意，精度有限。 [X 原帖](https://x.com/toyotamasan/status/2131513706995659198) · [反推提示词](prompts.md#prompt-chornobyl-archive) |
| <a name="case-nara-buddha"></a>**奈良大佛铸造过程可视化** · 新田あきひろ | [X 原帖](https://x.com/akionionio/status/2136341601157062848) | Astra 制作 DXF 和 Blender 分段铸造动画，Opus 审查、Gemini 统筹。历史假设性演示。 [模型分工](https://x.com/akionionio/status/2136341687710687241) · [反推提示词](prompts.md#prompt-nara-buddha) |
| <a name="case-tower-634"></a>**634 米广播塔建造可视化** · 新田あきひろ | [X 原帖](https://x.com/akionionio/status/2135996843238776848) | 从 DXF 到 Blender 的广播塔施工示意。Astra 制图和动画，Opus 审查，Gemini 统筹。无真实工程图纸。 [制作说明](https://x.com/akionionio/status/2135996929268228150) · [反推提示词](prompts.md#prompt-tower-634) |
| <a name="case-office-cad"></a>**视频转办公室 CAD 平面图** · 新田あきひろ | [X 原帖](https://x.com/akionionio/status/2131994316088496299) | 从虚拟办公室 159 帧与三项尺寸推断九室平面图。作者报告 24 项中 17 项吻合，入口门左右颠倒。 [反推提示词](prompts.md#prompt-office-cad) |
| <a name="case-road-grid"></a>**美国道路网格方向分析** · Ethan Mollick | [X 原帖](https://x.com/emollick/status/2136151116970971512) | 把俄亥俄州路网走向与历史土地分区对照。后续说明引用已有研究，未见可独立复算的数据与代码。 [作者补充](https://x.com/emollick/status/2136229495782678698) · [作者提示词](prompts.md#prompt-road-grid) |
| <a name="case-macro-materials"></a>**六组极微距材质模拟** · Perplexity | [X 原帖](https://x.com/AravSrinivas/status/2136167833604362558) | 石墨剥落、火柴燃烧、油墨转移等微距可视化。Astra 与 Opus 合写 CUDA / OptiX 渲染器，物理精度未验证。 [反推提示词](prompts.md#prompt-macro-materials) |
| <a name="case-arctic-fur"></a>**北极狼毛发物理可视化** · Perplexity | [X 原帖](https://x.com/AravSrinivas/status/2136510272278008137) | Astra 与 Opus 模拟风吹、湿毛聚束和甩水。作者称成年狼有近五百万根毛发，未见可核验工程。 [反推提示词](prompts.md#prompt-arctic-fur) |
