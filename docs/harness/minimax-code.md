# pstack in MiniMax Code

MiniMax Code is a desktop coding agent with its own tool names, its own model
catalog, and its own skill folders. None of Cursor's names appear in it, so map
every Cursor word to what this harness actually calls.

## Detect

`scripts/harness-detect.sh` reports `minimax-code` from MiniMax Code's own
environment markers (`MCODE_APP_SCHEME=minimax-cn`, or
`__CFBundleIdentifier=com.minimax.agent.cn`), or from a `MiniMax Code.app`
process in the ancestor chain. Those markers are read before the Claude Code
ones, because MiniMax Code runs a Claude Code compatible runtime and can carry
them too.

## Tools

| Cursor | MiniMax Code |
|---|---|
| `Task` | `task` (`agent_name`: `explore`, `worker`, `verifier`) |
| `AskQuestion` | `ask_user` (a questionnaire, 2 to 4 options per step) |
| Open a todolist | `todowrite` |
| `Grep`, `Glob` | `grep`, `glob` |
| Read a file | `read` |
| Run a command | `bash` |
| Run another pstack skill | Read the sibling skill's `SKILL.md` and follow it. |

## Subagents

| Cursor | MiniMax Code |
|---|---|
| `subagent_type: generalPurpose` | `agent_name: worker` for bounded production work, `explore` for read-only investigation, `verifier` for an independent review. |
| `readonly: true` | `agent_name: explore` or `verifier`. Say in the brief that no file may change. |
| `environment: "cloud"` | No equivalent. Create a worktree yourself when the work needs one. |
| `run_in_background: true` | `run_in_background: true`. A background child reports back when it ends. |
| `model` | `model`, as `<provider>/<model>`, with `effort` set separately. |
| `description` | A short label the user sees for that child. |

## Models

| Cursor | MiniMax Code |
|---|---|
| `claude-opus-5-5-xhigh` | `<provider>/<model>`, such as `custom_provider:magpie/codex~gpt-6.1-sol`. |
| `auto` or `inherit-parent` | Omit `model`, so the parent chat model runs. |
| A role value `<model> <effort>` | A model plus the `effort` parameter: `low`, `medium`, `high`, `xhigh`, `max`, `ultra` for the codex-backed models. |

Per-role choices live in `~/.agents/pstack-models.minimax-code.md`, with the
shared `~/.agents/pstack-models.md` as a fallback. A model id carries its
provider, so a slug written for another harness does not resolve here. A model
other than the parent's needs `effort`; a missing or unsupported effort fails
the call, so pass a level that model lists.

## Skills

MiniMax Code discovers skills from `.minimax/skills/` in a project and
`~/.minimax/skills/` for the user, one folder per skill holding a `SKILL.md`.
Point those folders at a pstack checkout with a symlink per skill:

```bash
ln -s ~/workspace/git/pstack/skills/<name> ~/.minimax/skills/<name>
```

## Paths

| Cursor | MiniMax Code |
|---|---|
| `.cursor/skills/`, `~/.cursor/skills/` | `.minimax/skills/`, `~/.minimax/skills/` |
| `~/.cursor/rules/*.mdc` | `~/.agents/pstack-models.minimax-code.md` |
| `~/.cursor/plugins/` | `~/.minimax/` (runtime, agents, data) |
| Transcripts | `~/.mirasim/sessions/minimax/<session-id>/turns.jsonl`. Read only this workspace's. |

### Always-loaded files

| Path | Role |
|---|---|
| `<project>/AGENTS.md` | Project instructions, loaded in every session of that workspace |

`/setup-pstack` writes a pointer to `~/.agents/pstack-models.minimax-code.md`
in that file.

## Invoking a skill

Most pstack skills set `disable-model-invocation: true`, so they run when the
user types them. In MiniMax Code the user types `/<name>`.

## Cursor-only features

| Cursor | MiniMax Code |
|---|---|
| Cursor Automations | Skip with one line: `Skipped in MiniMax Code: <step>. No automations here.` |
| Bugbot | Triage GitHub PR review threads with `gh`. Skip a step that starts or configures Bugbot when the PR has no Bugbot check. |
| Cursor cloud agents | `environment: "cloud"` maps to a local worktree. |
| A built-in PR tool | `gh pr create`. Not a skip, so write no line. |
| `create-skill` | Follow the Agent Skills format at agentskills.io. |
| `deslop`, `control-cli`, `control-ui` | No equivalent. Reread the diff before commit yourself. Drive UIs with Playwright or a CDP browser, tmux or a PTY for CLIs and TUIs. |
| `/loop` | No builtin. Wait between checks with a timed shell command. |
