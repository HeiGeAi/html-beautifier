# HTML Beautifier

<div align="center">

![Version](https://img.shields.io/badge/version-1.3.3-blue.svg)
![Claude](https://img.shields.io/badge/Claude-Skill-orange.svg)
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

**多功能 HTML 美化系统 | Multi-Purpose HTML Beautification System**

将任何文件转换为专业级视觉化 HTML 页面

[快速开始](#快速开始-quick-start) • [在线演示](#在线演示) • [功能特性](#核心能力-core-capabilities) • [使用指南](#使用指南-usage-guide)

</div>

---

## 这是什么？What is this?

一个跨平台通用的 HTML 美化 skill，能将任何输入内容（文本、Markdown、数据、报告）转换为高品质的视觉化 HTML 页面。

**不是**简单的 Markdown 转 HTML 工具，而是一套完整的视觉设计系统：
- ✅ 三种专业布局模式（长滚动/看板/单页）
- ✅ 完整的马卡龙色系设计语言
- ✅ 生成前与用户确认风格和场景
- ✅ 支持参考学习现有网页并创新
- ✅ 纯静态单文件输出，仅依赖 CDN 字体与图标
- ✅ 无动画效果，打印即最终呈现
- ✅ 适配所有主流 AI 编程助手

**适用场景**：报告美化、数据看板、方案展示、产品介绍、内容可视化

**支持平台**：Claude Code、Cursor、Windsurf、Cline、Aider、OpenClaw、Hermes、ChatGPT、Claude.ai 等

---

## 为什么需要它？Why this matters?

### 解决的问题

| 传统方式 | HTML Beautifier |
|---------|-----------------|
| Markdown 转 HTML 样式单调 | 三种专业布局模式，视觉品质接近设计师产出 |
| 数据报告缺乏视觉冲击力 | 自动选择最佳布局，卡片化呈现信息 |
| 需要设计师参与才能做出好看的页面 | AI 自动生成专业级视觉设计 |
| 参考网页但不知如何实现 | 支持视觉拆解和创新重构 |
| 打印效果与屏幕显示不一致 | 无动画设计，打印即最终呈现 |

### 核心差异点

1. **交互式确认**：生成前询问使用场景和风格偏好，避免返工
2. **多模式智能选择**：根据内容特征自动推荐最合适的布局
3. **参考学习能力**：能从现有网页提炼精髓并用自己的设计语言重构
4. **专业级输出**：完整的设计系统（配色、字体、组件、模板）
5. **跨平台兼容**：适配所有主流 AI 编程助手，不限于特定工具

---

## 核心能力 Core Capabilities

### 🎨 三种布局模式

#### 1. Editorial（编辑式长滚动）
**适用于**：分析报告、复盘总结、深度内容、方案展示
- 连续滚动阅读体验
- 模块间有明确分界
- 适合内容量大的场景
- 打印友好，章节清晰

#### 2. Dashboard（看板/仪表盘式）
**适用于**：数据总览、项目状态、多维信息汇总
- 单屏或少量滚动
- 信息密度高，卡片网格排列
- 一眼看全貌

#### 3. Single（单页海报式）
**适用于**：活动海报、单页简历、产品单页
- 一页搞定，居中排版
- 强视觉冲击力

### 🎨 马卡龙六色设计系统

| 色名 | 主色 | 用途 |
|------|------|------|
| 玫瑰粉 | #e8889a | 强调、警示 |
| 薄荷绿 | #6bc4a6 | 正向、完成 |
| 薰衣草 | #a78bda | 品牌、引导 |
| 奶油黄 | #e4c56a | 提醒、金色调 |
| 天空蓝 | #7ab4d9 | 信息、数据 |
| 蜜桃橙 | #e8a87c | 温暖、活力 |

每色三级：主色（-500）、浅底（-100）、极浅底（-50）

### 🧩 六大核心组件

1. **card-light**：白底卡片，万能信息容器
2. **gt-渐变文字**：标题强调词渐变色
3. **section-divider**：章节标题下方渐变短线
4. **badge**：药丸标签，分类标识
5. **num-dot**：编号圆点，列表序号
6. **icon-box**：方形圆角图标框

---

## 快速开始 Quick Start

### TL;DR

```bash
# 1. 克隆仓库到 skills 目录
# Claude Code / Cursor / Windsurf / Cline:
git clone --depth 1 https://github.com/HeiGeAi/html-beautifier.git ~/.claude/skills/html-beautifier

# ChatGPT / Claude.ai / 其他平台:
# 直接将 SKILL.md 内容作为 system prompt 或自定义指令使用

# 2. 使用
# 在 AI 助手中输入：
把这个报告做成网页
```

### 平台安装指南

#### 方法 1：支持 Skill 系统的平台（推荐）

**适用于**：Claude Code、Cursor、Windsurf、Cline

```bash
# 克隆仓库到 skills 目录
git clone --depth 1 https://github.com/HeiGeAi/html-beautifier.git ~/.claude/skills/html-beautifier

# 使用
/html-beautifier 把这个报告做成网页
```

#### 方法 2：作为 System Prompt 使用

**适用于**：ChatGPT、Claude.ai、Aider、OpenClaw、Hermes

1. 打开本仓库的 `SKILL.md` 文件（GitHub 网页或 git clone 后本地查看均可）
2. 将内容复制到 AI 助手的 system prompt 或自定义指令中
3. 直接对话使用，无需特殊命令

**ChatGPT 设置方法**：
- 进入 Settings → Personalization → Custom instructions
- 将 SKILL.md 内容粘贴到 "How would you like ChatGPT to respond?" 区域

**Claude.ai 使用方法**：
- 在对话开始时粘贴 SKILL.md 内容
- 或使用 Projects 功能将其设为项目知识库

#### 方法 3：从源码安装

```bash
# 克隆仓库
git clone --depth 1 https://github.com/HeiGeAi/html-beautifier.git

# 将整个目录复制到 skills 目录（Claude Code 等）
mkdir -p ~/.claude/skills
cp -r html-beautifier ~/.claude/skills/
# 或直接使用 SKILL.md 作为 prompt
```

### 最短路径

1. **准备内容**
   - 直接提供文本内容
   - 或指定文件路径（.txt, .md, .csv, .json 等）
   - 或提供参考网页 URL

2. **调用 skill**
   
   **Claude Code / Cursor / Windsurf / Cline**:
   ```
   /html-beautifier 把这个季度报告做成网页
   ```
   
   **ChatGPT / Claude.ai / 其他平台**:
   ```
   把这个季度报告做成网页（使用 HTML Beautifier 系统）
   ```

3. **确认风格**
   - AI 会询问使用场景（方案展示/数据报告/看板/海报）
   - 选择视觉风格（商务专业/活力创意/简约优雅）
   - 是否需要参考现有网页

4. **获取输出**
   - **支持文件写入的平台**：HTML 自动保存到指定位置
   - **不支持文件写入的平台**：复制代码块内容，手动保存为 .html 文件
   - 可直接打开、打印、截图或分享

---

## 使用指南 Usage Guide

### 基础用法

#### 场景 1：将 Markdown 文件美化为 HTML

**Claude Code / Cursor / Windsurf / Cline**:
```
/html-beautifier 把 project-report.md 做成网页
```

**ChatGPT / Claude.ai**:
```
把 project-report.md 的内容做成网页
[粘贴文件内容]
```

AI 会：
1. 读取/分析文件内容
2. 询问使用场景（建议选"数据报告"）
3. 询问视觉风格（建议选"商务专业"）
4. 自动选择 Editorial 或 Dashboard 模式
5. 生成 HTML 文件

#### 场景 2：制作产品介绍长滚动页面

**所有平台通用**:
```
把这段产品介绍做成 PPT 风格的网页：
[粘贴产品介绍文本]
```

AI 会：
1. 分析内容结构
2. 建议使用 Editorial 模式，按章节拆成强节奏模块
3. 生成适合演示和打印的静态 HTML
4. 通过首屏、章节分隔和卡片密度变化营造展示感

#### 场景 3：参考学习现有网页

**支持网页抓取的平台**:
```
参考 https://example.com 的设计风格，
把我们的公司介绍做成更好看的版本
```

**不支持网页抓取的平台**:
```
参考这个网页的设计风格（见截图/描述），
把我们的公司介绍做成更好看的版本
[提供网页截图或设计描述]
```

AI 会：
1. 读取参考网页
2. 进行视觉拆解（节奏、卡片、留白、配色）
3. 提炼精髓后用本系统的设计语言重构
4. 说明借鉴了什么、创新了什么

### 高级用法

#### 自定义风格组合

**所有平台通用**:
```
场景：数据看板
风格：活力创意
内容：[粘贴数据]
要求：使用 Dashboard 模式，突出关键指标
```

#### 批量生成（仅支持文件系统的平台）

**Claude Code / Cursor / Windsurf / Cline**:
```bash
# 为多个 Markdown 文件生成 HTML（-p 为非交互模式）
for file in reports/*.md; do
  echo "/html-beautifier 把 $file 做成网页" | claude -p
done
```

**Aider**:
```bash
# 使用 aider 批量处理
for file in reports/*.md; do
  aider --message "把 $file 做成网页（使用 HTML Beautifier）"
done
```

---

## 平台兼容性 Platform Compatibility

### 完全支持（推荐）✅

| 平台 | 文件读写 | 用户交互 | 网页抓取 | 安装方式 |
|------|---------|---------|---------|---------|
| **Claude Code** | ✅ | ✅ | ✅ | git clone 整目录 |
| **Cursor** | ✅ | ✅ | ✅ | git clone 整目录 |
| **Windsurf** | ✅ | ✅ | ✅ | git clone 整目录 |
| **Cline** | ✅ | ✅ | ⚠️ | git clone 整目录 |

### 基础支持 ⚠️

| 平台 | 文件读写 | 用户交互 | 网页抓取 | 安装方式 |
|------|---------|---------|---------|---------|
| **Aider** | ✅ | ⚠️ | ❌ | System prompt |
| **OpenClaw** | ✅ | ⚠️ | ❌ | System prompt |
| **Hermes** | ✅ | ⚠️ | ❌ | System prompt |

### 手动模式 📝

| 平台 | 文件读写 | 用户交互 | 网页抓取 | 安装方式 |
|------|---------|---------|---------|---------|
| **ChatGPT** | ❌ | ✅ | ❌ | Custom instructions |
| **Claude.ai** | ❌ | ✅ | ❌ | Projects / Prompt |
| **其他 AI** | ❌ | ✅ | ❌ | System prompt |

**图例**：
- ✅ 完全支持
- ⚠️ 部分支持（需要文本交互）
- ❌ 不支持（需要手动操作）

---

## 项目结构 Project Structure

```
html-beautifier/
├── SKILL.md                    # Skill 主文件（AI 助手读取）
├── skill-intro-content.md      # 官方介绍页文案源文件
├── references/                 # 参考文档
│   ├── design-system.md       # 完整 CSS 组件库和设计系统
│   ├── visual-learning-guide.md # 视觉学习指南
│   └── quality-checklist.md   # 质量验收清单
├── examples/                   # 示例文件
│   ├── demo.html              # 正式版静态示例页
│   ├── skill-introduction.html # 官方介绍页
│   └── assets/
│       └── intro-header.png   # 介绍页顶部视觉图
├── tests/                      # 浏览器回归测试
│   └── mobile-overflow.test.mjs # 移动端横向溢出回归
├── .github/
│   └── workflows/
│       └── ci.yml              # CI（npm test）
├── package.json                # 版本号与测试脚本
├── package-lock.json           # 依赖锁定
├── USAGE.md                    # 详细使用指南
├── CHANGELOG.md                # 版本更新历史
├── LICENSE                     # MITNC-1.0 许可证
├── SECURITY.md                 # 安全策略
└── README.md                   # 本文件
```

---

## 在线演示

- 官方介绍页：[heigeai.github.io/html-beautifier/examples/skill-introduction.html](https://heigeai.github.io/html-beautifier/examples/skill-introduction.html)
- 正式版静态示例页：[heigeai.github.io/html-beautifier/examples/demo.html](https://heigeai.github.io/html-beautifier/examples/demo.html)

也可以直接查看仓库内源文件：[examples/skill-introduction.html](examples/skill-introduction.html)、[examples/demo.html](examples/demo.html)。

当前示例展示了：
- 顶部视觉图 + 正式版版本信息
- 三种布局模式的使用边界
- 静态输出、打印友好、跨平台安装方式
- 与当前 skill 一致的无动画示例结构

---

## 设计规范速览

### 配色原则
- 白底页面中，彩色只做点缀和浅面层
- 商务风格优先使用天空蓝/薄荷绿/奶油黄
- 活力风格可使用全部六色，但每页主色不超过 3 种

### 字体
- 中文正文：Noto Sans SC（300-900）
- 中文标题：Noto Serif SC（600-900）
- 英文/数据：DM Sans
- 图标：Font Awesome 6.5

### 严格禁止
- ❌ 任何 CSS 动画（animation / transition）
- ❌ 任何 JavaScript 交互逻辑
- ❌ hover 效果（打印时不可见）
- ❌ 使用 emoji（统一用 Font Awesome 图标）
- ❌ 大段文字堆砌（必须通过卡片结构承载）

---

## 质量验收 Quality Checklist

生成的 HTML 应满足：
- ✅ 首屏 3 秒内能看出页面主题
- ✅ 卡片体系统一（圆角、阴影、标签语言一致）
- ✅ 白底干净，彩色只做层次点缀
- ✅ 模块间有明确边界和节奏感
- ✅ 打印预览无空白、无缺失
- ✅ 响应式适配（移动端可读）
- ✅ 单文件输出，仅依赖 CDN 字体与图标

---

## 版本历史 Version History

### v1.3.3 (2026-09-13)
- 🐛 密度硬规则自洽：side-by-side gap 降为 18px，移除 gap-20 / gap-24 工具类
- 🐛 介绍页补 1024px 断点，删除废弃 .page-number 组件残留
- 🔒 cdnjs 链接加 SRI 校验，README 依赖口径统一为仅依赖 CDN 字体与图标
- 🔄 版本断言改从 package.json 读取，CI 缓存 Playwright 浏览器

### v1.3.2 (2026-07-31)
- 🐛 修复移动端安装代码块造成的 1px 横向溢出
- 🔄 两个公开示例页的可见版本与当前 Release 保持一致
- ✅ 新增真实浏览器回归、GitHub Actions CI 与私密安全报告入口

### v1.3.1 (2026-06-10)
- 🔄 安装方式全面改为 git clone 整目录，所有命令统一加 `--depth 1`
- 🔄 references 间距口径统一到密度基准，design-system.md 章节编号与目录修复
- 🐛 修复锚点断链、Discussions 死链、历史年份、批量示例缺 `-p` 等文档问题
- 🎨 介绍页头图压缩到 194KB，示例页文案与密度口径对齐

### v1.3.0 (2026-04-18)
- ✨ 新增「密度基准」硬约束：卡片密度、布局密度、章节密度、首屏密度
- ✨ 新增反向锚定：严格禁止列表新增 4 条反稀疏反模式，致命项扩展到 6 条
- ✨ 新增 quality-checklist B2 信息密度自检章节
- 🔄 系统性收紧 9 组核心参数：Hero padding、section padding、card padding、grid gap 等
- 🔄 card-light 补齐默认 padding `18px 20px` 和 border-radius `14px`
- 🎨 重写示例页：增加 hero-stats、深色对比段、卡片信息层数扩展

### v1.2.2 (2026-04-16)
- ✅ 修复正式文档与示例中的 Deck / scroll-snap 残留描述
- ✅ 修复 `design-system.md` 中 Dashboard 骨架误写为 Editorial 的问题
- ✅ 更新官方介绍页与文案源中的版本号和发布日期
- ✅ 为官方介绍页加入顶部视觉图，并同步成正式版静态示例
- ✅ 重写 `examples/demo.html`，与当前三模式静态体系保持一致

### v1.2.1 (2026-04-16)
- ✨ 新增官方介绍页面模板 `examples/skill-introduction.html`
- 📚 完整展示 Editorial 模式、核心组件和马卡龙色系

### v1.2.0 (2026-04-15)
- 🔄 移除 Deck（幻灯片）模式，简化为三种布局模式
- 🔄 移除所有动画效果（transition、animation、scroll-snap），打印即最终呈现
- 📝 精简 design-system.md，从 1188 行减少到 866 行

### v1.1.0 (2026-04-15)
- ✅ 跨平台兼容性支持，覆盖 Claude Code / Cursor / Windsurf / Cline / Aider 等
- 📝 README 改为双语格式，新增 USAGE.md、LICENSE、examples/ 目录

### v1.0.0 (2026-04-15)
- 🎉 首次发布
- ✅ 历史版本曾支持四种布局模式（Deck/Editorial/Dashboard/Single）
- ✅ 完整的马卡龙六色设计系统
- ✅ 交互式风格确认流程
- ✅ 参考学习和视觉拆解能力
- ✅ 完整的组件库和模板代码

---

## 许可证 License

本项目的原创部分采用 [MIT + NO CLAUDE (MITNC-1.0)](LICENSE)。该许可不向 Anthropic 及第 2 条列明的其他主体授权。此前按 MIT 发布的版本仍适用 MIT，第三方内容保留原许可。

Original work is available under [MIT + NO CLAUDE (MITNC-1.0)](LICENSE). Section 2 excludes Anthropic and the other parties defined there. Earlier MIT versions and third-party materials retain their original licenses.

---

## 贡献 Contributing

欢迎提交 Issue 和 Pull Request！

如果你有好的设计建议或发现了 bug，请：
1. Fork 本项目
2. 创建你的特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交你的修改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启一个 Pull Request

---

## 📧 联系方式 Contact

- **Author**: Blake 黑哥
- **WeChat**: 488137
- **GitHub**: [@HeiGeAi](https://github.com/HeiGeAi)

---

## 🙏 致谢 Acknowledgments

本项目整合了以下资源的精华：
- [Anthropic Skills - frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) - 设计系统基础
- 多个商业产品的视觉设计实践
- Claude Code 社区的反馈和建议

感谢所有为开源社区做出贡献的开发者和设计师！

---

<div align="center">

**如果这个项目对你有帮助，请给个 ⭐️ Star 支持一下！**

Made by Blake 黑哥

</div>

## 更多开源工具

问问黑哥的其他项目、用途和许可说明,见 [heigeai.com/opensource](https://www.heigeai.com/opensource/)。
