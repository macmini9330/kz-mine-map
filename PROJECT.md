# 哈萨克斯坦矿点分布图 — 项目档案

> 最后更新：2026-11-30　｜　状态：已上线并完成全部交互修复
> 本文档是项目唯一权威档案。改动代码前先读「踩坑记录」与「决策记录」两节。

---

## 一、基本信息

| 项 | 值 |
|---|---|
| 线上地址 | https://macmini9330.github.io/kz-mine-map/ |
| 仓库 | `macmini9330/kz-mine-map`（**独立仓库**，不在日报仓库内） |
| 本地目录 | `~/Documents/kz-mine-map/` |
| 发布方式 | `main` 分支直接发布，无 Actions workflow，无 CNAME |
| git 推送 | SSH over 443 |
| 技术栈 | 单页 `index.html` + Leaflet 1.9.4（打入 `vendor/`）+ `data/*.js` |
| 底图 | Esri 三层（影像 + 边界地名 + 路网），免 key |
| 页面语言 | 中文 |

### 迁移史

初版曾临时并入 `~/Documents/news-daily/kz-map/` 子目录（当时误判「建独立仓库无自动化路径」）。
2026-11-30 用 `.env` 里的 `GITHUB_TOKEN` 走 API 建独立仓库并迁出，日报仓库内已删除（旧地址 404）。
**教训：先穷尽记忆与飞书日志找 token，再谈阻塞；永远不要把两个无关项目混在一个仓库。**

---

## 二、数据来源

源文件：`位置信息汇总.xlsx`（由用户提供，四工作表）

| 工作表 | 内容 | 条数 |
|---|---|---|
| 1. 位置一览 | 对象／类别／行政区划／坐标／相对位置／标高或深度／范围或面积／资料来源 | 42 |
| 2. 拐点坐标 | 6 个矿权区的拐点，按原件照录 | 48 |
| 3. 洞口位置 | 5 个洞口，**全部「无坐标」** | 5 |
| 4. 待核与矛盾 | 待核事项 | 11 |

原文件缓存路径（会周期性清理，以项目内副本为准）：
`~/.hermes/cache/documents/native-inputs/5815f004.../doc_c37f9fd3e67b_位置信息汇总.xlsx`

---

## 三、数据口径（最重要，任何改动都要守住）

```
41 个表1对象 = 13 个直接打点
             +  5 个经拐点多边形 / 洞口估算上图（covered.json）
             + 23 个原缺坐标
                                     ↓ 全网检索补全 12 个
             已上图 30/41  +  待补坐标 11
```

另计：洞口 5 个、矿权区多边形 6 个。

**页面顶部统计与侧栏页签必须能加回 41。** 初版曾把那 5 个已上图的算进「无坐标」，误报 28 个。

---

## 四、目录结构

```
kz-mine-map/
├── index.html              主页面（约 630 行，含全部内联样式与脚本）
├── vendor/leaflet/         Leaflet 1.9.4（leaflet.js / leaflet.css / images/）
├── data/
│   ├── locations.{json,js}    13 条，原表有坐标的点位
│   ├── boundaries.{json,js}   6 条，矿权区多边形
│   ├── portals.{json,js}      5 条，洞口
│   ├── unlocated.{json,js}    23 条，原表无坐标
│   ├── covered.json           5 条，已通过多边形/洞口估算上图的
│   ├── supplement.{json,js}   23 条，网络补全结果（12 有坐标 + 11 无）
│   ├── official_blocks.json   官方矿权地块原始角点
│   └── meta.json              统计
├── scripts/
│   ├── build_data.py          xlsx → data/*.json
│   └── json2js.py             json → window.DATA_*
├── 待补坐标清单.txt
├── 位置信息补全报告.txt        网络补全的完整分级说明
└── README.md
```

### 为什么用 `data/*.js` 而不是 JSON

赋给 `window.DATA_*` 后，`file://` 双击可直接打开，无跨域限制。

---

## 五、视觉编码

| 类型 | 样式 |
|---|---|
| 洞口（借用/实测） | 实心红 `#ff453a` + 脉冲圈，`zIndexOffset:1000` |
| 洞口（估算） | 琥珀 `#fbbf24` 虚线空心 + 问号，无脉冲 |
| 矿权区边界 | 蓝 `#4fb0ff`，weight 2.2，fillOpacity .16，dashArray `6,4` |
| 矿床／矿点 | 蓝点 `#3b9dff` |
| 地表设施 | 灰方块 |
| 网络补全 A 级 | 绿 `#34d399` 实线 + 多边形 |
| 网络补全 A- 级 | 绿虚线 |
| 网络补全 B 级 | 粉 `#f472b6` |
| 网络补全 C 级 | 黄 `#fbbf24` 虚线 |
| 聚合圆 | 36 px 数字圆，聚合半径 `R_PX = 34` |

主题色：`--bg:#0b1220`　`--panel:#111b2e`　`--red:#ff453a`　`--blue:#3b9dff`
`--cyan:#38d0f8`　`--purple:#a78bfa`　`--green:#34d399`　`--amber:#fbbf24`

---

## 六、关键技术决策

**1. 底图选 Esri 单源**
国内实测唯一在哈萨克斯坦有影像且可达的源。高德境外返回占位图、OSM/CartoDB/Google 均不通。

**2. `maxZoom` 封顶 16**
Esri 原生上限 z=16（1.7 m/px），z=17 是插值放大，z=18 返回无数据。不如不让用户拉。

**3. 必须叠加参考层**
纯影像没有国界、州界、路网、地名，用户无法定位。`World_Boundaries_and_Places` + `World_Transportation` 与影像同域可达。**初始视野须 ≥ z=6，否则看不到州界。**

**4. Leaflet 打入 `vendor/`**
不依赖 CDN，仅增 160 KB，页面保持自包含。

**5. 自动聚合（34 px）**
全览时阿奇赛 12 个点相距不足 10 km，会叠成同一像素。

**6. 侧栏点击 = 无动画跳转 + 同步重算 + 立即开窗**
不用 `flyTo` + `moveend` + 重试。目标标记用 `__focus` 临时从聚合中摘出。

**7. 网络补全坐标必须分级**
A（官方角点）/ A-（矿田范围内）/ B（官方描述推算）/ C（区域指示）/ D（查无）。
搜来的坐标只做大致指示，不能当勘界坐标。

**8. 洞口精度分三档，不因重要而标高精度**
弹窗底部黄色警示条明写「非洞口实测值，仍需现场 GPS 复核」。

---

## 七、踩坑记录

### 坑 1：`clearLayers()` 会关掉自己刚打开的弹窗（最隐蔽）

**症状**：卡片弹出来 1–2 秒后又消失，只有部分对象发作。

**因果链**：
```
openPopup()
  → 卡片超出容器边缘，Leaflet 默认 autoPan:true 自动平移地图
  → 触发 moveend
  → 挂在 map.on("moveend", redraw) 上的聚合重算被调用
  → declutter 里 layer.clearLayers() 把带弹窗的 marker 从地图移除
  → 弹窗随之关闭
```

**修法**：`redraw()` 开头加 `if(popupIsOpen()) return;`。
**不要**改 `autoPan:false` —— 那样弹窗会真的跑到视野外。

### 坑 2：侧栏点击的试错式逻辑

原写法「飞到目标 zoom → 若标记被聚合吞掉则再跳两级重试」：
能一次拆开的 0.85s 弹出，需二次跳转的 1.5s 以上；二次跳转后若仍在同一簇内，**永远打不开**。

### 坑 3：别萨加什-1 的顶点不是顶点

原件 11 个点含 2 处「原件重复标注」（点 3 同点 2、点 11 同点 10）和 5 处标为
「内部区块标记点／南部区块标记点」。后两类**不是边界顶点**。
按编号直连会自相交，面积仅 7.25 km²（凸包的 5%），画成折返乱线。

改最小凸包（5 顶点）后周长 52.17 km 对官方 52.58 km（−0.8%），面积 141.96 大于官方 103.84（凹处填平）。
**该形状仅供定位，不可用于权属划界，须以合同附图为准。**

### 坑 4：官方网页坐标会多插一个 0

`zakon.uchet.kz` 把 `43°29′49″` 输出成 `4302949`（7 位），按 DDMMSS 直读得
`43°02′94.9″`（秒 94 非法）。同一文件里 Смена 却写作 `43о3017`（6 位）。
**必须用多边形面积反算验证**（错误解析的卡拉赛地块只有 0.14 km²，官方 13.53 km²，差 95 倍）。

### 坑 5：测试方法的假阳性

只查点击后 0.6 秒那一刻 `!!document.querySelector('.leaflet-popup')` 是**假阳性**——
那只能证明「弹出来了」，不能证明「还在」。
而且不重置视图时，前面的点击已把地图放大，后面的点自然命中，测出来全绿。

**正确测法**：
- 每次点击前 `map.setView(全览, 6, {animate:false})` 重置
- 点击后等 **3–4 秒**再查
- 用 MutationObserver 记录 `+POPUP` / `-POPUP` 时刻，配合 `moveend`/`zoomend` 时间线定位

### 坑 6：字段标签错配

曾把「官方周长面积」塞进 `kv("原始坐标")`、把「5 个拐点」塞进 `kv("范围/面积")`。
不同类数据要各自留参数：`coord_raw`（真坐标）、`bnd_info`（边界数据）、`point_count`（拐点数）、`area`（面积）。

### 坑 7：后台标签页 rAF 节流

浏览器页面不在前台时，瓦片 `opacity` 会卡在 0，看起来像「底图全黑」。
`cdp("Page.bringToFront")` 后恢复正常。**不要误判为数据缺失。**

---

## 八、待办

1. **11 个 D 级对象补坐标** —— 需现场 GPS 或哈萨克斯坦地质基金前苏联档案：
   艾纳尔马、库鲁克塔伊、坎巴萨伊、巴达姆拜、普里多罗日诺耶（四处）、分水岭、下朗格、
   科图尔布拉克、布尔格姆、阿努奇诺尾矿库、图尔兰图幅
2. **别萨加什-1 真实边界** —— 需《矿权区位置与边界图件》清晰版，按图逐个顶点描出
3. **三号洞／八号洞实测坐标** —— 目前按水平相对位置估算
4. **丰富弹窗内容** —— 用户明确说过「架子搭起来之后慢慢丰富」
5. **考虑加时间轴／储量图层** —— 未与用户确认需求

---

## 九、复用手册

### 修改数据后如何重新生成

```bash
cd ~/Documents/kz-mine-map
~/.hermes/hermes-agent/venv/bin/python scripts/build_data.py   # xlsx → json（若源数据变）
~/.hermes/hermes-agent/venv/bin/python -c "
import json
for n in ['locations','boundaries','portals','unlocated','supplement']:
    d=json.load(open(f'data/{n}.json',encoding='utf-8'))
    open(f'data/{n}.js','w',encoding='utf-8').write(
        'window.DATA_'+n.upper()+'='+json.dumps(d,ensure_ascii=False,separators=(',',':'))+';\n')
"
```

### 本地预览

```bash
cd ~/Documents/kz-mine-map && python3 -m http.server 8769 --bind 127.0.0.1
```

### 发布

```bash
cd ~/Documents/kz-mine-map
git add -A && git commit -m "..." 
GIT_SSH_COMMAND="ssh -o ConnectTimeout=25" git push origin main
# 轮询 Pages 生效：grep 某个新增关键词，通常 2 轮内 200
```

### 验收清单（每次改交互后必须全跑）

- [ ] 36 个侧栏项，每次先重置回全览 zoom，点击后**等 3–4 秒**确认卡片仍在
- [ ] 12 项间隔 250ms 的快速连点测试
- [ ] 关闭卡片后聚合圆恢复正常
- [ ] 无 JS 错误（`window.onerror` 收集）
- [ ] 瓦片 `naturalWidth > 0` 全部加载
- [ ] 公网地址复查一轮（Pages 缓存与本地可能不一致）

---

## 十、相关记录

- 技能：`static-map-webpage`（方法论、瓦片实测、聚合与弹窗、顶点校验、token 查找顺序）
- fact_store：项目事实 #97–#106
- 用户偏好：先研究方案再动手；不做表格用「第一第二第三」；数据缺失接受估算但须标注
