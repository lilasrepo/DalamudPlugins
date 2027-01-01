# lilas 的繁中服 Dalamud 插件

把國際版的 Dalamud 插件移植到**繁體中文版 FFXIV**，目前共 31 個。功能以原作者的版本為準，介面大多已翻譯成繁體中文。

適用環境：繁中服 7.20、Dalamud API 13。

[安裝](#安裝)｜[介面語言](#介面語言)｜[想做什麼就裝什麼](#想做什麼就裝什麼)｜[插件總覽](#插件總覽)｜[各插件說明](#各插件說明)｜[常見問題](#常見問題)｜[問題回報](#問題回報)

## 安裝

1. 在遊戲內輸入 `/xlsettings`，切到「實驗性功能」分頁。
2. 在「自訂插件存放庫」貼上下面的網址，按 **+**，再儲存。

   ```
   https://raw.githubusercontent.com/lilasrepo/DalamudPlugins/main/pluginmaster.json
   ```

3. 輸入 `/xlplugins` 開啟插件安裝器，搜尋插件名稱並安裝。

這裡的插件在安裝器中，名稱後面都有 `[TC api13]`。

## 介面語言

輸入 `/xlsettings`，把 Dalamud 的語言改成「繁體中文」，再重新載入插件，大多數插件就會顯示繁體中文。

- **要在插件自己的設定裡選語言**：AutoDuty 選「zh-TW」、AutoHook 選「zh-Hant」、Splatoon 選「ChineseTraditional」。
- **選「简体中文」也會顯示繁體中文**：這是刻意的。從沒選過語言的人，Dalamud 會把繁體中文版 Windows 當成簡體中文，以前很多插件因此顯示英文。想用簡體中文的話，Artisan、GatherBuddy Reborn、MappingTheRealm、PandorasBox、Saucy 可以在插件自己的設定裡選。

## 想做什麼就裝什麼

| 目的 | 要安裝的插件 |
|---|---|
| 自動跑副本 | [AutoDuty](#autoduty)、[Boss Mod](#boss-mod)、[vnavmesh](#vnavmesh)、[Wrath Combo](#wrath-combo) |
| 自動解任務 | [Questionable](#questionable)、[MappingTheRealm](#mappingtherealm)、[TextAdvance](#textadvance)、[Boss Mod](#boss-mod) |
| 自動採集 | [GatherBuddy Reborn](#gatherbuddy-reborn)、[Gather & Chill](#gather--chill)、[MappingTheRealm](#mappingtherealm) |
| 自動製作 | [Artisan](#artisan) |
| 老主顧交易 | [Satisfier](#satisfier)、[vnavmesh](#vnavmesh)、[Artisan](#artisan)、[Gather & Chill](#gather--chill) |
| 宇宙探索 | [Ice's Cosmic Exploration](#ices-cosmic-exploration)、[Artisan](#artisan)、[AutoHook](#autohook)、[vnavmesh](#vnavmesh) |
| 僱員自動化 | [AutoRetainer](#autoretainer) |
| 深層迷宮看陷阱 | [Palantir](#palantir) |

## 插件總覽

### 戰鬥與副本

| 插件 | 用途 | 主要指令 |
|---|---|---|
| [Boss Mod](#boss-mod) | 顯示首領機制提示、輔助走位，也能自動循環技能 | `/vbm` |
| [Wrath Combo](#wrath-combo) | 把連擊和互斥技能整合到一個按鍵，也支援自動循環 | `/wrath` |
| [AutoDuty](#autoduty) | 自動跑副本：自己尋路、戰鬥、打首領 | `/ad` |
| [Splatoon](#splatoon) | 在畫面上畫自訂的標記、範圍和文字 | `/splatoon` |
| [Palantir](#palantir) | 在深層迷宮顯示陷阱、寶箱、埋藏的寶藏和敵人索敵範圍 | `/palantir` |
| [Palace Pal](#palace-pal) | 已停止更新，請改用 Palantir。在深層迷宮顯示陷阱和埋藏寶藏可能的位置 | `/pal` |
| [Orbwalker](#orbwalker) | 詠唱時鎖住移動，避免中斷施法 | `/orbwalker` |
| [NoClippy](#noclippy) | 降低延遲對插入能力技的影響 | `/noclippy` |

### 任務與移動

| 插件 | 用途 | 主要指令 |
|---|---|---|
| [Questionable](#questionable) | 自動解任務：走到任務點並完成步驟 | `/qst` |
| [MappingTheRealm](#mappingtherealm) | 規劃路線並自動移動，Questionable 需要它 | `/mtr` |
| [TextAdvance](#textadvance) | 自動推進對話、接交任務、跳過過場動畫 | `/at` |
| [SkipCutscene](#skipcutscene) | 跳過隨機任務「主線任務」的過場動畫 | `/sc` |
| [vnavmesh](#vnavmesh) | 已停止更新，請改用 MappingTheRealm。自動尋路並避開障礙 | `/vnav` |
| [Lifestream](#lifestream) | 快速前往其他伺服器、都市傳送網、市場或房屋 | `/li` |

### 製作、採集與僱員

| 插件 | 用途 | 主要指令 |
|---|---|---|
| [Artisan](#artisan) | 自動製作，支援製作清單與半成品 | `/artisan` |
| [GatherBuddy Reborn](#gatherbuddy-reborn) | 查採集點和魚的位置、時間、天氣，並可自動採集 | `/gbr` |
| [Gather & Chill](#gather--chill) | 依清單自動採集，適合採掘師與園藝師 | `/gatherchill` |
| [Satisfier](#satisfier) | 自動完成老主顧交易 | `/vsatisfy` |
| [AutoHook](#autohook) | 釣魚時自動提鉤，可依魚餌和魚種設定 | `/autohook` |
| [Ice's Cosmic Exploration](#ices-cosmic-exploration) | 自動循環宇宙探索的任務 | `/ice` |
| [AutoRetainer](#autoretainer) | 自動收取並重派僱員探險，支援多角色輪流 | `/ays` |

### 裝備與市場

| 插件 | 用途 | 主要指令 |
|---|---|---|
| [Gearsetter](#gearsetter) | 已停止更新，請改用 Stylist。瀏覽各職業裝備，並列出可以升級的部位 | `/gup` |
| [Stylist](#stylist) | 一個指令把套裝更新成最佳裝備 | `/stylist` |
| [Price Insight](#price-insight) | 滑鼠移到物品上就顯示市場價格 | `/priceinsight` |

### 便利功能與其他

| 插件 | 用途 | 主要指令 |
|---|---|---|
| [Pandora's Box](#pandoras-box) | 便利功能合集：自動衝刺、開寶箱、背包搜尋等 | `/pandora` |
| [CBT](#cbt) | 小功能合集：FATE 工具、點擊移動、自動排隊、多開管理等 | `/cbt` |
| [YesAlready](#yesalready) | 自動按掉你指定的確認視窗 | `/yesalready` |
| [Something Need Doing](#something-need-doing) | 執行加強版巨集與 Lua 腳本 | `/snd` |
| [Saucy](#saucy) | 自動玩金碟遊樂園的小遊戲 | `/saucy` |
| [NotificationMaster](#notificationmaster) | 遊戲在背景時發出通知，例如排到副本 | `/pnotify` |
| [AntiAfkKick](#antiafkkick) | 避免因長時間未操作而被踢出遊戲 | 不需要 |

## 各插件說明

這裡只列重點，完整指令請看各插件的「說明與指令」連結。

### Boss Mod

顯示首領戰的機制提示與安全位置，並提供自動循環與自動走位。AutoDuty 等自動化插件會用它來處理戰鬥。

- **開始使用**：輸入 `/vbm` 開啟設定。要用自動循環時，輸入 `/vbm ar` 開啟循環視窗並選擇預設。
- **連結**：[說明與指令](https://github.com/lilasrepo/ffxiv_bossmod#readme)｜[下載](https://github.com/lilasrepo/ffxiv_bossmod/releases/latest)｜[原始 repo](https://github.com/awgil/ffxiv_bossmod)｜作者：veyn

### Wrath Combo

把整套連擊和不會同時使用的技能整合到一個按鍵，並提供 PvE／PvP 功能與自動循環（Auto-Rotation）。

- **開始使用**：輸入 `/wrath` 開啟視窗，選擇職業後勾選要用的功能。
- **可以搭配**：[Orbwalker](#orbwalker)（自動循環時，詠唱中停止移動）
- **連結**：[說明與指令](https://github.com/lilasrepo/WrathCombo#readme)｜[下載](https://github.com/lilasrepo/WrathCombo/releases/latest)｜[原始 repo](https://github.com/PunishXIV/WrathCombo)｜作者：Team Wrath

### AutoDuty

自動完成副本，支援親信戰友、任務輔助、冒險者分隊、多變迷宮與一般副本。

- **開始使用**：先裝好需要搭配的插件，再輸入 `/ad` 開啟視窗，選擇副本後開始。
- **需要搭配**：[Boss Mod](#boss-mod)（處理首領機制）；[vnavmesh](#vnavmesh)（自動尋路）；[Wrath Combo](https://github.com/lilasrepo/WrathCombo) 或 Boss Mod 內建的自動循環（自動施放技能，擇一即可）
- **繁中版差異**：「執行時停用 3D 渲染」選項沒有作用。介面語言要在插件自己的設定裡選，不會跟著 Dalamud 切換：選「zh-TW」。
- **連結**：[說明與指令](https://github.com/lilasrepo/AutoDuty#readme)｜[下載](https://github.com/lilasrepo/AutoDuty/releases/latest)｜[原始 repo](https://github.com/erdelf/AutoDuty)｜作者：Herculezz、erdelf

### Splatoon

在遊戲畫面上繪製自訂的標記、範圍與文字，讓重要的物件和機制更容易看清楚。

- **開始使用**：輸入 `/splatoon` 開啟設定，自己建立標記，或匯入現成的標記。插件本身不附帶任何標記。
- **繁中版差異**：介面語言要在插件自己的設定裡選，不會跟著 Dalamud 切換：選「ChineseTraditional」。
- **連結**：[說明與指令](https://github.com/lilasrepo/Splatoon#readme)｜[下載](https://github.com/lilasrepo/Splatoon/releases/latest)｜[原始 repo](https://github.com/PunishXIV/Splatoon)｜作者：NightmareXIV

### Palantir

Palace Pal 的後繼插件。利用玩家共同回報的資料，在深層迷宮標出已知的陷阱與埋藏的寶藏，也能顯示寶箱、傳送裝置、敵人的索敵範圍與小地圖。

- **開始使用**：輸入 `/palantir` 開啟視窗並按下「連線」，進入深層迷宮後就會顯示標記。想要自動連線，可以在設定中勾選「啟動時自動連線」。
- **注意**：連線後，你在深層迷宮發現的陷阱和寶藏位置會上傳到 Palantir 伺服器，和其他玩家共用。不連線時只會顯示本機已有的標記。
- **連結**：[說明與指令](https://github.com/lilasrepo/Palantir#readme)｜[下載](https://github.com/lilasrepo/Palantir/releases/latest)｜[原始 repo](https://github.com/PunishXIV/Palantir)｜作者：kawaii、Ice

### Palace Pal

在死者宮殿、天之御柱與正統優雷卡中，顯示陷阱與埋藏寶藏可能出現的位置。

- **開始使用**：先安裝 Splatoon，再輸入 `/pal` 開啟設定。進入深層迷宮後會自動顯示標記。
- **需要搭配**：[Splatoon](#splatoon)（在畫面上繪製標記）
- **注意**：已停止更新，API14 改版時會從這個存放庫移除，請改用 [Palantir](https://github.com/lilasrepo/Palantir)。
- **連結**：[說明與指令](https://github.com/lilasrepo/PalacePal#readme)｜[下載](https://github.com/lilasrepo/PalacePal/releases/latest)｜[原始 repo](https://github.com/PunishXIV/PalacePal)｜作者：Liza Carvelli

### Orbwalker

詠唱時鎖定角色移動，讓施法職業不會因為太早移動而中斷，並在可以滑步的時間點放開。

- **開始使用**：輸入 `/orbwalker` 開啟設定並啟用。
- **連結**：[說明與指令](https://github.com/lilasrepo/Orbwalker#readme)｜[下載](https://github.com/lilasrepo/Orbwalker/releases/latest)｜[原始 repo](https://github.com/PunishXIV/Orbwalker)｜作者：kawaii、NightmareXIV、Wah

### NoClippy

降低網路延遲對部分遊戲機制的影響，例如插入能力技。可取代 XivAlexander，也可以一起使用。

- **開始使用**：輸入 `/noclippy` 開啟設定。
- **連結**：[說明與指令](https://github.com/lilasrepo/NoClippy#readme)｜[下載](https://github.com/lilasrepo/NoClippy/releases/latest)｜[原始 repo](https://github.com/UnknownX7/NoClippy)｜作者：UnknownX

### Questionable

盡可能自動完成任務：自動走到任務地點，並完成過程中的步驟。並不是每個任務都支援。

- **開始使用**：先裝好需要搭配的插件，再輸入 `/qst` 開啟視窗並按下開始。
- **需要搭配**：[MappingTheRealm](#mappingtherealm)（自動移動，取代以前的 vnavmesh）；[TextAdvance](#textadvance)（自動推進對話與接交任務）；[Boss Mod](#boss-mod)（戰鬥與首領機制）
- **可以搭配**：[Wrath Combo](#wrath-combo)（戰鬥時改用它的技能循環）；[AutoDuty](#autoduty)（任務需要的副本）；[Artisan](#artisan)（需要製作的任務）；[Gather & Chill](#gather--chill)（需要採集的任務）；[Satisfier](#satisfier)（老主顧交易）；[Lifestream](#lifestream)（完成後回家、切換角色）；[AutoRetainer](#autoretainer)（多個角色輪流解任務）；[Stylist](#stylist)（自動換上更好的裝備）；[NotificationMaster](#notificationmaster)（在遊戲外顯示通知）
- **繁中版差異**：釣魚任務和自動購買任務物品需要的插件沒有繁中版，這些步驟要自己完成。
- **連結**：[說明與指令](https://github.com/lilasrepo/Questionable#readme)｜[下載](https://github.com/lilasrepo/Questionable/releases/latest)｜[原始 repo](https://github.com/PunishXIV/Questionable)｜作者：liza、qstxiv 與眾多貢獻者

### MappingTheRealm

規劃路線並自動移動角色，支援步行、飛行，以及前往其他區域。Questionable 用它來移動。

- **開始使用**：安裝後依畫面完成首次設定，之後輸入 `/mtr` 開啟視窗。第一次進入某個區域時要先建立導航資料，請稍等一下。
- **注意**：AutoDuty、Ice's Cosmic Exploration 等其他插件仍然需要 vnavmesh，兩個可以同時安裝。
- **繁中版差異**：跨界傳送、未探索地圖區域和宇宙探索的傳送網等功能無法使用。
- **連結**：[說明與指令](https://github.com/lilasrepo/MappingTheRealm#readme)｜[下載](https://github.com/lilasrepo/MappingTheRealm/releases/latest)｜[原始 repo](https://github.com/PunishXIV/MappingTheRealm)｜作者：Knightmore

### TextAdvance

加快任務進度：自動推進對話、接受與完成任務，並確認跳過過場動畫。

- **開始使用**：輸入 `/at` 開啟或關閉功能，輸入 `/at c` 開啟設定。
- **可以搭配**：[vnavmesh](#vnavmesh)（`/at mtq` 等自動移動功能）
- **連結**：[說明與指令](https://github.com/lilasrepo/TextAdvance#readme)｜[下載](https://github.com/lilasrepo/TextAdvance/releases/latest)｜[原始 repo](https://github.com/NightmareXIV/TextAdvance)｜作者：NightmareXIV

### SkipCutscene

跳過隨機任務「主線任務」中原本不能跳過的過場動畫。

- **開始使用**：安裝後就會生效。輸入 `/sc` 可以切換啟用或停用。
- **連結**：[說明與指令](https://github.com/lilasrepo/SkipCutscene#readme)｜[下載](https://github.com/lilasrepo/SkipCutscene/releases/latest)｜[原始 repo](https://github.com/KangasZ/SkipCutscene)｜作者：KangasZ

### vnavmesh

自動移動角色並避開障礙物。多數人安裝它，是因為 AutoDuty、Ice's Cosmic Exploration 等插件需要它來尋路。

- **開始使用**：安裝後不需要設定，其他插件會自動使用它。第一次進入某個區域時要先建立導航資料，請稍等一下。
- **注意**：已停止更新，API14 改版時會從這個存放庫移除，請改用 [MappingTheRealm](https://github.com/lilasrepo/MappingTheRealm)。如果你使用 Ice's Cosmic Exploration，或 Boss Mod 的自動障礙地圖，請先保留 vnavmesh。
- **連結**：[說明與指令](https://github.com/lilasrepo/ffxiv_navmesh#readme)｜[下載](https://github.com/lilasrepo/ffxiv_navmesh/releases/latest)｜[原始 repo](https://github.com/awgil/ffxiv_navmesh)｜作者：veyn

### Lifestream

加快都市傳送網移動與跨界傳送，一個指令就能前往其他伺服器、市場布告板或房屋。

- **開始使用**：輸入 `/li 伺服器名稱` 就會前往該伺服器。輸入 `/lifestream` 可開啟設定，「說明」分頁有完整指令。
- **可以搭配**：[vnavmesh](#vnavmesh)（自訂別名中的自動走路步驟）
- **連結**：[說明與指令](https://github.com/lilasrepo/Lifestream#readme)｜[下載](https://github.com/lilasrepo/Lifestream/releases/latest)｜[原始 repo](https://github.com/NightmareXIV/Lifestream)｜作者：NightmareXIV

### Artisan

功能齊全的製作插件，可以自動計算並執行製作手法，也能依清單大量製作。

- **開始使用**：輸入 `/artisan` 開啟視窗，或打開製作筆記後使用旁邊出現的選項。
- **繁中版差異**：國際版嵌在遊戲原生視窗裡的部分按鈕與高亮效果無法使用，請改從 Artisan 自己的視窗操作。
- **連結**：[說明與指令](https://github.com/lilasrepo/Artisan#readme)｜[下載](https://github.com/lilasrepo/Artisan/releases/latest)｜[原始 repo](https://github.com/PunishXIV/Artisan)｜作者：Taurenkey

### GatherBuddy Reborn

依物品名稱尋找採集點與魚類，追蹤出現時間與天氣，也能依清單自動採集。

- **開始使用**：輸入 `/gbr` 開啟視窗。要自動採集時，先建立自動採集清單，再啟用自動採集。
- **可以搭配**：[MappingTheRealm](#mappingtherealm)（自動採集時的移動，和 vnavmesh 擇一；兩個都安裝時預設用這個）；[vnavmesh](#vnavmesh)（自動採集時的移動，和 MappingTheRealm 擇一）
- **注意**：不能和原版 GatherBuddy 一起使用，安裝前請先移除原版。
- **連結**：[說明與指令](https://github.com/lilasrepo/GatherBuddyReborn#readme)｜[下載](https://github.com/lilasrepo/GatherBuddyReborn/releases/latest)｜[原始 repo](https://github.com/FFXIV-CombatReborn/GatherBuddyReborn)｜作者：The Combat Reborn Team（原始 GatherBuddy 作者為 Ottermandias）

### Gather & Chill

依清單自動前往採集點採集物品，適合採掘師與園藝師。Questionable 和 Satisfier 用它來採集需要的物品。

- **開始使用**：輸入 `/gatherchill` 開啟視窗，把物品加入清單後輸入 `/gatherchill start`。
- **需要搭配**：[MappingTheRealm](#mappingtherealm)（自動移動，也可以改用 vnavmesh）
- **可以搭配**：[vnavmesh](#vnavmesh)（沒有 MappingTheRealm 時用來移動）；[Artisan](#artisan)（接收製作清單需要的素材）；[Stylist](#stylist)（練級時自動換裝備）
- **連結**：[說明與指令](https://github.com/lilasrepo/Gather-Chill#readme)｜[下載](https://github.com/lilasrepo/Gather-Chill/releases/latest)｜[原始 repo](https://github.com/LeontopodiumNivale14/Gather-Chill)｜作者：Ice

### Satisfier

自動完成老主顧交易（Satisfy）：購買素材、製作或採集，再帶你去交貨。

- **開始使用**：輸入 `/vsatisfy` 開啟視窗，選擇要交易的老主顧與方式。
- **需要搭配**：[vnavmesh](#vnavmesh)（自動移動）
- **可以搭配**：[Artisan](#artisan)（製作類交貨時需要）；[Gather & Chill](#gather--chill)（採集類交貨時需要）
- **注意**：釣魚要自己來，可以搭配 AutoHook。這個插件在安裝器中原本顯示為 vsatisfy，指令沒有改變。
- **連結**：[說明與指令](https://github.com/lilasrepo/ffxiv_satisfy#readme)｜[下載](https://github.com/lilasrepo/ffxiv_satisfy/releases/latest)｜[原始 repo](https://github.com/awgil/ffxiv_satisfy)｜作者：veyn

### AutoHook

釣魚時自動提鉤，可以依魚餌、魚種和咬鉤強度設定不同的做法。

- **開始使用**：輸入 `/autohook` 開啟設定，建立或匯入預設後開始釣魚。
- **繁中版差異**：介面語言要在插件自己的設定裡選，不會跟著 Dalamud 切換：選「zh-Hant」。
- **連結**：[說明與指令](https://github.com/lilasrepo/AutoHook#readme)｜[下載](https://github.com/lilasrepo/AutoHook/releases/latest)｜[原始 repo](https://github.com/PunishXIV/AutoHook)｜作者：Det

### Ice's Cosmic Exploration

自動循環宇宙探索的任務：重選任務、接取、移動、製作或採集、達到指定評價後交件，再接下一個。

- **開始使用**：輸入 `/ice` 開啟視窗，勾選要做的任務後開始。插件內的說明視窗會列出每種任務需要哪些插件。
- **需要搭配**：[Artisan](#artisan)（製作任務）；[AutoHook](#autohook)（釣魚任務）；[vnavmesh](#vnavmesh)（採集任務與移動）
- **繁中版差異**：繁中服目前只有第一顆星球「渴望灣」（Sinus Ardorum），其他星球的介面會是空白。
- **連結**：[說明與指令](https://github.com/lilasrepo/Ices-Cosmic-Exploration#readme)｜[下載](https://github.com/lilasrepo/Ices-Cosmic-Exploration/releases/latest)｜[原始 repo](https://github.com/LeontopodiumNivale14/Ices-Cosmic-Exploration)｜作者：Ice（LeontopodiumNivale14）

### AutoRetainer

自動收取僱員的探險成果並重新派遣，也可以在多個角色之間自動輪流處理。

- **開始使用**：輸入 `/ays` 開啟視窗並啟用，再到傳喚鈴旁使用。
- **繁中版差異**：自動把裝備存入收藏櫃的功能無法使用。
- **連結**：[說明與指令](https://github.com/lilasrepo/AutoRetainer#readme)｜[下載](https://github.com/lilasrepo/AutoRetainer/releases/latest)｜[原始 repo](https://github.com/PunishXIV/AutoRetainer)｜作者：NightmareXIV、kawaii

### Gearsetter

瀏覽各職業可以使用的所有裝備，並檢查身上和背包裡有沒有更好的裝備。只會列出建議，不會改動套裝。

- **開始使用**：輸入 `/gup` 檢查所有套裝，結果會顯示在聊天視窗。
- **注意**：已停止更新，API14 改版時會從這個存放庫移除，請改用 [Stylist](https://github.com/lilasrepo/Stylist)。Stylist 會直接修改你的套裝。
- **連結**：[說明與指令](https://github.com/lilasrepo/Gearsetter#readme)｜[下載](https://github.com/lilasrepo/Gearsetter/releases/latest)｜[原始 repo](https://github.com/VeraNala/Gearsetter)｜作者：Liza Carvelli

### Stylist

檢查套裝有沒有可以升級的裝備，並以一個指令完成更新。它會直接修改你的套裝。

- **開始使用**：輸入 `/stylist` 開啟設定，確認後用 `/stylist all` 更新全部套裝。
- **連結**：[說明與指令](https://github.com/lilasrepo/Stylist#readme)｜[下載](https://github.com/lilasrepo/Stylist/releases/latest)｜[原始 repo](https://github.com/NightmareXIV/Stylist)｜作者：NightmareXIV

### Price Insight

滑鼠移到物品上時，在說明底部顯示 NQ／HQ 的市場布告板價格與最近一次成交紀錄。

- **開始使用**：安裝後把滑鼠移到物品上就會顯示。輸入 `/priceinsight` 可以調整顯示內容。
- **連結**：[說明與指令](https://github.com/lilasrepo/ffxiv-priceinsight#readme)｜[下載](https://github.com/lilasrepo/ffxiv-priceinsight/releases/latest)｜[原始 repo](https://github.com/Kouzukii/ffxiv-priceinsight)｜作者：Kouzukii

### Pandora's Box

大量便利功能的合集，每一項都可以單獨開關。

- **開始使用**：輸入 `/pandora` 開啟視窗，勾選想用的功能。
- **注意**：部分功能附帶自己的指令，要先在視窗中啟用該功能才能使用。
- **連結**：[說明與指令](https://github.com/lilasrepo/PandorasBox#readme)｜[下載](https://github.com/lilasrepo/PandorasBox/releases/latest)｜[原始 repo](https://github.com/PunishXIV/PandorasBox)｜作者：Taurenkey

### CBT

Croizat's Bundle of Tweaks，專門自動化各種瑣碎小事的功能合集，每一項都可以單獨開關。在插件清單中的內部名稱是 Automaton。

- **開始使用**：輸入 `/cbt` 開啟視窗，勾選想用的功能。
- **注意**：除了 `/cbt`，其他指令都要先在視窗中啟用對應的功能才能使用。
- **繁中版差異**：沒有「自動重新登入」功能，也不能用 `/norender` 關閉 3D 渲染。「即時更換介面主題」不會立即套用。
- **連結**：[說明與指令](https://github.com/lilasrepo/ffxiv-bundleoftweaks#readme)｜[下載](https://github.com/lilasrepo/ffxiv-bundleoftweaks/releases/latest)｜[原始 repo](https://github.com/Jaksuhn/ffxiv-bundleoftweaks)｜作者：croizat

### YesAlready

在你指定的對話框自動按「是」，也內建處理分解、精選等類似視窗的模組。

- **開始使用**：輸入 `/yesalready` 開啟視窗，加入想自動確認的對話框文字。
- **繁中版差異**：沒有「自動放入並確認魔晶石合成」功能。園圃的自動施肥沒有作用，自動選擇土壤與種子可以正常使用。
- **連結**：[說明與指令](https://github.com/lilasrepo/YesAlready#readme)｜[下載](https://github.com/lilasrepo/YesAlready/releases/latest)｜[原始 repo](https://github.com/PunishXIV/YesAlready)｜作者：daemitus、croizat

### Something Need Doing

儲存並執行加強版巨集與 Lua 腳本，可以呼叫其他插件，做出複雜的自動化流程。

- **開始使用**：輸入 `/snd` 開啟視窗，新增或匯入巨集後執行。
- **注意**：匯入別人的腳本前，請先確認來源與內容。
- **連結**：[說明與指令](https://github.com/lilasrepo/SomethingNeedDoing#readme)｜[下載](https://github.com/lilasrepo/SomethingNeedDoing/releases/latest)｜[原始 repo](https://github.com/Jaksuhn/SomethingNeedDoing)｜作者：daemitus、croizat

### Saucy

自動進行金碟遊樂園的遊戲，幫你累積金碟幣。

- **開始使用**：輸入 `/saucy` 開啟視窗，選擇遊戲並啟用。
- **可以搭配**：[MappingTheRealm](#mappingtherealm)（自動移動，取代以前的 vnavmesh）；[Boss Mod](#boss-mod)（「必中一閃快刀斬魔」自動閃避）；[Questionable](#questionable)（解九宮幻卡 NPC 的前置任務）；[AutoRetainer](#autoretainer)（空檔時處理雇員）
- **連結**：[說明與指令](https://github.com/lilasrepo/Saucy#readme)｜[下載](https://github.com/lilasrepo/Saucy/releases/latest)｜[原始 repo](https://github.com/PunishXIV/Saucy)｜作者：Taurenkey、Kagekazu

### NotificationMaster

遊戲縮到最小或在背景時，發生指定的事件就通知你。

- **開始使用**：輸入 `/pnotify` 開啟設定，勾選要通知的事件。
- **連結**：[說明與指令](https://github.com/lilasrepo/NotificationMaster#readme)｜[下載](https://github.com/lilasrepo/NotificationMaster/releases/latest)｜[原始 repo](https://github.com/NightmareXIV/NotificationMaster)｜作者：NightmareXIV

### AntiAfkKick

避免因長時間未操作而被踢出遊戲。

- **開始使用**：安裝並啟用即可，不需要任何設定。
- **連結**：[說明與指令](https://github.com/lilasrepo/AntiAfkKick#readme)｜[下載](https://github.com/lilasrepo/AntiAfkKick/releases/latest)｜[原始 repo](https://github.com/NightmareXIV/AntiAfkKick)｜作者：NightmareXIV

## 常見問題

### 安裝器裡找不到插件

先確認網址已經儲存，而且旁邊的啟用選項有勾選。如果還是沒有，請確認你的 Dalamud 是 API 13；版本不同時，安裝器不會顯示這些插件。

### 介面是英文，或選了簡體卻顯示繁體

請看上面的[介面語言](#介面語言)。

### 中文字缺字，或字形像簡體

輸入 `/xlsettings`，把預設字型改成系統字型「Microsoft JhengHei UI」（微軟正黑體）。

### 國際版有的內容，這裡沒有

繁中服目前是 7.20，之後版本才加入的職業、副本和功能，在繁中服更新之前都無法使用。

### 版本號怎麼看

前面幾碼和國際版相同，最後一碼是「國際版最後一碼 × 100 + 繁中版修訂序號」。

| 繁中版 | 對應的國際版 | 說明 |
|---|---|---|
| `2.1.0.1101` | `2.1.0.11` | 第一個繁中版 |
| `2.1.0.1102` | `2.1.0.11` | 同一個國際版，繁中版多修了一次 |
| `1.15.4.8` | `1.15.4.0` | 國際版最後一碼是 0，所以只看得到修訂序號 |
| `15.701` | `15.7` | 只有兩碼的版本也一樣 |

2026-12-23 以前，第一個繁中版的序號從 `00` 開始，之後改為從 `01` 開始。還沒有新內容的插件會保留舊格式，下次更新時才會換成新規則。

## 問題回報

請到[這裡的 Issues](https://github.com/lilasrepo/DalamudPlugins/issues) 回報，並附上插件名稱、版本號和操作步驟。**繁中版的問題請不要回報給原作者。**

## 授權與聲明

- 這些是非官方的移植版。插件的功能與設計都來自原作者，著作權屬於原作者，授權依各插件的原始 repo 為準。
- 使用第三方插件可能違反遊戲規範，請自行評估並承擔風險。
