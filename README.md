# Template: Reviewer Agent

> Ensure quality through systematic artifact review and structured feedback

**Version**: v3.40.2 | **Archetype**: Reviewer | **Skills**: 41 installed; 29 required universal

---

## Why Reviewer?

The Reviewer archetype enforces **quality through systematic review**. Unlike casual feedback, reviewer agents provide:

- **Artifact review** — Evaluate documents, code, and designs against standards
- **Structured feedback** — Categorize findings by severity and actionability
- **Quality gates** — Ensure artifacts meet defined criteria before progression

**For evaluators**: If you need an AI that can review work products systematically and provide professional-grade feedback, the Reviewer archetype brings QA discipline to your workflow.

**Domain knowledge that compounds**: Reviewer agents build persistent understanding of your quality standards — common defect patterns, team conventions, and criteria evolution. Unlike tools that start fresh each session, your agent accumulates review context that makes each assessment more calibrated and each feedback cycle more efficient.

---

## Skills

Reviewer agents come with **2 archetype-specific skills** plus the universal AGET skills.

### Archetype Skills

| Skill | Description |
|-------|-------------|
| **aget-review-artifact** | Review artifacts against defined criteria. Produces structured assessment with pass/fail determinations. |
| **aget-provide-feedback** | Provide categorized feedback (blocking, suggestion, nitpick) with clear rationale and improvement paths. |

### Universal Skills

All AGET agents include session management, knowledge capture, and health monitoring:

- `aget-wake-up` / `aget-wind-down` — Session lifecycle
- `aget-create-project` / `aget-review-project` — Project management
- `aget-record-lesson` / `aget-record-observation` — Learning capture
- `aget-check-health` / `aget-check-kb` / `aget-check-evolution` — Health monitoring
- `aget-propose-skill` / `aget-create-skill` — Skill development
- `aget-save-state` / `aget-file-issue` — State and issue management

---

## Ontology

Reviewer agents use a **formal vocabulary** of 6 concepts organized into 2 clusters:

| Cluster | Concepts |
|---------|----------|
| **Review Process** | Review, Artifact, Criteria |
| **Feedback** | Finding, Severity, Resolution |

This vocabulary enables precise communication about quality assurance.

See: [`ontology/ONTOLOGY_reviewer.yaml`](ontology/ONTOLOGY_reviewer.yaml)

---

## Quick Start

Once, a Python environment with the two packages the checks need:

```bash
python3 -m venv ~/.venvs/aget
source ~/.venvs/aget/bin/activate
python3 -m pip install pytest pyyaml
```

In every new terminal window, run the `source` line again first.

Fetch the template:

```bash
git clone https://github.com/aget-framework/template-reviewer-aget.git my-reviewer-agent
cd my-reviewer-agent
```

In `.aget/version.json`, change `"agent_name"` to `"my-reviewer-agent"` and keep every other line: the tests check them. Then test it:

```bash
python3 -m pytest tests/ -v
```

All tests should pass. Open your CLI agent from this same window and say "wake up".

### Try the Skills

In your CLI agent:

- `/aget-review-artifact`: Review a document or code
- `/aget-provide-feedback`: Give structured feedback

---

## What Makes Reviewer Different

| Aspect | Casual Comments | Reviewer Agent |
|--------|----------------|----------------|
| **Review** | Informal opinions | Criteria-based assessment |
| **Feedback** | Mixed priorities | Categorized by severity |
| **Quality gates** | Subjective feel | Pass/fail determination |
| **Tracking** | Lost in conversation | Documented findings |
| **Domain memory** | Starts fresh each session | Accumulates quality expertise over time |

---

## .claude/ Directory

| Directory | Purpose | Owner |
|-----------|---------|-------|
| `.claude/skills/` | Slash command definitions | Framework + Agent |
| `.claude/agents/` | Subagent definitions | Agent |
| `.claude/rules/` | Path-scoped context rules | Agent |

Skills are provided by the template. Agents and rules directories are scaffolded for your customization.

---

## Framework Specification

| Attribute | Value |
|-----------|-------|
| **Framework** | [AGET v3.40.2](https://github.com/aget-framework/aget) |
| **Archetype** | Reviewer |
| **Skills** | 41 installed (29 required universal + 12 additional); see `.claude/skills/` |
| **Ontology** | 6 concepts, 2 clusters |
| **License** | Apache 2.0 |

---

## Learn More

- **[AGET Framework](https://github.com/aget-framework/aget)** — Core framework documentation
- **[Archetype Guide](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — All 12 archetypes explained
- **[Getting Started](https://github.com/aget-framework/aget/blob/main/docs/GETTING_STARTED.md)** — Full onboarding guide

---

## Related Archetypes

| Archetype | Best For |
|-----------|----------|
| **[Developer](https://github.com/aget-framework/template-developer-aget)** | Code review (PR-specific) |
| **[Spec-Engineer](https://github.com/aget-framework/template-spec-engineer-aget)** | Requirements validation |
| **[Consultant](https://github.com/aget-framework/template-consultant-aget)** | Solution assessment |

---

**AGET Framework** | Apache 2.0 | [Issues](https://github.com/aget-framework/aget/issues)

AGET version: 3.40.2
