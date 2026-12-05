# Vineet Tiwari — AI/ML Engineer Portfolio

[![Live Portfolio](https://img.shields.io/badge/Live-Portfolio-emerald?style=for-the-badge&logo=googlechrome)](https://vineetiitg.github.io)
[![GitHub](https://img.shields.io/badge/GitHub-Vineetiitg-181717?style=for-the-badge&logo=github)](https://github.com/Vineetiitg)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-vineet--tiwari971-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/vineet-tiwari971/)

Hey, welcome! 👋 Explore the real-time AI systems, autonomous agents, and live demos I've built.

---

## 🎨 Design System

- **Dark Theme (Default):** Rich Charcoal Black (`#121214`) canvas with elevated zinc surfaces (`#1a1a1e` / `#222228`), crisp borders, and off-white typography (`#f4f4f5`).
- **Light Theme:** Soft Alabaster White canvas (`#f8f9fa`) with pure white card surfaces (`#ffffff`), slate borders, and deep charcoal text (`#0f172a`).
- **Interactive Dock:** Minimalist social controls with animated hover states, instant tooltips, and one-click email copying.
- **Theme Switcher:** Seamless header toggle with animated Sun/Moon icons, state persistence via `localStorage`, and zero flash on initial load.

---

## 🚀 Featured Projects

### 1. Agentic Support Copilot — Self-Correcting RAG & Semantic Cache System
- **Tech Stack:** Python, FastAPI, LangGraph, Qdrant, Redis, PostgreSQL 16, Cohere / FlashRank, Docker, AWS EC2, React
- **Live Demo:** [https://supportcopilot.me](https://supportcopilot.me)
- **GitHub:** [Vineetiitg/Agentic-Support-Copilot](https://github.com/Vineetiitg/Agentic-Support-Copilot)
- **Highlights:** Hybrid Dense+Sparse RAG with RRF (100% Source Hit Rate, 97.7% Context Recall, 89.8% Faithfulness), dual-tier Redis + Cross-Encoder semantic cache, LLM-as-a-Judge reflection loops, and 3-tier guardrails across a 7-container AWS EC2 deployment.

### 2. FlashServe-Lite — Paged KV Cache & Continuous Batching LLM Engine
- **Tech Stack:** PyTorch (CUDA), FastAPI, bitsandbytes, SSE, React 18, Prometheus, Docker
- **GitHub:** [Vineetiitg/flashserve-lite](https://github.com/Vineetiitg/flashserve-lite)
- **Highlights:** Virtual-memory `PagedKVCache` with greedy token-for-token parity, iteration-level `ContinuousBatchingScheduler` (6.33x throughput speedup at N=4), INT4/INT8 quantization benchmarks (up to 61.6% peak VRAM reduction), and `SpeculativeDecoder`.

### 3. SafeChat — Multilingual Toxic Chat Moderation & Detoxification System
- **Tech Stack:** PyTorch, Hing-RoBERTa (LoRA), FastAPI, Gemini 2.5, WebSockets, PostgreSQL, MongoDB, Redis, AWS EC2
- **Live Demo:** [https://safechat.supportcopilot.me](https://safechat.supportcopilot.me)
- **Hugging Face Model:** [vineet88/hingbert-toxicity-finetuned](https://huggingface.co/vineet88/hingbert-toxicity-finetuned)
- **GitHub:** [Vineetiitg/Safechat](https://github.com/Vineetiitg/Safechat)
- **Highlights:** Fine-tuned Hing-RoBERTa (7.95ms GPU forward pass, 0.9451 ROC-AUC, 0.7154 Macro F1 on 37.2k samples) paired with Gemini 2.5 Flash escalation and script-preserving WebSocket detoxification.

### 4. Open Source Contributions
- **Google DeepMind (`google-deepmind/gbench`):** [PR #20 (Merged)](https://github.com/google-deepmind/gbench/pull/20) — 3-stage task coverage tracking & macro win-rate breakdowns for `gdpval`.
- **CVXPY (`cvxpy/cvxpy`):** [PR #3646 (Merged)](https://github.com/cvxpy/cvxpy/pull/3646) — Fixed Uno NLP solver infeasible status mapping.

---

## 📁 Repository Structure

```
Vineetiitg.github.io/
├── index.html              # Core single-page portfolio layout & semantic markup
├── css/
│   └── style.css           # Design tokens, Charcoal Black & Alabaster White themes
├── js/
│   └── main.js             # Vanilla JS for header blur, theme toggle & interaction
└── assets/
    ├── favicon.svg         # Monospace "VT" warm amber favicon
    └── avatar-placeholder.svg  # Minimalist avatar graphic
```

---

## 💻 Local Preview

No package managers or build tools are required. Open `index.html` directly in your browser or run a lightweight local server:

```bash
# Using Python built-in HTTP server:
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

---

## 📬 Contact & Connect

- **Developer:** Vineet Tiwari
- **Email:** [vineettiwari971@gmail.com](mailto:vineettiwari971@gmail.com)
- **GitHub:** [@Vineetiitg](https://github.com/Vineetiitg)
- **LinkedIn:** [linkedin.com/in/vineet-tiwari971](https://www.linkedin.com/in/vineet-tiwari971/)
- **Twitter / X:** [@VINEETTIWARI971](https://x.com/VINEETTIWARI971)
- **Location:** Gwalior, Madhya Pradesh, India
