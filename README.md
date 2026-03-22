# 🤖 LLM 教学演示网站

> 基于 GPT-2 架构的 Transformer 交互式教学演示平台，通过动画和可视化帮助理解大语言模型的核心原理。

## 📖 项目简介

本项目是一套**纯前端、零依赖**的交互式教学网站，用于讲解 Transformer / GPT-2 的核心架构。所有页面均为自包含的单文件 HTML，可直接在浏览器中打开使用，无需安装任何环境。

## 🚀 快速开始

```bash
# 克隆仓库
git clone https://github.com/OUCHPC/llm_teaching_website.git
cd llm_teaching_website

# 直接用浏览器打开主页
# Windows
start presentation.html
# macOS
open presentation.html
```

## 📁 文件结构

| 文件 | 说明 |
|------|------|
| `presentation.html` | 📊 **主演示文稿** — 6 页幻灯片，涵盖 Transformer 背景、架构、训练、组件详解等 |
| `transformer-explainer.html` | 🎬 **交互式动画页** — 5 大核心动画（QKV 注意力、LayerNorm、FFN、位置编码、前向传播） |
| `gpt-attention.html` | 🔍 自注意力机制详解（含代码） |
| `gpt-embedding.html` | 🔢 词嵌入与位置编码详解 |
| `gpt-ffn.html` | 🧠 前馈神经网络详解 |
| `gpt-layernorm.html` | ⚖️ 层归一化详解 |
| `gpt-output.html` | 🎯 输出层与生成详解 |
| `image.png` | Transformer 架构图 |
| `paper_arch.png` / `paper_title.png` | 论文截图素材 |
| `transformer_arch.png` | GPT-2 架构示意图 |

## ✨ 核心特性

### 🎬 5 大交互动画（`transformer-explainer.html`）

1. **QKV 注意力全流程** — 逐步展示 Q×Kᵀ 矩阵乘法、缩放、掩码、Softmax 的完整计算过程，矩阵元素逐个弹出动画
2. **层归一化 (LayerNorm)** — 柱状图可视化归一化前后的数值分布变化
3. **因果掩码 (Causal Mask)** — 4×4 矩阵动画演示"不偷看未来"的掩码机制
4. **前馈网络 (FFN)** — 扩展→激活→压缩的维度变化可视化
5. **位置编码** — 对比"鲸鱼是帅哥"与"帅哥是鲸鱼"，直观展示位置信息的重要性

### 📊 前向传播数据流

- 完整的 11 步 token 数据流可视化（从输入到预测输出）
- **KaTeX 数学公式渲染**，专业美观
- **可调速度控制**：正常(1.2s)、较慢(3s)、极慢(5s)、手动逐步

### 🎨 设计亮点

- 深色主题 + 渐变色卡片，视觉效果精美
- 全中文界面，适合国内教学场景
- 响应式布局，支持不同屏幕尺寸
- 使用 KaTeX 渲染数学公式

## 🛠️ 技术栈

- **HTML5 + CSS3 + Vanilla JavaScript**（无框架依赖）
- **Canvas API** — 绘制矩阵动画
- **KaTeX** — 数学公式渲染（CDN 引入）
- **Google Fonts (Noto Sans SC, Inter)** — 字体

## 📝 使用场景

- 大学课堂 LLM/Transformer 教学
- 技术分享与宣讲
- 自学 Transformer 架构原理

## 📄 License

MIT

---

*Made with ❤️ by OUCHPC*
