はい。追記するならこの章です。

## Multi-Agent / Lightweight Model Offloading
This skill should be designed so that expensive reasoning models only handle high-level judgment, while deterministic scripts or lightweight agents handle narrow tasks.
### Good offload targets
Use lightweight models or subagents for:
- searching `.knowledge` without editing
- reading one concept and summarizing what it contains
- checking whether one concept follows authoring rules
- editing a single concept file
- generating a first draft of a small concept
- converting a user note into one `.knowledge` concept
- checking broken `type:id` references
- generating review Markdown from compiled cache
- comparing two concept files
- proposing missing references
- rewriting Japanese discussion into compact English `.knowledge`
Do not offload:
- global architecture decisions
- deciding concept boundaries across many files
- resolving contradictions
- changing multiple related concepts
- accepting/rejecting generated concepts
- designing new schema/types
- final review before commit
### Offload strategy
Prefer this order:
1. deterministic Python scripts
2. lightweight model/subagent
3. main reasoning model
Examples:

compile/search/reference extraction -> Python
single concept cleanup -> lightweight agent
cross-concept design judgment -> main agent

Suggested agents

agents:
  concept-searcher:
    model: lightweight
    tools: read_only
    tasks:
      - search concepts
      - inspect compiled cache
      - list related concept ids
  concept-editor:
    model: lightweight
    tools: file_edit_single
    tasks:
      - edit one concept
      - preserve machine-first style
      - avoid markdown tables
      - keep English concise
  concept-reviewer:
    model: lightweight_or_medium
    tools: read_only
    tasks:
      - check authoring rules
      - detect oversized concepts
      - detect missing type:id references
  concept-architect:
    model: strong
    tools: full
    tasks:
      - split concepts
      - resolve ambiguity
      - design schema changes
      - approve multi-file changes

Product compatibility

Claude Code

Claude Code has the clearest native fit. It supports custom subagents, including read-only tool restrictions and model selection per subagent. Anthropic’s docs explicitly describe selecting tools for a read-only reviewer and choosing the model used by the subagent.  

So for Claude Code, ship:

.claude/agents/concept-searcher.md
.claude/agents/concept-editor.md
.claude/agents/concept-reviewer.md

Claude Code also documents skills, so the knowledge skill can be packaged as a skill plus optional subagents.  

GitHub Copilot

Copilot supports repository custom instructions and agent skills. GitHub describes agent skills as folders of instructions, scripts, and resources that Copilot can load when relevant.  

Copilot also supports custom agents for Copilot cloud agent, where behavior and instructions are written in Markdown with YAML frontmatter.  

So for Copilot, ship:

.github/copilot-instructions.md
.github/skills/knowledge-catalog/
.github/agents/concept-reviewer.md

Model-level offload control may be less explicit than Claude, so design it as instruction-based delegation plus deterministic scripts.

Codex

For Codex, keep the skill centered on scripts and clear task boundaries:

.skills/knowledge-catalog/SKILL.md
.skills/knowledge-catalog/scripts/concept.py

I would not assume native per-subagent model routing unless the target Codex environment explicitly supports it. Instead, make offloading possible through:

read-only tasks
single-file edit tasks
script-first workflows
clear prompts for smaller agents

Key instruction to add

When a task can be solved by `concept compile`, `concept search`, `concept show`, or `concept export`, prefer the script over model reasoning.
When model reasoning is needed, prefer delegating small, read-only or single-file tasks to lightweight agents.
Use the main reasoning agent only for cross-concept judgment, schema changes, and final approval.
