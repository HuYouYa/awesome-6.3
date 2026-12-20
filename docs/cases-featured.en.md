# GPT‑6.3 Astra Featured Showcase (16 Cases)

[简体中文](cases-featured.md) | **English**

[Back to Home](../README.en.md) · [Animated Gallery](../README.en.md#gallery) · [Extended Casebook (52)](cases-collection.en.md)

[Lakes & Campuses 2](#places) · [Flight Sims & Expeditions 2](#flight) · [Games & Narrative 5](#games) · [Interactive 3D & Shaders 3](#interactive) · [Code-Driven Film 1](#film) · [Agents & Math Research 3](#research)

Want to jump straight in? Go boating on a snowy [West Lake](https://fanhhh1103.github.io/west-lake-first-snow/) or fly across Antarctica in [Echo Seven](https://echo-seven-seven.vercel.app/Echo-Seven-3D.html). Prefer inspecting how things are built? Grab the animated [Meridian clockwork globe model](https://github.com/oofangoo/Meridian#downloads) or compare the two [HKUST campus running gaits](#case-hkust).

Click any animated preview to watch the demo video, or open the live links to experience full audio and controls.

<a name="places"></a>

## Lakes & Campuses · 2 Cases

| Project | Preview & Source | Highlights & Links |
| --- | --- | --- |
| <a name="case-xihu"></a>**West Lake First Snow (西湖初雪)** · 阿凡 Evan | [![West Lake First Snow · Looking toward Bai Causeway in snow](../demos/xihu.webp)](../demos/xihu.mp4)<br>[Web Capture](../demos/xihu.mp4) | Start at Beishan Street overlooking Broken Bridge, click Next View to step onto the bridge, then switch to Bai Causeway for snowy views across the lake. Built from OpenStreetMap roads and Copernicus elevation data with 29 camera presets, plus a Raytrace toggle comparing against Blender renders of the same landscape. [Explore Live](https://fanhhh1103.github.io/west-lake-first-snow/) · [84s Short Film](https://raw.githubusercontent.com/fanhhh1103/west-lake-first-snow/main/media/xihu-fuxue.mp4) · [Making-of Notes](https://www.teapaw.org/evanpunk2077/status/2133433508026794332) · [Source](https://github.com/fanhhh1103/west-lake-first-snow#修改和重建) |
| <a name="case-hkust"></a>**HKUST (Guangzhou) Digital Twin (港科大广州)** · moyitech | [![HKUST (Guangzhou) · Side-by-side running gait comparison](../demos/hkust.webp)](https://raw.githubusercontent.com/moyitech/hkust-gz-digital-twin/main/docs/running-comparison.mp4)<br>[Comparison Video](https://raw.githubusercontent.com/moyitech/hkust-gz-digital-twin/main/docs/running-comparison.mp4) | Two runs down Palm Avenue with identical camera and inputs, comparing heel lift and foot-strike timing side by side—the half-speed section makes stride tweaks crystal clear. Inside the campus, press T to toggle night mode. [Campus Walk](https://moyitech.github.io/hkust-gz-digital-twin/) · [Locomotion & Camera Notes](https://github.com/moyitech/hkust-gz-digital-twin#跑步与镜头) · [Douyin Post](https://www.douyin.com/video/7718647785939029248) |

<a name="flight"></a>

## Flight Sims & Expeditions · 2 Cases

| Project | Preview & Source | Highlights & Links |
| --- | --- | --- |
| <a name="case-echo-seven"></a>**Echo Seven** · thatsavant | [![Echo Seven · Taking off over Antarctic ice](../demos/echo-seven.webp)](../demos/echo-seven.mp4)<br>[Web Capture](../demos/echo-seven.mp4) | Pick *Watch flight* to trail the red plane off the snow runway and out among icebergs; when flying manually, tune the cockpit radio dial to track signals. All eight narrative chapters, dialogue, and Three.js assets fit inside a single ~26 MB HTML file. [Play Online](https://echo-seven-seven.vercel.app/Echo-Seven-3D.html) · [Offline Build & Notes](https://github.com/thatsavant/echo-seven#get-started) |
| <a name="case-tailfin"></a>**Tailfin** · Felix Yang | [![Tailfin · Switching flight cameras through clouds](../demos/tailfin.webp)](https://github.com/felixpy/tailfin/blob/main/docs/media/tailfin.webp)<br>[Original Animation](https://github.com/felixpy/tailfin/blob/main/docs/media/tailfin.webp) | Launches straight into autopilot cruising over the Jungfrau. Press 2 to enter the cockpit, pan around to frame your shot, and hit K to snap a photo. Aircraft and audio are bundled locally while terrain and satellite tiles stream live (requires a WebGPU-capable browser). [Local Setup & Source](https://github.com/felixpy/tailfin#first-flight) · [Original Post](https://x.com/gofelixpy/status/2132500262023799267) |

<a name="games"></a>

## Games & Narrative · 5 Cases

| Project | Preview & Source | Highlights & Links |
| --- | --- | --- |
| <a name="case-crossfall"></a>**Crossfall** · Jink Games | [![Crossfall · From dusk plaza to desert fort](../demos/crossfall.webp)](https://raw.githubusercontent.com/jinkgames/crossfall/main/play/Crossfall.mp4)<br>[22s Trailer](https://raw.githubusercontent.com/jinkgames/crossfall/main/play/Crossfall.mp4) | Pick *Free roam* under *Match setup* to explore Rosewater and catch the stained-glass reflections across the shallow pool. Built by letting Astra study classic gameplay footage to scaffold two maps and a multiplayer prototype, then tuning one change at a time—cutting Play-to-smooth-frame startup from 541 ms down to 397 ms. [Play](https://jinkgames.com/crossfall/) · [Mirror](https://jink-arcade-284289128827.us-central1.run.app/crossfall/) · [Offline & Source](https://github.com/jinkgames/crossfall#play-or-download-by-os) · [Dev Write-up](https://www.reddit.com/r/vibecoding/comments/1ymki39/i_let_gpt63_astra_watch_youtube_overnight_to/) |
| <a name="case-wildheart"></a>**Wildheart** · Daniel Morgan | [Shapeshifting Gameplay (from 02:50)](https://www.youtube.com/watch?v=I8gkQy_gwfA&t=170s)<br>[Design Breakdown (from 08:48)](https://www.youtube.com/watch?v=I8gkQy_gwfA&t=528s) | A shapeshifting Three.js adventure packed into a ~1.9 MB single-file HTML build. Watch the smooth form swaps first, then jump to the breakdown on which game-feel details still benefited from hands-on playtesting and tuning. |
| <a name="case-crush"></a>**Crush It All** · NoteFragrant9647 | [![Crush It All · Flattening a sports car under a press](../demos/crush.webp)](../demos/crush.mp4)<br>[Web Capture](../demos/crush.mp4) | Level 1 sends a Ferrari 458 straight under the hydraulic press; Level 2 swaps in twin shredder rollers. Instead of ~23.6 MB of pre-baked crush animations per vehicle, real-time browser physics shrinks each object down to ~1 KB of deformation parameters—making room for 200 levels. [Play All 200 Levels](https://crushitall.pages.dev/) · [Video & Dev Notes](https://www.reddit.com/r/codex/comments/1ymfvf1/i_built_an_absurdly_ssssatisfying_hydraulic_press/) |
| <a name="case-starglade"></a>**Starglade** · Kevin Ngo | [![Starglade · Three skins and worlds for one hero](../demos/starglade.webp)](../demos/starglade.mp4)<br>[Web Capture](../demos/starglade.mp4) | Pick Sola on the roster screen and cycle through Aster Reach, Hotel Palma, and Jackpot City—costumes and backdrops transform together while her E ability stays Glide. Preview ability animations, pick your lane and difficulty, and hit *Start match* for a 5v5 bot game. [Play](https://kevintngo.github.io/starglade-astra/) · [Gameplay & Source](https://github.com/kevintngo/starglade-astra#solo-play) · [Original Post](https://x.com/kevin_t_ngo/status/2132577679430037902) |
| <a name="case-catalan"></a>**Les Catalan Rooms** · Arnau Font | [![Les Catalan Rooms · Grandma's Christmas Eve VHS tape](../demos/catalan.webp)](../demos/catalan.mp4)<br>[Opening Capture](../demos/catalan.mp4) | The VHS timestamp reads Christmas Eve, 1996—remember where the smiling wooden log sits under the tree, then turn around and see where it went. A first-person atmospheric horror experience built with Astra persistent mode, with an opening option (*Atenua els flaixos i el moviment*) to reduce flashes and camera sway. [Play](https://catalanrooms.cat/) · [Original Post](https://x.com/senyorfont/status/2132916688987586816) |

<a name="interactive"></a>

## Interactive 3D & Shaders · 3 Cases

| Project | Preview & Source | Highlights & Links |
| --- | --- | --- |
| <a name="case-open-grand"></a>**Open Grand** · o-zhu | [![Open Grand · Piano hammers & vibrating soundboard](../demos/open-grand.webp)](../demos/open-grand.mp4)<br>[Web Capture](../demos/open-grand.mp4) | Press Space to play Debussy's *Clair de Lune* and switch to *Action* to watch the hammers strike strings. Back in *Piano* view, enable *Live soundboard* and pick *Slow replay* to inspect soundboard vibrations at 1/160 speed. Simulates 243 strings with real-time browser audio synthesis and a dedicated mechanical vibration model. [Play & Inspect](https://open-grand.zhuou557737.chatgpt.site/?camera=exploded&piece=debussy&t=0) · [Source & Offline](https://github.com/o-zhu/open_grand#run-locally) · [Demo Post](https://www.reddit.com/r/codex/comments/1yn491h/i_asked_63_astra_to_physically_simulate_a_concert/) |
| <a name="case-meridian"></a>**Meridian** · oofangoo | [![Meridian · Clockwork Earth under a glass dome](../demos/meridian.webp)](https://oofangoo.github.io/Meridian/Meridian.mp4)<br>[16s Short Clip](https://oofangoo.github.io/Meridian/Meridian.mp4) | Dial Clockwork to 0× to inspect the coastlines along the brass meridian rings, then switch to rain mode and tap a lantern reflection in the water to watch ripples break it apart. Includes downloadable animated GLB models and an offline build. [Moonlight View](https://oofangoo.github.io/Meridian/?light=moonlight&view=3) · [Rainy Pond](https://oofangoo.github.io/Meridian/?view=2&light=rain) · [Models & Source](https://github.com/oofangoo/Meridian#downloads) |
| <a name="case-wukong"></a>**Wukong in the Browser (浏览器里的悟空)** · maoruibin001 | [Parts Exploded View](https://github.com/maoruibin001/wukong-web/blob/main/docs/assembly.jpg) · [Character Close-Up](https://github.com/maoruibin001/wukong-web/blob/main/docs/portrait.jpg) | Download `wukong.html` and open it on desktop: hit *Play* to watch 44 armor and body parts detach and reassemble, or switch to *Grip* to see all 14 finger joints wrap around the staff one by one. Built with Astra and ForgeAX as a procedural code model with a clay-shader toggle for checking armor and fur detail. [Offline Release](https://github.com/maoruibin001/wukong-web/releases/tag/v1.0.0) · [Source & Build](https://github.com/maoruibin001/wukong-web#build-from-source) |

<a name="film"></a>

## Code-Driven Film · 1 Case

| Project | Preview & Source | Highlights & Links |
| --- | --- | --- |
| <a name="case-xcm-ink"></a>**XCM Ink** · earthwalker17 | [Full Film (watch 01:14)](https://www.reddit.com/r/codex/comments/1ynkw6l/i_used_gpt63_astra_in_codex_to_make_a_chinese/) | As the character turns away, a second face emerges out of ink strokes within ten frames. Iterated over eight passes with Astra from an animation reference and rendered purely on CPU in Python into a 111-second ink-wash short; you can render shot U08 solo to study the turn. [Ten-Frame Turn Breakdown](https://github.com/earthwalker17/xcm-ink/blob/main/docs/v2/final.md#the-turn-in-ten-frames) · [Source & Single-Shot Render](https://github.com/earthwalker17/xcm-ink#build-the-film) |

<a name="research"></a>

## Agents & Math Research · 3 Cases

| Project | Preview & Source | Highlights & Links |
| --- | --- | --- |
| <a name="case-lightcone"></a>**LightCone** · swuk | [![LightCone · Replaying a second dawn by the lake](../demos/lightcone.webp)](../demos/lightcone.mp4)<br>[Replay Capture](../demos/lightcone.mp4) | Select *A new dawn* on the timeline to view the exact same lakeside morning from the shore and from above, then click *Back to live* to return to real time. A persistent 24/7 3D virtual world where Astra observes the scene every 30 minutes and directs weather shifts and wildlife behavior. [Enter World](https://edge2.uk/lc) · [Video Tour](https://www.youtube.com/watch?v=EDdFiuIpFbI) · [How It Runs](https://community.openai.com/t/i-gave-gpt-6-3-astra-a-persistent-3d-virtual-world-to-direct-24-7/1440420) |
| <a name="case-opensky"></a>**Opensky** · Saad Kamal | [![Opensky · Voice assistant fact-checking camera reviews](../demos/opensky.webp)](https://saadkamal.github.io/opensky/demo/shopping.mp4)<br>[33s Demo](https://saadkamal.github.io/opensky/demo/shopping.mp4) | Ask by voice for reviews of a pink camera—the desktop assistant opens the browser, digs up the reviews, and catches that the reviewer is actually talking about the white model. Both the cross-platform app and its test suite were written with Astra; v0.8.0 adds numbered UI overlays to verify click targets. [Captioned Demo](https://saadkamal.github.io/opensky/#demo) · [Source](https://github.com/saadkamal/opensky) · [Downloads](https://github.com/saadkamal/opensky/releases/tag/v0.8.0) |
| <a name="case-pullbacks"></a>**Motivic Cohomology Spectra & Pullbacks** · Doosung Park | [arXiv Preprint](https://arxiv.org/abs/2612.22165v1) | Studies compatibility of Elmanto–Morrow motivic cohomology spectra with pullbacks. Guided by the author, Astra produced the proof strategy for the main result (Theorem 1.1), which the author then reworked into the full paper (Section 4), accompanied by Lean formalization code for the positive-characteristic resolution-of-singularities prerequisite. [Theorem 1.1 & AI Note](https://arxiv.org/html/2612.22165v1#S1) · [Section 4 Proof](https://arxiv.org/html/2612.22165v1#S4) |

[Back to Gallery](../README.en.md#gallery) · [Continue to Extended Casebook (52 Cases)](cases-collection.en.md)
