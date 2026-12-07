### Pasquale Alessandro Denora

AI & Data Science master's student (double degree, Politecnico di Bari and Université Côte d'Azur).
I build **machine learning for finance**: models that read financial text, tools that check what LLMs say about
markets, and the statistics that tell a real result from a lucky backtest.

The first five finance projects below are built to be rerun: one command per step, an architecture diagram,
measured runtime and memory, a limitations section, and a Docker image that CI builds and tests on every push.

**Finance and ML**

- [**earnings-tone-pipeline**](https://github.com/Alexden28/earnings-tone-pipeline) · [live dashboard](https://alexden28.github.io/earnings-tone-pipeline/):
  end to end from SEC filings to a backtest. A fine-tuned RoBERTa reads 256,620 sentences of 4,650 earnings
  releases: the market prices a change in tone within two days (+1.9% between the extreme fifths, t = 6.2),
  and nothing is left to trade afterwards. The README shows what a review by AI agents changed before publishing.
- [**finllm-qa**](https://github.com/Alexden28/finllm-qa): fact-checks LLM-written financial
  commentary against SEC EDGAR and FRED data. Every number, direction word, period and company
  is traced back to the source. Four small open LLMs told to use only the facts
  still contradicted the data in 68% of 1,068 commentaries; checker precision 88% in two audits labelled with an AI assistant.
- [**backtest-overfitting-lab**](https://github.com/Alexden28/backtest-overfitting-lab): how much of a
  backtest is luck? 512 industry momentum strategies on 96 years of data, tested with the deflated
  Sharpe ratio, the probability of backtest overfitting and a placebo search on random signals.
- [**equity-vol-forecasting**](https://github.com/Alexden28/equity-vol-forecasting): GARCH, HAR
  and an LSTM forecasting NASDAQ and S&P 500 volatility out of sample (1998–2026), with Diebold-Mariano
  tests, VaR backtests and a volatility-targeting strategy. The LSTM does not beat GARCH(1,1).
- [**finsent-lora**](https://github.com/Alexden28/finsent-lora): financial sentiment with a
  TF-IDF baseline, a fine-tuned RoBERTa, LoRA on Qwen2.5 and zero-shot LLMs, tested in domain
  (Financial PhraseBank) and out of domain (finance tweets). LoRA on Qwen2.5-1.5B ties a fully fine-tuned
  RoBERTa on news (88 macro-F1) but generalises worse to tweets (61 vs 73).
- [**fx-ml-trading-research**](https://github.com/Alexden28/fx-ml-trading-research): a published
  negative result. An MT4 + Python forex bot with an ML filter and a risk manager (demo only),
  and the backtest, Monte Carlo and pre-registered walk-forward tests that found no edge.

**Federated and privacy-preserving learning**

- [**Fed_Avg-vs-Fed_Adam**](https://github.com/Alexden28/Fed_Avg-vs-Fed_Adam): FedAvg against server-side Adam
  (FedAdam) on CIFAR-10 with Flower. With clients that each hold a few classes, FedAdam reaches 37–39% while
  FedAvg at the same learning rate stays at chance. This is the setting of banks that cannot pool customer data.

**LLM security and evaluation**

- [**openclaw-security-study**](https://github.com/Alexden28/openclaw-security-study): indirect
  prompt injection against LLM agents (research internship, INRIA Sophia Antipolis).
- [**Impact-of-Large-Language-Model-on-the-Cognitive-Process**](https://github.com/Alexden28/Impact-of-Large-Language-Model-on-the-Cognitive-Process):
  protocol for measuring cognitive offloading and undue trust in LLM role-playing agents.

**Other**: [ontology enrichment pipeline](https://github.com/Alexden28/Progetto_FLC-main) ·
[KiCad PCB from Python](https://github.com/Alexden28/esp32c3-sensor-node-pcb) ·
[parametric CAD](https://github.com/Alexden28/freecad-parametric-parts) ·
[browser game](https://github.com/Alexden28/neon-swarm)

Python · PyTorch · Hugging Face (transformers, PEFT) · scikit-learn · pandas · arch · Flower ·
Docker · GitHub Actions · Italian (native), English, French

[LinkedIn](https://www.linkedin.com/in/alessandro-denora-33220b238/)
