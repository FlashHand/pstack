# pstack in Dozin

pstack skills use Cursor names. In [Dozin](https://dozin.ai), read this file once per session, then map each Cursor name in a skill with the tables below. `<pstack>` means the folder that holds `skills/` and `docs/`.

Install the repo with Dozin's `skill_install` tool: give it `https://github.com/backnotprop/pstack` and select `["*"]`. It reads `plugin.json`, installs the declared skills, and lists the two agent files (`agents/poteto-agent.md`, `agents/comment-sicko.md`) as not installed. Dozin honors `disable-model-invocation: true`, so the marked skills stay out of the model's skill list and run only when the user picks them from the `/` menu.

## Tools

| Cursor | Dozin |
| --- | --- |
| `Task` | `workflow_add_task` for one background worker: `title`, `description`, `input` (the full brief) and an optional `model`. The result posts back into the chat and the chat resumes on it. For a fan-out, `workflow_run` with a script that calls `agent(prompt, { label, model, thinking })` once per worker, `parallel([...])` for concurrency. |
| `AskQuestion` | `ask_user` (up to 4 options per question, your pick in `recommended`), or `questionnaire_create` for several questions at once. |
| Open a todolist, or copy steps into the todolist tool | `update_plan`. |
| Run another pstack skill (`/name` or "the **name** skill") | `get_skill_contract(name)`, or read `<pstack>/skills/<name>/SKILL.md`. When you ask the user to run one, tell them to pick `/name` from the `/` menu. |
| `Grep`, `Glob` | `grep`, `find`. |
| `/loop` | `scheduler_create` with an interval schedule, or `workflow_wait` on the runs you started. `wait` pauses up to 60 s inside one turn. |
| `control-ui` | For a web UI, `page_snapshot` then `ui_act` on a browser tab. For a desktop app, the `computer_*` tools. |
| Read a file, edit a file, run a command | `read`, `edit`, `write`, `bash`. |

## Subagent fields

| Cursor | Dozin |
| --- | --- |
| `subagent_type: generalPurpose` | Omit. Dozin has one kind of worker. |
| `poteto-agent`, `comment-sicko` | Not registered. Start the brief with "Read `<pstack>/skills/poteto-mode/SKILL.md` in full, including its Principles section, before any work.", keep the kickoff line that points at `<pstack>/skills/poteto-mode/worker.md`, and paste the agent file's rules into the brief. |
| `readonly: true` | No such field. Write "do not edit files" in the brief and check `git status` afterward. |
| `environment: "cloud"` | No cloud agents. In a `workflow_run` script, pass `isolation: 'worktree'` to `agent()` so the worker gets its own worktree. |
| `run_in_background: true` | Default. Both tools return at once. |
| `resume` | Not available. Start a fresh worker with the original brief and the prior worker's report; `parentRunId` on `workflow_add_task` adds a prior run as context. |

Workers get `read`, `bash`, `edit`, `write`, `grep`, `find`, `ls`, `web_search` and `web_fetch`. They have no browser, skill or integration tools, and they cannot start workflows, so a nested fan-out runs from a chat.

## Multiverse child chats

| Case | Dozin |
| --- | --- |
| A child chat runs a panel or fan-out (**arena**, **interrogate**, **swarm**) | A child chat is a full chat and calls `workflow_add_task` and `workflow_run` itself. It starts the panel; never hand the panel to a worker. |
| The main chat assigns a pstack skill | Skills marked `disable-model-invocation: true` are not in a child chat's skill list. Name `<pstack>/skills/<name>/SKILL.md` and `~/.agents/pstack-models.md` in the task, so the child reads both files. |

## Models

A model is `provider/model` from the user's model list, such as `claude-agent/claude-opus-5-6` or `gemini-agent/gemini-4-neon`. Add the level as a suffix: `claude-agent/claude-opus-5-6:high`. In a `workflow_run` script, `thinking` on `agent()` sets the level too. A name not in the list fails with "not in the model list", and a listed model whose provider is not signed in fails with "not signed in or configured on this computer". Fall back as poteto-mode's Subagents section says.

`/setup-pstack` writes `~/.agents/pstack-models.md`. Write each value as `provider/model:level`, and read the file at task start.

## Paths

| Cursor | Dozin |
| --- | --- |
| Transcripts | `<appData>/RuntimeData.noindex/agent-io/<timestamp>-<chatId>/session.jsonl`, one JSON object per line. `<appData>` is `~/Library/Application Support/Dozin` on macOS; other editions add a suffix, such as `Dozin_PREVIEW`. Folders are not grouped by workspace: keep a file only when its first line has `detail.entry.cwd` equal to the workspace path. The current chat's folder ends in its chat id. Only the 200 most recent chats keep a record, and a chat in safe mode keeps none. |
| The user's own messages | `<appData>/chain/<chatId>.jsonl`. Each turn's context names this path for the current chat. |
| Project skills | `<workspace>/.agents/skills/`. |
| User skills | `~/.agents/skills/` (managed by `npx skills`, read-only in Dozin) and Dozin's own skills folder. |
