# 🤖 AI Agent Prompt Library

精心设计的Prompt模板集合，帮助AI Agent更高效地工作。

![Version](https://img.shields.io/badge/version-v1.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## 📚 概述

AI Agent Prompt Library 是一个精心策划的提示词模板库，包含12个经过验证的Prompt模板，涵盖：

- 🎯 问题解决与思考
- 📝 技术文档生成
- 💡 创意头脑风暴
- 📊 数据分析报告
- 🎨 UI/UX 设计评审
- 🐛 代码调试专家
- 📧 专业邮件撰写
- 🎓 学习计划制定
- 🚀 项目规划师
- 💼 商业计划书
- 🤝 谈判策略顾问
- 🔍 代码审查专家

## ✨ 特点

### 🎯 专业化设计
每个Prompt都经过精心设计，包含：
- 清晰的角色定义
- 详细的工作流程
- 具体的评估标准
- 可操作的建议

### 🌍 多语言支持
- 中文界面
- 中文Prompt模板
- 适合中国用户使用习惯

### 💻 开箱即用
- 单HTML文件，无需任何依赖
- 响应式设计，支持各种设备
- 离线可用

## 🚀 快速开始

### 本地运行

```bash
# 方式1: 直接在浏览器中打开
open ai-agent-prompt-library/index.html

# 方式2: 使用Python简单HTTP服务器
cd ai-agent-prompt-library
python3 -m http.server 8080
# 然后访问 http://localhost:8080
```

### 在线部署

你可以轻松部署到 GitHub Pages:

```bash
# 1. Fork 此项目
# 2. 在GitHub仓库设置中启用 Pages
# 3. 访问 https://你的用户名.github.io/ai-agent-prompt-library/
```

## 📁 项目结构

```
ai-agent-prompt-library/
├── index.html          # 主应用文件
├── README.md           # 项目说明
└── assets/            # 资源文件夹（可选）
    └── ...
```

## 🎨 功能特性

### 搜索和筛选
- 🔍 实时搜索
- 📂 按类别筛选
- 🏷️ 标签过滤

### Prompt 管理
- 👆 点击卡片查看详情
- 📋 一键复制
- 💡 查看使用示例

### 响应式设计
- 🖥️ 桌面端优化
- 📱 移动端友好
- 🌙 深色主题

## 📊 Prompt 模板列表

| # | 名称 | 类别 | 描述 |
|---|------|------|------|
| 1 | 🎯 问题解决专家 | 思考与分析 | 系统性分析和解决复杂问题 |
| 2 | 📝 技术文档生成器 | 开发与文档 | 自动生成清晰的技术文档 |
| 3 | 💡 创意头脑风暴 | 创意与设计 | 激发创意灵感，产生独特想法 |
| 4 | 📊 数据分析报告 | 数据分析 | 深入分析数据，发现规律 |
| 5 | 🎨 UI/UX 设计评审 | 创意与设计 | 评审设计方案，提供改进建议 |
| 6 | 🐛 代码调试专家 | 开发与文档 | 系统性定位和解决代码问题 |
| 7 | 📧 专业邮件撰写 | 写作与沟通 | 撰写专业、得体的商务邮件 |
| 8 | 🎓 学习计划制定 | 个人成长 | 制定系统性的学习计划 |
| 9 | 🚀 项目规划师 | 项目管理 | 制定详细的执行计划和时间表 |
| 10 | 💼 商业计划书 | 商业分析 | 撰写专业的商业计划书 |
| 11 | 🤝 谈判策略顾问 | 商业分析 | 制定谈判策略，达成双赢 |
| 12 | 🔍 代码审查专家 | 开发与文档 | 全面审查代码，提供改进建议 |

## 🔧 自定义扩展

### 添加新的 Prompt

在 `index.html` 中找到 `promptLibrary` 数组，添加新的模板：

```javascript
{
    id: 13,
    title: "新标题",
    category: "所属类别",
    icon: "🎯",
    iconBg: "渐变色",
    description: "简短描述",
    tags: ["标签1", "标签2"],
    author: "作者名",
    usageCount: 0,
    template: `你的Prompt模板内容 ${1:变量提示}`,
    examples: [
        {
            input: "输入示例",
            output: "输出示例"
        }
    ]
}
```

### 自定义样式

在 `<style>` 标签中修改 CSS 变量：

```css
:root {
    --primary: #6366f1;      /* 主色调 */
    --secondary: #ec4899;    /* 次色调 */
    --bg-dark: #0f172a;      /* 背景色 */
    --bg-card: #1e293b;      /* 卡片背景 */
}
```

## 🤝 贡献

欢迎贡献新的 Prompt 模板！请：

1. Fork 此项目
2. 创建新的分支
3. 添加你的 Prompt 模板
4. 提交 Pull Request

## 📝 更新日志

### v1.0 (2026-02-10)
- ✨ 初始发布
- 📚 12个精选 Prompt 模板
- 🎨 现代深色主题 UI
- 🔍 搜索和筛选功能
- 📋 一键复制功能

## 📄 许可证

MIT License - 自由使用和修改

## 🙏 致谢

- 灵感来源：OpenAI、Anthropic 等AI平台的最佳实践
- UI 设计参考：现代 Web 设计趋势
- 图标：Emoji

---

**Made with ❤️ by AI Agent Community**
