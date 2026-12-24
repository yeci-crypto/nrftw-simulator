# 恶意不息模拟器

《恶意不息》（No Rest for the Wicked）配装模拟器：宝石融合、符文技能、特质搭配与装备选择，纯前端单文件应用，[在线使用](https://yeci-crypto.github.io/nrftw-simulator/)。

## 功能

- **纸娃娃**：头盔 / 胸 / 手 / 腿 / 武器 / 副手 / 3 戒指，部位间联动
- **宝石融合**：21 种宝石、210 组融合效果，每孔可调品质（Lv.1 / Lv.21）；孔位数与融合对数可自由调整（0 起步，融合数上限为孔数一半）
- **装备选择**：474 件护甲（85 个具名套装 + 固定词条主题）、192 件武器、35 面盾、29 枚戒指，全部官方中文名；选装备即选词条主题
- **符文技能与特质**：24 职业、384 特质、122 Cerim 技能、221 符文，跨职业自由搭配
- **内置配装**：鬼人流（流血刺剑）、暴力推进流（蓄力大剑），一键载入后可任意修改
- **配装管理**：保存 / 继承（本地，UUID 标识、名称不重复、有改动才出现保存按钮）、改名、导入 / 导出 JSON、投稿（自动创建 GitHub PR）、图文分享卡片
- **AI 优化**：填入 DeepSeek API Key 即可让 AI 分析当前配装（可选）
- **PWA**：可安装到桌面，离线可用

## 数据来源

- 宝石与职业数据：[WCKD Gem Atlas](https://moonseadev.github.io/WCKD-Gem-Atlas/) / [WCKD Class Atlas](https://moonseadev.github.io/WCKD-Class-Atlas/)（BUILD 36880）
- 装备与官方中文：公开测试版数据（BUILD 27503322）

## 投稿配装

在「配置」中填入对本仓库有 Contents / Pull requests 权限的 GitHub Token，点投稿即可把配装提交到 `builds/` 目录并自动创建 PR。欢迎分享你的 BD。

## 本地运行

克隆仓库后直接用浏览器打开 `index.html` 即可（无需构建）。
