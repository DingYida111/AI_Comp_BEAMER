# RatePulse 人工智能竞赛演示

本仓库保存
[`rates-liquidity-agent`](https://github.com/DingYida111/rates-liquidity-agent)
项目的中文 Beamer 演示稿，可直接与 Overleaf 同步。

## 交付内容

- `main.tex`：12 页、16:9 中文 Beamer 源码。
- `main.pdf`：已编译的最终演示文件。
- `SPEAKER_NOTES_CN.md`：逐页讲稿提示与内网信息披露口径。
- `assets/dashboard-execution.png`：询价流动性决策工作台。
- `assets/dashboard-books.png`：组合关系与集中度工作台。
- `assets/dashboard-pnl.png`：官方账本盈亏归因工作台。
- `assets/qlib-workbench.png`：隔离的 Qlib 研究报告页。

所有工作台截图均来自 `rates-liquidity-agent` 的确定性合成样例；演示中的固定工程证据更新至
提交 `16ed6fc`。内网能力开发和接入工具已基本完成；由于真实内网数据不能出域，公开演示只说明完成状态、
工程机制和脱敏证据结构，不包含真实业务数值、身份标识、内网路径、凭据或未获批截图。
“内网阶段完成”不等于自动交易承诺，也不替代正式生产授权。

## 本地编译

```bash
latexmk -xelatex main.tex
```

## Overleaf 设置

将 `main.tex` 设为主文档，并将编译器选择为 XeLaTeX。源码只使用 Overleaf
标准 TeX Live 中的 Beamer、CTeX、Fandol 字体、TikZ 和图像包，不需要网络资源或
Shell Escape。

## 演示结构

1. RFQ Flow、组合协同和 PnL 归因三类静态信息痛点。
2. 本体理解、Agent 编排、确定性工具与证据输出的闭环设计。
3. RFQ Flow Intelligence、组合风险分散、交互式 PnL 实验台三项业务创新。
4. 同一 Agent 在三类工作流中的连续追问和界面协作。
5. 本体作为业务操作系统，以及与通用聊天助手的差异。
6. 可测试、可追踪、可回退的工程证据。
7. 内网能力基本完成、数据不出域的披露方式和三层创新总结。
