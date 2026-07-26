# AI 完全使用手册 · AI Prompt Handbook

> 融合 Andrew Ng《AI Prompting for Everyone》课程精华、[prompts.chat](https://github.com/f/prompts.chat) 开源 Prompt 指南、以及作者多年 AI 协作实战经验的 **中文 AI Prompt 完全手册**。开源、免费、即开即用。

**🇨🇳 中文原生 · prompt engineering · prompt template · AI tutorial · single-file HTML · 零依赖**

[在线体验](https://ai-prompt-yourdomain.netlify.app) · [GitHub Pages](https://你的用户名.github.io/ai-prompt-handbook)

---

## 这是什么

一个**中文 AI 提示词工程（Prompt Engineering）实战手册**。不是翻译或搬运——是面向中文用户原创的系统性内容，覆盖**通用方法论、职业专属模板、零基础入门**三个维度。

内容来源三合一：
- **Andrew Ng**《AI Prompting for Everyone》——课程核心框架与方法论
- **[prompts.chat](https://github.com/f/prompts.chat)**——开源社区的 Prompt 最佳实践
- **作者实战**——8年以上内容创作、2年AI协作的踩坑与经验

## 三个入口，覆盖所有阶段

| 入口 | 定位 | 一句话 |
|---|---|---|
| 📖 **通用 Prompt** | 方法论 · prompt patterns | 从「随便问」到「有意识地设计 AI 协作」 |
| 🎯 **专属 Prompt** | 按职业定制 · prompt template | 输入职业 → 匹配 ChatGPT / Claude / DeepSeek 专属模板 |
| 💬 **大白话用AI** | 零基础 · AI 入门 | 不讲技术，把 AI 当成一个耐心的朋友 |

## 核心特性

### 📖 通用 Prompt 方法论（7 章）
- 三种信息模式决策树（预训练知识 / Web Search / Deep Research）
- Prompt 策略选择矩阵（2×2：任务复杂度 × 信息确定性）
- Prompt 成熟度阶梯（L1 模糊指令 → L4 链式迭代）
- 渐进式优化对比表（同一任务 V1→V4 四轮迭代的实际变化）
- 模型差异指南（Claude / GPT-4 / DeepSeek / Gemini 的行为差异）
- Sycophancy 警告与对抗方法
- Prompt 版本管理模板

### 🎯 10 大职业专属 Prompt（40+ 场景模板）
程序员 · 编辑与文案策划 · 市场营销 · 数据分析 · 教师 · 产品经理 · 科研 · 律师 · 设计师 · 创业者

每个职业含：
- 职业级 AI 使用洞察（面向有经验从业者的深度建议）
- 4 个高频场景 + 完整 Prompt 模板
- 💡 使用提示（最容易填错什么、AI 最容易在哪跑偏）
- 常见错误与纠正（❌→✅ 对照）
- 推荐工作链（场景串联，上一步输出 = 下一步输入）
- 模型适配建议

**编辑职业额外含**：完整腕表品牌项目 7 步 Prompt 链演示（选题→资料→角度→提纲→初稿→审稿→定稿），含每步 Prompt + AI 输出 + 编辑判断。

### 💬 大白话用AI（中老年 AI 入门指南）
- 怎么开始：微信小程序 → App → 网页三步渐进 + 难度标签
- 五大场景分类：生活 / 健康 / 学习 / 子女教育 / 兴趣娱乐
- ❌→✅ 问法对比案例
- 进阶技巧：怎么问得更深（加「为什么」「举个例子」「两方面说」）
- 隐私提醒、语音输入引导
- 一张图总结速查表（可截图保存）

### 🎨 设计
- 编辑式极简主义风格
- 低饱和莫兰迪色系，4 色配色
- 纯 CSS 信息图表（策略矩阵、决策树、成熟度阶梯、迭代对比表）
- 响应式布局，移动端可用

## 技术

单文件 HTML + CSS + JavaScript，零依赖，零构建。

```
ai-prompt-handbook/
├── index.html    ← 完整应用（CSS / JS / 10职业数据全部内联）
└── README.md
```

## 使用方法

下载 `index.html`，双击用浏览器打开。无需安装任何东西。

## 适用模型

内容为跨模型通用方法论，Prompt 模板在以下模型上验证有效：
**ChatGPT · Claude · DeepSeek · Gemini · Kimi · 豆包 · 文心一言 · 通义千问**

## Star 历史

如果这份手册对你有帮助，请点 ⭐ Star——帮助更多中文用户在 GitHub 上发现它。

## 内容来源与致谢

- Andrew Ng《AI Prompting for Everyone》（[deeplearning.ai](https://www.deeplearning.ai/courses/ai-prompting-for-everyone/)）
- [prompts.chat](https://github.com/f/prompts.chat) 开源 Prompt 指南
- 作者多年编辑、文案策划与 AI 协作实战

## 许可证

MIT License
