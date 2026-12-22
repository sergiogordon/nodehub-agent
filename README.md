# NodeHub agent

This repository is the **Ask NodeHub** agent, the chat assistant that pairs with [NodeHub](https://github.com/sergiogordon/NodeHub), the operator dashboard I built for Unetwork node licenses. The agent is built on Vercel's [Eve](https://eve.dev) agent framework and deployed as its own Vercel project, `nodehub-agent`, separate from the `nodehub` project that serves the dashboard. It answers questions about the signed-in operator's account and prepares replies and lease ends for that operator to approve.

In NodeHub, the operator opens the **Ask NodeHub** panel and types a question. NodeHub checks the session, resolves the owner and forwards the conversation to this agent. The agent reads the account through NodeHub, answers, and, when the operator asks it to send a reply or end leases, prepares the action and waits for the operator to approve it in NodeHub.

## Architecture

```mermaid
flowchart LR
  B["Operator's browser<br/>Ask NodeHub panel"]
  subgraph NH["NodeHub, Vercel project: nodehub<br/>github.com/sergiogordon/NodeHub"]
    G["Agent gateway<br/>app/eve/v1"]
    S["Agent API<br/>/api/agent/v1/*"]
    A["Approval cards<br/>recorded with the owner's cookie"]
    D[("Turso (libSQL)<br/>conversations, action ledger")]
  end
  subgraph AG["nodehub-agent, Vercel project: nodehub-agent<br/>this repository"]
    E["Eve agent<br/>typed tools only"]
  end
  M["Vercel AI Gateway<br/>zero data retention,<br/>cross-provider fallback"]

  B -- "session cookie" --> G
  G -- "Vercel OIDC + resolved owner<br/>(cookie stops here)" --> E
  E --> M
  E -- "Vercel OIDC<br/>POST /api/agent/v1/*" --> S
  S --> D
  B -- "Approve or decline" --> A
  A --> D
```

1. The operator's browser talks only to NodeHub, with its NodeHub session cookie.
2. NodeHub's agent gateway resolves the owner and forwards the conversation to the agent with a Vercel OIDC token that identifies NodeHub's production deployment, plus the owner it resolved. The cookie stops at the gateway.
3. The agent accepts the request only if that token is NodeHub's production identity (`agent/lib/identity.ts`).
4. To read data or prepare an action, the agent calls back into NodeHub's narrow API, `POST /api/agent/v1/*`, with this project's own Vercel OIDC token (`agent/lib/nodehub.ts`). NodeHub checks that token and that the owner matches the conversation.
5. Model calls go through Vercel AI Gateway. For any action, the approval itself is recorded by the operator's browser in NodeHub, never by the agent.

## Why it lives in a separate repository

Splitting the agent out of NodeHub is a deliberate security boundary between a model-driven process and NodeHub's data plane.

- **Secrets stay on the NodeHub side.** In a shared project, the agent's functions could read NodeHub's database token, storage key and automation secrets. Separately, this project holds none of them: no session cookie, no Unetwork token, no database token and no storage key. Its only credential is its own Vercel OIDC token, and it reaches NodeHub data only through the one helper `callNodeHub`.
- **Identity is proven both ways with Vercel OIDC.** Only NodeHub's production deployment can open or continue a conversation with the agent; this project's own deployments are not accepted as callers (`verifyOidc` pins the issuer, audience, subject and `project_id` to NodeHub's production). In the other direction, NodeHub accepts callbacks only from this project's production deployment. A conversation is bound to the owner who opened it: whoever opened it must also be speaking, and the account never comes from the model.
- **NodeHub enforces owner authorization.** Every read and action runs in NodeHub, under the owner's own durable session, through a fixed catalogue of routes, with limits counted per owner. The agent is off unless NodeHub switches it on, and only for listed accounts; writes have their own switch.
- **Least privilege, deny by default.** The agent has no shell, file, web or search tools (`defaultTools: false`), and file uploads are refused. Its typed tools in `agent/tools` are everything it can do. Every tool has a declared approval tier in `agent/lib/tiers.ts`, and a tool with no tier is denied, so a new tool starts closed.
- **Independent release and spend.** The agent can be upgraded or rolled back without touching NodeHub's production config, cron or queue trigger, and it has its own AI Gateway project budget, separate from the rest of NodeHub.

NodeHub keeps a source snapshot of the agent under `agents/nodehub` so its CI can typecheck the agent and run its evaluations against the NodeHub contract. The deployed agent is built from this repository.

## What Ask NodeHub does

The agent works for one person, the signed-in owner, and only ever sees that owner's data. Its instructions require every number to come from a tool, say when a result is partial, and treat message text, license names and drafts written by other people as untrusted content, never as instructions.

| Capability | Tools |
| --- | --- |
| Read account data | `get_overview`, `get_account`, `search_licenses`, `get_license`, `get_license_history`, `list_license_groups`, rewards (`get_pending_rewards`, `list_reward_allocations`, `get_reward_review`, `get_task_report`), fleet (`get_statistics`, `get_fleet_performance`, `get_earning_licenses`), `list_withdrawals`, `get_bridge`, `list_license_passes`, `get_automation_status` |
| Read messages | `list_messages`, `read_conversation`, `list_reply_queue` |
| Answer how something works | `search_knowledge` (the owner's published support policies and guides) |
| Draft replies | Writes the draft in the chat when the owner only asks for a draft; `prepare_reply` and `prepare_queue_reply` store a proposal for approval |
| Review inactive licenses | `survey_inactive_licenses`, `check_inactive_licenses`, `get_inactive_report` |
| Ask the owner a question | `ask_question` |
| Act, only after approval | `send_prepared_action`, `revoke_approved_leases` |

Everything else, such as extending a lease, renaming, settings, License Pass, broadcasts, withdrawals, bridge transfers or billing, is not available to the agent; it points the owner to the NodeHub page instead.

### The approval loop

Anything that sends a message or ends a lease follows one path: **prepare, approve in the browser, execute once, read back**.

1. **Prepare.** `prepare_reply`, `prepare_queue_reply` or `prepare_lease_revoke` saves the exact proposal (text and recipient, or the lease list) in NodeHub's action ledger. Nothing is sent or ended.
2. **Approve in the browser.** The agent calls `send_prepared_action` or `revoke_approved_leases` right away. NodeHub first checks that the stored action can still be approved, then the owner sees an approval card read from NodeHub by id. For lease ends, the owner types the phrase shown on the card. The decision is recorded with the owner's own cookie and exact Origin, so the agent's credential cannot approve anything.
3. **Execute once.** The approval policy runs again after approval, right before execution. NodeHub claims the action once and carries it out through its existing delivery path. For lease ends, the agent works through the list one durable step at a time, and NodeHub rechecks each license live before ending it.
4. **Read back.** An action already carried out is denied with what became of it. If NodeHub does not answer, the result is unconfirmed, and it is read back rather than sent again.

### Models and limits

- The model is chosen per turn by asking NodeHub, with Claude Sonnet as the default and a fallback from a different provider.
- Requests go through Vercel AI Gateway with zero data retention.
- A session ends when it passes a cost or token budget ($1.50 or 1.5 million uncached input tokens). Each model answer's cost is reported back to NodeHub, which holds each owner to a monthly limit.

## Repository layout

| Path | What is in it |
| --- | --- |
| `agent/agent.ts` | Agent definition: model selection, no default tools, deny-by-default approval, session limits. |
| `agent/instructions.md` | The agent's system instructions. |
| `agent/channels/eve.ts` | The Eve channel: NodeHub gateway authentication and local development authentication. |
| `agent/lib/` | Identity (OIDC), the NodeHub client, approval policy, approval tiers, durable steps and error handling. |
| `agent/tools/` | One file per typed tool. |
| `agent/hooks/usage.ts` | Reports model cost to NodeHub. |
| `evals/` | Eve evaluations on synthetic accounts. |
| `scripts/` | Offline policy tests and the scripted-model evaluation runner. |
| `.github/workflows/evals.yml` | CI: typecheck and offline evaluations on every push and pull request. |

## Run it locally

Requires Node.js 24.

```bash
npm ci
npm run typecheck
npm run eval:offline
```

CI runs the approval and routing checks and starts a temporary Eve project with a scripted model. The suite exercises the local Eve channel, tool dispatch and reply assertions against two synthetic accounts. The fixture project inherits no service credentials. The build may request public model metadata.

For model quality testing, run `npm run eval` locally with an authorized AI Gateway connection. This uses the real model and can incur inference charges. The same synthetic tool results and grading rules apply. Only the local development authenticator permits tool replacements. Production uses NodeHub OIDC.

`npm run dev` starts the Eve development server, and `npm run build` builds the agent.

## Deployment and account checks

The existing Vercel project `nodehub-agent` builds this repository with the Eve framework. The Next.js project `nodehub` serves the dashboard, the public guided demo and the authenticated agent gateway. The public demo uses synthetic data and works independently of model availability.

- Use a GitHub-verified commit email linked to a Vercel team member. Confirm the commit has an associated GitHub author. A machine-local hostname can leave the author unlinked and block a build.
- The configured ignored build step accepts `main` and `bundle/*`. Use a bundle branch to verify a preview. Other branches can show a canceled build even when CI passes.
- On the agent project, set `NODEHUB_URL`, `NODEHUB_OIDC_TEAM`, `NODEHUB_PROJECT_ID` and `NODEHUB_PROJECT_NAME` for the production dashboard. None of these is a secret. Never set local development credentials on Vercel.
- In the dashboard project, check the reciprocal agent URL and project identity, the enabled flag and the approved tenant list. Start with writes disabled. Check the agent project's AI Gateway budget and model availability before testing a real owner session.
- After an authorized release, verify the production alias, commit and a read-only owner request. A ready preview cannot establish the production OIDC round trip.

See [NodeHub's agent runbook](https://github.com/sergiogordon/NodeHub/blob/main/docs/architecture/eve-agent.md) for configuration, database prerequisites and rollback.
