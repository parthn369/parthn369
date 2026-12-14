# Parth Nimbalkar

**Quantitative research · machine learning · trading systems** (Atlanta, Georgia Tech)

I build research pipelines that go from raw market data to a tested trading or allocation decision: clean point-in-time data, honest out-of-sample splits, and code that someone else can rerun. I use AI coding agents (Claude Code) as a daily part of that workflow for research, building and review, while I own the design decisions and the validation.

## Featured projects

| Project | What it is | How it is used in practice | Stack |
|---|---|---|---|
| [**self-driving-portfolio**](https://github.com/parthn369/self-driving-portfolio) | Agentic strategic asset allocation for 13 assets. LLM "judges" pick methods and blends; Python computes every number. 2007–2026 out-of-sample replay against an investment policy statement. | How an allocator or OCIO could use LLMs safely: the model gives judgement and deterministic code keeps authority over the numbers | Python, LLM agents, Jupyter |
| **latency-trading-strategy** *(private, available on request)* | Low-latency taking strategy on a cycle-level exchange simulator. It infers the instrument from the bid four clocks before the symbol arrives, so orders reach the exchange first. It uses a sunk-fee execution rule and is validated by sub-period consistency, block bootstrap and walk-forward tests. **+$78k net vs −$54k baseline**, capturing 74% of the latency-limited ceiling. | How HFT firms decide when to commit an order before all the market data has arrived (FPGA cut-through trading), and how performance researchers split PnL into speed, selection and fees | Hardware-style DSL, Python |
| [**market-impact-models**](https://github.com/parthn369/market-impact-models) | Market microstructure: order-flow imbalance, Hawkes-process MLE (branching ratio), propagator impact kernels and a depth-scaled propagator. Each one is checked on simulated limit order books with known ground truth. | Execution algos and TCA (how fast and when to slice an order), OFI quote skewing for market makers, Hawkes branching as a flash-crash warning | Python, NumPy, SciPy |
| [**ercot-virtual-bidding**](https://github.com/parthn369/ercot-virtual-bidding) | Forecasts and trades the ERCOT day-ahead/real-time spread with look-ahead-tested features, edge thresholds, conviction sizing and knapsack allocation. Sharpe 2.6 on the 2025 test year after costs. | The daily INC/DEC virtual-bidding workflow of power traders under collateral limits | Python, scikit-learn |
| [**crypto-stat-arb**](https://github.com/parthn369/crypto-stat-arb) | Hourly market-neutral stat-arb on 40 tokens: rolling PCA eigenportfolios, OU residuals, s-score signals; tested through the 2022 crash. | The Avellaneda–Lee residual-reversion engine used on equity stat-arb desks, plus eigenvalue-based regime risk | Python, NumPy, pandas |
| [**delta-hedging-engine**](https://github.com/parthn369/delta-hedging-engine) | C++ Black–Scholes engine: implied vol by bisection, discrete delta hedging on simulated and real GOOG option data. | The hedge loop and P&L attribution an options market maker runs all day | C++11 |

## Earlier work

[NLP sentiment](https://github.com/parthn369/amazon-review-sentiment-analysis) · [Live tweet sentiment](https://github.com/parthn369/live-tweet-sentiment-elections) · [Face detection (OpenCV)](https://github.com/parthn369/realtime-face-detection-opencv) · [CNN classifier](https://github.com/parthn369/cats-vs-dogs-cnn) · [MNIST ANN](https://github.com/parthn369/mnist-digit-classifier-ann) · [Campground review app (Node/Mongo)](https://github.com/parthn369/campground-review-app)

## Toolkit

**Quant:** time-series and regime models, PCA / factor models, Ornstein–Uhlenbeck, GARCH, Black–Scholes and the Greeks, backtesting, transaction-cost analysis
**ML:** scikit-learn, gradient boosting, regularised regression, deep learning (Keras)
**Engineering:** Python (pandas, NumPy, polars), C++, SQL, Git, LLM agent pipelines
