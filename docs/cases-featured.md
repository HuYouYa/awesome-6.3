# GPT‑6.3 Astra 精选案例集（16 例）

**简体中文** | [English](cases-featured.en.md)

[返回首页](../README.md) · [浏览动图](../README.md#gallery) · [扩展案例合集（52 例）](cases-collection.md)

[湖山与校园 2](#places) · [飞行模拟与探险 2](#flight) · [游戏与叙事 5](#games) · [交互建模与光影 3](#interactive) · [代码短片 1](#film) · [智能体与数学研究 3](#research)

想直接上手试玩，可以先去[西湖泛舟](https://fanhhh1103.github.io/west-lake-first-snow/)，或跟着 [Echo Seven](https://echo-seven-seven.vercel.app/Echo-Seven-3D.html) 飞越南极；想拆开看实现细节，可以下载 [Meridian 的机械地球模型](https://github.com/oofangoo/Meridian#downloads)，或对照[港科大校园里的两版跑步动作](#case-hkust)。

点击动图可直接观看演示，想体验完整交互和配乐请点进各项目的在线入口。

<a name="places"></a>

## 湖山与校园 · 2 例

| 作品 | 演示与原文 | 亮点与链接 |
| --- | --- | --- |
| <a name="case-xihu"></a>**西湖初雪** · 阿凡 Evan | [![西湖初雪 · 雪中从断桥望向白堤](../demos/xihu.webp)](../demos/xihu.mp4)<br>[网页实录](../demos/xihu.mp4) | 从「北山街 · 望断桥」出发，点「下一景」走上断桥，再切到白堤看对岸雪景。基于 OpenStreetMap 路网和 Copernicus 高程数据搭景，内置 29 个游览机位，点「光追」还能直接对照同一片湖山的 Blender 渲染效果。 [在线漫游](https://fanhhh1103.github.io/west-lake-first-snow/) · [84 秒《西湖赴雪》](https://raw.githubusercontent.com/fanhhh1103/west-lake-first-snow/main/media/xihu-fuxue.mp4) · [制作说明](https://www.teapaw.org/evanpunk2077/status/2133433508026794332) · [源码](https://github.com/fanhhh1103/west-lake-first-snow#修改和重建) |
| <a name="case-hkust"></a>**港科大（广州）** · moyitech | [![港科大（广州） · 同一路段对比两版跑姿](../demos/hkust.webp)](https://raw.githubusercontent.com/moyitech/hkust-gz-digital-twin/main/docs/running-comparison.mp4)<br>[作者对比视频](https://raw.githubusercontent.com/moyitech/hkust-gz-digital-twin/main/docs/running-comparison.mp4) | 在棕榈大道用相同机位与输入跑两次，左右直观对比脚跟抬起和落地的时机，半速段看脚底步幅变化最清楚。进入校园后还能按 T 一键切换夜景。 [校园漫游](https://moyitech.github.io/hkust-gz-digital-twin/) · [跑步与镜头设计](https://github.com/moyitech/hkust-gz-digital-twin#跑步与镜头) · [抖音原帖](https://www.douyin.com/video/7718647785939029248) |

<a name="flight"></a>

## 飞行模拟与探险 · 2 例

| 作品 | 演示与原文 | 亮点与链接 |
| --- | --- | --- |
| <a name="case-echo-seven"></a>**Echo Seven** · thatsavant | [![Echo Seven · 从南极冰原起飞](../demos/echo-seven.webp)](../demos/echo-seven.mp4)<br>[网页实录](../demos/echo-seven.mp4) | 选「Watch flight」跟着红色飞机滑过雪地跑道、掠过冰山；自己驾驶时可以转动机舱电台旋钮追踪信号。完整八章故事的场景、对白和 Three.js 代码全装进了一个约 26 MB 的单文件 HTML。 [在线体验](https://echo-seven-seven.vercel.app/Echo-Seven-3D.html) · [离线版与制作记录](https://github.com/thatsavant/echo-seven#get-started) |
| <a name="case-tailfin"></a>**Tailfin** · Felix Yang | [![Tailfin · 在云层间切换飞行视角](../demos/tailfin.webp)](https://github.com/felixpy/tailfin/blob/main/docs/media/tailfin.webp)<br>[作者原动图](https://github.com/felixpy/tailfin/blob/main/docs/media/tailfin.webp) | 本地启动后飞机已在少女峰上空自动巡航，按 2 进入驾驶舱，拖动视角取景再按 K 拍照。飞机模型与音效随仓库内置，地形和卫星图随航程实时加载（需在支持 WebGPU 的浏览器中运行）。 [本地试飞与源码](https://github.com/felixpy/tailfin#first-flight) · [作者原帖](https://x.com/gofelixpy/status/2132500262023799267) |

<a name="games"></a>

## 游戏与叙事 · 5 例

| 作品 | 演示与原文 | 亮点与链接 |
| --- | --- | --- |
| <a name="case-crossfall"></a>**Crossfall** · Jink Games | [![Crossfall · 从黄昏广场打到沙城](../demos/crossfall.webp)](https://raw.githubusercontent.com/jinkgames/crossfall/main/play/Crossfall.mp4)<br>[作者预告 · 22 秒](https://raw.githubusercontent.com/jinkgames/crossfall/main/play/Crossfall.mp4) | 在「Match setup」选「Free roam」进入 Rosewater，沿着浅水池看彩窗倒影。让 Astra 参考经典游戏录像搭出两张地图与联机原型，再逐项迭代调优，把从点击 Play 到画面流畅的启动耗时从 541 ms 压到了 397 ms。 [试玩](https://jinkgames.com/crossfall/) · [备用入口](https://jink-arcade-284289128827.us-central1.run.app/crossfall/) · [离线版与源码](https://github.com/jinkgames/crossfall#play-or-download-by-os) · [制作复盘](https://www.reddit.com/r/vibecoding/comments/1ymki39/i_let_gpt63_astra_watch_youtube_overnight_to/) |
| <a name="case-wildheart"></a>**Wildheart** · Daniel Morgan | [变身冒险 · 02:50 起](https://www.youtube.com/watch?v=I8gkQy_gwfA&t=170s)<br>[玩法复盘 · 08:48 起](https://www.youtube.com/watch?v=I8gkQy_gwfA&t=528s) | 一款支持形态切换的 Three.js 变身冒险游戏，整套工程装进了约 1.9 MB 的单文件 HTML。先看角色丝滑切换形态，再跳到后半段复盘，聊聊哪些玩法手感要靠反复试玩来打磨。 |
| <a name="case-crush"></a>**Crush It All** · NoteFragrant9647 | [![Crush It All · 液压机把跑车压成薄片](../demos/crush.webp)](../demos/crush.mp4)<br>[网页实录](../demos/crush.mp4) | 第一关把法拉利 458 送上液压板，下一关直接换双滚筒粉碎。相比动辄 23.6 MB 的预烘焙变形动画，改用浏览器实时物理计算后，每件物体只需约 1 KB 的变形参数，一口气塞进了 200 关。 [试玩 200 关](https://crushitall.pages.dev/) · [作者视频与制作笔记](https://www.reddit.com/r/codex/comments/1ymfvf1/i_built_an_absurdly_ssssatisfying_hydraulic_press/) |
| <a name="case-starglade"></a>**Starglade** · Kevin Ngo | [![Starglade · 同一角色切换三套造型](../demos/starglade.webp)](../demos/starglade.mp4)<br>[网页实录](../demos/starglade.mp4) | 在选人页选 Sola，依次切换 Aster Reach、Hotel Palma 和 Jackpot City，服装与场景同步变化，E 技能保持为 Glide。点技能即可预览动作，选定位置和难度后按「Start match」就能开启 5v5 人机对局。 [试玩](https://kevintngo.github.io/starglade-astra/) · [玩法与源码](https://github.com/kevintngo/starglade-astra#solo-play) · [作者原帖](https://x.com/kevin_t_ngo/status/2132577679430037902) |
| <a name="case-catalan"></a>**Les Catalan Rooms** · Arnau Font | [![Les Catalan Rooms · 外婆家的圣诞夜录像](../demos/catalan.webp)](../demos/catalan.mp4)<br>[网页实录 · 开场](../demos/catalan.mp4) | VHS 录像带定格在 1996 年的平安夜——先记住圣诞树下那段笑脸木头的位置，再回头看看它去了哪里。用 Astra 持续模式打造的第一人称微恐怖体验，开场支持勾选「Atenua els flaixos i el moviment」减弱闪光与晃动。 [试玩](https://catalanrooms.cat/) · [作者原帖](https://x.com/senyorfont/status/2132916688987586816) |

<a name="interactive"></a>

## 交互建模与光影 · 3 例

| 作品 | 演示与原文 | 亮点与链接 |
| --- | --- | --- |
| <a name="case-open-grand"></a>**Open Grand** · o-zhu | [![Open Grand · 看琴槌击弦和音板振动](../demos/open-grand.webp)](../demos/open-grand.mp4)<br>[网页实录](../demos/open-grand.mp4) | 按空格播放德彪西《月光》，切到「Action」视角看琴槌击弦；回到「Piano」打开「Live soundboard」再选「Slow replay」，以 1/160 的慢速观察音板振动。全琴模拟 243 根琴弦，琴声由浏览器实时合成，振动波形由独立力学模型驱动。 [弹琴与拆解](https://open-grand.zhuou557737.chatgpt.site/?camera=exploded&piece=debussy&t=0) · [源码与离线版](https://github.com/o-zhu/open_grand#run-locally) · [作者演示](https://www.reddit.com/r/codex/comments/1yn491h/i_asked_63_astra_to_physically_simulate_a_concert/) |
| <a name="case-meridian"></a>**Meridian** · oofangoo | [![Meridian · 玻璃穹顶下的机械地球](../demos/meridian.webp)](https://oofangoo.github.io/Meridian/Meridian.mp4)<br>[作者短片 · 16 秒](https://oofangoo.github.io/Meridian/Meridian.mp4) | 先把 Clockwork 调到 0×，沿黄铜刻度细看地球海岸线；再切到雨景，点一下水里的灯影，看涟漪如何打散倒影。仓库还附带了可动画播放的 GLB 模型和离线版。 [月光机位](https://oofangoo.github.io/Meridian/?light=moonlight&view=3) · [雨中池畔](https://oofangoo.github.io/Meridian/?view=2&light=rain) · [模型与源码](https://github.com/oofangoo/Meridian#downloads) |
| <a name="case-wukong"></a>**浏览器里的悟空** · maoruibin001 | [部件拆解图](https://github.com/maoruibin001/wukong-web/blob/main/docs/assembly.jpg) · [角色特写](https://github.com/maoruibin001/wukong-web/blob/main/docs/portrait.jpg) | 下载 wukong.html 在桌面浏览器直接打开：点「Play」看 44 个部件拆解重组，切到「Grip」细看 14 节手指逐一扣紧金箍棒。由 Astra 与 ForgeAX 协作打造，纯代码生成模型并支持切换白模细看盔甲和毛发。 [离线演示](https://github.com/maoruibin001/wukong-web/releases/tag/v1.0.0) · [源码与构建](https://github.com/maoruibin001/wukong-web#build-from-source) |

<a name="film"></a>

## 代码短片 · 1 例

| 作品 | 演示与原文 | 亮点与链接 |
| --- | --- | --- |
| <a name="case-xcm-ink"></a>**XCM Ink** · earthwalker17 | [作者成片 · 留意 01:14](https://www.reddit.com/r/codex/comments/1ynkw6l/i_used_gpt63_astra_in_codex_to_make_a_chinese/) | 人物转身之间，短短十帧，另一张面孔从水墨笔触中浮现。以动画片段为参考，用 Astra 迭代八轮，纯靠 Python 在 CPU 上渲染出 111 秒水墨短片，想细看转场落笔可以单独渲染 U08 镜头。 [转头的十帧拆解](https://github.com/earthwalker17/xcm-ink/blob/main/docs/v2/final.md#the-turn-in-ten-frames) · [源码与单镜头渲染](https://github.com/earthwalker17/xcm-ink#build-the-film) |

<a name="research"></a>

## 智能体与数学研究 · 3 例

| 作品 | 演示与原文 | 亮点与链接 |
| --- | --- | --- |
| <a name="case-lightcone"></a>**LightCone** · swuk | [![LightCone · 回看湖边的第二个清晨](../demos/lightcone.webp)](../demos/lightcone.mp4)<br>[网页实录 · 回放](../demos/lightcone.mp4) | 在时间轴选中「A new dawn」，分别从岸边和高空回看同一刻的清晨湖景，再点「Back to live」切回实时状态。这是一个 24 小时持续运转的 3D 虚拟世界，由 Astra 每半小时巡检一次并自主调度天气与动物行为。 [进入世界](https://edge2.uk/lc) · [作者视频](https://www.youtube.com/watch?v=EDdFiuIpFbI) · [运行机制](https://community.openai.com/t/i-gave-gpt-6-3-astra-a-persistent-3d-virtual-world-to-direct-24-7/1440420) |
| <a name="case-opensky"></a>**Opensky** · Saad Kamal | [![Opensky · 用语音核对相机评论](../demos/opensky.webp)](https://saadkamal.github.io/opensky/demo/shopping.mp4)<br>[作者视频 · 33 秒](https://saadkamal.github.io/opensky/demo/shopping.mp4) | 语音查询粉色相机评价，桌面助手自动打开浏览器核对详情，还能敏锐发现评论其实在说白色款。应用本体与测试代码均由 Astra 编写，v0.8.0 支持给界面控件编号，确认目标后再精准点击。 [带字幕演示](https://saadkamal.github.io/opensky/#demo) · [源码](https://github.com/saadkamal/opensky) · [三平台下载](https://github.com/saadkamal/opensky/releases/tag/v0.8.0) |
| <a name="case-pullbacks"></a>**动机上同调谱与拉回** · Doosung Park | [arXiv 预印本](https://arxiv.org/abs/2612.22165v1) | 研究 Elmanto–Morrow 动机上同调谱与拉回的相容性。在作者引导下，Astra 给出了主定理（定理 1.1）的证明思路，随后由作者梳理并重写成文（主证明见第 4 节）；其中正特征情形依赖的奇点消解前置结论还附带了 Lean 形式化代码。 [定理 1.1 与 AI 使用说明](https://arxiv.org/html/2612.22165v1#S1) · [第 4 节证明](https://arxiv.org/html/2612.22165v1#S4) |

[回到首页画廊](../README.md#gallery) · [继续浏览 52 个扩展案例](cases-collection.md)
