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

---

## 6. Solutions & Explanations (Try Answering First!)

### Q1 Solution: Workflow vs. Agent Over-Engineering
- **Answer:** A support router with fixed categories, one deterministic lookup, and a templated reply has zero unknown steps—making it a **Routing workflow**, not an agent problem.
- **Explanation:** Putting an autonomous ReAct loop here hurts production in three ways:
  1. **Latency & Cost:** Instead of 1 quick classification call + code, an agent runs multiple LLM thought/action/observation round-trips.
  2. **Reliability Drift:** An autonomous agent might invoke the wrong tool, repeat lookups, or ignore your template wording on edge-case tickets.
  3. **Harder Testing:** Deterministic `if/else` routing is unit-testable; free-form agent loops require trajectory evaluation.

### Q2 Solution: Evaluator-Optimizer Failure Mode
- **Answer:** Vague or overly strict evaluation causes runaway **latency and token costs** and often **degrades answer quality** as the generator over-edits previously correct parts to chase fuzzy feedback.
- **Explanation & Safe Fallback:** Always pair Evaluator-Optimizer loops with:
  1. A **hard cap** (`max_retries = 2` or `3`) and **specific binary/checkable rubric items** (e.g., *"Must cite 2 sources and contain no code syntax errors"* instead of *"Make it better"*).
  2. **Best-so-far tracking:** Store `(draft, score)` at every iteration so when `max_retries` hits, your code returns the **highest-scoring draft** (or flags it for human review) rather than returning an arbitrary last draft or throwing an error.

### Q3 Solution: Context Window Poisoning in Loops
- **Answer:** Because LLMs are stateless, that 15,000-token HTML dump stays inside the prompt for Steps 3, 4, and 5—multiplying token cost on every iteration, diluting attention on your original instructions (*lost in the middle*), and risking context-limit crashes or hidden prompt injection.
- **Explanation & Prevention:** Never pipe raw tool dumps back into the loop. Before appending the observation to message history:
  1. **Parse & Strip:** Convert HTML to clean text/Markdown (strip `<script>`, `<style>`, navbars, and boilerplate).
  2. **Bound Size:** Truncate to a safe ceiling (e.g., max 2,000–4,000 characters) or extract only matching snippets/chunks.
  3. **Summarize Large Outputs:** If full-page context is needed, run a lightweight summarizer step to return structured facts instead of raw markup.

### Q4 Solution: Prompt Chaining vs. Orchestrator-Workers
- **Answer:** Prompt Chaining fails when **the number or type of subtasks cannot be known until runtime**—for instance, *"Investigate why CI tests are failing across this codebase and patch the root cause."*
- **Explanation:**
  - **Prompt Chaining** works for fixed pipelines like `Extract requirements -> Draft SQL -> Check syntax` because every step is known when you write the Python script.
  - **Orchestrator-Workers** is needed for tasks like multi-file codebase debugging or open-ended competitive research, where Step 1 discovers *which* 3 files or 5 competitors actually exist, and the Orchestrator must dynamically spawn one worker per discovered target before synthesizing the findings.

### Q5 Solution: The "Reply in JSON" Trap
- **Answer:** Natural-language prompt rules are probabilistic—the model can still prepend `"Here is your JSON:"`, wrap output in `` ```json `` markdown fences, drop required keys, or return wrong types (e.g., `"10"` instead of `10`), crashing `json.loads()` or downstream key access.
- **Explanation & Fix:** Replace hope-based prompting with **API-level Structured Outputs** (passing a strict JSON Schema / Pydantic model via `response_schema` or `response_format={"type": "json_schema", ...}` with constrained decoding) or **strict Tool/Function Calling schemas**, then validate the parsed payload with **Pydantic** in Python.
