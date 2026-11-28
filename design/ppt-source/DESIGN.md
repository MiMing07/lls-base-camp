# DESIGN.md — lls大本营团队介绍

## 全局视觉约定

### ① 画布与安全区
- 画布 1280×720，四边 padding 60px，内容区 x 60–1220 / y 60–660。
- 四区：页眉 60–110，标题 110–170，正文 170–650，页脚 y=670。
- 封面 / 结尾页允许满底出血，内容页不越过安全区。

### ② 配色方案（默认中性 / 极简编辑）
- 主色 accent `#334EAC`
- 辅色 surface `#ECECEC`，线 line `#D4D7E0`
- 底色 bg `#F5F5F5`
- 文字：ink `#081F5C`，secondary `#203988`，body `#20346B`，muted `#737FA1`
- 深色底 deep_bg `#041133`，深底文字 on_deep `#F5F5F5`
- 点缀青瓷 `#27707F`（LOGO 青绿的品牌呼应，仅图标/Logo 使用）

### ③ 字体系统
- 中文标题：思源宋体 Bold；中文正文：思源黑体
- 西文/数字：随所在文字；封面 LLS 用 Arial Bold
- 字号阶梯：封面主标 96；页面主标 36；卡片小标 26；正文 18–20；脚注 14。

### ④ 视觉母题
- 每页内容区顶部一条 1px 贯通细线（主标题下方），仅落一次。
- 页脚左下固定 14px “lls大本营 · Day 2”；右下页码。

### ⑤ 配图清单
- 无外部位图；LOGO 用内联 SVG 绘制，全篇统一矢量语言。

---

## 逐页设计

### P1 封面
- title: lls大本营
- type: cover
- role: hero
- rhythm: peak
- layout: 大字报式（deep_bg 满底 + 白字）
- visual: L1 大字标题 + 盾牌 LOGO SVG
- density: 字数约 40 / 图片 0 张 / 留白约 45%
- anti_pattern: 禁止浅灰底 + 40–60px 标题；禁止三等分卡片
- description: 深蓝满底，居中大字 lls大本营，副标“团队介绍 · 六人一营，实战必赢”，底部 Day 2 信息。

### P2 关于我们
- title: 关于我们
- type: content
- role: supporting
- rhythm: valley
- layout: 左标题色块 + 右内容（m）
- visual: 左侧深蓝色块“01 / 关于我们”，右侧四行信息
- density: 字数约 130 / 图片 0 张 / 留白约 25%
- anti_pattern: 禁止等宽卡片横排；禁止把口号放进装饰框
- description: 右栏依次写队名、主口号、团队愿景、6 人配置；每行用 1px 细线分隔。

### P3 成员与分工
- title: 成员与分工
- type: content
- role: supporting
- rhythm: valley
- layout: 卡片组 + 底部结论条（d，3 张非等高卡）
- visual: 核心组卡（组长+技术支持）、开发组卡（4 名组员）、协作方式卡
- density: 字数约 150 / 图片 0 张 / 留白约 20%
- anti_pattern: 禁止 6 张等宽小卡；禁止把人名做成表格
- description: 核心组卡放龚昕圪、戴玉勋；开发组卡放陈志勇、李俊饴、雷晓东、赵安民；协作方式卡写例会与任务认领；底部结论条“六人一营，各司其职”。

### P4 视觉标识
- title: 视觉标识
- type: content
- role: supporting
- rhythm: valley
- layout: 左图右文（a，6:4）
- visual: 左侧 55% 盾牌 LOGO SVG，右侧四段说明
- density: 字数约 120 / 图片 0 张 / 留白约 22%
- anti_pattern: 禁止 50:50 等分；禁止小图配长段落
- description: 右侧说明盾牌代表大本营、LLS 是队名缩写、六圆点代表六名成员、蓝绿配色代表专业与活力。

### P5 协作规则
- title: 协作规则
- type: content
- role: supporting
- rhythm: valley
- layout: 流程链（g，4 阶段）
- visual: 任务认领 → 执行推进 → 同步检查 → 提交复盘，箭头连接，底部输出条
- density: 字数约 110 / 图片 0 张 / 留白约 28%
- anti_pattern: 禁止并列卡片；禁止阶段多于 6 个
- description: 四阶段横向流程，每阶段一句说明；底部输出条写“按时提交 · 文档同步 · 遇到问题先查再问”。

### P6 结尾
- title: 六人一营，实战必赢
- type: ending
- role: hero
- rhythm: peak
- layout: 收束金句 + 落款（b）
- visual: 居中大字宣言 + 六人落款
- density: 字数约 60 / 图片 0 张 / 留白约 55%
- anti_pattern: 禁止只写“谢谢”；禁止联系方式表格
- description: 深蓝满底，中央大字口号，下方列六名成员姓名，收束全篇。
