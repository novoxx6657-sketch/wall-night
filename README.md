# 墙外长夜 / Wall Night

[中文](#中文) | [English](#english)

## 中文

《墙外长夜》是一款单机城墙防守游戏，融合肉鸽式远征玩法。游戏免费，支持 Windows，提供中文与英文界面，可在主页右上角切换。当前版本：2.9.1。

入夜之后，僵尸向墙根聚拢，踩踏同伴的身体层层攀升。部署士兵、修建工事，在天亮之前守住城墙。

![标题画面](docs/title_zh.jpg)

### 下载与安装

1. 前往[下载页](https://github.com/novoxx6657-sketch/wall-night/releases/latest)，下载 `wall-night-windows.zip`。
2. 解压至任意文件夹，运行“墙外长夜.exe”。`.exe` 与 `.pck` 两个文件须位于同一文件夹。

游戏未购买代码签名证书，首次运行时 Windows 可能提示“未知发布者”。选择“更多信息”，再选择“仍要运行”即可启动。

### 游戏模式

#### 闯关

共 200 关，分为 20 章，从郊外、港口、工厂一直到矿坑与公墓，各章拥有不同的场景与规则。

- 每一关设有一项任务，首次完成可获得奖励
- 第二章起，三星通关的关卡开放突袭，附加两条固定规则后可再次挑战
- 各章累计的星数可兑换章节星章奖励
- 另有 18 次外勤行动

![闯关：工厂 3-5](docs/stage_zh.jpg)

#### 无尽

从 12 个流派中选择一个开始，每波结束后选择强化卡，应对不断增强的尸潮。

- 每 25 波出现一位霸主，击败后从三件战利品中选择一件，战利品共 10 种
- 设有 15 座里程碑

![无尽：第 36 波](docs/endless_zh.jpg)

#### 作战室

五种短局模式，所得奖章可为其他模式提供加成。

| 模式 | 说明 |
| --- | --- |
| 今夜值班 | 规则每日更换，战斗中途再更换一次 |
| 临时征召 | 仅可使用缆车运来的士兵，同一兵种可提升星级 |
| 沙盘推演 | 指挥僵尸进攻城墙，共 15 座 |
| 首领车轮战 | 共 5 级，击败首领可获得其战利品 |
| 营救行动 | 掩护幸存者撤回城内 |

![作战室](docs/war_zh.jpg)

![临时征召](docs/draft_zh.jpg)

![首领车轮战](docs/rush_zh.jpg)

#### 远征

共五幕。在随机生成的地图上规划路线，管理步数、弹壳与希望，沿途招募士兵并收集遗物。

- 28 支分队，各具独立特性
- 300 名远征专属兵种，分为五类职业、六个品级，携带一至三个技能
- 276 件遗物、95 个奇遇、40 种地点、9 种雾区
- 16 级危机，逐级增加规则
- 11 个结局，部分结局需满足特定条件方可开启
- 使用相同的种子数字，可获得相同的地图

首次进入时可选择新手教学。

![远征地图](docs/map_zh.jpg)

### 士兵与工事

- 112 种常规兵种，分为射手、爆破、术师、近战、支援五类职业，可升级、注射药剂并选择专精
- 常规与远征专属兵种共 412 种，各有独立的攻击、待机与移动动作
- 11 种工事与 9 个技能；城墙上的守夜炮可手动操作，也可开启自动瞄准
- 研发中心、训练场与武器工坊
- 图鉴收录僵尸与首领，并标明各项能力评级
- 210 项成就，分为铜、银、金、铂金四级

### 按键

| 按键 | 作用 |
| --- | --- |
| 1–9 | 释放技能 |
| 空格 | 释放大招；不使用大招的模式中为暂停 |
| Q W E R T | 选择工事 |
| Y | 升级工事 |
| G | 开关自动瞄准 |
| N | 敲锣 |
| P | 暂停 |
| M / F | 静音 / 全屏 |
| Esc | 返回上一级，或打开暂停菜单 |

### 自动更新

游戏启动时自动检查新版本，确认后下载并安装，存档予以保留。1.5 及更早版本不支持自动更新，需重新下载。各版本的更新内容见[更新公告](https://github.com/novoxx6657-sketch/wall-night/releases)。

### 版本说明

| 文件 | 说明 |
| --- | --- |
| `wall-night-windows.zip` | 正式版 |
| `wall-night-admin.zip` | 管理员版，包含测试用资源开关，存档与正式版相互独立 |

### 问题反馈

请在 [Issues](https://github.com/novoxx6657-sketch/wall-night/issues) 中提交，并附上截图与版本号。版本号显示于主页右上角。

### 开发环境

[Godot](https://godotengine.org) 4.8

## English

Wall Night is a single-player wall-defense game with roguelike expeditions. It is free, runs on Windows, and can be played in Chinese or English. Switch languages at the top right of the home page. Current version: 2.9.1.

After dark, zombies gather at the foot of the wall and climb over one another to reach the top. Post soldiers and build fortifications to hold the wall until dawn.

![Home page](docs/title_en.jpg)

### Download and install

1. Download `wall-night-windows.zip` from the [releases page](https://github.com/novoxx6657-sketch/wall-night/releases/latest).
2. Extract it to any folder and run `墙外长夜.exe`. Keep the `.exe` and `.pck` files in the same folder.

The game has no code-signing certificate, so Windows may show an "Unknown publisher" warning on first launch. Select "More info", then "Run anyway".

### Game modes

#### Stages

There are 200 stages in 20 chapters, from the Outskirts, Harbor and Factory to the Mine and Cemetery. Each chapter has its own setting and rules.

- Every stage has a task that gives a reward the first time it is completed
- From the second chapter, stages cleared with three stars can be replayed as Raids with two fixed rules
- Stars earned in a chapter unlock chapter rewards
- There are also 18 field missions

![Stages: Factory 3-5](docs/stage_en.jpg)

#### Endless

Start with one of 12 schools, then choose an upgrade card after each wave as the horde grows stronger.

- An Overlord appears every 25 waves; defeat it to choose one of three spoils, from 10 kinds in all
- There are 15 milestones to reach

![Endless: wave 35](docs/endless_en.jpg)

#### War Room

Five short modes. The badges they award give bonuses in other modes.

| Mode | Description |
| --- | --- |
| Night Watch | The rules change every day, and once more halfway through the battle |
| Emergency Draft | Only soldiers brought by the cable car can be used, and copies raise their stars |
| War Table | Command the zombies and attack 15 walls |
| Boss Rush | Five levels; each boss defeated leaves a trophy to use |
| Rescue Operation | Cover the survivors falling back to the city |

![War Room](docs/war_en.jpg)

![Emergency Draft](docs/draft_en.jpg)

![Boss Rush](docs/rush_en.jpg)

#### Expedition

Plan a route across five acts on randomly generated maps. Manage steps, shells and hope while recruiting soldiers and collecting relics.

- 28 squads, each with its own traits
- 300 soldiers found only in the Expedition, in five classes and six ranks, each with one to three skills
- 276 relics, 95 encounters, 40 kinds of places and 9 kinds of fog
- 16 Crisis levels, each adding a rule
- 11 endings, some of which must be unlocked
- The same seed always gives the same map

A tutorial is offered on the first expedition.

![Expedition map](docs/map_en.jpg)

### Soldiers and fortifications

- 112 regular soldiers in five classes: Shooter, Demolition, Caster, Melee and Support. They can be leveled up, given serums and specialized through masteries
- All 412 units, regular and Expedition-only, have their own attack, idle and movement animations
- 11 fortifications and 9 skills; the Night Cannon on the wall can be fired by hand or left on auto-aim
- An R&D Center, a Training Ground and an Armory
- A Codex of zombies and bosses with ability ratings
- 210 achievements in four tiers: bronze, silver, gold and platinum

### Controls

| Key | Action |
| --- | --- |
| 1–9 | Use skills |
| Space | Use the ultimate; pauses in modes without one |
| Q W E R T | Select fortifications |
| Y | Upgrade a fortification |
| G | Toggle auto-aim |
| N | Strike the gong |
| P | Pause |
| M / F | Mute / fullscreen |
| Esc | Go back, or open the pause menu |

### Automatic updates

The game checks for a new version at launch, then downloads and installs it once you confirm. Saves are kept. Version 1.5 and earlier cannot update automatically and must be downloaded again. Changes in each version are listed on the [releases page](https://github.com/novoxx6657-sketch/wall-night/releases) in Chinese, and in the game under News in both languages.

### Editions

| File | Description |
| --- | --- |
| `wall-night-windows.zip` | Standard edition |
| `wall-night-admin.zip` | Admin edition with resource switches for testing; its saves are separate from the standard edition |

### Feedback

Report problems in [Issues](https://github.com/novoxx6657-sketch/wall-night/issues) with a screenshot and the version number, shown at the top right of the home page.

### Built with

[Godot](https://godotengine.org) 4.8
