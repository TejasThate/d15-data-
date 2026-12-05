# Day 3 Summarized Notes: Agent Reasoning, Landmark Papers & 4 Design Patterns (Visual Guide)

**Goal:** Understand the theoretical architecture behind modern AI agents (Planning, Memory, Tool Use, ReAct, Reflexion, Toolformer, and Andrew Ng's 4 Design Patterns) through graphs and flow diagrams before coding ReAct + Reflection from scratch on Day 4.

**Primary Sources:**
- [Lilian Weng — LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)
- Papers: [ReAct (2210.03629)](https://arxiv.org/abs/2210.03629) | [Reflexion (2303.11366)](https://arxiv.org/abs/2303.11366) | [Toolformer (2302.04761)](https://arxiv.org/abs/2302.04761)
- [Andrew Ng — Agentic AI (Modules 1, 2, 5)](https://www.deeplearning.ai/courses/agentic-ai/)
- [Microsoft — AI Agents for Beginners (Lessons 1–3)](https://github.com/microsoft/ai-agents-for-beginners)

---

## 1. The Complete Agent Architecture (Lilian Weng Map)

```mermaid
flowchart TD
    LLM["LLM Core (Agent Brain)"] --> P["1. Planning"]
    LLM --> M["2. Memory"]
    LLM --> T["3. Tool Use"]

    P --> P1["Task Decomposition (Subgoals / CoT / Tree of Thoughts)"]
    P --> P2["Self-Reflection (Critique Past Failures & Refine)"]

    M --> M1["Short-Term Memory (Current Context Window)"]
    M --> M2["Long-Term Memory (External Vector DB / Retrieval)"]
    M --> M3["Episodic Memory (Saved Lessons Across Trials)"]

    T --> T1["APIs & Web Search"]
    T --> T2["Code Execution & Calculators"]
    T --> T3["Databases & Local Files"]
```

| Pillar | What It Solves | Typical Implementation |
|---|---|---|
| **Planning** | Breaks big ambiguous goals into executable steps | CoT, ToT, explicit step plans, self-critique |
| **Memory** | Retains working state + recalls past facts/lessons | Prompt buffer (short), Vector DB (long), Reflection log |
| **Tool Use** | Overcomes knowledge cutoff, math weakness & inaction | JSON function calling, APIs, Python sandboxes |

---

## 2. Task Decomposition: From CoT to Tree of Thoughts

```mermaid
flowchart LR
    Q["Complex Goal"] --> Z["Zero-Shot: Direct Guess"]
    Q --> C["Chain-of-Thought: Linear Step 1 → Step 2 → Answer"]
    Q --> T["Tree-of-Thoughts: Explore Multiple Branches & Prune Weak Paths"]
    T --> B1["Branch A (Valid)"] --> R["Best Path Selected"]
    T --> B2["Branch B (Dead End - Pruned)"]
```

- **CoT:** Single linear path—if Step 1 is wrong, the rest fails silently.
- **ToT:** Explores multiple reasoning paths, evaluates intermediate states, and backtracks from dead ends.

---

## 3. Landmark Paper #1: ReAct (Reasoning + Acting)

**Core Problem Solved:** Pure reasoning (*CoT-only*) hallucinates unknown facts; pure acting (*Act-only*) loses track of multi-step goals. **ReAct interleaves both.**

```mermaid
flowchart LR
    subgraph A["CoT Only (No Tools)"]
        A1["Thought 1"] --> A2["Thought 2"] --> A3["Hallucinated Fact!"]
    end

    subgraph B["Act Only (No Reasoning)"]
        B1["Action 1"] --> B2["Obs 1"] --> B3["Action 2 (Drifts Off-Goal)"]
    end

    subgraph C["ReAct (Synergized Loop)"]
        C1["Thought: What do I need next?"] --> C2["Action: Call Search / Tool"]
        C2 --> C3["Observation: Real Tool Output"]
        C3 --> C4{"Enough Info?"}
        C4 -->|No| C1
        C4 -->|Yes| C5["Final Grounded Answer"]
    end
```

---

## 4. Landmark Paper #2: Reflexion (Verbal Reinforcement Learning)

**Core Trick:** Instead of updating neural network weights via expensive RL gradients, the agent stores **verbal self-reflections** in episodic memory to do better on the next trial.

```mermaid
flowchart LR
    M["Episodic Memory (Past Reflections)"] --> ACT["Actor Agent (Generates Trajectory)"]
    ACT --> ENV["Environment / Task Execution"]
    ENV --> EVAL["Evaluator (Pass / Fail / Score)"]
    EVAL -->|"Success"| DONE["Return Final Solution"]
    EVAL -->|"Failed (Trial < Max)"| REFL["Self-Reflection LLM (Why did I fail?)"]
    REFL -->|"Append Verbal Lesson"| M
```

- **Key Difference from Standard Prompting:** Failures become **structured verbal lessons** injected into the prompt on Trial 2, Trial 3, etc.

---

## 5. Landmark Paper #3: Toolformer (Self-Supervised Tool Learning)

**Core Trick:** Teaches an LLM *when* and *how* to call APIs without huge human-labeled datasets—by keeping only API calls that actually **lower next-token prediction loss**.

```mermaid
flowchart LR
    RAW["Plain Text Corpus"] --> GEN["LLM Inserts Candidate API Calls"]
    GEN --> EXEC["Execute APIs & Inject Real Outputs"]
    EXEC --> FILTER{"Did API Output Reduce Future Token Loss?"}
    FILTER -->|"Yes (Helpful)"| KEEP["Keep Sample for Fine-Tuning"]
    FILTER -->|"No (Noise)"| DROP["Discard API Call"]
```

---

## 6. Andrew Ng's 4 Agentic Design Patterns (Visual Blueprint)

### Pattern 1: Reflection (Self-Correction Loop)

```mermaid
flowchart LR
    IN["Prompt"] --> GEN["Generate v1"]
    GEN --> CHK["Critique (LLM Judge OR External Error / Test / SQL Output)"]
    CHK -->|"Needs Fix"| REV["Revise Output"]
    REV --> CHK
    CHK -->|"Passes Criteria / Max Loops"| OUT["Final Output"]
```

### Pattern 2: Tool Use (Action & Grounding)

```mermaid
flowchart LR
    U["User Question"] --> LLM["LLM Picks Tool + JSON Args"]
    LLM --> PY["Host Code Executes Tool (Web / DB / Python / MCP)"]
    PY --> OBS["Return Result or Structured Error"]
    OBS --> LLM
    LLM --> ANS["Grounded Answer"]
```

### Pattern 3: Planning (Dynamic Decomposition + Re-Planning)

```mermaid
flowchart TD
    G["High-Level Goal"] --> PL["Planner Creates Step List"]
    PL --> EX["Execute Next Step"]
    EX --> OK{"Step Succeeded?"}
    OK -->|Yes| MORE{"More Steps Left?"}
    MORE -->|Yes| EX
    MORE -->|No| FIN["Synthesize Final Result"]
    OK -->|No| REPL["Re-Plan Remaining Steps"]
    REPL --> EX
```

### Pattern 4: Multi-Agent Collaboration (Roles & Topologies)

```mermaid
flowchart TD
    subgraph T1["Sequential Handoff"]
        R1["Researcher"] --> W1["Writer"] --> C1["Editor"]
    end

    subgraph T2["Supervisor Pattern"]
        SUP["Supervisor"] <--> A1["Researcher"]
        SUP <--> A2["Coder"]
        SUP <--> A3["Critic"]
    end

    subgraph T3["Hierarchical"]
        MGR["Lead Manager"] --> SUB1["Research Sub-Team"]
        MGR --> SUB2["Engineering Sub-Team"]
    end
```

---

## 7. How All Patterns Work Together in One Request

```mermaid
sequenceDiagram
    participant U as User
    participant P as Planner / Supervisor
    participant A as Worker Agent
    participant T as External Tool
    participant C as Critic / Reflection

    U->>P: Give complex multi-step goal
    P->>A: Assign Step 1 (Thought + Plan)
    A->>T: Action (API / Search / Code)
    T-->>A: Observation (Real Data or Error)
    A->>C: Draft Result
    C-->>A: Critique (Missing citation / fix calc)
    A->>P: Revised Verified Step Output
    P-->>U: Final Synthesized Answer
```

---

## 8. Day 3 Action Checklist

- [ ] Map Lilian Weng's 3 pillars (**Planning, Memory, Tool Use**) in `notes.md`.
- [ ] Write a **3-line summary** per paper (*Problem / Trick / Result*) for **ReAct**, **Reflexion**, and **Toolformer**.
- [ ] Watch Andrew Ng's selected **Agentic AI** videos (Modules 1, 2, 5).
- [ ] Clone [Microsoft: AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners) and run **Lessons 1–3** (tweak at least 1 prompt or tool per notebook).

---

## 9. Challenging Questions (Try Before Checking Section 10!)

1. **CoT vs. Act-Only vs. ReAct Failure Paths:**  
   Suppose an agent must answer: *"What is the current CEO's age multiplied by 2 for Company X?"* Trace how **CoT-only** fails and how **Act-only** fails—and pinpoint what **ReAct** adds to solve both.

2. **Reflexion's Limit (No Weight Updates):**  
   Why is Reflexion called *"verbal reinforcement learning,"* what sits inside its Episodic Memory, and describe a scenario where Reflexion keeps failing even after 5 reflection trials.

3. **Toolformer's Zero-Human-Label Trick:**  
   How does Toolformer mathematically decide during training data generation whether an inserted `[Calculator(...)]` or `[Search(...)]` call is actually worth keeping vs. deleting?

4. **Static Planning vs. Dynamic Re-Planning:**  
   Your agent builds a 4-step plan upfront: `1. Search API docs -> 2. Download CSV -> 3. Train model -> 4. Email summary`. At runtime, Step 2 fails with `404 Not Found`. What happens in a **static linear planner**, and how does **dynamic re-planning** fix it?

5. **Designing the 3 Memory Types Together:**  
   Using Lilian Weng's architecture, classify these three pieces of data into **Short-Term Memory**, **Long-Term Semantic Memory**, or **Episodic Reflection Memory**—and justify why each shouldn't live in the others:  
   - **A:** 500 company PDF policy documents  
   - **B:** *"Last time I queried the sales table, `revenue` was stored in cents, not dollars"*  
   - **C:** The last 4 messages and tool outputs in the current conversation

---

## 10. Solutions & Explanations

### Q1 Solution: CoT vs. Act-Only vs. ReAct

```mermaid
flowchart LR
    C["CoT-Only"] --> C_F["Guesses outdated CEO & wrong age → Hallucinates"]
    A["Act-Only"] --> A_F["Calls Search('Company X') blindly → Forgets age or x2"]
    R["ReAct"] --> R_S["Thought → Search CEO → Obs → Search Age → Obs → Calc x2 → Answer"]
```

- **Explanation:** **CoT-only** has no external grounding so it invents stale or fake facts. **Act-only** has tools but lacks an explicit reasoning trace linking sub-goals together. **ReAct** forces the model to state *why* it needs a tool (`Thought`), call it (`Action`), inspect real data (`Observation`), and carry state cleanly to the next step.

### Q2 Solution: Reflexion's Verbal RL & When It Fails
- **Answer:** Reflexion replaces numeric gradient updates with **natural-language lessons** written by a Self-Reflection LLM after an Evaluator flags failure, storing them in an **Episodic Memory buffer** injected into subsequent trials.
- **When it still fails:**
  1. **Missing Capability / Bad Tool:** No amount of self-critique helps if the agent literally lacks a needed tool (e.g., private DB access) or the underlying model cannot solve the domain logic.
  2. **Weak Evaluator Signal:** If the Evaluator gives vague feedback (*"Answer is wrong"*) without unit-test errors or ground-truth hints, the agent repeats the same mistake with different wording.

### Q3 Solution: Toolformer's Loss-Filtering Trick
- **Answer:** Toolformer compares the model's cross-entropy prediction loss on the tokens **immediately following** the API position **with** the API result injected vs. **without** calling the API.
- **Explanation:** If knowing the API result makes the next real tokens in the text significantly easier to predict (loss drops past a threshold), the API call is genuinely useful and kept for fine-tuning; otherwise it is pruned as noise. No manual human labeling of tool calls is required.

### Q4 Solution: Static Planning vs. Dynamic Re-Planning
- **Answer:** A static planner blindly marches into Step 3 (`Train model`) with missing data and crashes or hallucinates results.
- **Fix (Dynamic Re-Planner Loop):** After every executed step, feed the observation (`404 Not Found`) back to the Planner node (`Plan -> Execute 1 Step -> Inspect Result -> Update Remaining Plan`). The re-planner can search for a mirror URL, pick an alternate dataset, or gracefully abort and tell the user *why* Step 2 blocked completion.

### Q5 Solution: Short-Term vs. Long-Term Semantic vs. Episodic Memory
- **A (500 Company PDFs) -> Long-Term Semantic Memory (Vector DB / RAG):** Too massive to fit inside the context window; must be indexed and retrieved by semantic relevance on demand.
- **B ("Revenue is stored in cents, not dollars") -> Episodic Reflection Memory:** A specific behavioral lesson learned from past trial-and-error failures that prevents repeating the exact same bug across future sessions.
- **C (Last 4 messages & tool outputs) -> Short-Term Memory (Context Window):** Immediate working scratchpad required on every turn to preserve active reasoning state before summarizing or discarding stale turns.
