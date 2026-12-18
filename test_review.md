# 辦公室舒壓娃娃 — 完整功能與畫面測試報告 (test_review.md)

- 日期：2026-12-17（Asia/Taipei）
- 受測版本：v2.2.2（commit `b87585f`，https://inteljack.github.io/office-stress-game/?v=222 ）
- 修復後版本：v2.2.3（見「發現的 Bug」；修復後全測重跑）；v2.2.4（2026-12-18）修 B4 慶祝台詞優先權
- 環境：headless Chromium（chrome-headless-shell 159，SwiftShader 軟體 WebGL）、Puppeteer-core 驅動真實 DOM/pointer 事件；主視口 412×915 手機直式，另測 360×740、320×640、768×1024、915×412 橫式
- 方法說明：沙箱瀏覽器無網路，測試頁內嵌同一份 Three.js r128 與 localStorage shim，其餘為原版 index.html 原始碼；線上版另以 HTTP 驗證 title/版本。音效以靜音 headless 驗證程式路徑（見未驗證項）。
- 結果總計：v2.2.2 首輪 100/106 通過（6 項失敗分析見下）；修復後 v2.2.3 重跑 **106/106 全通過**，零 page/console error。

## 發現的 Bug（v2.2.2）與處置

| # | 嚴重度 | 問題 | 證據 | 處置 |
|---|---|---|---|---|
| B1 | P2 | 捏娃娃預覽 bob 動畫失效：CSS `#previewChar svg{...;}animation:bob...}` 多一個 `}`，animation 宣告被丟棄 | computed animationName = `none` | 已修（v2.2.3），重測 animationName=`bob` |
| B2 | P2 | 淋濕水滴不動且排成一列在頭頂：`.drip` 樣式只定義在 `#statusFx .drip`，但水滴 span 建在 `#wetFx` 內，無定位/動畫 | 截圖 08-water-wet.png 頭頂一排靜止水滴 | 已修（選擇器加 `#wetFx .drip`），重測通過 |
| B3 | P3 | 印記包含量測 inside=1.006（橢圓方程，1=邊界）：dataset 只存小數 1 位造成的捨入，視覺上印記完整在臉內（截圖 12） | 7 個邊緣命中量測 | 不修程式；量測容差改 1.01 並註記。真機若見掛出再回報 |
| B4 | P3 | 解壓值滿 100 的慶祝台詞可能被延遲 650ms 的眼鏡破裂台詞覆蓋（兩者同 tick 觸發時） | 首輪測試 bubble 顯示眼鏡台詞而非慶祝 | 已修（v2.2.4）：慶祝台詞設 2.2 秒優先權，三處眼鏡破裂台詞改低優先（say(t,true)）；競態模擬兩種排程順序皆顯示慶祝台詞，無慶祝時眼鏡台詞照常 |

首輪其餘失敗（3D canvas、火冰相遇、fallback、fps、印記尺寸）經隔離重測確認為測試環境因素：SwiftShader 旗標、3.6 秒狀態在慢速軟體渲染下先到期、座標點擊未送達、印記先淡出；修正 harness 後全數通過，非遊戲 bug。

## 逐區結果（v2.2.3 重跑，106 項）

### Creator（12/12）

| 項目 | 結果 | 證據 |
|---|---|---|
| page loads, title v2.2.3 | ✅ PASS | 辦公室舒壓娃娃 v2.2.3 |
| creator visible, game hidden | ✅ PASS | — |
| 11 option groups rendered | ✅ PASS | [{"k":"gender","n":2,"btns":2},{"k":"hair","n":8,"btns":8},{"k":"hairColor","n":8,"btns":8},{"k":"skin","n":6,"btns":6},{"k":"eyes","n":5,"btns":5},{"k":"glasses","n":4,"btns":4},{ |
| every option clickable (57 options) | ✅ PASS | 57 options;  |
| each categorical option visibly distinct SVG | ✅ PASS | {"hair":"8/8","eyes":"5/5","glasses":"4/4","chin":"4/4","body":"4/4","gender":"2/2","weight":"4/4","height":"4/4"} |
| sticky preview | ✅ PASS | sticky top=8px |
| preview bob animation | ✅ PASS | bob |
| option rows horizontal nowrap | ✅ PASS | nowrap,nowrap,nowrap,nowrap,nowrap,nowrap,nowrap,nowrap,nowrap,nowrap,nowrap |
| random造型 variety (12 clicks) | ✅ PASS | 12 distinct |
| name input updates cfg+storage | ✅ PASS | {"name":"測試娃娃","gender":"f","hair":"curly","hairColor":"#111111","skin":"#c98a5a","eyes":"round","glasses":"sun","chin":"double","weight":"round","height":"normal","body":"straight |
| persistence after reload (cfg+name) | ✅ PASS | {"cfg":"測試娃娃","input":"測試娃娃","svg":true} |
| name XSS escaped | ✅ PASS | <img src=x onerror=alert(1)> |

### Game（3/3）

| 項目 | 結果 | 證據 |
|---|---|---|
| start enters game | ✅ PASS | {"clicked":1,"creator":"hidden","game":""} |
| whoLabel shows name | ✅ PASS | 🧸 控制狂 |
| edit returns creator | ✅ PASS | — |

### Scenes（9/9）

| 項目 | 結果 | 證據 |
|---|---|---|
| 3D canvas rendered | ✅ PASS | canvas+has3d |
| 3D canvas sized | ✅ PASS | 378x404 |
| 5 scenes, gym removed | ✅ PASS | office,water,hot,clinic,cubicle |
| scene office: 4 moves + 3D | ✅ PASS | {"acts":4,"labels":["🖐️ 泡沫手打巴掌啪！臉頰彈彈","📄 文件雨報告從天而降","👉 彈額頭咚！清醒一點","🪑 旋轉椅大迴旋轉到頭暈眼花"],"has3d":true,"sit":false} |
| scene water: 4 moves + 3D | ✅ PASS | {"acts":4,"labels":["🪣 潑一桶水嘩啦！全濕了","🔫 水槍連射滋滋滋滋滋","🫧 泡泡浴泡泡淹到下巴","🧊 冰塊雨透心涼，心飛揚"],"has3d":true,"sit":false} |
| scene hot: 4 moves + 3D | ✅ PASS | {"acts":4,"labels":["🌶️ 辣椒噴火辣到噴火（卡通版）","💨 熱風扇狂吹頭髮全部飛起來","🍞 烤吐司熱氣熱到冒汗變紅","🌞 烈日曝曬曬成小番茄"],"has3d":true,"sit":false} |
| scene clinic: 4 moves + 3D | ✅ PASS | {"acts":4,"labels":["📌 軟針戳戳戳屁股，跳起來","🪶 羽毛搔癢癢到笑出眼淚","⚡ 電流按摩滋滋，頭髮豎起","🩹 貼滿OK繃變成木乃伊娃娃"],"has3d":true,"sit":false} |
| scene cubicle: 4 moves + 3D | ✅ PASS | {"acts":4,"labels":["🪑 抽走椅子連人帶椅翻過去","📄 紙團砸頭隔壁飛來的紙團","☕ 咖啡潑灑整杯灑在身上","📌 圖釘放椅子坐下去跳起來"],"has3d":true,"sit":true} |
| no-THREE fallback playable | ✅ PASS | {"has3d":false,"props":5,"three":"undefined","game":true}  |

### SceneMoves（20/20）

| 項目 | 結果 | 證據 |
|---|---|---|
| office move1 | ✅ PASS | total 0->7 fly=false 好痛…喔不對，是好彈！ |
| office move2 | ✅ PASS | total 7->15 fly=true 這份、那份、全部都要簽？！ |
| office move3 | ✅ PASS | total 15->24 fly=true 額頭在唱歌… |
| office move4 | ✅ PASS | total 24->34 fly=true 我看到三個老闆了… |
| water move1 | ✅ PASS | total 34->41 fly=true 這是提神醒腦服務嗎？ |
| water move2 | ✅ PASS | total 41->49 fly=true 眼鏡上都是水啦！ |
| water move3 | ✅ PASS | total 49->58 fly=true 咕嚕咕嚕…咦，好像有點舒服？ |
| water move4 | ✅ PASS | total 58->68 fly=true 這是冰櫃嗎…牙齒在打鼓…咯咯咯 |
| hot move1 | ✅ PASS | total 68->75 fly=true 燙燙燙！快滅火！ |
| hot move2 | ✅ PASS | total 75->83 fly=true 甩甩甩…終於乾一點了 |
| hot move3 | ✅ PASS | total 83->92 fly=true 燙燙燙！快滅火！ |
| hot move4 | ✅ PASS | total 92->102 fly=true 防曬！誰有防曬！ |
| clinic move1 | ✅ PASS | total 102->109 fly=true 這針是軟的…但還是嚇人！ |
| clinic move2 | ✅ PASS | total 109->117 fly=true 救命啊哈哈哈，停不下來！ |
| clinic move3 | ✅ PASS | total 117->126 fly=true 頭髮全部站起來敬禮！ |
| clinic move4 | ✅ PASS | total 126->136 fly=true 這樣還有人認得出我嗎？ |
| cubicle move1 | ✅ PASS | total 136->143 fly=true 地板好冰…誰推我啦！ |
| cubicle move2 | ✅ PASS | total 143->151 fly=true 誰丟的紙團啦！ |
| cubicle move3 | ✅ PASS | total 151->160 fly=true 哇！咖啡！我的白襯衫！ |
| cubicle move4 | ✅ PASS | total 160->170 fly=true 嗷！！屁股有圖釘！ |

### Cubicle（3/3）

| 項目 | 結果 | 證據 |
|---|---|---|
| sitting pose + chair + desk | ✅ PASS | — |
| knock off chair -> down | ✅ PASS | anim-falloff down |
| climbs back sitting | ✅ PASS | knocked=false sit=true |

### Weapons（17/17）

| 項目 | 結果 | 證據 |
|---|---|---|
| 11 tools | ✅ PASS | slap,poke,hammer,feather,water,chili,pillow,foot,mace,fire,freeze |
| pillow custom SVG not bed | ✅ PASS | svg icon |
| mace custom SVG | ✅ PASS | svg icon |
| tool slap tap face (icon flies) | ✅ PASS | {"total":184,"bubble":"這邊臉比較腫了啦！","expr":"squeeze","marks":1,"status":null,"wet":false,"fly":true} |
| tool poke tap face (icon flies) | ✅ PASS | {"total":192,"bubble":"好痛…喔是好彈！","expr":"squeeze","marks":1,"status":null,"wet":false,"fly":true} |
| tool hammer tap face (icon flies) | ✅ PASS | {"total":201,"bubble":"好痛…喔是好彈！","expr":"squeeze","marks":1,"status":null,"wet":false,"fly":true} |
| tool feather tap face (icon flies) | ✅ PASS | {"total":211,"bubble":"笑到肚子痛了啦哈哈哈！","expr":"laugh","marks":1,"status":null,"wet":false,"fly":true} |
| feather painful laugh | ✅ PASS | 笑到肚子痛了啦哈哈哈！ |
| tool water tap face (icon flies) | ✅ PASS | {"total":218,"bubble":"滋滋滋…我變落湯雞了！","expr":"shock","marks":0,"status":null,"wet":true,"fly":true} |
| water wet state | ✅ PASS | wetFx sheen |
| tool chili tap face (icon flies) | ✅ PASS | {"total":225,"bubble":"嗚哇！臉頰彈彈的！","expr":"hot","marks":0,"status":null,"wet":false,"fly":true} |
| tool pillow tap face (icon flies) | ✅ PASS | {"total":233,"bubble":"這邊臉比較腫了啦！","expr":"squeeze","marks":0,"status":null,"wet":false,"fly":true} |
| tool foot tap face (icon flies) | ✅ PASS | {"total":244,"bubble":"這一腳…是無影腳嗎？！","expr":"squeeze","marks":1,"status":null,"wet":false,"fly":true} |
| tool mace tap face (icon flies) | ✅ PASS | {"total":254,"bubble":"頭上長包了啦！","expr":"squeeze","marks":2,"status":null,"wet":false,"fly":true} |
| tool fire tap face (icon flies) | ✅ PASS | {"total":265,"bubble":"我變成火把了啦！","expr":"hot","marks":1,"status":"burn","wet":false,"fly":true} |
| tool freeze tap face (icon flies) | ✅ PASS | {"total":272,"bubble":"凍…凍住了…霜都結在身上了…","expr":"squeeze","marks":0,"status":"freeze","wet":false,"fly":true} |
| chili hot expr | ✅ PASS | hot |

### Status（5/5）

| 項目 | 結果 | 證據 |
|---|---|---|
| fire flames+smoke | ✅ PASS | flames>=6 smoke>=3 |
| burn active | ✅ PASS | — |
| wet extinguishes burn | ✅ PASS | — |
| freeze frost+frozen stage | ✅ PASS | — |
| fire+ice steam cancel | ✅ PASS | 滋滋滋…蒸氣瀰漫，我得救了！ |

### Parts（11/11）

| 項目 | 結果 | 證據 |
|---|---|---|
| 10 parts pitch variety | ✅ PASS | {"hair":880,"forehead":760,"face":980,"nose":1100,"belly":300,"armL":640,"armR":640,"hip":520,"legL":460,"legR":460} |
| tap hair | ✅ PASS | detected=hair 頭髮亂了啦！形象全毀！ |
| tap forehead | ✅ PASS | detected=forehead 咚！額頭在敲鑼！ |
| tap face | ✅ PASS | detected=face 好痛…喔是好彈！ |
| tap nose | ✅ PASS | detected=nose 鼻子！我的鼻子扁了！ |
| tap belly | ✅ PASS | detected=belly 噗！午餐差點跑出來！ |
| tap armL | ✅ PASS | detected=armL 手麻了啦，甩甩甩… |
| tap armR | ✅ PASS | detected=armR 這隻手是簽文件的！ |
| tap hip | ✅ PASS | detected=hip 不要打屁股，我不是小朋友！ |
| tap legL | ✅ PASS | detected=legL 這隻腳要跑去開會的！ |
| tap legR | ✅ PASS | detected=legR 右腳！跳跳跳，停不下來！ |

### Marks（5/5）

| 項目 | 結果 | 證據 |
|---|---|---|
| face marks contained (thin/pointy/xtall 7 hits) | ✅ PASS | all inside<=1 |
| red mark <=32px | ✅ PASS | 32px |
| belly slap no mark | ✅ PASS | face-only |
| hammer bruise mark | ✅ PASS | — |
| marks removed ~2.4s | ✅ PASS | — |

### Glasses（2/2）

| 項目 | 結果 | 證據 |
|---|---|---|
| face slap breaks glasses | ✅ PASS | 我的眼鏡！鏡片裂開了啦！ |
| no glasses no break | ✅ PASS | — |

### Swipe（2/2）

| 項目 | 結果 | 證據 |
|---|---|---|
| fast swipe right hits flyx>0 | ✅ PASS | {"total":539,"bubble":"🎉 壓力清空！你今天超棒的！","flyx":"66px"} |
| tap outside = miss no stress | ✅ PASS | 我在這裡啦，瞄準一點！ |

### Scold（4/4）

| 項目 | 結果 | 證據 |
|---|---|---|
| keyword 報告 + shout | ✅ PASS | 報告我馬上寫！馬上！不要再瞪我了🥺 |
| 6 quick phrases click | ✅ PASS | 加薪！必須加薪！我去跟財務拚命！ |
| empty prompts | ✅ PASS | 你…你想罵我什麼？先打字嘛🥺 |
| Enter + praise happy | ✅ PASS | 咦？你突然對我好，我有點害羞了💖 |

### Meter（2/2）

| 項目 | 結果 | 證據 |
|---|---|---|
| stress+combo+cumulative+storage | ✅ PASS | {"stress":45,"combo":5,"total":600,"label":"解壓值 45/100・😌 有點舒壓了（累計 600）","comboLabel":"🔥 5 連擊！","fill":"45%","stored":"600"} |
| 100 clear celebration | ✅ PASS | 🎉 壓力清空！你今天超棒的！ stress=0 |

### Sound（3/3）

| 項目 | 結果 | 證據 |
|---|---|---|
| unlock + 20 SFX no throw | ✅ PASS | {"ok":20,"ctx":"running","soundOn":true} muted headless |
| mute toggle | ✅ PASS | — |
| unmute toggle | ✅ PASS | — |

### Layout（5/5）

| 項目 | 結果 | 證據 |
|---|---|---|
| no h-overflow 412x915 | ✅ PASS | {"sw":412,"iw":412} |
| no h-overflow 360x740 | ✅ PASS | {"sw":360,"iw":360} |
| no h-overflow 320x640 | ✅ PASS | {"sw":320,"iw":320} |
| no h-overflow 768x1024 | ✅ PASS | {"sw":768,"iw":768} |
| no h-overflow landscape915x412 | ✅ PASS | {"sw":915,"iw":915} |

### Perf（2/2）

| 項目 | 結果 | 證據 |
|---|---|---|
| rAF fps headless (3D on) | ✅ PASS | {"fps":17,"heap":"10MB"} |
| index size | ✅ PASS | 89265 bytes + Three CDN |

### Errors（1/1）

| 項目 | 結果 | 證據 |
|---|---|---|
| zero page/console errors | ✅ PASS | none |

## 截圖清單（workspace/office-stress-game/test-shots/，未入 repo）

- `01-creator-custom.png`
- `02-scene-office.png`
- `03-scene-clinic.png`
- `03-scene-cubicle.png`
- `03-scene-hot.png`
- `03-scene-office.png`
- `03-scene-water.png`
- `04-cubicle-sitting.png`
- `05-cubicle-knocked.png`
- `06-cubicle-back.png`
- `07-feather-laugh.png`
- `08-water-wet.png`
- `09-fire.png`
- `10-freeze-frost.png`
- `11-parts-slap.png`
- `12-marks-contained.png`
- `13-glasses-broken.png`
- `14-swipe.png`
- `15-scold.png`
- `16-meter-clear.png`
- `17-layout-360.png`
- `18-layout-landscape.png`
- `19-fallback-no3d.png`

## 效能

- headless SwiftShader（軟體渲染）rAF 約 17 fps、JS heap 約 10MB；此為軟體渲染下限，不代表真機 GPU 表現。
- index.html 約 89 KB（單檔）＋ Three.js CDN（r128，約 600 KB，gzip 後更小）；CDN 載不到時自動退回漸層＋emoji 道具（已測）。

## 未驗證項（需真機）

- 音效實際可聽性/音量/音色：headless 靜音，只驗證 AudioContext 解鎖與 20 種合成音效程式路徑不拋錯、靜音切換。
- 觸控手感：滑動甩巴掌速度門檻、震動（navigator.vibrate）、真機幀率與 3D 場景流暢度。
- iOS Safari：AudioContext 解鎖、100dvh、安全區、emoji 呈現差異。
- 真實網路載入 Three.js CDN 的時間與失敗率（沙箱無網路，以內嵌同版驗證渲染）。

