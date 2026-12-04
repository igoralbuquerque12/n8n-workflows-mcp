# n8n-workflows-mcp

An MCP server (stdio) that lets Claude Code list, create and edit n8n workflows, and investigate their executions.
It talks to one n8n instance through the n8n public REST API (`/api/v1`).

Add it to as many projects as you like. Each project points to its own n8n and has its own rules.

## Requirements

- Node.js 20.12 or newer
- git (`npx` uses it to download this server from GitHub)
- [Claude Code](https://code.claude.com) (terminal, VS Code or desktop app)
- An n8n API key: in n8n, go to **Settings -> n8n API** and click **Create API key**

The server runs on your machine, so claude.ai in the browser and on mobile cannot use it.

## Add it to a project

You do not need to clone this repository. Do these steps in the root folder of **your** project.

### 1. Register the server

Run this one line (same command in PowerShell, macOS and Linux):

```bash
claude mcp add --scope project --transport stdio n8n-workflows -- npx -y github:igoralbuquerque12/n8n-workflows-mcp#v0.1.0 --dotenv=.env.n8n
```

It creates `.mcp.json`. You can also write the file yourself:

```json
{
  "mcpServers": {
    "n8n-workflows": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "github:igoralbuquerque12/n8n-workflows-mcp#v0.1.0", "--dotenv=.env.n8n"]
    }
  }
}
```

`.mcp.json` has no secrets. Commit it.

| Part | Meaning |
| --- | --- |
| `--scope project` | Save in this project's `.mcp.json`, not in your user settings. |
| `--` | Everything after it is the command that starts the server. |
| `#v0.1.0` | The version (git tag) to run. |
| `--dotenv=.env.n8n` | The file with this project's URL, key and rules. Relative to the project folder, or absolute. The `=` is required. |

### 2. Create `.env.n8n`

Only the first two lines are required.

```bash
# Required
N8N_URL=https://n8n.example.com
N8N_API_KEY=your-api-key-here

# Optional (see "Variables")
N8N_ACCESS=write
N8N_PROTECTED_NAMES=production,prod
N8N_BLOCK_PROTECTED=false
N8N_BACKUP_DIR=.n8n-backups
```

The name `.env.n8n` keeps these apart from your application's own `.env`.

### 3. Keep secrets out of git

Add to your project's `.gitignore`:

```gitignore
.env.n8n
.n8n-backups/
```

Backups are full workflow JSON and may contain tokens typed into nodes.

### 4. Test it in the terminal

```bash
npx -y github:igoralbuquerque12/n8n-workflows-mcp#v0.1.0 --dotenv=.env.n8n
```

The first run downloads and builds the server, which can take 30 seconds or more.

- **It waits and prints nothing:** the configuration loaded. Press Ctrl+C.
- **It prints an error and exits:** see [Troubleshooting](#troubleshooting).

This does not test the API key. Step 5 does.

### 5. Open Claude Code

1. Start a new Claude Code session in the project.
2. Approve the `n8n-workflows` server when asked. Until then it shows as "Pending approval".
3. Ask: "List my n8n workflows."

`claude mcp list` (in the terminal) or `/mcp` (in a session) shows whether the server is connected.

## Variables

| Variable | Required | Default | Description |
| --- | --- | --- | --- |
| `N8N_URL` | **yes** | | Base URL of the n8n instance, without `/api/v1`. Trailing slashes are removed. |
| `N8N_API_KEY` | **yes** | | Your personal n8n API key. Never share or commit it. |
| `N8N_ACCESS` | no | `write` | `read` (no writes), `confirm` (every write needs `confirmProduction=true`) or `write`. |
| `N8N_PROTECTED_NAMES` | no | none | Comma-separated words. A workflow is protected when its name contains one of them as a whole word, in any case. `prod` matches `Pillot AI - Prod` but not `Product sync`. |
| `N8N_BLOCK_PROTECTED` | no | `false` | `true` hides protected workflows and blocks every read and write to them. `false` lets you change them with `confirmProduction=true`. |
| `N8N_BACKUP_DIR` | no | no backups | Folder where the previous JSON is saved before update, patch and delete. Relative to the project folder, or absolute. |

The server stops at startup if `N8N_URL` or `N8N_API_KEY` is missing, if `N8N_BLOCK_PROTECTED=true` is set without `N8N_PROTECTED_NAMES`, or if the removed `N8N_PROTECTED_NAME_PATTERN` is still set (use `N8N_PROTECTED_NAMES`).

Do not put Windows paths in double quotes: inside quotes, `\n` becomes a line break.

Tip: ask an admin for an n8n user that only belongs to the staging project. A key from that user cannot reach production workflows at all.

## Rules per project

Pick the lines that fit each project.

| You want | Lines |
| --- | --- |
| Only look, never change | `N8N_ACCESS=read` |
| Approve every change | `N8N_ACCESS=confirm` |
| Edit staging freely, ask before touching production | `N8N_PROTECTED_NAMES=production,prod` |
| Edit staging, never see production | `N8N_PROTECTED_NAMES=production,prod` and `N8N_BLOCK_PROTECTED=true` |

### Share rules with the team

Rules in `.env.n8n` are personal. To give everyone the same rules, put them in the `env` block of `.mcp.json` and commit it. Each person keeps only `N8N_URL` and `N8N_API_KEY` in `.env.n8n`.

```json
{
  "mcpServers": {
    "n8n-workflows": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "github:igoralbuquerque12/n8n-workflows-mcp#v0.1.0", "--dotenv=.env.n8n"],
      "env": {
        "N8N_ACCESS": "confirm",
        "N8N_PROTECTED_NAMES": "production,prod",
        "N8N_BLOCK_PROTECTED": "true"
      }
    }
  }
}
```

**Precedence:** a variable that is already set (in this `env` block or in your system environment) wins over the file, even when it is empty.

### Without a `.env` file

If your variables already exist in the environment before Claude Code starts, drop `--dotenv` and reference them with `${VAR}`, or `${VAR:-default}` for optional ones. Claude Code fills these from its own environment; it does not read your `.env` files. An unset variable with no default is passed on as the literal text `${VAR}`, and `claude mcp list` warns about it.

```json
{
  "mcpServers": {
    "n8n-workflows": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "github:igoralbuquerque12/n8n-workflows-mcp#v0.1.0"],
      "env": {
        "N8N_URL": "${N8N_URL}",
        "N8N_API_KEY": "${N8N_API_KEY}",
        "N8N_ACCESS": "${N8N_ACCESS:-write}",
        "N8N_PROTECTED_NAMES": "${N8N_PROTECTED_NAMES:-}",
        "N8N_BLOCK_PROTECTED": "${N8N_BLOCK_PROTECTED:-false}",
        "N8N_BACKUP_DIR": "${N8N_BACKUP_DIR:-.n8n-backups}"
      }
    }
  }
}
```

Use one style or the other. Combined with `--dotenv`, these entries would override the file.

## Claude Code permissions

Let read tools run freely, make Claude ask before every write, and keep its file tools away from the key. Add this to the project's `.claude/settings.json` (or to `~/.claude/settings.json` for all projects). Merge it with any `permissions` you already have.

```json
{
  "permissions": {
    "allow": [
      "mcp__n8n-workflows__n8n_list_workflows",
      "mcp__n8n-workflows__n8n_get_workflow",
      "mcp__n8n-workflows__n8n_list_executions",
      "mcp__n8n-workflows__n8n_get_execution",
      "mcp__n8n-workflows__n8n_search_executions"
    ],
    "ask": [
      "mcp__n8n-workflows__n8n_create_workflow",
      "mcp__n8n-workflows__n8n_update_workflow",
      "mcp__n8n-workflows__n8n_patch_workflow",
      "mcp__n8n-workflows__n8n_set_workflow_active",
      "mcp__n8n-workflows__n8n_set_workflow_archived",
      "mcp__n8n-workflows__n8n_delete_workflow",
      "mcp__n8n-workflows__n8n_retry_execution"
    ],
    "deny": ["Read(./.env.n8n)"]
  }
}
```

Permission rules match tool names, not arguments. A rule cannot tell a staging workflow from a production one. Rules are checked in the order deny, then ask, then allow. The `deny` rule is not a hard boundary: a shell command could still read the file. See the [Claude Code permissions docs](https://code.claude.com/docs/en/permissions).

## Updating

Change the tag in each project's `.mcp.json` (for example `#v0.1.0` to `#v0.2.0`) and start a new session.

To publish a version of this server, create a new tag. Do not move an existing one, because `npx` caches what it already downloaded.

```bash
git tag v0.2.0
git push origin v0.2.0
```

## Registered it for your user before?

Earlier setups used `--scope user`, which makes one n8n available in **every** folder. A project's `.mcp.json` with the same name wins over it, but a folder without `.mcp.json` still connects to that n8n. To remove it:

```bash
claude mcp remove n8n-workflows -s user
```

## Working on this server

```bash
git clone https://github.com/igoralbuquerque12/n8n-workflows-mcp.git
cd n8n-workflows-mcp
npm install
npm test
```

To try your local build in a project, replace the `npx` part with `node` and the absolute path to `dist/server.js`:

```bash
claude mcp add --scope local --transport stdio n8n-workflows -- node <ABS_PATH>/dist/server.js --dotenv=.env.n8n
```

`--scope local` applies only to you, in this folder, and wins over `.mcp.json`. Remove it with `claude mcp remove n8n-workflows -s local`.

## Using it

Example prompts:

- "List my n8n workflows."
- "In the workflow `[Staging] Robo`, add a Set node after the Webhook node that sets `source` to `webhook`."
- "Dry-run renaming the node `Set` to `Prepare` in workflow `abc123` and show me the result without saving."

### Investigating executions

Describe what happened and let Claude dig through the execution history:

- "The customer 11 98888-7777 says they did not get the confirmation yesterday afternoon. Find out what happened in `[Staging] Atendimento`."
- "Which executions of workflow `abc123` failed today, and in which node?"
- "Compare execution 812 (failed) with the last successful one and tell me what was different."

A typical investigation: `n8n_search_executions` finds the executions that contain the value (phone, order id, e-mail, error text) in a time window, `n8n_get_execution` shows the path the execution took and what each node received and produced, and `n8n_get_workflow` explains the logic.

Notes:

- The n8n API has no date or content filter, so the search reads executions newest first and filters them in this server. Pass `workflowId` and a date range to keep it fast. Each call reads at most `scanLimit` executions (default 300); continue with the returned `nextCursor`.
- n8n only keeps executions that its save and prune settings keep (`EXECUTIONS_DATA_SAVE_ON_SUCCESS`, `EXECUTIONS_DATA_MAX_AGE`, and so on). An execution that was not saved cannot be found.
- Execution data often contains customer data. Matched snippets and node outputs are sent to the model. Long strings and arrays are trimmed, and binary files are replaced by their name, type and size.

## Tools

| Tool | What it does |
| --- | --- |
| `n8n_list_workflows` | List workflows (id, name, active, node count). |
| `n8n_get_workflow` | Get the full workflow JSON. |
| `n8n_create_workflow` | Create a workflow (created inactive). |
| `n8n_update_workflow` | Replace a whole workflow with new JSON. |
| `n8n_patch_workflow` | Apply operations (add/update/remove/rename node, connect, disconnect, setName, mergeSettings). |
| `n8n_set_workflow_active` | Activate or deactivate a workflow. |
| `n8n_set_workflow_archived` | Archive or unarchive a workflow. |
| `n8n_delete_workflow` | Permanently delete a workflow. |
| `n8n_list_executions` | One page of executions, newest first, with status, duration and (for errors) the failing node and message. |
| `n8n_get_execution` | One execution: the nodes that ran in order, where each input came from, the first items of each output, errors and stack. |
| `n8n_search_executions` | Find executions by date range and by a value in the node data or error messages. |
| `n8n_retry_execution` | Retry a failed execution (runs the workflow again, with its side effects). |

## Safety

- **Protected names.** A workflow is protected when its name contains a word from `N8N_PROTECTED_NAMES`. The check uses the current name and also the new name when a create, update or patch would rename a workflow into a protected one.
- **Two modes for protected workflows:**

  | `N8N_BLOCK_PROTECTED` | List / search | Get | Create / update / patch / activate / archive / delete / retry |
  | --- | --- | --- | --- |
  | `false` (default) | shown | allowed | only with `confirmProduction=true` |
  | `true` | hidden | blocked | blocked, even with `confirmProduction=true` |

  Executions follow the protection of their workflow. With `N8N_BLOCK_PROTECTED=true`, executions of a workflow that no longer exists are also hidden, because its name cannot be checked.

- **Access mode.** With `N8N_ACCESS=confirm`, every write needs `confirmProduction=true`. With `N8N_ACCESS=read`, all writes are blocked.
- **These are guards in this server, not n8n permissions.** Protection is based on the workflow name only, so a production workflow without a protected word in its name is not protected. The API key is the real boundary: anything your key can reach is reachable by other tools that use it. For a hard block, use a key from an n8n user that has no access to the production project.
- **Backups.** With `N8N_BACKUP_DIR` set, the current JSON is saved before every update, patch and delete.
- **Dry run.** `dryRun: true` on update and patch validates the change and shows the result without writing.

## Troubleshooting

Run the command from step 4 in the project folder: it shows the error that Claude Code hides behind "Failed to connect".

- **Fails only the first time.** The download and build took too long. Run step 4 once, or give Claude Code more time: `MCP_TIMEOUT=60000 claude` (PowerShell: `$env:MCP_TIMEOUT=60000; claude`).
- **"Cannot load --dotenv file".** The file is not there. The error shows the full path that was tried.
- **"Unknown argument".** Write `--dotenv=.env.n8n`, with `=` and no space.
- **"Missing configuration".** `N8N_URL` or `N8N_API_KEY` is not in the file. On Windows, the file may also have a UTF-8 BOM, which breaks the first line. `Set-Content -Encoding utf8` in PowerShell 5.1 adds one; use `-Encoding ascii`:
  ```powershell
  @'
  N8N_URL=https://n8n.example.com
  N8N_API_KEY=your-api-key-here
  '@ | Set-Content -Encoding ascii .env.n8n
  ```
- **PowerShell says "running scripts is disabled".** In the terminal, type `npx.cmd` instead of `npx`.
- **Wrong n8n, or a rule is ignored.** A variable with the same name is already set in the `env` block or in your system, and it wins over the file.
- **401.** The API key or `N8N_URL` is wrong. `N8N_URL` is the base URL, without `/api/v1`.
- **400 "must NOT have additional properties".** Your n8n version rejects a field the server sent. The n8n error message is returned in the tool result so you can see which field. The server already leaves these out of what it sends:
  - top-level fields whose value is `null` (the GET returns `description: null`, and the API rejects it);
  - the read-only settings `binaryMode`, `engineType` and `credentialResolverId`;
  - node keys outside the public API node schema (`id`, `name`, `type`, `typeVersion`, `position`, `parameters`, `credentials`, `webhookId`, `disabled`, `notes`, `notesInFlow`, `retryOnFail`, `maxTries`, `waitBetweenTries`, `alwaysOutputData`, `executeOnce`, `continueOnFail`, `onError`). An example is `rewireOutputLogTo`, which the editor adds to converted tool nodes. Update and patch report each dropped key in `warnings`, for example `node "Execute_Backend_Tool": dropped editor-only key rewireOutputLogTo`. Backups keep the full original JSON.
