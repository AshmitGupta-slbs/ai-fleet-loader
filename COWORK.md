# Use the fleet from Claude Cowork / Desktop / web

The local **Claude Code** kit in this repo runs the fleet on your machine (local shell, your `.env`,
your local skills). **Claude Cowork** — the autonomous background-agent surface in Claude Desktop —
runs in an Anthropic-managed VM with *no* local shell, `.env`, or skill folders, so it can't run this
kit directly.

Instead, the fleet is exposed as a **custom remote MCP connector**. Add it once and you can ask the
fleet for real data from **Cowork, Claude Desktop, claude.ai, and mobile** — the same BigQuery /
HubSpot / reporting answers you get in Claude Code, with the same per-user access and audit.

> This is **additive**. Your Claude Code setup keeps working exactly as before. Cowork is just another
> way in.

## What you get

- A tool, **`fleet_query`**, that asks the live fleet agent anything needing real company data. It runs
  all tools server-side and returns the answer, citing the exact table/metric and stating assumptions
  rather than asking you questions (it's one-shot). It follows the same
  [Fleet Cockpit Protocol](PROTOCOL.md) as the Claude Code `fleet` skill.
- **Per-user identity:** you sign in as yourself, so the allow-list and audit apply to *you* — no shared
  key on the client, and none of the company's data credentials ever touch your device.
- **Multi-turn:** each answer ends with `[fleet_session_id=…]`; the agent reuses it to keep context.

## One-time setup

1. **Wait for your admin to publish the connector.** On Team/Enterprise, an **Owner** adds it once
   (org-wide); you then just connect. Your admin will share the **connector URL** (one per pod, e.g.
   `https://<dwight-host>/mcp`).
2. In Claude (Desktop or claude.ai): **Customize → Connectors**, find the fleet connector, click
   **Connect**.
3. Complete the **one-time OAuth sign-in / consent** with your work account. (No password is shared with
   Claude; no key is pasted per request.)
4. In a chat or **Cowork task**, open the **+** menu → **Connectors** and enable the fleet connector.

## Using it

Just ask, e.g. *"what was MRR last month, broken down by plan?"* Claude calls `fleet_query`, the fleet
runs the data tools server-side, and the answer comes back with its source tables/metrics. For a
follow-up in the same investigation, stay in the same chat/task — the connector reuses the session.

## Which pod?

Each pod (Dwight / Jim / Toby / Ryan / Pam / Kelly) is a **separate connector URL**, just as each pod has its
own agent URL in the Claude Code kit. Connect the pod(s) you need; your admin lists the URLs.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Prompted to sign in again / **401** | Your session expired or access was revoked — re-connect (reauthorize) under Customize → Connectors. |
| **"Access denied"** in the answer | You're not on this agent's allow-list. Ask the admin to add you (Members & Keys). |
| **"Couldn't reach the MCP server"** | Connector URL wrong, or the server/IdP isn't reachable from Anthropic's cloud — flag to your admin (see `MCP.md` in the agent-service repo). |
| Long queries seem to cut off | Hosted surfaces cap a tool response at ~150k characters and time out at ~5 min; ask for a narrower slice. |
| Connector not listed | On Team/Enterprise it must be added by an Owner first. |

## Claude Code vs Cowork — when to use which

- **Claude Code** (this kit): you want local files, local shell, and your own local skills alongside the
  fleet. Full cockpit.
- **Cowork / Desktop / web:** you want fleet answers without a terminal — background tasks, quick
  questions, mobile. Same data, same per-user identity, no local setup.

Admin/deployment details (how the connector is built and registered) live in `MCP.md` in the
agent-service repo.
