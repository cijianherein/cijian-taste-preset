# 此间品味预设 · Cijian Taste Preset

> **Restrained · Paper-toned · Ink-text · Seal-accent**  
> A brand-taste preset for [taste-skill](https://github.com/Leonxlnx/taste-skill) — the anti-slop frontend framework for AI agents.

![GitHub stars](https://img.shields.io/github/stars/Leonxlnx/taste-skill?style=flat-square)
![Taste Skill](https://img.shields.io/badge/taste--skill-preset-111111?style=flat-square)
![此间](https://img.shields.io/badge/此间-HEREIN-ab503d?style=flat-square)

---

## 一·这是什么

此间品味预设是 taste-skill 的一个 **社区预设（Community Preset）**——它将「此间 HEREIN」的完整视觉语言（米白纸色·墨黑宋体·朱砂印章·零装饰）封装为 taste-skill 兼容的品味配置。

加载后，任何 AI 工具（Claude Code / Codex / Cursor / v0）产出的数字界面自动符合此间的审美标准。

> 这不是一套"设计规范文档"——这是一份 **可执行的品味配置文件**。AI 直接读取，无需人工解释。

---

## 二·快速使用

### 安装方式一：作为 taste-skill 内置预设加载

```bash
npx skills add https://github.com/Leonxlnx/taste-skill --skill "cijian-taste-preset"
```

### 安装方式二：手动放置

将 `SKILL.md` 复制到 taste-skill 的 `skills/cijian-taste-preset/` 目录下，然后在 taste-skill 配置中启用：

```json
{
  "activePreset": "cijian-taste-preset"
}
```

### 使用示例

安装后直接对 AI Agent 说：

```text
加载此间品味预设，帮我把这篇文章做一张公众号封面。
```

或：

```text
用此间预设生成一张在场记录卡片：一张夏至的草帽照片，金句"夏至快过完了。草帽还挂在门后。"
```

---

## 三·旋钮锁定值

taste-skill 的三个品味旋钮在此间预设中被**锁定**。此间的审美不是一个风格选择，是品牌底线。

| 旋钮 | 锁定值 | 区间 | 含义 |
|:---:|:---:|:---:|:---|
| **DESIGN_VARIANCE** | **2** | 1-10 | 此间不实验——克制是底线 |
| **MOTION_INTENSITY** | **1** | 1-10 | 此间不动——在场不需要动画 |
| **VISUAL_DENSITY** | **2** | 1-10 | 此间留白——每屏信息点≤3个 |

### 允许微调的场景

| 场景 | VARIANCE | DENSITY |
|:---|:---:|:---:|
| 公众号封面 | 3 | 2 |
| 小红书图文 | 2 | 3 |
| 在场柱数字版 | **锁定** | **锁定** |
| 联名提案 | 4 | 3 |

---

## 四·色板

| 色值 | 角色 | 用途 |
|:---:|:---|:---|
| `#faf8f3` | 纸白 | 主背景色 |
| `#1a1a1a` | 墨黑 | 主体文字 |
| `#ab503d` | 朱砂红 | 印章/锚点强调（仅此） |
| `#3a3a3a` | 深灰 | 辅助文字 |
| `#d4d0c8` | 浅灰 | 分割线 |

---

## 五·排版

| 层级 | 字体 | 字重 |
|:---|:---|:---:|
| 标题 | 思源宋体 Source Han Serif SC | Heavy |
| 正文 | 思源宋体 Source Han Serif SC | Regular |
| 辅助 | 思源黑体 Source Han Sans SC | Light |

---

## 六·反模式清单（摘要）

```
❌ 禁止渐变背景
❌ 禁止毛玻璃 backdrop-filter: blur
❌ 禁止阴影发光 box-shadow / text-shadow
❌ 禁止 HDR / 高饱和色彩（饱和度>30%）
❌ 禁止 AI 感光滑渲染（保持纸纹理/胶片颗粒感）
❌ 禁止完美几何圆角（border-radius ≤ 4px）
❌ 禁止紫色、蓝色、青色、粉色
❌ 禁止动画、粒子、视差滚动
❌ 禁止伪数据填充
❌ 禁止印章覆盖在主要内容上
```

完整禁令清单见 `SKILL.md` 第4节。

---

## 七·校准测试

此预设通过以下负载测试验证：

| 负载 | 输入 | 金句输出 | 结果 |
|:---|:---|:---|:---:|
| 夏至草帽 | 照片·草帽挂在门后·夏至末期·万科翡翠公园家中 | 「夏至快过完了。草帽还挂在门后。」 | ✅ 全部通过 |

---

## 八·此间是什么

**「此间 HEREIN」** 是一个人和AI共同运行的城市记录系统——主理人负责感知与判断，AI负责结构与延展，知识库负责沉淀与回收，工作流负责让内容持续发生。让每一座城市不被算法选中的角落，都拥有属于自己的在场证明。

| 维度 | 内容 |
|:---|:---|
| **一句话** | 此间 = 一个体系 + 两个装置（在场柱 + 品味文件） |
| **Slogan** | 此间.不舍得 |
| **愿力** | 愿万相，皆有人在场。 |
| **创始人** | 赵奇光 · 大连 |
| **始于** | 2007 星海创意岛 → 2026 此间 HEREIN |

---

## 九·许可证

此品味预设以 **MIT** 许可证发布——你可以自由使用、修改、分发。

但请注意：此预设封装的是「此间」品牌的视觉语言（色值·字体·排版比例·禁令清单）。如果你用此预设生成的内容被误认为是「此间」官方出品——那是我们最好的褒奖。

---

*此间 HEREIN · 大连 · 2026*
*"凿一口井，掘万丈深。"*
