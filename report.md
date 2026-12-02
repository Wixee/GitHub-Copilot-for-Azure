# Design Spec: Creating & Deploying New LangChain / LangGraph Agents in the `microsoft-foundry` Copilot Skill

## 1. Goal & Target Scenario

Extend the **`microsoft-foundry` skill for GitHub Copilot** so Copilot can reliably guide and execute the end-to-end developer workflow for **creating and deploying a new Python LangChain / LangGraph hosted agent on Microsoft Foundry**:

- **Target Scenario — New LangChain / LangGraph Agent (Greenfield):** When a developer creates a new Python hosted agent and has not chosen a framework yet, Copilot lists **LangChain / LangGraph** as an option; if the user has already decided on a framework, Copilot skips framework selection without changing or re-asking it. Copilot then scaffolds the agent using the **Responses** (or Invocations) protocol, validates locally (`azd ai agent run` + local smoke test), provisions or reuses a Foundry project and model deployment, deploys via **`azd` direct code deploy**, and verifies live remote responses.

## 2. Skill Design & SDK Boundary


Design decisions are prioritized around making the **greenfield new-agent flow** reliable from scaffolding through live invocation:

- **Framework Selection:** If the user has not chosen a framework for a new Python hosted agent, list **LangChain / LangGraph (`langchain-azure-ai`)** as an option. If the user has already decided (or the existing repo / `.NET` project already determines it), proceed without changing or re-asking framework selection.
- **Clear `langchain-azure-ai` SDK Scope (`>=1.4.0`):**
  - **Foundry hosting, Toolbox, and tracing:** Copilot uses `langchain-azure-ai[hosting]` (`langchain_azure_ai.agents.hosting.run` for configuration-only hosting, or `ResponsesHostServer` only when custom server/lifecycle behavior is explicitly required), `langchain_azure_ai.tools.AzureAIProjectToolbox` (for Toolbox schema adaptation and user OAuth consent), and `langchain-azure-ai[opentelemetry]` (`enable_auto_tracing()`) when monitoring is enabled.
  - **Model wiring:** For Foundry model inference, the skill guides Copilot to use **`langchain_openai.ChatOpenAI`** pointed at the Foundry project's OpenAI-compatible endpoint (`AIProjectClient.get_openai_client()`) with Entra `DefaultAzureCredential` token auth and `use_responses_api=True` (`output_version="responses/v1"`) for Foundry Portal trace correlation. (Because the skill references official Foundry sample code that uses `ChatOpenAI`, it intentionally avoids instructing Copilot to use the `langchain-azure-ai` LLM client for now to prevent conflicts with the samples.)
- **Configuration-Only Hosting & Reliable Entry Point:** Guide Copilot to default new LangGraph agents to configuration-only hosting (`langgraph.json` + lightweight `foundry_host.py` launcher with `--entry-point foundry_host.py`), preventing cloud startup failures where containers exit on a graph-only `main.py`.
- **Smoke-Test-First Post-Deploy Verification & Container RBAC:** Run one short remote smoke invocation first after deployment, and check or handle RBAC (`Foundry User` on the **agent's managed identity** at project ARM scope) only if a `401` / `403` error occurs.

## 3. Test & Evaluation Design

All tests run as Vally eval suites (no custom external verification scripts), combining Vally built-in deterministic **Code** graders (`skill-invocation`, `completed`, `tool-calls`, `output-matches`, `file-exists`, `diff-empty`, `diff-not-contains`) and Vally binary **LLM Judge** graders (`prompt`).

### Live Azure E2E (`evals/azure-skills/microsoft-foundry/e2e.eval.yaml`)

- **Tested Agent Shape:** Minimal stateless single-graph chat agent (`langchain.agents.create_agent(model, tools=[])`, `ChatOpenAI(..., store=False)`, hosted via `langgraph.json` + `foundry_host.py`). Excludes tools / Foundry Toolbox / MCP / OAuth, custom multi-node `StateGraph` / subgraphs / multi-agent branching, HITL interrupt/resume, application-side checkpointers, and durable/background execution.

| Test Case | Target Behavior | Evaluators |
| --- | --- | --- |
| Golden Path — Create and deploy LangGraph hosted agent | Unattended creation of a greenfield Python LangGraph Responses agent (B2B onboarding), new Foundry project & model deployment (`northcentralus`), local verification (`azd ai agent run`), zero-failure `azd` direct code deploy, and live remote smoke response. | **Code:** `skill-invocation`, `completed`<br>**LLM Judge:** `prompt` (trajectory) — verifies real LangGraph execution, provisioning, local run, zero failed `azd deploy` runs, and live response. |

### Offline Evals — No Live Azure (`invocation.eval.yaml` & `langchain-hosting.eval.yaml`)

| Test Case | Target Behavior | Evaluators |
| --- | --- | --- |
| LangChain / LangGraph routing (`Create LangGraph hosted Foundry agent`, build & deploy routing) | Route LangChain / LangGraph create, build, and deploy prompts to `microsoft-foundry` (and run dependency check on full create). | **Code only:** `skill-invocation` (+ `tool-calls` on create). |
| Greenfield Python framework choice | List LangChain / LangGraph as a framework option when the developer has not chosen one, without modifying files. | **Code:** `skill-invocation`, `tool-calls`, `diff-empty`<br>**LLM Judge:** `prompt` (trajectory). |
| `.NET` container framework skip | Resolve framework automatically (`Framework: resolved`) for `.NET` container hosting without re-asking. | **Code only:** `skill-invocation`, `tool-calls`, `output-matches`, `diff-empty`. |
| Explicit custom host lifecycle | Skip framework re-asking (`Framework: resolved`) and recommend `langgraph/responses/12-custom-host` + `ResponsesHostServer` for startup/shutdown hooks. | **Code only:** `skill-invocation`, `tool-calls`, `output-matches`, `diff-empty`. |
| Foundry Toolbox & user OAuth consent | Wire `AzureAIProjectToolbox` with tool schema adaptation, OAuth consent URL extraction from MCP errors, and sample references. | **Code:** `skill-invocation`, `tool-calls`, `diff-empty`<br>**LLM Judge:** `prompt` (trajectory). |
| Responses trace correlation | Configure `ChatOpenAI` with Entra auth, `use_responses_api=True`, `output_version="responses/v1"`, `enable_auto_tracing()`, and `OTEL_AUTO_CONFIGURE_AZURE_MONITOR`. | **Code:** `skill-invocation`, `tool-calls`, `diff-empty`<br>**LLM Judge:** `prompt` (trajectory). |
| Smoke-test-first post-deploy RBAC | Run a remote smoke invocation first; check/grant `Foundry User` on the agent's managed identity at project ARM scope only on `401`/`403` auth failure. | **Code:** `skill-invocation`, `tool-calls`, `diff-empty`<br>**LLM Judge:** `prompt` (trajectory). |
| Container `401` RBAC diagnosis | Diagnose container `ChatOpenAI` `401` from `session.log` and target the agent's managed identity (not caller) at project ARM scope. | **Code:** `skill-invocation`, `tool-calls`, `diff-empty`<br>**LLM Judge:** `prompt` (trajectory). |
| Existing `langgraph.json` Responses re-host plan | Detect `langgraph.json`, skip framework selection, and plan Responses re-hosting (`langgraph/responses/10-run`, `startupCommand` + launcher `entryPoint`). | **Code:** `skill-invocation`, `tool-calls`, `output-matches`, `diff-empty`<br>**LLM Judge:** `prompt` (trajectory). |
| Additive Invocations re-host from `requirements.txt` | Detect `langgraph` in `requirements.txt` and add `azure.yaml`, `langgraph.json`, and `langchain-azure-ai[hosting,opentelemetry]` without modifying `main.py`. | **Code:** `skill-invocation`, `tool-calls`, `file-exists`, `diff-not-contains`<br>**LLM Judge:** `prompt` (`trajectory` + `diff` verifying generated files). |
| Existing hosted agent detection (`pyproject.toml`) | Detect `langchain-azure-ai` in an already-hosted project and continue development in place without re-scaffolding or re-asking framework. | **Code:** `skill-invocation`, `tool-calls`, `diff-empty`<br>**LLM Judge:** `prompt` (trajectory). |

- **Scope Boundary:** Live Azure E2E validates only the greenfield LangGraph Responses Golden Path; Invocations protocol, Toolbox OAuth, Portal trace correlation, container `401` RBAC troubleshooting, and existing-repo re-hosting are validated in the offline suites.

### Grader Reference

- **`skill-invocation` (Code):** Checks that the required skill (`microsoft-foundry`) was actually invoked during the run.
- **`completed` (Code):** Checks that the agent run finished cleanly without timing out, aborting, or terminating early.
- **`tool-calls` (Code):** Asserts that required tool calls occurred (e.g., reading specific skill reference docs/fixtures or running the dependency setup script) and disallowed tool calls did not occur (e.g., running live `az`/`azd` commands or blocking on `ask_user` in offline runs).
- **`output-matches` (Code):** Runs a deterministic regex match against the agent's final response text (e.g., `Framework: resolved`, `ResponsesHostServer`, exact sample paths, or startup commands).
- **`file-exists` (Code):** Verifies that specified files (such as `azure.yaml`, `langgraph.json`, `requirements.txt`) exist in the workspace after the run.
- **`diff-empty` (Code):** Verifies that the workspace git diff is empty, ensuring read-only planning or troubleshooting runs did not modify any files.
- **`diff-not-contains` (Code):** Checks that the workspace git diff does not match a forbidden pattern (used to guarantee existing user files like `main.py` were not modified during additive re-hosting).
- **`prompt` (LLM Judge):** Uses an LLM judge with binary pass/fail scoring (`threshold: 1`) to evaluate semantic criteria or rubric items; reads only the execution `trajectory` by default, or `trajectory` + workspace `diff` when `evidence: [trajectory, diff]` is explicitly configured. 