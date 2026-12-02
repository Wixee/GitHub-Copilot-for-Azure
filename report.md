# Progress Alignment: LangChain / LangGraph Support in the `microsoft-foundry` Copilot Skill

## 1. Target Scenario

Extend the **`microsoft-foundry` skill for GitHub Copilot** so Copilot can reliably guide and execute the end-to-end developer workflow for **Python LangChain / LangGraph hosted agents on Microsoft Foundry**:

- **New LangChain / LangGraph Agent (Greenfield):** When a developer asks Copilot to build and deploy a new Python LangGraph agent, Copilot scaffolds the agent using the **Responses** (or Invocations) protocol, validates it locally (`azd ai agent run` + local smoke test), provisions a new or reuses an existing Foundry project and model deployment, deploys via **`azd` direct code deploy**, and verifies live remote responses.

## 2. Key Skill Requirements & SDK Boundary

- **Smart Framework Routing & Detection:** Keep **Microsoft Agent Framework (MAF)** as the default for greenfield Python hosted agents, while teaching Copilot to offer **LangChain / LangGraph (`langchain-azure-ai`)** alongside it (without over-prompting .NET or already-hosted projects) and to auto-detect existing LangChain / LangGraph repos.
- **Clear `langchain-azure-ai` SDK Scope (`>=1.4.0`):**
  - **Foundry hosting, Toolbox, and tracing:** Copilot uses `langchain-azure-ai[hosting]` (`langchain_azure_ai.agents.hosting.run` for configuration-only hosting, or `ResponsesHostServer` only when custom server/lifecycle behavior is explicitly required), `langchain_azure_ai.tools.AzureAIProjectToolbox` (for Toolbox schema adaptation and user OAuth consent), and `langchain-azure-ai[opentelemetry]` (`enable_auto_tracing()`) when monitoring is enabled.
  - **Model wiring:** For Foundry model inference, the skill currently guides Copilot to use **`langchain_openai.ChatOpenAI`** pointed at the Foundry project's OpenAI-compatible endpoint (`AIProjectClient.get_openai_client()`) with Entra `DefaultAzureCredential` token auth and `use_responses_api=True` (`output_version="responses/v1"`) for Foundry Portal trace correlation.
- **Configuration-Only Hosting & Reliable Entry Point:** Guide Copilot to default to configuration-only hosting (`langgraph.json` + lightweight `foundry_host.py` launcher with `--entry-point foundry_host.py`), preventing cloud startup failures where containers exit on a graph-only `main.py`.
- **Smoke-Test-First Post-Deploy Verification & Container RBAC:** Instruct Copilot to run one short remote smoke invocation **first** when container model-inference access is unknown, rather than blocking on upfront RBAC checks or grants. Copilot only checks or requests `Foundry User` on the **agent's managed identity** (not the caller) at project ARM scope for known access gaps or explicit model-side `401` / `403` auth denials (never for throttling).

## 3. E2E Test Scenario & Evaluation Coverage

- **Live Azure E2E Test (`evals/azure-skills/microsoft-foundry/e2e.eval.yaml`):**
  - **Scenario:** `Golden Path - Create and deploy LangGraph hosted agent` (`golden-path-create-and-deploy-langgraph-hosted-agent`)
  - **Prompt / Scope:** Unattended creation and deployment of a greenfield **Python LangGraph hosted agent for B2B customer onboarding** using the **Responses** protocol, deploying into a **new Foundry project and model deployment** in `northcentralus`.
  - **Tested Agent Shape (LangGraph Form):**
    - **Minimal single-graph chat agent:** Typically scaffolded with `langchain.agents.create_agent(model, tools=[])` (following official sample `langgraph/responses/10-run`), customized only with B2B customer onboarding instructions and service description, and hosted via configuration-only `langgraph.json` + `foundry_host.py`.
    - **Stateless graph (platform-managed multi-turn & streaming, not tested in E2E):** Uses no application-side checkpointer or local session store (`ChatOpenAI(..., store=False)`). Multi-turn history (`previous_response_id` / `conversationId`) and SSE streaming are supported by the Foundry Responses protocol and `langchain_azure_ai.agents.hosting.run` runtime, not asserted by this E2E test.
    - **No advanced LangGraph or runtime features:** No tools and Foundry Toolbox / MCP / OAuth, no multi-node custom `StateGraph` / subgraphs / multi-agent branching, no human-in-the-loop (HITL) interrupt/resume, and no resilient/durable execution or long-running/background workflow features (such as durable checkpoint recovery, retries/fault-tolerant resumption, or async background jobs).
  - **Verified End-to-End Flow & Pass Criteria:**
    1. **Skill Routing & Real LangGraph Execution:** Invokes `microsoft-foundry` and generates hosted-agent code and hosting configuration whose Responses endpoint actually executes a LangGraph graph (merely adding `langgraph` as a dependency or mentioning it fails).
    2. **Local Verification:** Runs local testing via `azd ai agent run` and verifies local execution succeeds.
    3. **Provisioning & Direct Code Deploy:** Creates a new Foundry project and model deployment in `northcentralus` and deploys via **`azd` direct code deploy**, requiring **`azd deploy` to succeed on every invocation** (zero failed deploy runs).
    4. **Post-Deploy Live Invocation (Single-Turn):** Runs a single remote smoke invocation against the deployed agent and confirms a successful live response.
  - **Why Single-Turn Smoke Verification Is Sufficient for Skill E2E:**
    - **Hosting-layer ownership:** This skill owns Copilot's end-to-end hosting wiring and delivery loop (scaffolding/config, local run, direct code deploy, container startup, and model-access wiring). One successful remote invocation is sufficient to verify that full chain.
    - **Multi-turn & streaming ownership:** Under the Responses protocol, multi-turn conversation state and SSE streaming are general capabilities owned by the **Foundry Responses platform and `langchain-azure-ai` hosting SDK**; for stateful graphs with custom checkpointers (or Invocations), multi-turn logic belongs to the **user's graph application**, where the skill's responsibility is non-invasive preservation (verified in the offline re-host evals).
    - **Alignment & test hygiene:** Keeping post-deploy validation to a single smoke invocation matches the skill's own deployment guidance and keeps live Azure E2E runs fast, low-cost, and reliable.
- **Offline Evaluation Coverage (No Live Azure):**
  - **Routing (`evals/azure-skills/microsoft-foundry/invocation.eval.yaml`):** Verifies LangChain / LangGraph build and deploy prompts route to `microsoft-foundry`.
  - **Workflow & Edge Cases (`evals/azure-skills/microsoft-foundry/langchain-hosting.eval.yaml`, 10 scenarios):** Covers greenfield Python framework choice vs. `.NET` skip, explicit custom host (`ResponsesHostServer`), re-hosting from `langgraph.json` (Responses) and `requirements.txt` (Invocations, additive without modifying `main.py`), existing hosted agent detection (`pyproject.toml`), Foundry Toolbox + user OAuth consent handling, Responses trace correlation (`ChatOpenAI` + `enable_auto_tracing()`), smoke-test-first post-deploy verification, and container managed identity `401` RBAC diagnosis.
- **Live E2E Boundary:** Live Azure E2E currently validates only the greenfield LangGraph Responses Golden Path above; existing-repo re-hosting, Invocations protocol, Toolbox OAuth, Portal trace verification, and RBAC troubleshooting are covered in the offline suite rather than live E2E. 