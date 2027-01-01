<div align="center">

<img src="https://raw.githubusercontent.com/SAWM-io/.github/main/profile/assets/sawm-basira-flower.png" alt="SAWM &amp; Basira" width="96">

# SAWM × Basira

### Liquid memory for AI that remembers, adapts and acts.

Build specialised agents with continuity, evolving character and traceable decisions.

[**Basira Cloud**](https://basira.sawm.io) · [**API documentation**](https://basira.sawm.io/documentation) · [**SAWM**](https://sawm.io) · [**Français**](https://github.com/SAWM-io/.github/blob/main/profile/README.fr.md)

[Community tests and credits](https://github.com/SAWM-io/liquid-memory/blob/main/community/README.md) · [Contribute a report by pull request](https://github.com/SAWM-io/liquid-memory/blob/main/community/REPORT.md)

</div>

---
## AI Agent Memory: SAWM & Basira Liquid memory Achieve 98.6% on LongMemEval-S
## Give intelligence a history it can use

An organisation needs its agents to carry a task forward: remember a constraint, revisit a source, recognise a correction and pick up where another authorised colleague left off.

**SAWM is our agent platform. Basira is its liquid-memory foundation, also available to your own agents through the Cloud API.** Together, they connect conversations, documents and events into a continuing context: what was known, what changed, what was decided and what happened afterwards.

This gives developers a foundation for more than stored text: **specialised work, shared organisational knowledge, evolving AI characters and decisions grounded in recorded experience.**

## What your organisation can build

| Domain | A concrete use |
|---|---|
| **Agentic cyberdefense** | Relate server events, investigate suspicious activity, propose containment, enforce local authorisations and check the result. |
| **Specialised enterprise agents** | Coordinate accounting, audit, legal or IT work around authorised dossiers, with sources, revisions and a clear handover. |
| **Security and governance** | Separate access by role and entity, share selected memories, and review recorded actions and supporting evidence. |
| **Gaming and virtual worlds** | Create NPCs that remember encounters, develop attitudes and carry relationships and commitments across play sessions. |
| **Telecommunications and networks** | Explore adaptive delivery, failover and load balancing with replayable experiments and measured outcomes. |
| **Robotics and service assistants** | Connect observations, interaction history, preferences and action outcomes to an agent's next authorised task. |
| **Agentic commerce** | Give agents tools to search, compare, negotiate and coordinate purchases while retaining relevant preferences and commitments. |

These are integration paths. Each demonstrator documents what it implements, the conditions tested and the work required for deployment in a particular environment.

## Memory, character and emotional context

**An evolving character needs a past.** A returning player should be able to meet a character that remembers their previous encounter. A work assistant should be able to retain an explicitly stated preference and revise it when the user changes their mind.

Connect memory to an agent runtime to carry forward:

- **Identity and character:** a continuing role, preferences and traits.
- **Emotional context:** modeled moods, caution, confidence and interpretations of relationships.
- **Experience:** encounters, successes, failures, corrections and their sources.
- **Continuity:** behaviour that can respond to accumulated history across sessions.

This is the foundation for a more coherent **feeling of interaction**: what happens today can matter tomorrow. Traits and emotional states are computational representations; they are not proof of subjective feelings or a measurement of a person's inner emotions. The model and application determine how these states affect behaviour; the memory kit alone does not generate personality.

## The technology behind the continuity

| Component | Its role |
|---|---|
| **SAWM** | Agent workflows, tools and coordination within the permissions of the application. |
| **Basira** | Evolving memory, history, provenance and governed contexts. |
| **TSST** | Retrieve relevant evidence. |
| **ODVL** | Re-rank memory. |

```mermaid
flowchart LR
    E[Observations and feedback] --> B[Basira: history and provenance]
    B --> T[TSST: retrieve evidence]
    T --> O[ODVL: re-rank memory]
    O --> A[SAWM or your agents]
    A --> P[Authorised tools and actions]
    P --> E
```

Corrections can retain their earlier history. Time-aware retrieval and flashback help revisit the evidence available at a chosen cutoff. Provenance keeps observations, reported information and inferences distinguishable. Access scopes and entity grants define which agents may read or contribute.

## Explore the public projects

**Claude → DeepSeek, then back.** A delivery moves from dock B83 to T57. Can the next model retrieve both the correction and the original instruction? [Replay SAWM’s saved test offline](https://github.com/SAWM-io/liquid-memory/blob/main/community/README.md).

| Project | Start here |
|---|---|
| [**Liquid Memory**](https://github.com/SAWM-io/liquid-memory) | Worlds, flashback, revisions, evolving characters and shared-memory integration. |
| [**Agentic Cyber Defense**](https://github.com/SAWM-io/cyber-defense-agentique-sawm-basira) | Linux observation, Cloud-backed memory, authorised decisions and auditable outcomes. |
| [**SAWM Anti-Brouillage**](https://github.com/SAWM-io/sawm-anti-brouillage) | Resilient delivery, a live VM-to-Mac demonstration and original ODVL simulation evidence. |
| [**SAWM Smart Réseau**](https://github.com/SAWM-io/sawm-smart-reseau) | Moving-average and ODVL comparisons for adaptive load-balancing experiments. |
| [**SAWM Agent Kit**](https://github.com/SAWM-io/sawm-agent-kit) | Connect your own model and runtime to SAWM's authenticated tools. |

The network projects distinguish numerical simulation, real IP transport and Cloud integration. These trials do not measure resistance to physical radio jamming.

## Community tests and references

Thank you to everyone who tested a case, reviewed evidence or credited our work. The links show what each account reported. A mention implies neither endorsement nor partnership.

| Work | Account and project |
|---|---|
| Basira Cloud | [Malena-yy](https://github.com/Malena-yy) · [OmniMemEval](https://github.com/MemTensor/OmniMemEval/pull/56#issuecomment-8248782067) |
| Checks on published answers and traces | [danielfullsite](https://github.com/danielfullsite) · [LongMemEval](https://github.com/xiaowu0162/LongMemEval/issues/73#issuecomment-8237338391) <br> [embervy-founder](https://github.com/embervy-founder) · [Embervy](https://github.com/Embervy-ai/embervy-benchmarks/issues/2#issuecomment-8250722142) |
|   | [PrayasPanda](https://github.com/PrayasPanda) · [Embervy Benchmarks](https://github.com/Embervy-ai/embervy-benchmarks/issues/2) <br> [ramonfaurdaniel-png](https://github.com/ramonfaurdaniel-png) · [Memora Checks / Dify](https://github.com/langgenius/dify/discussions/49430#discussioncomment-20927208) |
|   | [terracore-kr](https://github.com/terracore-kr) · [AI Memory Date Test](https://github.com/terracore-kr/ai-memory-date-test/issues/4#issuecomment-7249685907) |
| Related tests on other systems | [salahmakboul](https://github.com/salahmakboul) · [Call4Agents](https://github.com/salahmakboul/call4agents/pull/72#issuecomment-8251197648) <br> [DevAtzma](https://github.com/DevAtzma) · [Memtru / DeepEval](https://github.com/confident-ai/deepeval/discussions/4041#discussioncomment-20975601) |
|   | [TimeLayer-OS](https://github.com/TimeLayer-OS) · [TimeLayer / Microsoft Agent Framework](https://github.com/microsoft/agent-framework/discussions/10755#discussioncomment-20905189) <br> [vgudur-dev](https://github.com/vgudur-dev) · [OWASP Agent Memory Guard](https://github.com/OWASP/www-project-agent-memory-guard/discussions/247#discussioncomment-20846496) |
|   | [s78519300-creator](https://github.com/s78519300-creator) · [Agent Flight Recorder](https://github.com/s78519300-creator/agent-flight-recorder/pull/2) · [Refund examples · PR #4](https://github.com/s78519300-creator/agent-flight-recorder/pull/4) <br> [LucaFrancoAtlas](https://github.com/LucaFrancoAtlas) · [CrewAI](https://github.com/crewAIInc/crewAI/pull/11768#issuecomment-8278933728) |
|   | [ajmeier2](https://github.com/ajmeier2) · [MCAP / Foxglove](https://github.com/foxglove/mcap/discussions/2026#discussioncomment-20852986) <br> [recued](https://github.com/recued) · [Recued / FastMCP](https://github.com/PrefectHQ/fastmcp/discussions/7824#discussioncomment-20774532) |
| Directories listing Basira | [dell-zhang](https://github.com/dell-zhang) · [TeleAI-UAGI/Awesome-Agent-Memory](https://github.com/TeleAI-UAGI/Awesome-Agent-Memory/blob/d66cc55cbf53ba617a1888060401c7f2d744812c/README.md#L1544-L1547) <br> [code4DB](https://github.com/code4DB) · [OpenDataBox/awesome-agent-memory](https://github.com/OpenDataBox/awesome-agent-memory/blob/27f813a331338c47ffad31153e92e10f2ed94203/README.md#L2626-L2627) |
|   | [haoruilee](https://github.com/haoruilee) · [haoruilee/awesome-agent-native-services](https://github.com/haoruilee/awesome-agent-native-services/blob/31511444c5602c3d6d4b427ed9951a0d681fabfe/README.md#L494) <br> [OlyaTi](https://github.com/OlyaTi) · [mnemoverse/awesome-agent-memory](https://github.com/mnemoverse/awesome-agent-memory/blob/5149a30675f7349d7ad6b39fb4b66814f340d2e5/README.md#L44) |
| Product feedback and game credits | [JinJis](https://github.com/JinJis) · [Tiara](https://github.com/OpenAgenticFlow/tiara/issues/75) <br> [kitao](https://github.com/kitao) · [Pyxel](https://github.com/kitao/pyxel/discussions/766#discussioncomment-20748911) |
|   | [evorjh](https://github.com/evorjh) · [Amusehall](https://github.com/evorjh/awesome-games-made-with-ai/issues/31#issuecomment-8074074723) |
| Research citation | [agent-memory-lab](https://github.com/agent-memory-lab) · [Agent Memory Lab](https://github.com/agent-memory-lab/agent-memory/pull/76#issuecomment-8057743083) |

[Methods and original evidence](https://github.com/SAWM-io/liquid-memory/blob/main/community/README.md) · [Contribute a report by pull request](https://github.com/SAWM-io/liquid-memory/blob/main/community/REPORT.md)

## Build with us

Start from a public example, connect **your authorised Basira / SAWM Cloud environment**, and evaluate it on your own workload. Keep credentials server-side, scope access to the intended dossiers and verify the effects of actions.

Public repositories contain integration code, examples and evidence. The private SAWM, Basira, TSST and ODVL engines are not distributed in these repositories. Each repository states its own licence and dependencies.

---

<div align="center">

**Memory that carries forward. Intelligence that can build on experience.**

[Basira Cloud](https://basira.sawm.io) · [Developers](https://basira.sawm.io/documentation) · [SAWM](https://sawm.io)

Luxembourg · contact@sawm.io

</div>
