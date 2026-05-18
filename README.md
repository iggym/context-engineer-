# context-engineering

**Patterns, primitives, and production-grade techniques for building reliable AI systems through precise context design.**

Context engineering is the discipline of structuring what an AI model sees — and when — to produce consistent, high-quality outputs at scale. This repo is a working reference for engineers and architects building serious AI systems: not toy demos, but RAG pipelines, agent workflows, and multimodal applications that need to perform reliably in production.

---

## What's here

### Prompt architecture patterns
Reusable prompt structures for common production scenarios: classification, extraction, structured generation, chain-of-thought reasoning, and tool-augmented workflows. Each pattern includes failure modes and mitigation strategies — not just the happy path.

### Context window management
Techniques for managing context across long conversations, multi-turn agent loops, and document-heavy retrieval workflows. Covers truncation strategies, priority-based context assembly, and token budget management for cost-sensitive deployments.

### RAG context design
Patterns for structuring retrieved content so models use it well. Covers chunk design, metadata injection, source attribution, and the common failure modes that cause RAG systems to hallucinate or ignore retrieved context entirely.

### Agent system prompts
Production system prompt templates for agent roles: tool-calling agents, orchestrators, subagents, and critic/validator patterns. Includes guidance on persona boundary enforcement, task decomposition framing, and tool use instruction design.

### Multimodal context patterns
Context structuring for systems that combine text, image, and document inputs — including techniques for grounding language model responses in visual content.

### Evaluation harnesses
Lightweight evals for prompt regression testing. Catches context-related regressions before they reach production.

---

## Design philosophy

Most LLM failures are context failures. The model wasn't broken — it was working perfectly on the wrong information, in the wrong frame, with the wrong instructions. Context engineering is how you fix that systematically rather than by prompt-tuning your way into a local maximum.

This repo treats prompt and context design as a first-class engineering discipline: versioned, testable, composable, and grounded in how frontier models actually process information.

---

## Use cases

- **RAG systems** — designing retrieval pipelines where models consistently use retrieved context and cite accurately
- **Agent workflows** — structuring multi-step agent loops that stay on task and fail gracefully
- **Enterprise AI integration** — embedding AI capabilities into existing workflows with predictable, auditable behavior
- **Multimodal systems** — grounding language outputs in images, documents, and structured data
- **AI system audits** — evaluating existing prompt and context designs for reliability and cost efficiency

---

## Stack & compatibility

Patterns are model-agnostic and have been validated against Claude (Anthropic), GPT-4o (OpenAI), and Gemini 1.5/2.0 (Google). Implementation examples use Python and TypeScript. Infrastructure examples target Cloudflare Workers, AWS Lambda, and standard REST patterns.

---

## Background

Built and maintained by [@iggym](https://github.com/iggym) — AI architect with 25+ years of enterprise engineering experience across Apple, AT&T, Verizon, and Sam's Club. Current focus: production GenAI systems including RAG pipelines, multi-agent architectures, and multimodal applications.

---

## Work together

If you're building an AI system and running into reliability, consistency, or cost problems — context design is usually the lever. I take on a small number of consulting engagements (audits, architecture reviews, and implementation projects) focused on exactly this class of problem.

→ **[linkedin.com/in/iggym](https://linkedin.com/in/iggym)** · **[@iggym on X](https://x.com/iggym)**

---

*Contributions, issues, and discussion welcome.*
