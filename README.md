# RatePulse AI Competition Beamer Deck

This repository contains the competition presentation for
[`rates-liquidity-agent`](https://github.com/DingYida111/rates-liquidity-agent).
It is designed for direct synchronization with Overleaf.

## Deliverables

- `main.tex`: 10-slide, 16:9 Beamer source.
- `main.pdf`: compiled presentation for review and delivery.
- `assets/dashboard-execution.png`: live deterministic RFQ decision workspace.
- `assets/dashboard-books.png`: Book relationship and concentration workspace.
- `assets/dashboard-pnl.png`: official-ledger PnL attribution workspace.
- `assets/qlib-workbench.png`: isolated Qlib research report.

All screenshots were generated from `rates-liquidity-agent` commit `6f09802`.
The displayed analyses use deterministic synthetic fixtures and are not claims
of real intranet or production performance.

## Compile locally

```bash
latexmk -pdf main.tex
```

The source uses standard packages available in Overleaf's TeX Live image:
Beamer, Source Sans Pro, TikZ, booktabs, graphicx, and ragged2e.

## Overleaf

Set `main.tex` as the main document and use pdfLaTeX. The repository does not
require shell escape, external fonts, or network assets.

## Narrative

The deck is written for an AI competition judging panel:

1. The rates decision problem.
2. The separation of deterministic calculation, AI explanation, and research.
3. RFQ liquidity decisioning.
4. Book network intelligence.
5. Official-ledger PnL attribution.
6. Bounded Copilot authority.
7. Isolated Qlib research.
8. Validation evidence and explicit limitations.
9. Governed intranet roadmap.
