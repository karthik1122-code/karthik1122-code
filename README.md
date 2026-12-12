### Karthik Uppari

CS (AI/ML) student at NIAT, Hyderabad. I build AI products and test them until the numbers hold up: evaluation sets, regression gates and approval steps, not just demos.

Open to internships. [Portfolio](https://karthikuppari.vercel.app) | [LinkedIn](https://www.linkedin.com/in/karthik-uppari-4005a7373) | upparikarthik505@gmail.com

#### Machine learning

| Project | What it is | Measured |
|---|---|---|
| [TinyGPT](https://github.com/karthik1122-code/tinygpt) | Byte-level BPE tokenizer and a GPT written from scratch in PyTorch, trained on CPU | Vocab 512 reached 2.199 val bits/byte at 2,000 steps, beating 256 and 1024 at fixed compute |
| [evalkit](https://github.com/karthik1122-code/evalkit) | Evaluation harness for LLM and RAG systems with caching and bootstrap confidence intervals | Retrieval adds 34.6 points of exact match for flan-t5-base, 95% CI [+15.4, +53.8] |

#### Products

| Project | What it is | Measured |
|---|---|---|
| [DocuMind](https://github.com/karthik1122-code/documind) | Answers questions about the Express 5 docs with the exact source sentence, or says it isn't there | recall@5 91.4% on 35 answerable questions, 15 of 15 unanswerable refused |
| [RecoverFlow](https://github.com/karthik1122-code/recoverflow) | Failed Razorpay payment recovery: rules diagnose, a policy layer decides, a person approves | 46 of 47 on its regression set, 0 unsafe actions, one record per 200 duplicate webhooks |
| [AgentGate](https://github.com/karthik1122-code/agentgate) | Policy gate for AI agent tool calls with second-person approval and a tamper-evident log | 0 of 44 attack calls executed, 0 of 12 legitimate calls blocked |
| [CogniSpace](https://github.com/karthik1122-code/cognispace) | Notes, docs and a sprint board with an AI Copilot that edits the page you're on | 45 server tests |
| [SpendLog](https://github.com/karthik1122-code/spendlog) | Expense tracker small enough to explain end to end | 23 API tests |

Every number above comes from a command in that repo's README, so you can rerun it.

#### Now

Daily competitive programming, and working through how language models are built from scratch.
