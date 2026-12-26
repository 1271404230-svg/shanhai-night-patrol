# 山海夜巡：碎片原野 / Shanhai Night Patrol: Fragment Wilds

[![make.fun bounty](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/1271404230-svg/shanhai-night-patrol/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/1271404230-svg/shanhai-night-patrol/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000)
Built for the [make.fun "Make the best open world game" bounty](https://make.fun/bounty/best-open-world-game-20261224-0000).

一款原创 3D 开放世界小游戏，灵感来自中国古籍《山海经》。山海图碎裂，碎片散落在原野各处；你扮演夜巡人，穿过松林、镜湖和古村，找回 5 块发光的山海图碎片，击败 3 只讹火兽，最后点亮北边祭坛。九尾狐九灵在红门边等你接任务。

An original 3D open-world mini game inspired by the Chinese classic *Shanhaijing* (Classic of Mountains and Seas). The Shanhai Map has shattered across the wilds. As the night patrolman, cross pine forests, a mirror lake and an old village; recover 5 glowing map fragments, defeat 3 Ehuo beasts, and light the northern altar. The nine-tailed fox Jiuling waits by the red gate to give you the quest.

## 玩法 / Gameplay

1. 与九尾狐九灵对话接任务（按 E）。
2. 沿石灯笼路探索原野，找回 5 块山海图碎片（碎片有冲天光柱，靠近自动拾取）。
3. 用剑击败 3 只讹火兽（点击或按 F 攻击；敌人会巡逻、追击、攻击，头顶有血条）。
4. 碎片找齐、讹火兽清除后，去北边祭坛按 E 点亮，获胜。

1. Talk to Jiuling the nine-tailed fox (E) to accept the quest.
2. Follow the stone-lantern routes and recover 5 map fragments (each has a light pillar; walk into it to collect).
3. Defeat 3 Ehuo beasts with your sword (click or F; enemies patrol, chase and attack, with HP bars).
4. With all fragments recovered and beasts defeated, light the northern altar (E) to win.

## 操作 / Controls

- W A S D 移动 / move
- 鼠标转视角（点击画面锁定，Esc 释放）/ mouse look (click to lock, Esc to release)
- 点击 / F 攻击 / attack
- Shift 奔跑 / sprint
- 空格跳跃 / jump
- E 对话 / 使用 / talk & use
- M 放大地图 / enlarge map
- 手机：虚拟摇杆 + 攻击/跳跃/使用按钮 / touch joystick and buttons

## 开放世界要素对应 / Open-world elements

- **可穿越的开放世界 / traversable open world**：程序化地形与远山、松林/樱花林/竹林、镜湖与红桥、古村、博物馆地标、五层宝塔、朱红鸟居、北部祭坛，全部可步行到达，带碰撞。Procedural terrain and rim mountains, forests, a mirror lake with a red bridge, a village, a museum landmark, a five-storey pagoda, vermilion torii gates and the northern altar — all walkable, with collision.
- **角色 / character**：夜巡人（斗笠、长袍、背灯、剑，行走摆臂与挥剑动画）；NPC 九灵（九尾扇形展开、狐耳、灵火环绕）可对话。The night patrolman with walk/attack animation; Jiuling the nine-tailed fox NPC with dialogue.
- **地图 / map**：右上角小地图常驻，含路线、湖泊、地标、碎片/敌人/NPC/祭坛标记与玩家朝向箭头，按 M 放大。Always-on minimap with routes, lake, landmarks, objective markers and player heading; M enlarges it.
- **路线 / routes**：石灯笼路连接出生点、村庄、湖边、宝塔与祭坛，地面与小地图同步绘制。Stone-lantern routes link spawn, village, lake, pagoda and altar, drawn both on the ground and the minimap.
- **地标 / landmarks**：博物馆、五层宝塔、鸟居、红桥、祭坛作为导航参照。Museum, pagoda, torii gates, red bridge and altar as navigation landmarks.
- **任务 / quests**：任务链（对话 → 收集 5 碎片 → 击败 3 讹火兽 → 点亮祭坛），任务列表 HUD 实时勾选。Quest chain with a live checklist HUD.
- **敌人与战斗 / enemies & combat**：讹火兽 AI 巡逻/追击/攻击，玩家血量、受击红闪、死亡重生、缓慢回血。Enemy AI, player HP, hurt flash, respawn and regeneration.
- **收集品 / collectibles**：5 块发光旋转的山海图碎片，带光柱远处可见。5 glowing rotating fragments with light pillars.
- **昼夜循环 / day-night cycle**：完整一轮约 3 分钟，太阳/月亮、天空与雾色、星空、萤火虫随时间变化。Full cycle in about 3 minutes with sun/moon, sky and fog color shifts, stars and fireflies.

## 技术 / Tech

- 单文件 `game/index.html`（约 55KB），手写 WebGL 引擎（矩阵、着色器、雾效、昼夜光照、程序化几何全部内嵌），零外部引用、零网络请求、完全离线运行，无构建步骤，桌面 Chrome 打开即玩。音效为合成音，无音频文件。
- Single file `game/index.html` (~55KB), hand-written WebGL engine, zero external references or network requests, fully offline, no build step — open in desktop Chrome and play. Synthesised sound effects, no audio files.

## 截图 / Screenshots

`screenshots/01-cover.png` 开始界面（封面）· `02-explore-village.png` 白天探索古村与任务 HUD · `03-combat-dusk.png` 黄昏遭遇讹火兽 · `04-night-altar.png` 夜晚沿石灯笼路前往祭坛。截图由游戏真实渲染生成（本机无可用无头浏览器，用软件光栅化回放游戏自身的绘制调用与小地图绘制生成，未修图拼接）。

Screenshots are rendered from the game itself (software rasterization replaying the game's own draw calls and minimap drawing, as no headless browser was available; no retouching or compositing of external imagery).
