# RatePulse 人工智能竞赛演示

本仓库保存
[`rates-liquidity-agent`](https://github.com/DingYida111/rates-liquidity-agent)
项目的中文 Beamer 演示稿，可直接与 Overleaf 同步。

## 交付内容

- `main.tex`：11 页、16:9 中文 Beamer 源码。
- `main.pdf`：已编译的最终演示文件。
- `assets/dashboard-execution.png`：询价流动性决策工作台。
- `assets/dashboard-books.png`：组合关系与集中度工作台。
- `assets/dashboard-pnl.png`：官方账本盈亏归因工作台。
- `assets/qlib-workbench.png`：隔离的 Qlib 研究报告页。

所有截图均来自 `rates-liquidity-agent` 提交 `6f09802`。展示分析使用确定性合成
样例，不代表真实内网数据、影子运行或生产表现。

## 本地编译

```bash
latexmk -xelatex main.tex
```

## Overleaf 设置

将 `main.tex` 设为主文档，并将编译器选择为 XeLaTeX。源码只使用 Overleaf
标准 TeX Live 中的 Beamer、CTeX、Fandol 字体、TikZ 和图像包，不需要网络资源或
Shell Escape。

## 演示结构

1. 利率交易痛点与可审计决策需求。
2. 确定性核心、智能助手与 Qlib 研究侧车的职责边界。
3. 询价执行、组合网络和官方盈亏三类真实工作台。
4. 智能助手的工具调用、权限约束和故障回退。
5. 本体层的对象卡、别名、能力问题与证据权威。
6. Qlib 研究增强、验证证据和内网影子路线。
