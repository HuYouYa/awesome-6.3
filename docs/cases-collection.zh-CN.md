# GPT‑6.3 Astra 扩展案例合集（52 例）

[English](cases-collection.md) | **简体中文**

[首页](../README.zh-CN.md) · [分类画廊](../README.zh-CN.md#gallery) · [精选案例 37](cases-featured.zh-CN.md) · [社区案例 91](cases-community.zh-CN.md)

[城市与校园漫游 13](#places) · [游戏与驾驶 13](#games) · [交互建模与光影 8](#interactive) · [短片与音视频处理 14](#film) · [数学与机器人实验 4](#research)

本页整理了 **52 个 GPT‑6.3 Astra 实战案例**，涵盖城市漫游、游戏驾驶、交互光影、短片制作以及数学与机器人实验。此外，主页还收录了[高圆寺站台](../README.zh-CN.md#koenji)的百年切换实录与 [Afterlight](../README.zh-CN.md#afterlight) 的光影技术拆解。

点击动图可观看演示视频，想体验完整交互和配乐请点进试玩页；小红书链接若网页端打不开，可在 App 内搜索作品名。

<a name="places"></a>

## 城市与校园漫游 · 13 例

| 作品 | 演示视频 | 亮点与链接 |
| --- | --- | --- |
| <a name="case-porto-rosa"></a>**Porto Rosa · FocalAgency** | [![Porto Rosa · 从棕榈大道飞到沙滩](../demos/porto-rosa.webp)](../demos/porto-rosa.mp4)<br>[网页实录](../demos/porto-rosa.mp4) | 从棕榈大道飞到沙滩，路灯、泳池和车流都在实时运转。从一张截图起步，用 Three.js 逐步搭出随镜头延展的海滨街区。 [逛海滨城](https://porto-rosa-city.vercel.app/) · [制作记录](https://www.reddit.com/r/codex/comments/1yk6ccm/gpt63_astra_one_screenshot_a_whole_playable_city/) · [源码](https://github.com/FocalAgency/porto-rosa-city) |
| <a name="case-le-pli"></a>**Le Pli · reivorien** | [![Le Pli · 巴黎街道向头顶折叠](../demos/le-pli.webp)](../demos/le-pli.mp4)<br>[网页实录](../demos/le-pli.mp4) | 按 F 看咖啡馆前的整条巴黎街折到头顶，滑条可精准停在 90°。原生 WebGL 2 页面把模型和生成模型的 Blender 脚本打包进了同一个 HTML。 [折叠巴黎](https://reivorien.github.io/le-pli/) · [源码](https://github.com/reivorien/le-pli) · [作者原帖](https://x.com/reivorien/status/2131687175733579963) |
| <a name="case-lune"></a>**LUNE · CX** | [![LUNE · 在同一条街切换世界](../demos/lune.webp)](../demos/lune.mp4)<br>[网页实录](../demos/lune.mp4) | 进入 Explore 后按 V，即可在同一条街道无缝切换两个世界。Three.js 场景经多轮迭代打磨，概念图与配音由外部工具配合完成。 [体验](https://dream.hello.cx/) · [制作记录](https://www.reddit.com/r/ChatGPT/comments/1ykq08o/i_built_an_interactive_3d_world_that_runs_in/) |
| <a name="case-titanic"></a>**RMS Titanic** | [![泰坦尼克号 · 右舷甲板与船舱地图](../demos/titanic.webp)](../demos/titanic.mp4)<br>[网页实录](../demos/titanic.mp4) | 站在右舷散步甲板，按 T 欣赏海上日落，按 M 查看船舱地图。用 Three.js 搭出了完整的十层甲板结构。 [登船](https://titanic.polyworld.workers.dev/) · [作者原帖](https://www.reddit.com/r/vibecoding/comments/1yky3nj/i_let_gpt63_astra_spend_26_hours_recreating_the/) |
| **九龙城寨·雨夜 · duliangkuan** | [在线漫步](https://kowloon-walled-city-inky.vercel.app/) | 选「步行」，看霓虹红招牌倒映在雨夜积水里。把 355 栋楼与实时合成的雨声、滴水声全部装进了单个 HTML 文件。 [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1cfbb2000000000901ef74) · [离线版与源码](https://github.com/duliangkuan/kowloon-walled-city) |
| **田子坊·弄堂漫游 · CatsJuice** | [在线对照](https://catsjuice.github.io/tian-zi-fang/) | 切到俯视视角后点「原图」，就能对照手绘导览图穿行在过街楼与弄堂巷道之间。 [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1d10d80000000013005127) · [参考图与建模步骤](https://github.com/CatsJuice/tian-zi-fang) |
| **赛博重庆 · Vanso AI** | [Windows 试玩包约 2.84 GB](https://github.com/martininightll-ctrl/ShanCheng/releases/tag/v0.2.0) | 从洪崖洞 28 楼坐电梯直达街面，再一路走向江边。团队结合实景、高程与路网数据搭建了 UE5 场景，并提供试玩包。 [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b210ea3000000000602679b) |
| **拾秋·枫汀 · yiranli519-ops** | [试玩](https://yiranli519-ops.github.io/shiqiu/) | 低头捡橡果，再抬头时湖边已飘起雪花。从一张秋景照片做起，逐步加入了落叶互动与果实图鉴。 [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1e53d3000000000f02aa5c) · [源码](https://github.com/yiranli519-ops/shiqiu) |
| <a name="case-yanyuan"></a>**燕园飞书 · Agilulf** | [![燕园飞书 · 沿校园路线切换机位](../demos/yanyuan.webp)](../demos/yanyuan.mp4)<br>[网页实录](../demos/yanyuan.mp4) | 从体育馆到百讲南路口，实录依次切换了「视频路线」前五个机位，也支持按 Z 自由飞行。完整校园模型约 92 MB。 [在线漫游](https://yanyuan.cv/) · [作者原帖 · App](https://www.xiaohongshu.com/explore/6b1d59b40000000015027cc5) |
| **PlayUBC · sishenx** | [校园入口](https://playubc.com/) | 基于真实道路和地形数据还原温哥华校区，支持和朋友在同一座校园里碰面漫游。 [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1f40d10000000001031400) |
| **中山大学深圳校区 · quanfeifan** | [构建说明](https://github.com/quanfeifan/sysu-shenzhen-3d) | 社区作者打造的三维校园重建，支持从源码构建离线漫步页或直接导出 GLB 模型。 [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1e8d250000000026011e16) |
| **漫游港中深 · 深海鳕鱼堡** | [试玩](https://fishingfishinfisherence.github.io/cuhksz-walk/) | 从思廷书院内庭出发，按 M 在下园与上园之间传送，按 T 随时切换光照氛围。 [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b20c5830000000028012dad) · [源码](https://github.com/fishingfishinfisherence/cuhksz-walk) |
| **东方幻想乡 · Chaotic-Pendulum** | [试玩包与工程](https://github.com/Chaotic-Pendulum/Gensokyo-3D) | 沿山道从人间之里飞回博丽神社。同一套场景同时支持实时漫游与 Blender 渲染，Windows 整包约 10.6 GiB，也可单独查看「鸟船遗迹」工程。 [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b214a61000000000902fc36) |

<a name="games"></a>

## 游戏与驾驶 · 13 例

| 作品 | 演示视频 | 亮点与链接 |
| --- | --- | --- |
| <a name="case-nordring"></a>**Nordring · ybbster** | [![Nordring · 从斯帕赛道发车](../demos/nordring.webp)](../demos/nordring.mp4)<br>[网页实录](../demos/nordring.mp4) | 从斯帕赛道起跑，切到 Tokyo Drift 还能按空格拉手刹漂过计分门，支持自建服务器联机。 [上赛道](https://racer.polyworld.workers.dev/?circuit=spa) · [制作记录](https://www.reddit.com/r/codex/comments/1yk3fyb/fun_little_racing_game_that_gpt63_astra_built_in/) |
| <a name="case-strada"></a>**STRADA · Passo Sera · Leonxlnx** | [![STRADA · 从山湖驶入森林](../demos/strada.webp)](../demos/strada.mp4)<br>[网页实录](../demos/strada.mp4) | 沿盘山公路从山湖驶入树林，按 C 切换跟车视角。仓库附带可编辑的 Blender 工程、地形分段加载以及引擎声合成代码。 [自驾](https://strada-passo-sera.lexn8.chatgpt.site/) · [源码与工程](https://github.com/Leonxlnx/Strada) · [重拍流程](https://github.com/Leonxlnx/Strada/blob/main/FILMS.md#rebuilding-the-30-second-edit) |
| <a name="case-pelican-vice"></a>**Pelican Vice · Sulat** | [![Pelican Vice · 海滨大道骑车冲坡](../demos/pelican-vice.webp)](../demos/pelican-vice.mp4)<br>[网页实录](../demos/pelican-vice.mp4) | 沿海滨大道加速冲坡，手感轻快。制作复盘里还分享了如何把 Safari 触控失灵问题定位到两个按钮的排查过程。 [骑行](https://pelican-vice.gpt-6-3-astra.demos.sulat.com/) · [复盘与源码包](https://news.sulat.com/2026/12/14/amp-persistent-mode/#asking-astra-how-it-built-it) |
| <a name="case-crumple-kings"></a>**Crumple Kings · Briar Games** | [![Crumple Kings · 多车碰撞与车身变形](../demos/crumple-kings.webp)](https://briargames.com/media/crumple-kings-mobile-aabe5042246e6fcb.mp4)<br>[18 秒预告](https://briargames.com/media/crumple-kings-mobile-aabe5042246e6fcb.mp4) | 撞毁后可以倒回三秒，切到另一辆车继续冲撞。先由 Claude 搭出原型，再用 Astra 多轮打磨车损物理和回放系统。 [试玩](https://briargames.com/games/crumple-kings/) · [制作记录](https://www.reddit.com/r/codex/comments/1ylt1wd/handed_a_3d_threejs_demolition_derby_prototype/) |
| <a name="case-swingverse"></a>**Swingverse · earthtojake** | [![Swingverse · 曼哈顿楼宇间摆荡](../demos/swingverse.webp)](../demos/swingverse.mp4)<br>[网页实录](../demos/swingverse.mp4) | 从曼哈顿高空纵身跃下，按住 E 在摩天楼间高速摆荡。操作说明见项目仓库，新版地图见作者原帖。 [试玩](https://swingverse.app/) · [源码与操作](https://github.com/earthtojake/swingverse#controls) · [新版原帖](https://x.com/earthtojake/status/2132641339997311351) |
| <a name="case-changfeng"></a>**长风 · 归藏** | [![长风 · 穿越雪山上空的圆环](../demos/changfeng.webp)](../demos/changfeng.mp4)<br>[网页实录](../demos/changfeng.mp4) | 穿梭在雪山上空的圆环之间，地形随飞行动态生成，机库界面还可以自定义飞机外观。 [试飞](https://changfeng-guizang.op7418.chatgpt.site/) · [作者视频](https://x.com/op7418/status/2132077646934888751) |
| **梵高画中飞行 · Simon_阿文** | [站内搜索](https://www.xiaohongshu.com/search_result/?keyword=Simon_%E9%98%BF%E6%96%87%20%E6%A2%B5%E9%AB%98%20%E9%A3%9E%E8%A1%8C) · [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1e5233000000000c00fde1) | 把已有的 Blender 油画场景交给 Astra 改造成飞行游戏，移动视角下的油画笔触和空间层次感非常惊艳。 |
| **云海突围 · thsun6** | [离线 HTML 与工程](https://github.com/thsun6/skybreak-raiden-like-html-game---) | 鼠标悬停启动按钮，动态桌面里的海岛直接变成第一关。全程单手移动鼠标即可畅玩，作者还公开了 Blender 工程。 [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1e32b1000000000f02a0d8) |
| <a name="case-hollow-wake"></a>**Hollow Wake 2.0 · TokenGremlin** | [![Hollow Wake 2.0 · 昏暗太空舱里的探索](../demos/hollow-wake.webp)](../demos/hollow-wake.mp4)<br>[网页实录](../demos/hollow-wake.mp4) | 昏暗太空舱内的第一人称探索。推荐进试玩页戴耳机感受开门前后的声场变化，呼吸与心跳声也都在浏览器内实时合成。 [试玩](https://hollow-wake.tokengremlin.chatgpt.site/) · [作者演示 · 可能需登录](https://x.com/TokenGremlin/status/2132350678731215344) |
| <a name="case-cinder-choir"></a>**Cinder Choir · VBGNT** | [![Cinder Choir · 落地冲击与残留的焦痕](../demos/cinder-choir.webp)](../demos/cinder-choir.mp4)<br>[网页实录](../demos/cinder-choir.mp4) | 按 E 砸地，按 F 切换着色器，留意红光消退后残留在地面上的焦痕。制作方还放出了同输入下的逐帧对照分析。 [试玩](https://games.vbgnt.com/games/5051576dfd9d/builds/ed3ca624/index.html) · [同帧对照与代码](https://vbgnt.com/blog/gpt-6-3-astra-in-the-studio/#what-do-the-shaders-actually-add) |
| <a name="case-ashen-vow"></a>**Ashen Vow · EvoLink** | [![Ashen Vow · 庭院中的火圈与腾跃](../demos/ashen-vow.webp)](https://cdn.evolink.ai/blog/gpt-6-3-astra-game/20261214-72d64257/ashen-vow-run.mp4)<br>[57 秒通关回放](https://cdn.evolink.ai/blog/gpt-6-3-astra-game/20261214-72d64257/ashen-vow-run.mp4) | 回放 0:34 展示了在屋顶学会的身法如何用到庭院战斗中。团队在首次无伤通关后又主动测了受击流程，顺手修掉了隐藏崩溃。 [试玩](https://cdn.evolink.ai/blog/gpt-6-3-astra-game/20261214-72d64257/ashen-vow.html) · [提示词与离线包](https://evolink.ai/zh/blog/gpt-6-3-astra-game#用-codex-和-gpt-63-astra-开发游戏交付了什么) |
| <a name="case-village-lights"></a>**一村灯火·林家村十二夜 · ki123-gif** | [![一村灯火 · 林家村从秋日走入冬夜](../demos/village-lights.webp)](https://github.com/ki123-gif/a-game/blob/main/%E4%B8%80%E6%9D%91%E7%81%AF%E7%81%AB-%E9%A2%84%E5%91%8A%E7%89%87.mp4)<br>[作者预告片](https://github.com/ki123-gif/a-game/blob/main/%E4%B8%80%E6%9D%91%E7%81%AF%E7%81%AB-%E9%A2%84%E5%91%8A%E7%89%87.mp4) | 统筹十二户人家的过冬物资。断粮缺柴的人家暂避祠堂后，还能用应急灯油把他们接回家中。 [离线 HTML](https://github.com/ki123-gif/a-game/blob/main/%E4%B8%80%E6%9D%91%E7%81%AF%E7%81%AB.html) · [源码](https://github.com/ki123-gif/a-game) |
| <a name="case-mossmere"></a>**Mossmere · Ethan Mollick** | [![Mossmere · 云鲸飞过微缩小镇](../demos/mossmere.webp)](https://raw.githubusercontent.com/emollick/mossmere/78c7205387037bc0733615479f60dc5b67703e7c/Mossmere-v4.5-sky-and-interiors.mp4)<br>[云鲸实录 54 秒](https://raw.githubusercontent.com/emollick/mossmere/78c7205387037bc0733615479f60dc5b67703e7c/Mossmere-v4.5-sky-and-interiors.mp4) · [文件页](https://github.com/emollick/mossmere/blob/78c7205387037bc0733615479f60dc5b67703e7c/Mossmere-v4.5-sky-and-interiors.mp4) | 跟着云鲸飞越微缩小镇与山谷，还能推门走进亮着灯的屋子。配乐、鲸鸣与环境音效由游戏音频引擎单独渲染并同步。 [跟随云鲸](https://emollick.github.io/mossmere/?saga=clouds) · [离线版与其他实录](https://github.com/emollick/mossmere/releases/tag/v4.5.0) |

<a name="interactive"></a>

## 交互建模与光影 · 8 例

| 作品 | 演示视频 | 亮点与链接 |
| --- | --- | --- |
| <a name="case-kiln"></a>**一日陶坊 · WindArt** | [![一日陶坊 · 陶轮上的器型与釉色](../demos/kiln.webp)](../demos/kiln.mp4)<br>[网页实录](../demos/kiln.mp4) | 春壶从松石青渐变到霁蓝，还能切换月罐、莲盏与柿红釉。网页支持直接拖动拉坯，并提供 STL 导出和插花模式。 [拉坯](https://tingfeng347.github.io/windart/?demo=kiln) · [源码](https://github.com/tingfeng347/windart) |
| <a name="case-pelagia"></a>**Pelagia · cyanheads** | [![Pelagia · 让发光水母跟随鼠标游动](../demos/pelagia.webp)](../demos/pelagia.mp4)<br>[网页实录](../demos/pelagia.mp4) | 移动鼠标时发光水母的触须会自然滞后半拍，按空格触发脉冲。进体验页按 M 开启声音，高度和左右位置会实时改变音高与声像。 [体验](https://pelagia.caseyjhand.com/) · [源码与初版](https://github.com/cyanheads/pelagia) |
| <a name="case-antikythera"></a>**安提基特拉机械 · Patrice Gaudi** | [![安提基特拉机械 · 十九年月相与齿轮分解](../demos/antikythera.webp)](../demos/antikythera.mp4)<br>[网页实录](../demos/antikythera.mp4) | 点 19 yr，计数走到 235 个朔望月时月相正好回到新月；再点 Exploded view 可一键拆解内部齿轮结构。 [转动齿轮](https://wwk-anticythere.cocoamongoose9.chatgpt.site/) · [作者原帖](https://x.com/PatriceGaudi/status/2131649605851107416) |
| <a name="case-treegen"></a>**TreeGen Studio · SamG** | [![TreeGen Studio · 同一种橡树的不同树冠](../demos/treegen.webp)](../demos/treegen.mp4)<br>[网页实录](../demos/treegen.mp4) | 选中 English Oak 连续点击 Randomise，树形、枝干、树皮与叶片都会实时重新生成，支持直接导出 GLB。 [换种子](https://samg-coder.github.io/ProcThreeTree/) · [源码与 GLB 导出](https://github.com/SamG-Coder/ProcThreeTree) · [作者原帖](https://x.com/SamGCoder/status/2131500954109489213) |
| <a name="case-cloud-lab"></a>**Cloud Lab · Lovis Odin** | [![Cloud Lab · 穿过光照变化的云层](../demos/cloud-lab.webp)](https://cloud-lab-lovis.vercel.app/film.mp4)<br>[作者影片](https://cloud-lab-lovis.vercel.app/film.mp4) | 右键拖动太阳看云边透光变化，滚轮直接飞进云海。基于 WebGL 2 着色器实时渲染云层的多重散射光影。 [体验](https://cloud-lab-lovis.vercel.app/) · [作者原帖](https://x.com/OdinLovis/status/2131825651758125216) · [源码](https://github.com/lovisdotio/cloud-lab) |
| <a name="case-akane"></a>**茜·蝶引月華 · VdustR** | [![茜·蝶引月華 · 视线随蝴蝶移动](../demos/akane.webp)](../demos/akane.mp4)<br>[原片节选](../demos/akane.mp4) | 按 B 唤蝶，留意角色视线与瞳孔反光的细腻追踪，按 R 可触发完整花吹雪演出。 [互动页](https://vdustr.github.io/demo-gpt-6.3-astra-akane/) · [源码](https://github.com/VdustR/demo-gpt-6.3-astra-akane) · [原片与离线包](https://github.com/VdustR/demo-gpt-6.3-astra-akane/releases/tag/v1.0.0) |
| **事件视界 · 不系舟** | [站内搜索](https://www.xiaohongshu.com/search_result/?keyword=%E4%B8%8D%E7%B3%BB%E8%88%9F%20%E4%BA%8B%E4%BB%B6%E8%A7%86%E7%95%8C) · [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1cbbe4000000001203eddf) | 拖动质量与自旋滑杆，直观感受吸积盘形态和引力透镜光线扭曲的实时变化，整个 WebGL 2 演示压缩在约 214 KB 的单文件里。 |
| **原生 WebGL 直升机** | [站内搜索](https://www.xiaohongshu.com/search_result/?keyword=WebGL%20%E7%9B%B4%E5%8D%87%E6%9C%BA%20GPT) · [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1ca94c000000001201ef5f) | 0:08 零件分层展开，0:12 切入动态剖面。所有建模、阴影与海面渲染全在单个 HTML 内纯代码完成，零外部模型和贴图。 |

短片署名按[作者许可](https://github.com/VdustR/demo-gpt-6.3-astra-akane/blob/main/ASSETS.md)保留。

> Akane · 蝶引月華 by VdustR — [https://github.com/VdustR/demo-gpt-6.3-astra-akane](https://github.com/VdustR/demo-gpt-6.3-astra-akane)

<a name="film"></a>

## 短片与音视频处理 · 14 例

| 作品 | 演示视频 | 亮点与链接 |
| --- | --- | --- |
| <a name="case-sagrada"></a>**圣家堂 · krishnerkar** | [![圣家堂 · 塔顶十字架缓缓就位](../demos/sagrada.webp)](https://sagrada.krish.sh/watch?frame=2314)<br>[成片 1:36](https://sagrada.krish.sh/watch?frame=2314) | 塔顶十字架缓缓就位。页面向下滚动可对照同机位的 Blender 视图，还能通过工程表将时间码精确换算成帧号。 [作者原帖](https://x.com/krishnerkar/status/2131877531280347304) · [帧号索引](https://github.com/krishnerkar/sagrada-familia#find-any-frame) |
| <a name="case-mizhou"></a>**江城子·密州出猎 · 柳杉** | [![江城子·密州出猎 · 从俯瞰切到随骑](../demos/mizhou.webp)](../demos/mizhou.mp4)<br>[网页实录](../demos/mizhou.mp4) | 从 35.6 秒切入随骑视角，词句时间轴同步驱动朗诵、运镜与光照。模型底稿来自 Tripo，骨骼和动作经 Blender 精修。 [实时场景](https://liushan-github.github.io/mizhou-ride/?at=35.617) · [工程与运行说明](https://github.com/liushan-github/mizhou-ride#在本地打开) |
| **驶向圣诞夜的列车 · 禾里HeriAI** | [自由探索](https://the-christmas-express.tancywu1990.chatgpt.site/) | 先在温暖车厢内赏雪，再飞出车外追逐列车。基于同一套可探索 3D 场景完成运镜编排与剪辑节奏打磨。 [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1f3e64000000000d0307e3) |
| **圆明园 · 卡兹克** | [作者 B 站原片](https://www.bilibili.com/video/BV1hbCQz4EHK/) · [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1f4dd4000000000f03016b) | 镜头从断壁残垣时光倒流回大水法喷涌的盛景，再一路飞越福海，制作过程中参考了三百多份史料。 |
| **北京三环雪夜 · 木星42** | [站内搜索](https://www.xiaohongshu.com/search_result/?keyword=%E6%9C%A8%E6%98%9F42%20%E5%8C%97%E4%BA%AC%E4%B8%89%E7%8E%AF) · [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1d2b790000000028020a68) | 车辆驶过央视大楼时的雪夜光影氛围极佳。仅用一张参考图和一条提示词便搭出 Three.js 实时场景，评论区公开了提示词。 |
| **海湾微缩城 · 白露** | [站内搜索](https://www.xiaohongshu.com/search_result/?keyword=%E7%99%BD%E9%9C%B2%20%E6%B5%B7%E6%B9%BE%E5%BE%AE%E7%BC%A9%E5%9F%8E) · [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b20208a000000001b02925f) | 0:17.5 从老邮局报时钟面切到夜色下亮灯的摩天轮，还能在这座 WebGL 微缩城市里直接坐进列车车头漫游。 |
| **云上公路 · GemosDodo** | [站内搜索](https://www.xiaohongshu.com/search_result/?keyword=GemosDodo%20%E4%BA%91%E4%B8%8A%E5%85%AC%E8%B7%AF) · [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1e9de4000000000e001ad0) | 货车停留在立方体中央，田野飞速向后掠过。雨夜中轮胎扬起的水雾和红色尾灯倒影极具质感，由 Three.js 与 GLSL 打造。 |
| **榫卯纪录片** | [站内搜索](https://www.xiaohongshu.com/search_result/?keyword=GPT%20%E6%A6%AB%E5%8D%AF%20%E7%BA%AA%E5%BD%95%E7%89%87) · [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1fbc84000000000901743e) | 开篇近景直观展现凸榫如何精准嵌入凹卯。先用 Astra 开发了一套榫卯建模工具，再用这套工具制作出 30 秒短片。 |
| **回信 · EE-NW-2020** | [15 秒试拍流程](https://github.com/EE-NW-2020/waterdrop-cinematic#先试-15-秒) | 镜头从螺丝上的微尘一路拉远到星际舰队，通过比对相邻帧亮度解决大尺度切换时的闪烁问题，仓库分享了试拍流程。 [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1f1c7d00000000040276c2) |
| <a name="case-cpp-styles-113"></a>**C++ 动画风格库 · Peter Gostev** | [![C++ 动画风格库 · 第 113 号样片](../demos/cpp-styles-113.webp)](https://raw.githubusercontent.com/petergpt/cpp-3d-styles/main/skills/code-to-video-cpp/library/previews/113.mp4)<br>[样片 113](https://raw.githubusercontent.com/petergpt/cpp-3d-styles/main/skills/code-to-video-cpp/library/previews/113.mp4) · [文件页](https://github.com/petergpt/cpp-3d-styles/blob/main/skills/code-to-video-cpp/library/previews/113.mp4) | 汇集多种画风的 C++ 动画样片，还附带香港雨夜果摊的单镜头工作流，支持单独修改雨伞颜色重渲单帧。 [样片库](https://cpp-3d-styles.petergostev.chatgpt.site/) · [香港雨夜工程](https://github.com/petergpt/cpp-3d-styles/blob/main/films/twelve-steps-from-the-sea/README.md) |
| **NOCTILUCA · Riley Goodside** | [作者视频](https://x.com/goodside/status/2132004419512549836) | 发光粒子在八个三维场景间丝滑变形，配乐同样由程序实时合成，整个可执行文件仅有 16 KiB。 |
| <a name="case-zero-likes"></a>**Zero Likes · Simon Willison** | [![Zero Likes · 鹈鹕骑车的局部形变](../demos/zero-likes.webp)](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/#2d-animated-ai-mega-slop)<br>[成片与拆解](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/#2d-animated-ai-mega-slop) | 鹈鹕骑车时的腿部动态相当丝滑。以六张生成图为素材，用 C++ 完成局部形变、泪水模拟和金币旋转动画。 [代码与提示词](https://github.com/simonw/zero-likes) |
| **桌面弹琴配音 · Knarve** | [站内搜索](https://www.xiaohongshu.com/search_result/?keyword=Knarve%20%E6%A1%8C%E9%9D%A2%20%E9%92%A2%E7%90%B4) · [小红书原视频 · App](https://www.xiaohongshu.com/explore/6b1f52980000000015027044) | 打开声音对照手指快速颤动的几拍，Astra 直接听出桌上敲击的肖邦曲目并精准配上钢琴声。 |
| **MOV2RIG · DEXTUNE** | [动作演示](https://x.com/dextune/status/2132030262678634696) | 四位舞者交叉换位时角色追踪依然稳定。由 Astra 调用动捕工具链，支持直接导出 MP4 与离线三维网页。 [源码与复现步骤](https://github.com/dextune/mov2rig#quick-start) |

<a name="research"></a>

## 数学与机器人实验 · 4 例

| 作品 | 演示视频 | 亮点与链接 |
| --- | --- | --- |
| <a name="case-bang-planks"></a>**Bang 条带覆盖猜想 · Krachun 与 Balitskiy** | [![Bang 猜想 · 三条平行带覆盖椭圆](../demos/bang-planks.webp)](../demos/bang-planks.mp4)<br>[自制示意](../demos/bang-planks.mp4) | 三条平行带恰好盖住椭圆，相对宽度之和为 1。预印本进一步讨论了任意方向和凸体情形，由 Astra 找到证明思路、Claude Fable 5.2 撰写论文。 [预印本与贡献说明](https://hexagonmath.org/2612.01526v1) |
| <a name="case-minimum-modulus"></a>**Fonollosa 最小模数 · Robert Renneson** | [![最小模数 · 枚举三十五种取法](../demos/minimum-modulus.webp)](../demos/minimum-modulus.mp4)<br>[自制示意](../demos/minimum-modulus.mp4) | 从 1、2、4、8 中可重复取四次，35 种无序取法里只有四个数各取一次时，和除以 12 余 3。演示以具体特例直观呈现，论文给出一般情形证明。 [预印本](https://hexagonmath.org/2612.01482v1) · [Lean 4 复查步骤](https://github.com/sidequestbob/fonollosa-minimum-modulus#reproduce-the-proof) |
| <a name="case-sheehan-k5"></a>**Octopus 数学实验 · Sheehan 特例** | [![Sheehan 特例 · 完全图的十二条回路](../demos/sheehan-k5.webp)](../demos/sheehan-k5.mp4)<br>[自制示意](../demos/sheehan-k5.mp4) | 动画列出五点完全图的 12 条无向哈密顿回路，项目给出了树宽至多 4 的四正则图特例，并完成了 46 项 Lean 形式化核验（含 31 项新条目与 15 项旧条目补完）。 [实验报告](https://octopus-os.si/experiments/math-2/) · [证明与代码](https://github.com/octopus-sios/math-killer) |
| <a name="case-evo-rua"></a>**双臂机器人 · EVO-RUA** | [![EVO-RUA · 双臂机器人分拣传送带物品](../demos/evo-rua.webp)](../demos/evo-rua.webp)<br>[本地动图 · 2 秒](../demos/evo-rua.webp) | 先放过第一件物品，再从移动的传送带上精准挑出同款。原仓库和完整回放暂时无法访问，可查看本地动图。 [小红书视频 · App](https://www.xiaohongshu.com/explore/6b20b7f40000000006026ddd) |

[回到首页画廊](../README.zh-CN.md#gallery) · [浏览精选案例集（37 例）](cases-featured.zh-CN.md)
