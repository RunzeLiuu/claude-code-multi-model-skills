# Claude Code Multi-Model Skills

Claude Code skills for delegating work to other AI models (OpenAI Codex, Google Gemini), saving context window and tokens.

## Why

Claude Code is powerful, but every file read, code generation, and review consumes context and tokens. These skills let Claude offload heavy work to other models via their local CLIs, then review only the final output. The result: Claude stays focused on high-value decisions while other models handle the bulk work.

## Skills

### [`codex`](./codex/SKILL.md) - OpenAI Codex (GPT-5.3)

Delegates tasks to OpenAI Codex CLI (`codex exec`). Two modes:

| Mode | What Happens | Sandbox |
|------|-------------|---------|
| **Review** | Codex reads and reviews code/plans, Claude acts on feedback | `read-only` |
| **Write** | Codex writes code to disk, Claude reviews and fixes | `workspace-write` |

Features:
- Full capabilities in sandbox: web search, URL fetch, shell commands, file I/O
- Structured output with `[S1]/[I1]/[M1]` severity tags for reviews
- Write mode outputs a structured summary for efficient Claude review
- Configurable: model (`gpt-5.3-codex`), reasoning effort (`high`)

### [`gemini`](./gemini/SKILL.md) - Google Gemini 3.1 Pro

Delegates tasks to Gemini CLI (`gemini -p`). Same two modes:

| Mode | What Happens | Approval Mode |
|------|-------------|---------------|
| **Review** | Gemini reads and reviews code/plans, Claude acts on feedback | `default` |
| **Write** | Gemini writes code to disk, Claude reviews and fixes | `yolo` |

Features:
- Web search and file I/O capabilities
- Same prompt templates and severity tags as the Codex skill
- Output captured via `tee` (Gemini has no `-o` flag)

## Prerequisites

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed
- [OpenAI Codex CLI](https://github.com/openai/codex) installed and authenticated (for the codex skill)
- [Google Gemini CLI](https://github.com/google-gemini/gemini-cli) installed and authenticated (for the gemini skill)

## Installation

Copy the skill folders into your project's `.claude/skills/` directory:

```bash
# Clone the repo
git clone https://github.com/RunzeLiuu/claude-skills.git

# Copy skills to your project
cp -r claude-skills/codex your-project/.claude/skills/
cp -r claude-skills/gemini your-project/.claude/skills/
```

Or copy to your global Claude Code skills directory to make them available across all projects.

## Usage

Once installed, Claude Code will automatically detect and use these skills. You can also trigger them explicitly:

```
# Trigger Codex
"codex review src/main.ts"
"let codex write the auth module"

# Trigger Gemini
"gemini review PLAN.md"
"have gemini implement the API endpoints"
```

Claude will also proactively suggest using these skills when a task is large but well-specified.

## How It Works

```
You --> Claude Code
            |
            |-- Small task? --> Claude does it directly
            |
            |-- Large task / review needed?
            |       |
            |       |-- codex exec ... --> Codex works --> output file
            |       |                                        |
            |       |-- gemini -p ... --> Gemini works --> stdout
            |       |                                        |
            |       Claude reads output, reviews, fixes <----+
            |
            +-- Reports back to you
```

## License

MIT
