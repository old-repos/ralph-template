# Ralph Template

![Maintenance: Unmaintained](https://img.shields.io/badge/Maintenance-Unmaintained-lightgrey)

> **Archived · Unmaintained** — I’ve retired this template and kept the implementation here for reference. I don’t plan to release updates or security fixes.

I built this template to run Claude Code autonomously, one task at a time. Each iteration starts a fresh process and picks up where the previous one left off using a specification, a checklist and a progress log.

## What I learned

The part I kept was writing down the goal, the plan and what counts as done. That made it easy to resume work and review decisions.

The trade-off was starting each task from scratch. A fresh session helped limit context drift, but the agent had to reread the same instructions and rediscover parts of the codebase. For closely related tasks, that felt expensive in tokens.

I now use [OpenSpec](https://github.com/Fission-AI/OpenSpec) to plan changes and work through related tasks interactively in one session. I’d still consider a fresh loop for independent tasks with clear, automated checks.

## Core Concept

The Ralph Loop (named after the "Ralph Wiggum as a software engineer" pattern) treats the AI as a stateless worker.

```mermaid
graph TD
    Start((Start Loop)) --> BuildPrompt[Build PROMPT.md from Kernel + Project]
    BuildPrompt --> InvokeAgent[Invoke Agent with PROMPT.md]
    InvokeAgent --> ReadContext[Agent reads SPEC, PLAN, PROGRESS]
    ReadContext --> ExecuteTask[Agent executes task + tests + commit]
    ExecuteTask --> UpdateLog[Agent updates PLAN + PROGRESS]
    UpdateLog --> CheckStop{STOP file or Budget reached?}
    CheckStop -- No --> Sleep[Sleep N seconds]
    Sleep --> BuildPrompt
    CheckStop -- Yes --> End((End Loop))
```

Every iteration:
1. The runner concatenates a **Kernel** (generic rules) and **Project** (stack/conventions) prompt.
2. The agent reads the **Spec** (goal) and **Plan** (checklist).
3. The agent executes one task, updates the **Progress** log, and commits changes.
4. The loop continues until a `STOP` sentinel is created or budget limits are reached.

## Features

- **Language Agnostic:** Works with any stack (Python, Java, TypeScript, etc.).
- **Dual Runners:** Equivalent implementations in Bash (`ralph.sh`) and Python (`ralph.py`).
- **Just Integration:** Modern task runner support for initialization and cleanup.
- **Cost Controls:** Real-time token tracking and cumulative USD budget caps.
- **Circuit Breakers:** Automatically stops on consecutive failures or lack of progress.
- **Stateless Iterations:** Each run starts with a fresh process to prevent context drift.

## Original setup instructions

### Using `just` (Recommended)

1. **Initialize:** In your target repository:
   ```bash
   just --justfile /path/to/ralph-template/Justfile init
   ```
2. **Configure:** Fill in `ralph/PROJECT.md`, `ralph/SPEC.md`, and `ralph/PLAN.md`.
3. **Run:**
   ```bash
   ./ralph/ralph.sh --max 20 --max-total-cost 5.00
   ```

### Manual Setup

1. **Clone/Copy:** Drop the `ralph/` folder into your repository.
2. **Configure:**
   - Copy `PROJECT.md.template` to `PROJECT.md` and fill in your stack details.
   - Write your task goal in `SPEC.md` (based on `SPEC.md.template`).
   - Seed your initial checklist in `PLAN.md` (based on `PLAN.md.template`).
3. **Execute:**
   ```bash
   ./ralph/ralph.sh --max 20 --max-total-cost 5.00
   ```

## Repository Structure

- `ralph.sh` / `ralph.py`: The loop orchestration engines.
- `KERNEL.md`: The immutable "how to be an agent" instructions.
- `PROJECT.md`: Your local project's coding standards and build commands.
- `SPEC.md` / `PLAN.md`: The specific mission and execution checklist.
- `PROGRESS.md`: The append-only ledger of agent actions.
- `RALPH_GUIDELINES.md`: Operational best practices for autonomous loops.

## Credits

Based on the pattern pioneered by [Geoffrey Huntley](https://ghuntley.com/ralph/).
