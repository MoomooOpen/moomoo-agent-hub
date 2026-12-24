# moomoo Skill Installation Guide

Install moomoo Skills into your AI client in two steps.

---

## Prerequisites

| Dependency | Purpose | Check |
|------------|---------|-------|
| `curl` | Content skills and CLI installer download | `curl --version` |
| Node.js 18+ | Provides `npx` for `npx skills add` | `node -v` |
| `moomoo` CLI | Quote, trading, and Unusual skills | `moomoo version` |

> When upgrading from OpenD, remove the retired `moomooapi` and `install-moomoo-opend` skills with `bash scripts/migrate-renamed-skills.sh`, then install the current skills below. Quote, trading, and Unusual skills need the official `moomoo` CLI. See [moomoo-cli](https://github.com/MoomooOpen/moomoo-cli).

---

## Step 1 — Install Skill Files

Install search and Unusual skills into your AI client's skills directory:

```bash
npx skills add -y -g MoomooOpen/moomoo-agent-hub#main
```

> `-y` skips interactive selection; `-g` installs globally (all projects). Drop `-y` to pick skills interactively, or `-g` to install only into the current project.

Other useful invocations:

```bash
# Switch to another branch / tag / commit
npx skills add -y -g MoomooOpen/moomoo-agent-hub#<branch-or-tag>

# Upgrade one installed skill
npx skills update <slug> -g -y
```

`npx skills update` refreshes the current slug and leaves a renamed directory in place. If an older short name is still installed (`news-search`, `stock-digest`, `comment-sentiment`, `install-opend`, `capital-anomaly`, `derivatives-anomaly`, `technical-anomaly`), remove it once, then install again:

```bash
bash scripts/migrate-renamed-skills.sh
npx skills add -y -g MoomooOpen/moomoo-agent-hub#main
```

### Per-Client Targets

`npx skills add` auto-detects Claude-family clients. For others, pass `--target` or paste manually.

| AI Client | Command / Setup | Scope |
|-----------|-----------------|-------|
| Claude Code / VS Code / Cursor / JetBrains (Claude plugin) | Default — writes to `~/.claude/skills/` | Global |
| OpenClaw | Send in chat: `Install moomoo Developers Skill from this Git repo: <git-url>` | Global |
| Cursor (built-in AI) | Add `--target cursor` -> `~/.cursor/rules/` | Global |
| JetBrains (built-in AI) | Add `--target junie` -> `~/.junie/guidelines/` | Global |
| VS Code (Cline / Roo Code) | Paste SKILL.md into `cline.customInstructions` / `roo-cline.customInstructions` | Global |
| Claude Desktop / Claude.ai | Paste SKILL.md into **Custom Instructions** | Global |

---

## Step 2 — Install and authorize moomoo CLI

Quote, trading, and Unusual skills use the **`moomoo` CLI** (OAuth). OpenD is **not** required.

```bash
moomoo version
moomoo auth login
moomoo auth status --format json
moomoo check
```

To change permissions later, run `moomoo auth login` again without logging out. It replaces the existing token only after successful authorization. Use `moomoo auth login --reuse-token` if you want to keep using or refresh the current session instead.

Unusual skills use `moomoo unusual ...` (`anomaly` alias). If that subcommand is missing, upgrade the `moomoo` CLI.

---

## Troubleshooting

<details>
<summary><b>Skill not found in chat</b></summary>

Some clients require a restart or a new chat session to pick up newly installed skills. Restart the client and retry in a fresh conversation.

</details>

<details>
<summary><b><code>npx skills add</code> fails</b></summary>

- Confirm Node.js 18+: `node -v`
- `command not found: skills` -> upgrade npm: `npm install -g npm@latest`
- Private-repo clone failure -> ensure an SSH key or HTTPS credential helper is configured for `github.com`; verify with a manual `git clone`
- Restricted network -> use HTTPS with a token: `npx skills add -y -g https://<token>@github.com/MoomooOpen/moomoo-agent-hub.git#main`

</details>

<details>
<summary><b><code>moomoo</code> CLI fails</b></summary>

- Run `moomoo auth status --format json` for `token.client_id` and recorded scopes. An empty `trade_permissions` array means no trade scopes; an omitted field means unknown. If not logged in, run `moomoo auth login`.
- Run `moomoo check --format json` to distinguish the local token (`session.token`) from API reachability (`connectivity.api.ok`). This does not verify scopes online.
- Unknown `moomoo unusual`: check for an update with `moomoo update --check`, then update with `moomoo update` if needed

</details>
