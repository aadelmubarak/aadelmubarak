# Hi, I'm Aadel Mubarak 👋

### AI/ML · Cybersecurity · AI Security · Cloud Security

I build at the point where AI meets cybersecurity: using AI to detect attacks, and protecting AI systems from being attacked.

B.Tech in AI & Data Science (3rd year) · Google Cybersecurity Certificate · 3-month cybersecurity internship · Hackathon winner · CTF player

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge)](https://www.linkedin.com/in/aadel-mubarak-66b45b251) [![Lineage](https://img.shields.io/badge/Lineage-Live_demo-2DA44E?style=for-the-badge)](https://secure-rag-pipeline-aadelmubarak.vercel.app) [![AI SOC Lab](https://img.shields.io/badge/AI_SOC_Lab-Live_demo-2DA44E?style=for-the-badge)](https://ai-soc-lab.vercel.app)

## 🧬 Featured project: Lineage, secure RAG with Knowledge Recall

A RAG system that assumes its knowledge base **will** be poisoned. When a bad document gets through, Lineage traces it to **every answer and every user it reached**, re-answers those questions without it, and alerts only the people whose answer changed, without leaking documents they are not allowed to see.

<a href="https://secure-rag-pipeline-aadelmubarak.vercel.app"><img src="assets/lineage-recall.png" alt="Lineage Blue Team Monitor showing the blast radius of a revoked poisoned document" width="800"></a>

- **Signed provenance:** every document is hashed and signed (Ed25519), and every answer is recorded in a tamper-evident, hash-chained ledger.
- **Knowledge Recall:** revoke a source and see its blast radius in under 10 ms.
- **Defense in depth:** injection scoring, access control before ranking, trust-weighted retrieval, spotlighting, canary tokens, an influence gate and PII redaction.

On my small offline benchmark (12 attacks, 12 benign questions, 138 access probes):

| | Naive RAG | Lineage |
|---|---|---|
| Attacks that succeeded | 12 / 12 | **0 / 12** |
| Benign questions answered correctly | 6 / 12 | **12 / 12** |
| Unauthorized chunks put in context | 56 | **0** |

Mapped to the **OWASP Top 10 for LLM Applications** and **MITRE ATLAS**. The test set is small by design, so I treat these as regression results, not research claims.

**Built with:** Python · FastAPI · React · Groq (Llama 3.3 70B) with an offline fallback · Vercel

**[Live demo](https://secure-rag-pipeline-aadelmubarak.vercel.app)** · **[Code and full results](https://github.com/aadelmubarak/secure-rag-pipeline)**

## 🛡️ AI SOC Lab

A small security lab that detects **five Windows attack techniques**, uses a **local AI** to explain the alerts, and protects that AI from **prompt injection** hidden in the logs.

In a small test on synthetic logs, hidden messages tricked the unprotected AI into downgrading **34 of 100** alerts. With the full guard, that dropped to **0**.

**Built with:** Python · Wazuh · Ollama · MITRE ATT&CK

**[Live demo](https://ai-soc-lab.vercel.app)** · **[Code](https://github.com/aadelmubarak/ai-soc-lab)** · **[Test results and limits](https://github.com/aadelmubarak/ai-soc-lab/blob/main/RESULTS.md)**

## 💻 More projects

| Project | What it is |
|---|---|
| [Rockfall Prediction](https://github.com/aadelmubarak/rockfall-prediction-aiml) | Dashboard prototype for mine rockfall risk, using sample data. Built with React and TypeScript. |
| [Deep Learning](https://github.com/aadelmubarak/Deep-Learning) | My deep learning lab exercises |

## 🔭 What I'm exploring

| Area | Topics |
|---|---|
| 🔐 AI security | RAG poisoning, prompt injection and LLM defenses |
| 🤖 AI/ML | Deep learning and LLMs |
| 🛡️ Cybersecurity | Threat detection and log analysis |
| ☁️ Cloud security | Identity, access and secure configuration |

## 🤝 Let's connect

I'm looking for AI security and ML security roles and Master's opportunities, especially in New Zealand. Find me on [LinkedIn](https://www.linkedin.com/in/aadel-mubarak-66b45b251).
