# 🎙️ AI 圆桌会议

> 与你的 AI 员工开产品讨论会——架构师分析需求、开发评估技术、QA 把关质量，共享思维导图实时构建产品架构。

## ✨ 功能

- **AI 圆桌讨论**：4 人参会（你 + 架构师 + 开发 + QA），轮流发言、专业分工
- **共享思维导图**：AI 自动用 `[MINDMAP:父>子]` 更新导图，支持手动拖拽/编辑
- **真实 AI 驱动**：接入 DeepSeek API 获得智能回复，也可离线使用模拟模式
- **Premium UI**：暗色/亮色主题、发言动画、打字提示、流畅交互

## 🚀 快速使用

1. 直接访问：**[diago2013.github.io/ai-conference](https://diago2013.github.io/ai-conference/)**
2. 在输入框输入产品方向，比如「我们讨论一下在线教育平台」
3. AI 员工自动按顺序发言
4. 思维导图实时同步更新

## ⚙️ 配置 DeepSeek API（可选）

点击右上角 ⚙️ 设置 → 填入 [DeepSeek API Key](https://platform.deepseek.com/api_keys) → 保存。不填则使用内置模拟回复。

## 🛠️ 技术栈

- 纯 HTML/CSS/JS，零依赖
- DeepSeek Chat API
- SVG + DOM 实现思维导图
- Pointer Events 触屏支持

## 📂 项目结构

```
ai-conference/
├── index.html    # 完整应用
└── README.md
```

## 📄 License

MIT
