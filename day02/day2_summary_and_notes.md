# Day 2: Prompt Engineering, Tool Schemas & No-Framework Agent Loop

**Goal:** Master system prompts, few-shot examples, structured outputs, and JSON tool schemas—then build a working **3-tool agent loop in plain Python** with zero frameworks.

**Primary Sources:**
- Prompt Engineering: [Anthropic Prompt Engineering Docs](https://docs.claude.com/en/docs/build-with-claude/prompt-engineering/overview) | [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- Function / Tool Calling: [Gemini Function Calling Docs](https://ai.google.dev/gemini-api/docs/function-calling) | [OpenAI Function Calling Guide](https://platform.openai.com/docs/guides/function-calling) | [Anthropic Tool Use Docs](https://docs.claude.com/en/docs/agents-and-tools/tool-use/overview)

---

## Quick Summary (60-Second TL;DR)

- **Prompting for agents is behavioral design:** Your system prompt defines the role, tool-use boundaries, uncertainty policy (*"don't guess—call a tool"*), and failure rules.
- **LLMs never execute tools themselves:** The model only outputs a **structured JSON request** (`tool_name` + `arguments`). Your Python script executes the function, catches errors, and appends the result back into `messages` so the model can observe it.
- **Tool descriptions are prompt engineering:** Poor tool/parameter descriptions cause wrong tool selection and malformed arguments more often than weak model weights.
- **Every agent framework is just a fancy `while` loop:** Before touching LangGraph or CrewAI, build the raw `Think -> Act -> Observe` loop in plain Python with a `max_steps` cap, structured error handling, and sandboxed tools.

---

## Detailed Notes

### 1. Prompt Engineering Essentials for Agents

Unlike one-off chat prompts, agent prompts steer **multi-step decisions**. Three techniques matter most on Day 2:

#### A. System Prompts (The Agent's Operating Contract)
A strong agent system prompt clearly specifies:
1. **Role & Goal:** What the agent does and what "done" looks like.
2. **Tool Policy:** When to use tools vs. answer directly (e.g., *"Always use `calculator` for arithmetic; never compute multi-digit math mentally"*).
3. **Uncertainty & Refusal Policy:** What to do when tools fail or data is missing (e.g., *"If a file or search result lacks the answer, state what is missing rather than guessing"*).
4. **Constraints:** Step budget awareness, formatting rules, and prohibited actions.

#### B. Few-Shot Examples (Showing Instead of Describing)
If an agent repeatedly formats arguments wrong or calls tools unnecessarily, add **2–3 concrete input-to-action examples** inside your prompt:
- **Positive example:** User asks a math + lookup question -> Agent selects `search_web` first, then `calculator`.
- **Negative / abstain example:** User says *"Hi, how are you?"* -> Agent replies directly **without** calling any tool.
- **Edge-case example:** Tool returns an error -> Agent explains the limitation or retries with corrected arguments.

#### C. Structured Outputs (Guaranteed Shapes)
When downstream Python code reads an LLM output, never rely solely on *"Please reply in JSON."*
- Use **Schema-enforced Structured Outputs** (e.g., Pydantic schema / JSON Schema via API `response_schema` or `response_format`) or **strict Tool Calling** schemas.
- Always validate the parsed dictionary with **Pydantic** (`BaseModel`) before passing values into business logic or databases.

---

### 2. How Function / Tool Calling Works Under the Hood

Many beginners assume the LLM directly runs Python functions. In reality, **all execution stays on your machine**:

```text
1. User Prompt + Tool Schemas  --->  [ LLM ]
2. [ LLM ]  --->  Returns tool_call intent: {"name": "calculator", "args": {"expr": "245 * 18"}}
3. Your Python Code executes calculator("245 * 18")  --->  Returns "4410"
4. Your Python Code appends tool result to messages  --->  [ LLM ]
5. [ LLM ] observes "4410"  --->  Returns final natural-language answer (or requests another tool)
```

#### Anatomy of a Tool Schema
Every tool sent to an LLM API has four critical parts:

```json
{
  "type": "function",
  "function": {
    "name": "read_local_file",
    "description": "Read a plain-text or Markdown file from the sandboxed data/ folder. Use ONLY when the user asks about a local file. Do NOT use for web queries.",
    "parameters": {
      "type": "object",
      "properties": {
        "filename": {
          "type": "string",
          "description": "Relative file name inside data/, e.g. 'notes.txt'"
        }
      },
      "required": ["filename"],
      "additionalProperties": false
    }
  }
}
```

**Why every field matters:**
- `name`: Use clear `verb_noun` names (`read_local_file`, `search_web`). Avoid vague names like `process` or `helper`.
- `description`: Acts as routing instructions—state **when to use** AND **when NOT to use** the tool.
- `parameters` + `description`: Constrain formats (units, date format `YYYY-MM-DD`, `enum` choices) so the model passes valid arguments on the first try.
- `required` & `additionalProperties: false`: Prevent missing required keys or hallucinated extra fields.

---

### 3. The Hand-Written Agent Loop (No Frameworks)

Everything in LangGraph, CrewAI, or OpenAI Agents SDK builds on this core `while` loop (`day02/manual_tool_agent.py` blueprint):

```python
import json
from pathlib import Path

DATA_DIR = Path("data").resolve()

# --- 1. Define Safe Python Tools ---
def calculator(expression: str) -> str:
    """Safely evaluate basic arithmetic without raw eval()."""
    import ast, operator
    ops = {
        ast.Add: operator.add, ast.Sub: operator.sub,
        ast.Mult: operator.mul, ast.Div: operator.truediv,
        ast.Pow: operator.pow, ast.USub: operator.neg,
    }
    def _eval(node):
        if isinstance(node, ast.Constant) and isinstance(node.value, (int, float)):
            return node.value
        if isinstance(node, ast.BinOp) and type(node.op) in ops:
            return ops[type(node.op)](_eval(node.left), _eval(node.right))
        if isinstance(node, ast.UnaryOp) and type(node.op) in ops:
            return ops[type(node.op)](_eval(node.operand))
        raise ValueError(f"Unsupported expression node: {type(node).__name__}")
    tree = ast.parse(expression, mode="eval")
    return json.dumps({"result": _eval(tree.body)})

def search_web(query: str) -> str:
    """Stub first; swap with duckduckgo_search or Wikipedia later."""
    stub_db = {
        "python release": "Python 1.0 was released in January 1994; 3.13 is modern.",
        "react paper": "ReAct (Yao et al., 2022) interleaves reasoning traces and tool actions.",
    }
    for key, val in stub_db.items():
        if key in query.lower():
            return json.dumps({"results": [val]})
    return json.dumps({"results": [], "note": "No matching stub result found."})

def read_local_file(filename: str) -> str:
    """Sandboxed file reader restricted strictly inside data/."""
    target = (DATA_DIR / filename).resolve()
    if not target.is_relative_to(DATA_DIR):
        return json.dumps({"error": "Access denied: path escapes data/ sandbox."})
    if not target.is_file():
        available = [p.name for p in DATA_DIR.glob("*") if p.is_file()] if DATA_DIR.exists() else []
        return json.dumps({"error": f"File '{filename}' not found.", "available_files": available})
    return json.dumps({"content": target.read_text(encoding="utf-8")[:4000]})

TOOLS = {
    "calculator": calculator,
    "search_web": search_web,
    "read_local_file": read_local_file,
}

# --- 2. Core Agent Loop (Pseudocode compatible with OpenAI/Groq/OpenRouter clients) ---
def run_agent(client, model: str, user_prompt: str, tool_schemas: list, max_steps: int = 5) -> str:
    messages = [
        {"role": "system", "content": "You are a careful assistant. Use tools for math, web lookups, or local files. Never fabricate results."},
        {"role": "user", "content": user_prompt},
    ]

    for step in range(1, max_steps + 1):
        response = client.chat.completions.create(
            model=model,
            messages=messages,
            tools=tool_schemas,
        )
        msg = response.choices[0].message
        messages.append(msg)  # Preserve assistant message + tool_calls in history

        if not msg.tool_calls:
            return msg.content or ""  # Final answer reached

        for call in msg.tool_calls:
            fn = TOOLS.get(call.function.name)
            try:
                args = json.loads(call.function.arguments or "{}")
                output = fn(**args) if fn else json.dumps({"error": f"Unknown tool: {call.function.name}"})
            except Exception as exc:
                output = json.dumps({"error": f"{type(exc).__name__}: {exc}"})

            messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": str(output),
            })

    return "Stopped: reached max_steps without a final answer."
```

*(Note: If using the Gemini `google-genai` SDK directly, follow the exact `types.Tool` / `function_declarations` pattern from [Gemini Function Calling Docs](https://ai.google.dev/gemini-api/docs/function-calling); Groq, OpenRouter, and Ollama all support the OpenAI-compatible `tools=` loop above.)*

---

### 4. Production Habits Built on Day 2

1. **Return Errors as Observations, Never Crash:** Wrapping tool execution in `try/except` and returning JSON `{"error": ...}` lets the LLM read the failure, fix its arguments (e.g., typo in filename or divide-by-zero), and recover gracefully.
2. **Always Cap Iterations (`max_steps`):** Models can enter retry loops if a search keeps returning empty results. A hard `max_steps` ceiling protects your wallet and API quota.
3. **Sandbox Every Tool:** Never pass LLM arguments straight to `eval()`, `subprocess`, or unsanitized `open()`. Validate types, restrict paths with `.resolve().is_relative_to(...)`, and truncate oversized outputs before returning them to the prompt.

---

## Day 2 Lab Checklist

- [ ] Read system prompt, few-shot, and structured output sections in the prompt engineering docs.
- [ ] Follow the weather-tool example in your chosen provider's function-calling docs, then replace it with your own functions.
- [ ] Create `data/sample_notes.txt` and build `day02/manual_tool_agent.py` with all **3 tools** (`calculator`, `search_web`, `read_local_file`).
- [ ] Test **4 scenarios**:
  1. Direct greeting (should answer *without* calling a tool).
  2. Multi-step question needing 2 tools (e.g., read a number from `sample_notes.txt` and multiply it by `1.18`).
  3. Intentional error (ask to read a nonexistent file or divide by zero—verify clean recovery).
  4. Security test (ask to read `../.env`—verify sandbox blocks it).

---

## Challenging Questions (Try Before Reading Section 6!)

1. **Overlapping Tool Schemas:**  
   You give an agent two tools: `search_internal_wiki(query)` and `search_public_web(query)`. Both have lazy descriptions: *"Searches for helpful information."* What breaks at runtime, and how do you fix it purely in the JSON schema?

2. **The `eval()` Security Hole in `calculator`:**  
   Why is `def calculator(expr): return str(eval(expr))` dangerous even in a personal single-user Python agent—especially once your agent also reads web pages or local files? How did the Day 2 code fix it?

3. **Error Handling Comparison:**  
   Suppose `read_local_file("budget.txt")` cannot find the file. Compare three implementations:  
   - **A:** Let Python raise `FileNotFoundError` and crash the script.  
   - **B:** Catch the exception and return an empty string `""`.  
   - **C:** Catch the exception and return `{"error": "File 'budget.txt' not found", "available_files": ["q1_budget.txt"]}`.  
   Which behaves best in an agent loop, and why do **A** and **B** fail?

4. **Path Traversal via `os.path.join`:**  
   A developer writes `path = os.path.join("data", filename)` thinking the tool can only read inside `data/`. What happens when an adversarial prompt tricks the agent into calling `read_local_file("../.env")` or `read_local_file("C:/Users/Asus/.env")`, and why does `Path.resolve().is_relative_to(DATA_DIR)` stop both?

5. **Parallel Tool Calls & `tool_call_id` Mismatches:**  
   Modern LLMs often return **multiple** tool calls in a single response (e.g., `calculator("10 * 5")` and `search_web("react paper")`). What happens if your loop only executes `msg.tool_calls[0]`, or appends tool results without matching each `tool_call_id`?

---

## Solutions & Explanations (Check After Trying!)

### Q1 Solution: Overlapping Tool Schemas
- **Answer:** The model will guess randomly between `search_internal_wiki` and `search_public_web`, miss internal company docs (or waste web search quota on private questions), and enter unnecessary retry loops.
- **Explanation:** The LLM chooses tools primarily from their `name` and `description`. Fix it with **mutually exclusive boundary rules** in each description:
  - `search_internal_wiki`: *"Search ONLY private team docs, onboarding policies, and project specs. Do NOT use for public general knowledge or recent news."*
  - `search_public_web`: *"Search public internet articles and general facts. Do NOT use for private internal project files."*
  Adding negative constraints (*"Do NOT use for..."*) eliminates most tool-routing collisions.

### Q2 Solution: The `eval()` Security Hole
- **Answer:** Python's `eval()` executes arbitrary code, not just math (e.g., `__import__('os').system(...)` or reading `.env`). If a poisoned web page or file triggers **indirect prompt injection**, an attacker can trick the LLM into passing malicious Python code into `calculator()`.
- **Explanation:** Using Python's `ast` module with an explicit allow-list of numeric constants and math operators (`+`, `-`, `*`, `/`, `**`, unary `-`) ensures function calls, imports, attribute access, and loops raise `ValueError` before execution.

### Q3 Solution: Error Handling Comparison
- **Answer:** **C** is best because it keeps the loop alive and gives the LLM actionable context (`available_files`) to self-correct on the next turn (`read_local_file("q1_budget.txt")`).
- **Explanation:**
  - **A (Uncaught crash):** Kills the entire conversation on a minor typo, leaving no graceful response for the user.
  - **B (Empty string `""`):** Ambiguous—the LLM cannot tell whether the file exists and is literally empty vs. missing, often causing it to either loop blindly or hallucinate contents.

### Q4 Solution: Path Traversal via `os.path.join`
- **Answer:** `os.path.join("data", "../.env")` resolves to `"data/../.env"` (which opens `.env` in the project root), and `os.path.join("data", "C:/Users/Asus/.env")` **discards `"data"` completely** in Python (`os.path.join` resets whenever an argument is an absolute path!).
- **Explanation:** Calling `.resolve()` canonicalizes all `..`, symlinks, and absolute paths into a full normalized path, and `.is_relative_to(DATA_DIR)` mathematically verifies the resolved path still sits strictly inside `DATA_DIR` before opening the file.

### Q5 Solution: Parallel Tool Calls & `tool_call_id` Mismatches
- **Answer:** Executing only `msg.tool_calls[0]` or skipping/mismatching `tool_call_id` causes API `400 Bad Request` errors (because strict chat APIs require one `role: "tool"` reply per requested `tool_call.id`) or mixes up which output belongs to which call.
- **Explanation:** Always iterate over **every item** in `msg.tool_calls`, preserve the assistant message (`messages.append(msg)`) right before the tool replies, and attach the exact `call.id` (`"tool_call_id": call.id`) to each corresponding tool response message before the next model turn.
