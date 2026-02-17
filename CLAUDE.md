# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Environment

- **OS**: Windows 11 Pro, bash shell — use Unix syntax (forward slashes, `/dev/null`, etc.)
- **Python**: 3.11.8, virtual environment at `~/Desktop/hong_py/`
- **Node.js**: v24.13.1
- **Git user**: yhy (yuliz@naver.com)

## Python Virtual Environment

Always activate before running Python scripts:

```bash
source ~/Desktop/hong_py/Scripts/activate
```

Key packages available: pandas, numpy, scipy, scikit-learn, mlxtend, lifelines, hmmlearn, matplotlib, jupyter.

## Jupyter Notebooks

```bash
jupyter notebook
```

Existing notebooks are in `~/Desktop/hong_py/BTC/` (Bitcoin analysis) and `~/Desktop/hong_py/Scripts/Work/`.

## Related Projects (outside this repo)

- **Markov Chain Analysis**: `~/Desktop/markov_chain_analysis.py` — automotive diagnostic/repair correlation using Markov Chains, HMMs, association rules, survival analysis.
- **Bitcoin Trading Analysis**: `~/Desktop/hong_py/BTC/` — BTCUSDT Bollinger Bands %B backtesting via Binance API, date-stamped notebooks (e.g. `250921.ipynb`), Korean font configured for chart labels.
