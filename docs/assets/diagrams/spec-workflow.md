# Spec-Driven Workflow Diagram

```mermaid
graph TD
    K["<b>KNOWLEDGE.md</b><br/>WHY: Domain context,<br/>constraints, background"] --> S["<b>SPEC.md</b><br/>WHAT: Requirements,<br/>acceptance criteria"]
    S --> P["<b>PLAN.md</b><br/>HOW: Implementation steps<br/><i>(AI-generated)</i>"]
    P --> E["<b>Execute</b><br/>PLAN.md IS the prompt"]

    style K fill:#E6F3FF,stroke:#0066CC,stroke-width:2px
    style S fill:#FFF0E6,stroke:#CC6600,stroke-width:2px
    style P fill:#E6FFE6,stroke:#00CC00,stroke-width:2px
    style E fill:#FFE6FF,stroke:#CC00CC,stroke-width:2px
```

## The Key Insight

```
Traditional:   Human -> writes prompt -> AI executes
Spec-Driven:   Human -> writes SPEC -> AI writes PLAN -> AI executes

PLAN.md IS a prompt. Written by AI. Based on your SPEC.
You're not prompt engineering. You're SPEC engineering.
```

## Separation of Concerns

| Role | Artifact | Focus |
|------|----------|-------|
| Human | KNOWLEDGE.md | WHY - Domain expertise |
| Human | SPEC.md | WHAT - Requirements |
| AI | PLAN.md | HOW - Implementation |
| AI | Execution | DO - Run the plan |
