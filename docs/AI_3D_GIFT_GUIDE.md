# 🎁 AI 生成 3D 礼物（.glb）并上传给圣诞老人空投 · 完整指南

在本项目的 **「🎁 定制礼物」** 面板里，你可以上传任意数量自己用 AI 建好的 `.glb` / `.gltf` 3D 模型（也支持直接上传透明 PNG / 照片）。  
**每次点击空中的圣诞老人雪橇**，丝绒礼盒落地掀盖后都会**按顺序轮流升起你上传的礼物**，程序会自动完成：
- 自动计算包围盒并居中、等比例缩放到最适合丝绒礼盒展示的黄金尺寸；
- 自动补强 PBR 金属/玻璃环境反射与专属微暖展示光；
- 自动播放 `.glb` 自带的骨骼或循环动画；
- 存在浏览器本地 `IndexedDB` 中，刷新网页也不会丢失。

---

## 一、推荐的 AI 3D 建模工具（零门槛，均支持直接导出 `.glb`）

| 工具 | 官网 | 特点与适合方向 |
|---|---|---|
| **Tripo3D** | https://www.tripo3d.ai | 速度快、免费额度友好，文生 3D / 图生 3D 都稳，高定珠宝和萌宠手办效果很好 |
| **Meshy** | https://www.meshy.ai | 材质贴图精细，支持选 PBR 金属/玻璃质感，导出 `.glb` 一步到位 |
| **腾讯混元 3D** | https://3d.hunyuan.tencent.com | 中文理解最好，国内直连快，适合中式/二次元/国风或中文描述的礼物 |
| **Hyper3D Rodin** | https://hyper3d.ai | 写实几何与雕刻精度极高，适合香水瓶、皇冠、复古怀表、乐器等精细物件 |

> **小技巧（最稳的「两步图生 3D 法」）：**  
> 如果直接文生 3D 偶发造型跑偏，先用 **ChatGPT / Midjourney / 即梦** 生成一张 **纯白或纯黑背景、正面 45° 清晰单件静物图**，再把这张图丢进 Tripo3D / Meshy / 混元 3D 的 **Image-to-3D（图生 3D）**，成品率几乎 100%！

---

## 二、直接可用的 AI 3D 建模提示词模板

### 模板 1：高定钻切水晶香水瓶（女生最爱、3D 反光极显贵）
```text
Luxury haute-joaillerie faceted crystal perfume bottle, champagne-pink translucent glass with sharp diamond-cut facets, slim brushed 18K rose-gold ribbon collar and crystal crown cap, clean single centered object, studio PBR metallic-roughness materials, no pedestal, no background, high detail
```

### 模板 2：冰雪公主钻石迷你皇冠（Tiara）
```text
Delicate Chaumet-style miniature platinum diamond tiara crown, ultra-slender silver filigree arches set with pear-cut ice diamonds and tiny pearls, high-jewelry luxury finish, clean standalone 3D asset centered at origin, no stand, no background
```

### 模板 3：治愈系萌宠 / 专属盲盒手办
```text
Adorable porcelain and crystal miniature winter cat wearing a burgundy velvet scarf and tiny gold bell, glossy ceramic glaze with rose-gold accents, Pixar stylized collectible figurine, clean closed mesh centered at origin, no base, no background
```

### 模板 4：复古星盘怀表 / 魔法小物
```text
Antique Victorian brushed rose-gold open pocket watch showing a deep midnight-blue celestial astrolabe dial with tiny golden stars and delicate filigree hands, luxury horology PBR materials, single standalone object, no stand, no background
```

### 模板 5：中文通用模板（适合腾讯混元 3D）
```text
一件精致的高定圣诞礼物：【替换成你想要的物品，如：系着香槟色丝带的粉色水晶小熊 / 铂金镶钻雪花胸针 / 复古迷你八音盒】，通体高光琉璃与细腻拉丝玫瑰金材质，主体完整居中，不要底座，不要背景，高细节 PBR 渲染
```

### 写自己提示词时的 4 条避坑原则
1. **必须加 `no base, no pedestal, no background`（不要底座、不要背景）**：因为我们的丝绒礼盒落地开盖后本身就是高定展示台，模型自带土底座会拉低档次。
2. **明确写 `single standalone object, centered`（单个独立主体居中）**：防止 AI 多生成一堆零碎地面或配饰。
3. **优先选强反光/通透材质关键词**：如 `faceted crystal`（多面切工水晶）、`brushed rose gold`（拉丝玫瑰金）、`platinum`（铂金）、`glossy porcelain`（亮面陶瓷）、`pearl`（珍珠），在圣诞夜景灯光下最亮眼。
4. **不要太细的悬浮线条**：极细链条容易在 AI 网格重建中断裂，优先选主体紧凑、轮廓清晰的物件。

---

## 三、导出与上传步骤

1. 在 AI 3D 工具里生成完成后，选择 **导出 / Download → `.glb` 格式**（建议单文件 `< 15 MB`，面数 `1万 ~ 8万` 之间，加载最流畅）。
2. 打开圣诞小镇网页：
   - **方式 A**：点击底部工具栏 **`🎁 定制礼物`**（快捷键 `G`），批量选择或拖入你的 `.glb` 文件；可以上传多件，每次点圣诞老人都会按 `#1 → #2 → #3` 顺序掉落，点列表里的 **「试投」** 可立刻拉近特写验收效果。
   - **方式 B**：直接把电脑里的 `.glb` 文件**拖拽到网页画面任意位置**即可自动加入空投队列！
3. 如果暂时不想做 3D 模型，也可以直接上传 **透明背景 PNG 图片**（如 AI 画好的小物贴纸或照片），程序会自动给它镶上香槟金细框作为悬浮纪念卡从丝绒礼盒里升起。
