---
name: zhijing-hotel-investment-advisor
description: Use when evaluating whether a stock hotel property is suitable for Zhijing Future esports hotel joint-operation investment; includes hotel address intake, business district and competitor research, Feishu Base investment calculation writeback/readback, compliance and energy risk checks, and investment decision advisory report generation.
---

# Zhijing Hotel Investment Advisor

Use this Skill for 智竞未来酒店联营投资测算决策参谋 tasks.

This is a standard AI Agent Skill. It does not run a Bot service, own an OpenClaw runtime, or manage a daemon. The calling Agent is responsible for conversation, tool execution, Feishu Bot integration, and scheduling. This Skill provides the investment-evaluation method, field rules, tool-use guidance, and report standards the Agent must follow.

Skill-first principle: business standards, formulas, field mapping, research standards, and report structure live in this Skill. OpenClaw Agents and Feishu Bots should call this Skill, not duplicate its investment logic in ad hoc prompts.

## Core Workflow

1. Classify the task.
   - If the user asks whether a hotel/property/address is suitable for esports hotel joint-operation investment, continue.
   - If the user asks about post-contract opening delivery/project management, switch to the project-management workflow instead.

2. Load the minimum needed references.
   - Always read `references/business-model.md`.
   - For input extraction and follow-up questions, read `references/field-human-vs-ai.md`.
   - For agent prompts and response style, read `references/prompt-patterns.md`.
   - For search-provider selection, information mining, and evidence quality, read `references/information-acquisition.md`.
   - For OTA, crawler, Feishu Base, Feishu Doc, Feishu IM, and concrete tool execution, read `references/tool-use.md`.
   - For Feishu Base writes/readbacks, read `references/lark-base-schema.md`.
   - For formulas and recommendation explanation, read `references/investment-formulas.md`.
   - For business district or competitor research, read `references/competitor-research-standard.md`.
   - For compliance, energy, or property-condition risk, read `references/compliance-and-energy.md`.
   - For final report generation, read `references/report-template.md`.
   - For OpenClaw/Feishu Bot integration boundaries, read `references/openclaw-runtime.md`.

3. Parse the user's input into structured fields.
   Required minimum for a formal task: city, address or hotel name, and planned esports-room count. If missing, ask follow-up questions before calculating unless the user explicitly requests a rough estimate.

4. Separate facts from assumptions.
   - User-provided values are facts.
   - Public web/search/OTA values are sourced observations.
   - AI-estimated ADR, occupancy, competitive pressure, and energy risk are assumptions and must be labeled.
   - Compliance status defaults to `待核验` unless verified.

5. Run research and scoring.
   Follow the competitor and risk standards. Use the Agent's available search/OTA/map/crawler tools. Record sources, collection time, confidence, and fields requiring manual confirmation.

6. Write to the company data system when doing a formal calculation.
   Feishu Base is the system of record. Use available Feishu Base tools or `lark-cli` according to `references/tool-use.md` and `references/lark-base-schema.md`. Do not produce a formal investment report without a Base project record unless the user explicitly requests a non-persistent draft.

7. Read calculation outputs from Feishu Base.
   Do not rebuild a separate financial model in the agent. Use Base formula outputs for core financial results and explain them using the formula reference.

8. Generate the advisory report.
   Use the report template. The conclusion must match the Base project recommendation or explicitly mark a conflict requiring manual review.

## Hard Rules

- Do not treat network fees as one-time investment; they are monthly operating costs.
- Do not put electricity cost directly into the standard monthly net profit formula; use it as an energy/admission risk factor unless the model version changes.
- Do not evaluate the project using only one payback metric; include both Zhijing asset payback and joint-operation incremental payback.
- Do not recommend `优先推进` when compliance is not verified as `通过`.
- Do not output competitor facts without sources and confidence.
- Do not expose internal cash cost, internal notes, API credentials, cookies, tokens, or other projects' data in user-facing outputs.
- Do not hardcode Feishu app secrets or Base tokens in generated code. Use environment/config.
- Formal reports must include Skill version, data sources, assumptions, and fields requiring manual confirmation.

## Output Modes

- **Follow-up questions**: when essential inputs are missing.
- **Structured payload**: normalized fields for Feishu Base and downstream tools.
- **Advisory summary**: short Feishu Bot response.
- **Full report**: Markdown/Feishu Doc report using `references/report-template.md`.
