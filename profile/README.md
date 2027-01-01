<p align="center">
  <a href="https://zespan.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Zespan/.github/main/profile/assets/logo-dark.svg">
      <img src="https://raw.githubusercontent.com/Zespan/.github/main/profile/assets/logo-light.svg" alt="Zespan" width="220">
    </picture>
  </a>
</p>

<h1 align="center">The reliability platform for AI agents</h1>

<p align="center">
  <b>Know when your AI agent gets it wrong, even when nothing crashes.</b>
</p>

<p align="center">
  <a href="https://zespan.com">Website</a> ·
  <a href="https://docs.zespan.com">Docs</a> ·
  <a href="https://docs.zespan.com/quickstart">Quickstart</a> ·
  <a href="https://github.com/Zespan/examples">Examples</a> ·
  <a href="https://zespan.com/pricing">Pricing</a> ·
  <a href="https://app.zespan.com">Start free</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@zespan/sdk"><img src="https://img.shields.io/npm/v/%40zespan%2Fsdk?label=npm&color=2540E8" alt="Zespan SDK version on npm"></a>
  <a href="https://pypi.org/project/zespan/"><img src="https://img.shields.io/pypi/v/zespan?label=pypi&color=2540E8" alt="Zespan SDK version on PyPI"></a>
  <a href="https://github.com/Zespan/examples/blob/main/LICENSE"><img src="https://img.shields.io/badge/SDK-Apache--2.0-2540E8" alt="SDK licence: Apache-2.0"></a>
</p>

## What is Zespan?

[Zespan](https://zespan.com) is the reliability platform for AI agents. It catches what your agent got wrong when nothing crashed, shows the exact step and why, and drafts the fix.

Agent mistakes rarely raise an error. The run finishes, the status says success, and the customer is the first to find out that the refund was never made or the price was wrong. Zespan compares what the agent said with what it did, and turns what went wrong into an issue your team can act on.

## What it does

| Step | What you get |
|---|---|
| **Catch** | A wrong answer, a broken promise, a tool that quietly failed. Repeated failures become one [issue](https://docs.zespan.com/dashboard/issues) with its examples. |
| **Explain** | The exact step, and why it happened, next to the full [trace](https://docs.zespan.com/dashboard/traces) of the run. |
| **Fix** | A drafted change for you to review. After you mark an issue fixed, Zespan watches real runs and reopens it if it comes back. |
| **Prevent** | A [guardrail](https://docs.zespan.com/dashboard/guardrails) that stops it next time, [tried on your past runs first](https://docs.zespan.com/dashboard/prevent-proven). |

Also in the product: [evaluations](https://docs.zespan.com/dashboard/evaluations), [alerts](https://docs.zespan.com/dashboard/alerts), [simulations](https://docs.zespan.com/dashboard/simulations), [prompt management](https://docs.zespan.com/dashboard/prompts), [cost tracking](https://docs.zespan.com/dashboard/costs), [policies](https://docs.zespan.com/dashboard/policies) and [voice calls](https://docs.zespan.com/sdk/integrations/livekit).

## Works with

| Type | Integrations |
|---|---|
| **Agent frameworks** | [LangChain and LangGraph](https://docs.zespan.com/sdk/integrations/langchain), [CrewAI](https://docs.zespan.com/sdk/integrations/crewai), [Google ADK](https://docs.zespan.com/sdk/integrations/google-adk), [Claude Agent SDK](https://docs.zespan.com/sdk/integrations/claude-agent-sdk), [OpenAI Agents SDK](https://docs.zespan.com/sdk/integrations/openai-agents-sdk), [Vercel AI SDK](https://docs.zespan.com/sdk/integrations/vercel-ai), [Pydantic AI](https://docs.zespan.com/sdk/integrations/pydantic-ai), [Mastra](https://docs.zespan.com/sdk/integrations/mastra), [Strands Agents](https://docs.zespan.com/sdk/integrations/strands-agents), [Agno](https://docs.zespan.com/sdk/integrations/agno), [AutoGen / AG2](https://docs.zespan.com/sdk/integrations/autogen), [Semantic Kernel](https://docs.zespan.com/sdk/integrations/semantic-kernel) |
| **Voice agents** | [LiveKit](https://docs.zespan.com/sdk/integrations/livekit), [Pipecat](https://docs.zespan.com/sdk/integrations/pipecat) |
| **RAG frameworks** | [LlamaIndex](https://docs.zespan.com/sdk/integrations/llamaindex), [Haystack](https://docs.zespan.com/sdk/integrations/haystack), [DSPy](https://docs.zespan.com/sdk/integrations/dspy) |
| **AI gateways** | [LiteLLM Proxy](https://docs.zespan.com/sdk/integrations/litellm-proxy), [Portkey](https://docs.zespan.com/sdk/integrations/portkey), [Kong AI Gateway](https://docs.zespan.com/sdk/integrations/kong-ai-gateway), [Vercel AI Gateway](https://docs.zespan.com/sdk/integrations/vercel-ai-gateway), [Cloudflare AI Gateway](https://docs.zespan.com/sdk/integrations/cloudflare-ai-gateway), [Bifrost](https://docs.zespan.com/sdk/integrations/bifrost), [Envoy AI Gateway](https://docs.zespan.com/sdk/integrations/envoy-ai-gateway) |
| **Models** | [Anthropic](https://docs.zespan.com/sdk/integrations/anthropic), [Google Gemini](https://docs.zespan.com/sdk/integrations/google-genai), [Amazon Bedrock](https://docs.zespan.com/sdk/integrations/bedrock), [OpenAI](https://docs.zespan.com/sdk/integrations/openai), [Mistral](https://docs.zespan.com/sdk/integrations/mistral), [Groq](https://docs.zespan.com/sdk/integrations/groq), [Cohere](https://docs.zespan.com/sdk/integrations/cohere), [OpenRouter](https://docs.zespan.com/sdk/integrations/openrouter), [LiteLLM](https://docs.zespan.com/sdk/integrations/litellm), [Ollama](https://docs.zespan.com/sdk/integrations/ollama) |
| **Vector databases** | [Pinecone](https://docs.zespan.com/sdk/integrations/pinecone), [Qdrant](https://docs.zespan.com/sdk/integrations/qdrant), [Weaviate](https://docs.zespan.com/sdk/integrations/weaviate), [Chroma](https://docs.zespan.com/sdk/integrations/chroma), [Vectra](https://docs.zespan.com/sdk/integrations/vectra) |
| **Tools** | [MCP servers and clients](https://docs.zespan.com/sdk/integrations/mcp) |
| **Alerts** | [Email, Slack, PagerDuty, Opsgenie, webhooks and more](https://zespan.com/integrations/alerts) |
| **Anything else** | [OpenTelemetry](https://docs.zespan.com/sdk/otel-integration), or [your own integration](https://docs.zespan.com/sdk/integrations/custom) |

[See all integrations](https://docs.zespan.com/sdk/integrations/overview)

## Add it to your agent

Keep your agent as it is and attach Zespan to it. Three examples:

**A support agent with a tool** (LangChain, Python)

```bash
pip install zespan langchain langchain-google-genai
```

```python
import os
import zespan
from zespan.integrations.langchain_handler import ZespanCallbackHandler
from langchain.agents import create_agent
from langchain.tools import tool

zespan.init(api_key=os.environ["ZESPAN_API_KEY"])

@tool
def issue_refund(order_id: str) -> str:
    """Refund an order."""
    return f"Refund for {order_id} was issued"

agent = create_agent("google_genai:gemini-3.8-flash", tools=[issue_refund], name="support_agent")

agent.invoke(
    {"messages": [{"role": "user", "content": "Please refund order A-102"}]},
    config={"callbacks": [ZespanCallbackHandler()]},
)
```

**A voice agent** (LiveKit, Python)

```python
from zespan.integrations import instrument_session

session = AgentSession(...)  # your speech, model and voice, unchanged
zs = instrument_session(session, job_context=ctx, agent_name="front-desk")

await session.start(agent=agent, room=ctx.room)
ctx.add_shutdown_callback(zs.aflush)
```

**A coding agent** (Claude Agent SDK, TypeScript)

```typescript
import { query } from "@anthropic-ai/claude-agent-sdk";
import { initZespan, ZespanClaudeHooks, claudeAgentHooks, traceClaudeQuery } from "@zespan/sdk";

initZespan({ apiKey: process.env.ZESPAN_API_KEY! });

const prompt = "Fix the failing test";
const hooks = new ZespanClaudeHooks();
const run = query({ prompt, options: { hooks: claudeAgentHooks(undefined, hooks) } });

for await (const message of traceClaudeQuery(run, { hooks, prompt })) {
  // your code, unchanged
}
```

Using something else? [Find your framework](https://docs.zespan.com/sdk/integrations/overview). Get a key at [app.zespan.com](https://app.zespan.com). The free plan has 10,000 traces a month and needs no card. No proxy sits between you and your model.

## Common questions

### How is Zespan different from observability tools?

Observability tools record and score what your agent did. Zespan also says which runs went wrong, why, and what to change, and can turn that into a guardrail. See [Zespan compared with other tools](https://zespan.com/vs).

### Can it find failures that raise no error?

Yes. That is what it is built for: for example an agent that says a refund was made when no refund was made.

### Does it change my agent by itself?

No. Fixes are drafts for you to review, and a guardrail runs only after you switch it on.

### Does it work for voice agents?

Yes. LiveKit and Pipecat calls are recorded turn by turn, with what was said, the tool calls and the delays.

### Which languages are supported?

TypeScript and JavaScript (`@zespan/sdk`), Python (`zespan`), and any language that sends OpenTelemetry.

### Is Zespan open source?

The SDKs are Apache-2.0. The platform is a hosted product, with private deployment by arrangement.

## Learn more

- [What is AI agent reliability?](https://zespan.com/ai-agent-reliability)
- [What is AI agent observability?](https://zespan.com/ai-agent-observability)
- [Product video, 2 minutes](https://youtu.be/fJCK6MGaTrI)
- [Security](https://zespan.com/security)

Questions: [letstalk@zespan.com](mailto:letstalk@zespan.com) · [LinkedIn](https://www.linkedin.com/company/zespan) · [X](https://x.com/zespanai)
