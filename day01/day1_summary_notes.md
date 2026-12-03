# Day 1 Summary Notes: Mental Model, Workflows vs. Agents & Setup

**Goal:** Know when to use a deterministic workflow vs. an autonomous agent, understand LLM core limits, and get a free multi-provider Python setup running.

**Primary Sources:**
- [Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Andrej Karpathy — Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g)

---

## 1. Workflows vs. Agents (The Most Important Distinction)

| Dimension | Workflow | Autonomous Agent |
|---|---|---|
| **Control Flow** | Predefined by your code (`if/else`, fixed sequence) | Dynamically chosen by the LLM in a loop |
| **Predictability** | High — easy to test and bound | Lower — path varies per input |
| **Cost & Latency** | Low and predictable | Higher (multiple LLM + tool round-trips) |
| **Best Used When** | Steps are clear and repeatable | Open-ended tasks where the number of steps isn't known upfront |

> **Golden Rule:** Always pick the **simplest solution** that works. Don't build an autonomous agent when a deterministic workflow (or single prompt) solves the problem reliably.

---

## 2. The 5 Core Agentic Building Blocks

1. **Prompt Chaining:** Break a task into fixed sequential steps (`Output A -> Validation Gate -> Prompt B`).
2. **Routing:** Classify the input first, then forward it to a specialized prompt, tool, or cheaper/stronger model.
3. **Parallelization:** Run multiple LLM calls at once—either **Sectioning** (independent subtasks) or **Voting** (run $N$ times for consensus/confidence).
4. **Orchestrator-Workers:** A central LLM dynamically decomposes a complex problem, delegates subtasks to worker LLMs, and synthesizes results.
5. **Evaluator-Optimizer:** One LLM generates a response; a second LLM critiques it and triggers revision cycles until criteria are met (or `max_retries` hits).

---

## 3. LLM Mental Model & Why Agents Need Tools (Karpathy)

- An LLM is a **stateless next-token predictor** conditioned solely on what fits in its **context window** (system prompt + conversation + retrieved text + tool outputs).
- **4 Inherent LLM Limitations** that justify tool-using agents:
  1. **Hallucinations:** Predicts plausible text, not guaranteed facts.
  2. **Knowledge Cutoff:** Cannot see live, private, or post-training data.
  3. **Weak Exact Computation:** Unreliable at exact math, multi-step arithmetic, or precise code execution without a tool.
  4. **Finite Context Window:** Long, noisy logs degrade reasoning accuracy and increase cost.
- **Takeaway:** Tools act as the LLM's *eyes and hands* (fresh data + deterministic execution), while the agent loop lets it observe real results before deciding what to do next.

---

## 4. Day 1 Action Checklist

- [ ] Create local virtual environment (`python -m venv venv`) and install `python-dotenv`, `openai`, `google-genai`.
- [ ] Grab **at least 2 free LLM providers** (e.g., [Google AI Studio](https://aistudio.google.com) + [Groq](https://console.groq.com), or [Ollama](https://ollama.com) locally).
- [ ] Store API keys in `.env` (never hardcode keys in scripts).
- [ ] Run a tiny `hello_agent.py` test confirming structured JSON output from two providers.

---

## 5. Challenging Questions (Answer Before Moving to Day 2)

1. **Workflow vs. Agent Over-Engineering:**  
   You are building a support system that classifies incoming tickets into *Billing*, *Bug Report*, or *Password Reset*, runs one fixed database lookup, and sends a templated reply. Why would replacing this with an autonomous ReAct agent likely make the system **worse** in production?

2. **Evaluator-Optimizer Failure Mode:**  
   In an Evaluator-Optimizer loop, what happens to latency, cost, and answer quality if the Evaluator's rubric is vague or overly strict—and how should your code behave cleanly when `max_retries` is exhausted?

3. **Context Window Poisoning in Loops:**  
   Since LLMs are stateless and carry state through the context window, what happens by Step 5 of an agent loop if Step 2 returns a 15,000-token raw HTML dump from a web tool? How would you prevent that before feeding the observation back to the model?

4. **Prompt Chaining vs. Orchestrator-Workers:**  
   Both break big tasks into subtasks. Give a concrete coding or research scenario where **Prompt Chaining** breaks down and **Orchestrator-Workers** is genuinely required—and explain why.

5. **The "Reply in JSON" Trap:**  
   If a downstream Python function calls `json.loads()` on an LLM response, why is writing *"Please respond only in valid JSON"* inside your system prompt still unsafe for production—and what API-level feature fixes this?
