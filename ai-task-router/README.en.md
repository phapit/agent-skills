# AI Router — Multi-Agent Orchestration across Antigravity, Codex, and Claude Code

**[English](README.en.md) | [Tiếng Việt](README.md)**

A local router that classifies engineering requirements and automatically dispatches each sub-task to the most suitable AI Coding Agent CLI:

- **Antigravity** (`agy`) — Frontend/UI (React, Vue, HTML/CSS) and lightweight operational tasks: scanning paths, reading files, `cd`, checking/confirming service status, and small UI fixes. Runs via CLI print mode with session persistence via `--continue` / `--conversation`.
- **Codex** (`codex`) — High-speed code generation, unit/integration test authoring, boilerplate scaffolding, database migrations, algorithms, and isolated function refactoring.
- **Claude Code** (`claude`) — Complex business reasoning: requirements analysis, handoff documentation, task decomposition, system architecture design, and database schema planning.

All routing logic resides in:
[`ai-task-router/classify_and_split_task.py`](ai-task-router/classify_and_split_task.py),
packaged as the **Universal Skill** `ai-task-router`.

---

## Key Features

- **3-Tier Rule-Based Classification**: Deconstructs user prompts into discrete clauses and maps each to Antigravity, Codex, or Claude Code. Ambiguous or high-complexity clauses default safely to Claude Code.
- **Direct Antigravity CLI Execution with Resume**: Runs via print mode (`-p`), seamlessly preserving context via `--continue` (or `--conversation <ID>`) when prompting for user confirmation or chaining sub-tasks.
- **Non-Interactive Codex Runs via `codex exec`**: Fast and secure execution inside a workspace sandbox with automatic error fallback.
- **Stateful Claude Code Sessions via `--session-id` + `--resume`**: Automatically persists sessions; pauses for human input when necessary and resumes cleanly to conserve token budget.
- **Intelligent 3-Level Fallback Chain**:
  - Antigravity error/timeout or 5-hour quota > 90% $\rightarrow$ Falls back to Codex/Claude Code.
  - Codex error $\rightarrow$ Falls back to Claude Code.
- **Antigravity Worker Pool & Auto-Failover (Auto-Handoff)**: Supports multiple profiles (`worker1`, `worker2`, `worker3`). When a profile reaches its 5-hour quota limit (> 90%) or triggers a `ResourceExhausted` / `429` error, the Router automatically generates a comprehensive handoff report (progress, `git diff`, modified files) and smoothly hands over to the next worker.
- **Mandatory Handoff Reporting**: Every code modification or analysis task writes a detailed markdown report into `.ai_router_reports/`.
- **Status & Quota Monitoring**: The `--check-quota` flag inspects remaining limits and operational readiness across `agy`, `claude`, and `codex`.

---

## Quick Installation for the 3 AI Model CLIs (Linux & macOS)

Before using the Router, you can quickly install the 3 AI Model CLIs as described below:

### 1. Antigravity (`agy`)
```bash
# Download and install by following the official instructions at https://antigravity.google
```

### 2. Claude Code (`claude`)
```bash
npm install -g @anthropic-ai/claude-code
```

### 3. Codex CLI (`codex`)
```bash
npm install -g @openai/codex
```

---

## Universal Skill Installation

### Method 1: Using the `skills` CLI (Recommended — One-liner)

Install globally for all AI Agents on your machine:
```bash
npx skills add phapit/agent-skills --skill ai-task-router -g
```

Or install locally for the current project only:
```bash
npx skills add phapit/agent-skills --skill ai-task-router
```

### Method 2: Manual Installation via Git & Symlink

```bash
# Clone repository (if not already cloned)
git clone https://github.com/phapit/agent-skills.git
cd agent-skills/ai-task-router

# Run installer
./install.sh
```

The script automatically creates symlinks in:
- `~/.claude/skills/ai-task-router`
- `~/.gemini/config/skills/ai-task-router`
- `~/.codex/skills/ai-task-router`
- `~/.agents/skills/ai-task-router`

---

## Usage

```bash
# Classify and orchestrate a multi-faceted task
python3 ai-task-router/classify_and_split_task.py "fix login button styling in React UI, write unit tests for auth function, and draft architecture handoff docs"

# Check quota & CLI availability
python3 ai-task-router/classify_and_split_task.py --check-quota

# Flexibly disable one or more AI Models
python3 ai-task-router/classify_and_split_task.py --disable codex "your prompt..."
python3 ai-task-router/classify_and_split_task.py --no-agy "your prompt..."
python3 ai-task-router/classify_and_split_task.py --enable codex,claude "your prompt..."
```

---

## Enabling / Disabling AI Models

End users can flexibly enable or disable any of the 3 AI models (`antigravity`, `codex`, `claude`) in two ways:

### 1. Via Command-Line Flags
- `--disable <agents>`: Disable one or more models (e.g. `--disable codex` or `--disable antigravity,claude`).
- `--no-agy` / `--no-antigravity`: Quickly disable Antigravity CLI.
- `--agy-continue`: Continue Antigravity's most recent conversation (`agy --continue`).
- `--agy-conversation <ID>`: Resume Antigravity session by specific Conversation ID (`agy --conversation <ID>`).
- `--agy-profiles <p1,p2,...>`: Specify a list of Antigravity profiles for worker pool rotation (e.g. `--agy-profiles worker1,worker2,worker3`).
- `--no-codex`: Quickly disable Codex CLI.
- `--no-claude`: Quickly disable Claude Code CLI.
- `--enable <agents>`: Only enable the specified models (e.g. `--enable codex,claude`).

*Dynamic Rerouting:* When a model is disabled:
- Any sub-task originally designated for it is automatically rerouted to the best available active model (following its fallback chain or alternative capabilities).
- Disabled models are automatically omitted from all fallback chains.

### 2. Persistent Configuration in `settings.json`
Edit [`ai-task-router/.agents/settings.json`](ai-task-router/.agents/settings.json):
```json
{
  "enabled_agents": {
    "antigravity": true,
    "codex": false,
    "claude": true
  }
}
```
Or as a list: `"disabled_agents": ["codex"]`.

---

## Context & Token Limit Configuration

Configure context limits and fallback behavior at [`ai-task-router/.agents/settings.json`](ai-task-router/.agents/settings.json):

```json
{
  "enabled_agents": {
    "antigravity": true,
    "codex": true,
    "claude": true
  },
  "context": {
    "auto_compact": true,
    "claude_max_token_threshold": 300000,
    "agy_max_token_threshold": 600000,
    "codex_max_token_threshold": 200000
  },
  "fallback_chains": {
    "antigravity": ["claude"],
    "codex": ["claude"],
    "claude": []
  }
}
```

### Customizing Fallback Chains

You can customize the fallback priority to suit your workflow:
- **In Configuration File**: Edit the `"fallback_chains"` block in `settings.json`.
  - Default:
    - `"antigravity": ["claude"]`: Antigravity error/quota depleted -> route to Claude Code.
    - `"codex": ["claude"]`: Codex error -> route to Claude Code.
    - `"claude": []`: Claude Code error -> terminate (no fallback).
  - Multi-tier chain: `"antigravity": ["codex", "claude"]` (Antigravity fails -> try Codex, Codex fails -> try Claude Code).
- **CLI Override**:
  ```bash
  python3 ai-task-router/classify_and_split_task.py --fallback "antigravity:claude,codex:claude,claude:none" "your prompt..."
  ```

---

## AI Supervisor & Quality Gate (Approach A + B)

Rather than relying purely on rigid script logic, you can designate an **AI Model to act as a Supervisor (Tech Lead)**:
- **Approach A (Terminal Control):** Actively monitor tmux terminals running workers (`agy_worker`, `codex_worker`, `claude_worker`), inspect terminal panes, and ask the user when a worker shows a `[y/N]` prompt; only read-only actions may be answered automatically.
- **Approach B (Quality Gate):** Independent verification after workers complete tasks — automatically inspect `git diff` and execute test suites (`pytest`, `npm test`...) to ensure code quality before final handoff.

```bash
# Designate Claude as Supervisor with Quality Gate
python3 ai-task-router/classify_and_split_task.py --supervisor claude "your prompt..."

# Designate Antigravity as Supervisor with an isolated profile
python3 ai-task-router/classify_and_split_task.py --supervisor antigravity --supervisor-profile supervisor "your prompt..."

# Explicitly enable or disable the independent Quality Gate
python3 ai-task-router/classify_and_split_task.py --quality-gate "your prompt..."
```

### AI Planner: the Supervisor splits and assigns tasks

When the Supervisor is enabled, the router uses the **AI model of the supervisor profile** to split the request into independent sub-tasks and assign each to the best agent, instead of the rigid keyword classifier (which can split sentences incorrectly). Each sub-task is self-contained; dependent steps are merged.

```bash
# Preview the split/assignment plan without running any agent
python3 ai-task-router/classify_and_split_task.py --supervisor codex --supervisor-profile default --dry-run "your prompt..."

# Force the keyword classifier for this run
python3 ai-task-router/classify_and_split_task.py --supervisor claude --no-ai-planner "your prompt..."
```

Configure under `supervisor` in `.agents/settings.json`: `ai_planner` (default `true`), `planner_timeout_sec` (default `120`). The router falls back to keywords if the profile is not logged in, the CLI is missing, the call times out, or the plan is malformed. `--supervisor-profile default` uses the machine's current account.

Full directives for the Supervisor AI: [`ai-task-router/SUPERVISOR_SYSTEM_PROMPT.md`](ai-task-router/SUPERVISOR_SYSTEM_PROMPT.md).

---

## Multi-Account Profile Manager

Run multiple independent accounts for Antigravity, Claude, or Codex simultaneously via tmux without token or quota conflicts:

```bash
# 1. Initialize and log in to a second account for Antigravity (or Claude, Codex)
python3 ai-task-router/profile_manager.py login antigravity supervisor

# 2. View existing isolated profiles and statuses
python3 ai-task-router/profile_manager.py status

# 3. Log out / delete a profile (e.g. on a duplicate-account warning); asks y/N to confirm
python3 ai-task-router/profile_manager.py logout antigravity worker2

# 4. Launch an isolated CLI session in tmux
tmux new-session -s agy_supervisor "python3 ai-task-router/profile_manager.py run antigravity supervisor"
```

**Automatic `settings.json` sync:** a successful `login` adds the Antigravity profile to `antigravity.profiles` (the `supervisor` profile instead sets `supervisor.enabled`); `logout` reverses it. The router reads `~/.agents/settings.json` first, so the commands write to that file. Use `--no-sync` to skip, or `python3 ai-task-router/profile_manager.py sync` to reconcile already-logged-in profiles.

All profile credentials and configurations are stored cleanly under `~/.agents/profiles/`.

---

## Antigravity Worker Pool & Auto-Failover (Auto-Handoff)

To overcome token limits and the 5-hour rolling quota on Antigravity accounts, the Router supports a multi-worker pool rotation (`worker1` $\rightarrow$ `worker2` $\rightarrow$ `worker3`):

### 1. Log in to Isolated Worker Profiles
Initialize and authenticate 3 distinct Google accounts in separate profile directories:
```bash
python3 ai-task-router/profile_manager.py login antigravity worker1
python3 ai-task-router/profile_manager.py login antigravity worker2
python3 ai-task-router/profile_manager.py login antigravity worker3
```

### 2. Configure in `settings.json` or CLI
Define the profile pool in [`ai-task-router/.agents/settings.json`](ai-task-router/.agents/settings.json):
```json
{
  "antigravity": {
    "profiles": ["worker1", "worker2", "worker3"],
    "quota_threshold_percent": 90
  }
}
```
Or pass directly via command line flag:
```bash
python3 ai-task-router/classify_and_split_task.py --agy-profiles worker1,worker2,worker3 "your task..."
```

### 3. Automated Handoff Protocol
Before rotating to a new worker, the Router guarantees **zero context loss**:
1. **Pre-flight Quota Inspection**: Prior to invoking a worker, the Router checks its 5-hour quota. If it exceeds the threshold (default > 90%), the worker is preemptively skipped in favor of the next available profile.
2. **Runtime Quota Detection**: If a worker hits a token ceiling (`ResourceExhausted`, `429 Too Many Requests`, or `quota exceeded`), the Router intercepts the failure and initiates handoff.
3. **Mandatory Handoff Report (`ensure_worker_handoff_report`)**:
   - The router extracts current progress, `git status --short`, `git diff --stat`, and touched files.
   - Saves a report to `.ai_router_reports/<timestamp>_handoff_agy_<profile>.md`.
4. **Seamless Continuation**: The replacement worker (`worker2`) is launched with the full handoff report injected directly into its prompt, picking up execution without human intervention.

---

## Disclaimer

- This project is an independent open-source orchestration tool and is not officially associated with, maintained by, or endorsed by Anthropic, Google, or OpenAI.
- All product and service names (`Claude`, `Antigravity`, `Codex`) are trademarks or registered trademarks of their respective holders.
- When running automated agents (such as `codex exec` or `agy`), ensure that you review workspace sandbox configurations and execution permissions to prevent unintended system side effects.

---

## License

This project is licensed under the [MIT](LICENSE) License. See the `LICENSE` file for details.

