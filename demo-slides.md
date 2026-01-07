# Claude Code: Agents, Skills & Workflows
## A Product Manager's Guide

---

# What is Claude Code?

**Anthropic's official CLI for AI-assisted development**

- Interactive terminal tool for software engineering tasks
- Reads, writes, and modifies code autonomously
- Executes commands, runs tests, manages git
- Extensible through **Agents**, **Skills**, and **Workflows**

> Think of it as an AI teammate that lives in your terminal

---

# The Building Blocks

```
┌─────────────────────────────────────────────────┐
│                  WORKFLOWS                       │
│         (Orchestration & Choreography)           │
│                                                  │
│    ┌─────────┐  ┌─────────┐  ┌─────────┐       │
│    │ Agent 1 │→ │ Agent 2 │→ │ Agent 3 │       │
│    └────┬────┘  └────┬────┘  └────┬────┘       │
│         │            │            │             │
│    ┌────┴────┐  ┌────┴────┐  ┌────┴────┐       │
│    │ Skills  │  │ Skills  │  │ Skills  │       │
│    └─────────┘  └─────────┘  └─────────┘       │
└─────────────────────────────────────────────────┘
```

---

# What are Skills?

**Reusable playbooks of expertise**

Skills teach Claude *how* to perform tasks in a repeatable way

### How They Work:
1. **Discover** - Claude scans available skills (~100 tokens)
2. **Load** - Full instructions load when relevant (<5k tokens)
3. **Execute** - Bundled scripts/resources used as needed

### Example Skills:
- PDF/Excel/PowerPoint manipulation
- PR review with your team's standards
- Frontend design best practices

---

# Skills: Key Benefits

| Benefit | Description |
|---------|-------------|
| **Reusable** | Write once, use across all conversations |
| **Shareable** | Distribute via git repos or plugins |
| **Efficient** | Progressive loading saves context |
| **Composable** | Multiple skills work together |

> **Key insight**: If you type the same prompt repeatedly, make it a Skill

---

# What are Agents?

**Specialized AI team members**

Agents are independent units that handle specific types of tasks

### Defined as markdown files in `.claude/agents/`

```yaml
---
name: security-reviewer
description: Reviews code for security vulnerabilities
tools: Read, Grep, Glob
---
Your specialized instructions here...
```

---

# Agents: Key Characteristics

| Feature | Description |
|---------|-------------|
| **Isolated** | Own context space, prevents cross-contamination |
| **Specialized** | Custom prompts, specific tool permissions |
| **Chainable** | 7+ agents can work in sequence |
| **Parallel** | Multiple agents can run simultaneously |

### Common Agent Types:
- Security auditor
- Code reviewer
- Test generator
- Documentation writer

---

# What are Workflows?

**The choreography that coordinates everything**

Workflows orchestrate sequences of agents and skills to complete complex multi-step processes

### Common Patterns:

```
Sequential:  Agent A → Agent B → Agent C
Parallel:    Agent A ↘
             Agent B → Combine → Result
             Agent C ↗
Iterative:   Agent A ↔ Review ↔ Refine
```

---

# How They Work Together

### Example: Code Review Workflow

```
1. Trigger: PR submitted
           ↓
2. Agent: security-reviewer
   Skills: security-patterns, threat-model
           ↓
3. Agent: code-reviewer
   Skills: style-guide, best-practices
           ↓
4. Agent: test-checker
   Skills: coverage-analysis
           ↓
5. Output: Comprehensive review
```

---

# Quick Decision Guide

| Use This... | When You Need... |
|-------------|------------------|
| **Skill** | Reusable expertise any agent can leverage |
| **Agent** | Specialized role with specific permissions |
| **Workflow** | Multi-step process with multiple agents |

### Combined Approach:
- Agents *use* Skills for expertise
- Workflows *orchestrate* Agents
- Skills *enhance* everything

---

# Real-World Use Cases

### Development Lifecycle
- **PR Review**: Automated security + style checks
- **Testing**: Generate tests following your patterns
- **Documentation**: Consistent API docs

### Content & Design
- **Presentations**: Create slides from requirements
- **Reports**: Generate PDF/Excel reports
- **Design**: Frontend components with best practices

---

# Getting Started

### 1. Enable Skills
```
Settings > Capabilities > Enable Skills
```

### 2. Install a Plugin
```bash
/plugin marketplace add anthropics/skills
```

### 3. Create Your First Agent
```
.claude/agents/my-agent.md
```

---

# Summary

| Concept | Analogy | Purpose |
|---------|---------|---------|
| **Skills** | Playbooks | Teach Claude *how* to do things |
| **Agents** | Team members | Handle specific task types |
| **Workflows** | Processes | Coordinate complex operations |

> Together they enable: **Scalable, repeatable, intelligent automation**

---

# Questions?

### Resources:
- [Claude Skills Docs](https://support.claude.com/en/articles/12512176-what-are-skills)
- [Agent Skills Engineering](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
- [Official Skills Repo](https://github.com/anthropics/skills)
