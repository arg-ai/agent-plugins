---
name: arg-code
version: "1.9.0"
description: Drive Arg Code from inside it with the `arg code` CLI - add a repository already on this machine, create worktrees (with an agent and a first message, in a terminal or an Arg chat, or a plain shell), choose the model an agent runs on, rename them, file them into Projects or nest them under each other, delete them when the user allows it, start an agent in an existing worktree, and read back repositories, worktrees, Projects and pull request state. Load when working in an Arg Code terminal pane, when the user asks for a new worktree, or when a task splits into separate threads of work that should each become their own pull request. Covers this machine's local worktrees only.
---

# Arg Code: orchestrating worktrees with `arg code`

Arg Code is the coding workspace in the Arg desktop app: repositories, their worktrees, Projects that group worktrees, and terminal panes running coding agents. Worktrees and Projects nest: either can sit under a worktree or a Project of the same repository, to any depth, and the sidebar draws each one indented under its parent. The `arg code` commands let an agent (or a script) do from a terminal what a person does in the Code sidebar, on the same machine.

- **A repository Arg Code does not list yet is one command away.** When `--repo-name` answers `unknown-repository` for a checkout you know is on this machine, run `arg code repo add <path>` and use what it prints, rather than asking the user to add it in the sidebar.

## The rules

- **If the user asks for a worktree in Arg Code, create it with `arg code worktree create`.** Never run `git worktree add` yourself: Arg Code only tracks worktrees it created or imported, so a raw git worktree never appears in the sidebar, gets no setup script, and cannot be targeted by the other commands.
- **Split separate threads of work into separate worktrees.** When a task has parts that should land as independent pull requests or merge requests, give each its own worktree (and usually its own agent) rather than doing them one after another in one checkout. Local worktrees are cheap and easy to throw away, so you do not need to ask permission to create them.
- **This is local only.** Every command acts on the machine you are running on. Remote boxes cost money and will come with their own rules; nothing here reaches them.
- **Hand the user a link to every agent you start.** `worktree create` and `agent start` print a `url` (`arg://code/worktree/<id>`); put it in your message when you say you started an agent. Clicked in an Arg Code pane, or in any terminal that opens links through the system, it selects that worktree in the Code sidebar and focuses the pane its agent runs in. `arg code worktree link [worktree-id]` prints one for a worktree you started earlier. Where the link goes somewhere that drops `arg://` links - a GitHub pull request or issue, which renders them as plain text - use the https form instead: `arg code worktree link --web` (its JSON field is `webUrl`), a page on arg.ai that opens the desktop app at the same worktree.
- **Agents cannot message each other yet.** There is no command to send a message to a running agent or to wait on one. Start an agent with everything it needs in its first message, and check on its work by reading its worktree or its pull request.

## Am I in an Arg Code pane?

Arg Code sets these variables in every pane that belongs to a worktree. None of them is a credential.

| Variable                 | Meaning                                                                                              |
| ------------------------ | ---------------------------------------------------------------------------------------------------- |
| `ARG_CODE_DAEMON_SOCKET` | Where this machine's terminal daemon listens. Loose terminals (not in a worktree) get only this one. |
| `ARG_CODE_WORKTREE_ID`   | The worktree this pane belongs to. Commands that take a worktree default to it.                      |
| `ARG_CODE_REPOSITORY_ID` | That worktree's repository. Commands that need a repository default to it.                           |

`arg code ping` confirms it: it reaches the daemon the other commands would use and reports its address, protocol and this machine's `environment` id. Pass `--json` to see `orchestration`, which is `true` only while the Arg app is running and will act on requests.

Inside a pane the commands reach the pane's own daemon through `ARG_CODE_DAEMON_SOCKET`. Outside a pane they still work from any terminal on the machine: name the repository and worktree explicitly, and if more than one Arg install is running on the machine (for example the desktop app and a code server), pass `--install <name>`; `arg code daemons` lists them.

## Commands

Every command accepts `--json` (and `--ndjson` for lists), and prints JSON whenever its output is piped. Each command prints the ids it created or touched, so one command's output can feed the next.

| Command                                                                      | What it does                                                        | Prints                                                                                                             |
| ---------------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------ |
| `arg code repo add <path>`                                                   | Adds a git checkout on this machine to Arg Code (see below)         | `repository` (`id`, `name`, `path`, `origin`) and `added`                                                          |
| `arg code repo list`                                                         | This machine's repositories                                         | `id`, `name`, `path`, `origin`, `worktrees` (a count) per row                                                      |
| `arg code repo remove <id\|name> [--include-imported]`                       | Stops listing a repository; nothing on disk changes                 | `repository`, `removedWorktrees`                                                                                   |
| `arg code worktree list [repo flag]`                                         | This machine's worktrees, all or one repository's                   | `id`, `repositoryId`, `projectId`, `parent`, `title`, `path`, `branch`, `lifecycle`, `agent` per row               |
| `arg code worktree create ...`                                               | Creates a worktree (see below)                                      | `worktree` (the row above), `newProjectId` when it made a Project, `parent` and `project` (where it landed), `url` |
| `arg code worktree set-project [worktree-id] --project <id> \| --no-project` | Moves a worktree into a Project, or out of any                      | the worktree                                                                                                       |
| `arg code worktree rename [worktree-id] --name <title>`                      | Retitles a worktree in the sidebar                                  | the worktree                                                                                                       |
| `arg code worktree delete <worktree-id> [--discard-work] [--stop-sessions]`  | Deletes a worktree; needs a setting the user turns on (see below)   | `worktree` (the row as it was), `filesKept`                                                                        |
| `arg code worktree pr [worktree-id]`                                         | The worktree's pull request as Arg Code last polled it              | `worktreeId`, `pullRequest` (or `null`)                                                                            |
| `arg code worktree link [worktree-id] [--web]`                               | A link that opens the worktree in Arg Code                          | the bare link (`--web`: the https form); with `--json`, `worktreeId`, `url` and `webUrl`                           |
| `arg code project list [repo flag]`                                          | This machine's Projects                                             | `id`, `repositoryId`, `name`, `parent` per row                                                                     |
| `arg code project create --name <name> [repo flag]`                          | Creates a Project in a repository                                   | `id`, `repositoryId`, `name`                                                                                       |
| `arg code agent start [worktree-id] --agent <agent> --prompt <text>`         | Starts an agent in an existing worktree                             | `worktreeId`, `openIn`, `sessionId` for a terminal, and `url`                                                      |
| `arg code models [--agent <agent>]`                                          | What `--model` takes for each agent                                 | per agent: `agent`, `selection`, `source`, `classes`, `models`                                                     |
| `arg code ping`                                                              | Checks the daemon this machine's commands reach                     | `install`, `address`, `protocol`, `environmentId`, `orchestration`, `sessions`                                     |
| `arg code daemons`                                                           | Lists the Arg installs on this machine and whether each daemon runs | one row per install                                                                                                |

A `[worktree-id]` left out means the pane's own worktree (`ARG_CODE_WORKTREE_ID`).

### Adding a repository

```bash
arg code repo add ~/Development/record-demo --json
arg code worktree create --repo-name record-demo --agent claude --prompt "..." --json
```

- The path must be the root of a git checkout that is already on this machine. A relative path is read from your working directory. It appears in the Code sidebar at once, under the folder's name, which is what `--repo-name` then takes.
- Adding a repository that is already listed changes nothing and prints it again with `added: false`, so it is safe to run before every `worktree create`.
- `repo add` does not clone or `git init`. To start a new project, run `git init` (and make a first commit, so there is a branch to start worktrees from) in the folder first; to work on a remote one, `git clone` it first. Then add it.
- `arg code repo remove` stops listing a repository and never deletes anything. It is refused while the repository has worktrees Arg created (`data.managed`); delete those first, with `arg code worktree delete` or by the user in the sidebar. Worktrees Arg only imported (`data.imported`) go with `--include-imported`, which closes any terminal open in them - do not pass it without checking nobody is working there.

### Creating a worktree

Start it either with an agent and its first message, or with a name and a plain shell:

```bash
# An agent working on its own branch from the start
arg code worktree create --repo-name arg --agent claude \
  --prompt "Add retry to the upload client, with tests" --json

# The same, with the name it shows in the sidebar
arg code worktree create --repo-name arg --name "Upload retry" --agent claude \
  --prompt "Add retry to the upload client, with tests" --json

# A shell, named
arg code worktree create --repo-name arg --name spike-upload-retry --json
```

- `--name` is the worktree's title in the sidebar, and its branch is `arg/` plus that name slugged and given a short random suffix. Without `--name`, an agent's worktree is named from the first line of its prompt.
- **Rename a worktree whose title came from a long prompt.** If your own worktree's `title` is the first line of your brief, give it a short name with `arg code worktree rename --name "<title>"`; an orchestrator should do the same for worktrees it created without `--name`. Renaming changes only the sidebar title, never the branch.

- `--agent` is one of `claude`, `codex`, `cursor`, `opencode`, `grok`, `hermes`, `antigravity` (Google's Antigravity CLI, `agy`). `grok` and `hermes` cannot take a first message on their command line, so when you hand over a prompt use one of the others.
- `--prompt <text>` or `--prompt-file <path>` (`-` reads standard input) gives the first message. Put everything the agent needs in it: the goal, constraints, and what "done" means.
- `--model <model>` runs the agent on a model of your choosing; without it the agent runs on its own default. See [Choosing a model](#choosing-a-model).
- `--start-ref <ref>` branches from that ref instead of the repository's base branch.
- `--open-in chat` opens the agent in an Arg chat pane instead of a terminal, with the prompt as its first message - the same as **Open in: Chat** in the New worktree dialog. Only `claude` and `codex` have a chat; any other agent is refused, never started in a terminal instead. The default is `--open-in terminal`. A chat starts in an open Arg window; if none is open, it starts when someone next opens the worktree.
- The worktree runs the repository's setup script first, then the agent starts on its own, as a tab behind whatever the user is looking at - nobody has to open the worktree. Until then its `lifecycle` is `provisioning`; it becomes `active` when it is ready (the other values are `archived`, `expired`, `failed` and `missing`).

**Where it goes.** Created from inside a pane, the new worktree goes **under the worktree that ran the command** when both are in the same repository: it is drawn beneath it in the sidebar, and it is in whatever Project that worktree is in. Created anywhere else, it goes at the top level. Naming a placement overrides that default, exactly as given - pass at most one of:

- `--parent <worktree-id>` - under another worktree in the same repository.
- `--project <id>` - directly in an existing Project in the same repository, not under your worktree.
- `--new-project <name>` - directly in a new Project (`newProjectId` in the output).
- `--no-parent` or `--no-project` - at the top level, under nothing.

The output says where it landed. `parent.from` is `pane` (the default), `named` or `none`, with a `reason` when the default could not apply (your pane's worktree is in another repository, or the Arg app is too old to nest worktrees - it then joins your worktree's Project instead). `project.from` is `named`, `created`, `inherited` (the Project above its parent) or `none`.

In `worktree list`, `parent` is `{"kind": "worktree", "worktreeId": ...}`, `{"kind": "project", "projectId": ...}`, or `null` at the top level, and `projectId` is the nearest Project above the worktree however deep it is nested - so `select(.projectId == "...")` finds everything in a Project, nested worktrees included. `worktree set-project` files a worktree directly in a Project (or at the top level), taking it out from under any worktree it was nested under. Moving a worktree under another worktree after it was created is done in the sidebar, by dragging.

### Deleting a worktree

```bash
arg code worktree delete <worktree-id> --json
```

- **It only works while a setting is on.** Deleting is off until **Settings > Code > Allow destructive arg code commands** is turned on in the Arg app, on this machine. Until then every delete is refused with `data.outcome` `destructive-commands-off` and nothing is deleted. The setting is turned on in the app, never by editing its files: if you need the delete, say which setting it needs (`data.setting`).
- It does what the sidebar's Delete worktree does: the worktree's terminals and agents stop, a worktree Arg created loses its checkout and its `arg/` branch, and its row leaves the sidebar and its Project. An imported worktree is only taken off the list; its files and branch stay (`filesKept: true`). Worktrees and Projects nested under it are **not** deleted: they move up to its place. To delete those too, delete each one by id.
- **It refuses to lose work.** While the worktree has uncommitted or untracked changes, or commits that are in neither its base, its upstream nor a merged pull request, the answer is `work-at-risk` naming each, and nothing is deleted. `--discard-work` lets it through and **permanently deletes** those changes and commits. To see exactly what that is, run `git status` and `git log` in the worktree's `path` (from `arg code worktree list --json`).
- **It refuses to stop what is running.** A terminal, agent, run script or setup step running in the worktree, or a worktree still being created, also answers `work-at-risk` (`data.busySessions`). A finished agent still sitting at its prompt counts, and so does an idle shell. `--stop-sessions` lets it through and **kills** them, losing anything they had not written to disk; it does not let any committed or on-disk work go, so a finished agent with uncommitted changes needs both flags.
- **Deciding whether to pass a flag is yours.** Weigh what the refusal says the flag gives up against the task you were given. If that loss is clearly part of the task (cleaning up a worktree whose branch you know merged, a scratch worktree you made), pass it. If the work could matter and nothing in your task says it can go, commit and push it, or let what is running finish, and retry. Ask only when you cannot tell.
- Name the worktree: it never defaults to your pane's own, and deleting your own pane's worktree is refused, since it would end your terminal mid-command. Run it from another pane, or delete it from the Code sidebar.
- A delete that Arg Code's own safety checks stop (for example, a branch that moved since Arg last looked) comes back `failed` with the reason. **Force delete** in the sidebar overrides it.
- `delete` is always listed in `arg code worktree --help`, whether or not the setting is on: the CLI cannot see the setting, only the app can.

### Starting an agent in an existing worktree

```bash
arg code agent start --agent codex --prompt-file brief.md --json
```

The agent runs interactively, exactly as if a person had launched it, and opens as a tab in that worktree behind whatever the user is looking at - it never takes their focus. The output gives its `sessionId`. With `--open-in chat` (`claude` or `codex` only) it opens as an Arg chat tab that sends the prompt as its first message instead; there is no `sessionId`, and with no Arg window open, or Code turned off in Arg's settings, the answer is `unavailable`. `--agent` is one of `claude`, `codex`, `cursor`, `opencode` or `antigravity`: `grok` and `hermes` cannot take a first message on their command line, so the command refuses them before sending anything. The worktree must be `active` and the agent installed on this machine; otherwise the answer is `failed`.

### Choosing a model

`--model` on `worktree create` and `agent start` takes either a **class** or a **specific model**:

```bash
arg code worktree create --repo-name arg --agent claude --model sonnet --prompt "..." --json
arg code agent start --agent claude --model opus-5-5 --prompt-file brief.md --json
arg code agent start --agent codex --model luna --prompt "Review the diff" --json
```

- A class names a family: `opus`, `sonnet`, `haiku`, `fable` for Claude Code; `astra`, `sol`, `terra`, `luna` for Codex. Claude Code is handed the class itself and keeps resolving it to its newest model. Codex takes only full ids, so a Codex class is pinned to the newest model of that family when the agent starts.
- A specific model is the harness's full id (`claude-opus-5-5`, `gpt-5.6-sol`) or its short spelling (`opus-5-5`, `sol-5-6`).
- `arg code models` lists what each agent takes, read from the agent's own model list on this machine. `selection: "unsupported"` means the agent cannot be started with `--model` (today `cursor`, `opencode`, `grok`, `hermes` and `antigravity`). `source: "built-in"` means the agent could not be asked and the app's own copy answered, which can name a model the signed-in account cannot use.
- A model the agent does not take is refused before anything is created or started, with outcome `unknown-model` and every valid name in `data.choices`. An agent never starts on its default in place of the model you asked for.
- `--model` works with `--open-in chat` too: the chat opens on that model and its composer's picker shows it.
- The model applies to the launch that delivers the first message. An agent started later in the same worktree from a pane runs on its own default.

### Pull request state

`arg code worktree pr` reads what Arg Code already knows. It never calls the forge on your behalf, so the answer is as fresh as Arg Code's last poll of that repository. `pullRequest` carries `id` (an opaque string - never parse it), `title`, `url`, `lifecycle` (`draft`, `open`, `merged`, `closed`), `checks`, `review`, `mergeable`, `headBranch`, `baseBranch` and `updatedAt`. `null` means the last poll found no pull request for the branch, or none has run yet.

## Naming a repository

Commands that act in a repository take exactly one of:

- `--repo-name <name>` - the name Arg Code lists it under, matched exactly.
- `--repo-origin <remote>` - its remote, such as `github.com/owner/repo`; https and ssh spellings of the same remote match, ignoring case. A repository whose remote Arg Code has not read yet does not match by origin.
- `--repo-id <id>` - its id on this machine. Lead with a name or origin; use the id when those match more than one repository.

With none of them, `worktree create` and `project create` use the pane's repository, and the list commands list everything.

Two clones of one repository can exist on a machine. When a name or origin matches more than one, the command is refused and lists each candidate's id, name and path. Pick one and pass `--repo-id`. Ids are only meaningful on the machine that minted them.

## When a command fails

There are two kinds of failure, and both exit with status 1 - branch on the JSON, never on the exit code or the message text. With `--json` (or when output is piped) the error goes to standard error as `{kind, message, retryable, data}`.

**Arg Code refused the request.** Arg Code on this machine understood it and said no. `data.outcome` says why:

| `data.outcome`             | Meaning                                                                                                                                    | What to do                                                                                              |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| `ambiguous-repository`     | More than one repository matches                                                                                                           | Pass `--repo-id` with one of `data.candidates`                                                          |
| `unknown-repository`       | Nothing on this machine matches                                                                                                            | Check `arg code worktree list`, or ask the user which repository they mean                              |
| `unknown-worktree`         | No such worktree here                                                                                                                      | List worktrees; the id may be from another machine                                                      |
| `unknown-project`          | No such Project in that repository                                                                                                         | List Projects, or use `--new-project`                                                                   |
| `unknown-model`            | The agent takes no model by that name; `data.choices` lists the ones it does                                                               | Pick one of `data.choices`, or leave out `--model`                                                      |
| `path-not-found`           | `repo add` named a path with nothing at it                                                                                                 | Check the path; clone or create the repository first                                                    |
| `not-a-repository`         | `repo add` named a folder that is not a checkout's root; `data.root` is the checkout it is inside                                          | Add `data.root` instead, or `git init` the folder when there is no `data.root`                          |
| `repository-in-use`        | `repo remove` would drop worktrees; `data.managed` and `data.imported` list them                                                           | Leave it, or ask the user; `--include-imported` covers only `imported`                                  |
| `destructive-commands-off` | Destructive commands are turned off; `data.setting` is the Settings > Code row that turns them on                                          | Nothing was changed. Say which setting the delete needs; it is turned on in the app                     |
| `work-at-risk`             | `worktree delete` would lose `data.uncommittedChanges` or `data.unmergedCommits`, or stop `data.busySessions`; only what blocked it is set | Decide whether what each flag gives up is acceptable for your task: pass it, or keep the work and retry |
| `unavailable`              | Arg Code cannot act on it right now, for example while it is starting                                                                      | Wait a moment and try once more; tell the user if it persists                                           |
| `wrong-destination`        | The daemon reached is not the machine the request names                                                                                    | Re-run `arg code ping`; you may have reached a different install                                        |
| `failed`                   | Arg Code tried and could not, for example an inactive worktree or a Project from another repository                                        | Read `message`, fix the cause, and try once more                                                        |
| `unsupported-verb`         | The Arg app is older than this command; `data.type` is the request it did not know                                                         | Ask the user to update the Arg app; do not retry                                                        |

**The request never reached Arg Code.** These have no `data.outcome`; read `message`:

- "nothing on this machine acts on orchestration requests right now" - the Arg app is closed. Ask the user to open it; do not retry in a loop.
- "this Arg is too old to be orchestrated" - the app or code server needs updating.
- "the Arg Code terminal daemon running here predates ..." - the app may already be up to date, but a terminal daemon it started before the update may still be running and refuses a command it does not know. It exits when Arg quits with no Arg Code terminal open and "Reach this machine's terminals from Arg web and your other devices" off in Settings, and the next launch starts a current one; on a code server, update it and rerun `arg code connect`. Tell the user rather than retrying.
- "this Arg app cannot open an agent in Chat" - the app predates `--open-in chat`. Update it, or start the agent with `--open-in terminal`. Nothing was created or started.
- "this Arg app is too old to choose the model an agent runs on" - the app predates `--model`. Ask the user to update it, or start without `--model`; nothing was created.
- "no Arg daemon is running here", or "more than one Arg install is running here" - no daemon was found, or several were and you need `--install`.
- A mistake in the command's own flags, such as `--agent` without a prompt, is reported before anything is sent. An Arg app older than this skill refuses `--name` together with `--agent` with a `failed` outcome; update the app.

## A worked example

Split a task into two independent pull requests, each with its own agent, in a new Project:

```bash
project=$(arg code project create --repo-name arg --name "Upload hardening" --json | jq -r .id)

arg code worktree create --repo-name arg --project "$project" --agent claude \
  --prompt "Add retry with backoff to the upload client. Open a PR when the tests pass." --json | jq -r .url

arg code worktree create --repo-name arg --project "$project" --agent codex \
  --prompt "Add a size limit to uploads, with a clear error. Open a PR when the tests pass." --json | jq -r .url
# Tell the user both agents are running, with the two links.

# Later: has either landed?
arg code worktree list --repo-name arg --json | jq -r '.[] | select(.projectId == "'"$project"'") | .id' \
  | while read -r id; do arg code worktree pr "$id" --json; done
```
