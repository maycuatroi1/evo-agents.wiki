# Agent identity, pools and credentials

Design proposal for the evo-agents hub, written 2026-11-01. Phase 1 is planned as `agent-dedicated-pools` on the hub.
None of it has been built.

[Editable diagrams on Google Drive](https://drive.google.com/file/d/1k2yavCFSNv0BdOVVlh7sc2QNYbMZTG_M/view), and the
[PNG exports](https://drive.google.com/drive/folders/1_3GYk7Xz9f-NeoM4GMUhnm227LJXjdFP).

## The hub today

An agent on the hub today has a name, a prompt and a profile, but no place to run and no credentials of its own. A run
of `@agent` goes to the worker its caller picked and leases its caller's secrets.

From the hub's runs, secrets and decisions on 2026-10-31:

- The main agent of the evo-agents project had 253 runs in four weeks on seven worker records, five machines in all.
  247 of those runs had a worker chosen for that run alone.
- Another project's agent ran 111 of its 159 runs in one week (70%) on machines of other members, because chat picks
  the worker of the member who mentions the agent.
- One plan run on a member's VPS received five secret leases, among them a personal Claude token and a personal GitHub
  token. The hub revoked the leases after two minutes; the values stay valid for months.
- All ten secrets on the hub belong to one member, and eight of them may go to any worker.
- 13 runs failed on `missing_tool`, `credentials` or `account_auth`. In one week, 9 of 50 decisions asked a person to
  fix a machine that lacked a tool or a credential.
- The last 100 decisions all went to one person.

## Agents as principals

![Who a run acts as, today and proposed](images/01-today-vs-proposed.png)

An agent becomes a principal of the hub, like a member or a service account. A run of the agent acts as the agent. The
member who called it is recorded as the trigger and can only narrow what the run may do.

![The agent and what belongs to it](images/02-agent-principal.png)

Each agent has:

- **Identity.** `spiffe://agents.omelet.tech/project/<project>/agent/<handle>`, never reused. Each run gets a short
  token signed by the hub with `sub` set to the agent.
- **Sponsor.** The member accountable for the agent. Decisions go to the sponsor, and only the sponsor and the project
  admins edit the agent's credentials.
- **Agent type.** The blueprint (prompt, skills, tools). Disabling a type stops every agent made from it.
- **Place to run.** A pool of its own. Its nodes run on machines the team administers, each under a Unix user of the
  agent.
- **Account pool.** The model accounts its runs rotate among, bound by an admin, in tiers: deep, standard, fast.
- **Vault.** Credentials the agent owns, in four layers by how much of the value reaches a machine.
- **Capacity.** Concurrent runs, request rate, budget, and how much of each account's usage window it may use.
- **Duties.** Kinds of hub events it picks up without being asked.
- **Audit.** A record of every token signed, lease handed out and key injected for it.

Rules:

1. A person picks an agent; the hub picks the machine.
2. A run never inherits its caller's secrets or the login stored on a machine. A member who lends a credential does it
   explicitly, with an expiry.
3. A credential value reaches a node only when nothing better works. Hub-signed short tokens come first, then keys the
   gateway injects, then static leases, which the agent's page lists as debt.
4. Permission only narrows: a run may do what the agent may do and what its caller may do, whichever is less.
5. Every use of a credential is recorded with agent, run and caller.
6. An agent starts work on its own within capacity and policy, and asks a person only for reasons listed in advance.

## Entities

![Entities where a run happens](images/03-entities-runtime.png)

![Entities a run may use](images/04-entities-credentials.png)

![Entities that bring work to an agent](images/05-entities-work.png)

| Entity | What it is | On the hub today | Change |
|---|---|---|---|
| Agent | A principal: profile, sponsor, pool, accounts | `agent_profiles` | adds `home_pool_id` (unique), `account_pool_id`, sponsor, initiative level |
| Pool | The nodes one agent runs on | `worker_pools`, owned by a member | owned by exactly one agent, named `agent-<handle>` |
| Host | A team machine that holds nodes of several agents | not modelled | new; a root bootstrap creates one Unix user and one service per agent |
| Node | One worker daemon of one agent on one host | `workers` | runs as `evo-<handle>`, reports its tools |
| Run | One unit of work | `runs` | the hub sets the selector; `pinned_worker_id` from a caller is refused; adds `spawned_by_run_id` |
| Account pool | Named set of model accounts | `account_policies` per member and project | new entity an admin binds to agents |
| Account | One model credential with weight and cooldown | `accounts` | adds account pool and tier |
| Credential | A secret the agent owns | `secrets.profile_id` (agent accounts) | adds layer, minimum caller role, approval, rotation date; bound to the agent's pool |
| Grant | A member lending a credential to an agent | not modelled | new, with expiry |
| Lease | A credential handed to a run | `credential_leases`, `run_accounts` | unchanged |
| Audit event | Who used which credential for what | partly in lease rows | new |
| Duty | An event kind an agent picks up | not modelled | new |
| Work item | A unit of work on the project's board | tasks and plan steps | new board with provenance and claims |
| Decision | A question to a person | `decisions` | goes to the sponsor; records why a person had to answer |

Invariants:

- An agent has exactly one pool, and a pool belongs to at most one agent.
- A run with an agent is claimed only by a ready node of that agent's pool.
- A run of an agent leases model accounts only from the agent's account pool. When none is usable, the run waits; it
  does not fall back to its caller's accounts or to a login stored on the node.
- A credential of layer 3 is bound to the agent's pool and to nothing wider.

## Architecture

![Where each part runs](images/06-deployment.png)

### Components

- **Placement** sets the selector of every agent run to the agent's pool and its tolerations to the pool's taints.
  Nodes outside the pool never see the run.
- **Account chooser** picks a model account from the agent's account pool by weight, priority, cooldown and the
  account's five-hour and seven-day usage. Today the hub records those two windows but does not read them when it
  chooses.
- **Token issuer** signs the run token (a JWT with a public JWKS), GitHub App installation tokens, SSH certificates
  and OIDC tokens for cloud providers.
- **Vault** holds the agents' credentials, sealed as today.
- **Gateway** sits on the egress path of each node. It adds a real key to requests for hosts a credential names; the
  node only sees a placeholder.
- **Duty engine** turns hub events into work items for agents.
- **Audit log** records every signature, lease and injection, never a value.

A host is a team machine. It joins once, and a bootstrap that runs as root creates a Unix user `evo-<handle>` and a
systemd unit for each agent an admin assigns to the host. Each node has its own home, worker token, run sockets and
caches. A node of `@alpha` cannot read the token or sockets of `@beta` on the same host, because they run under
different uids.

A machine where the team has no root can only run nodes under one uid, so agents there are separated by directory, not
by user. Agents that hold layer-3 credentials get no node on such a machine.

### A chat mention, end to end

![Messages between member, hub, node of @alpha, gateway and GitHub](images/07-chat-run-sequence.png)

The caller appears twice: as `evo_trigger` in the run token, and in the permission check.

### Placement

- Every way a person picks a machine goes away for agent runs: `--worker`, `--pool`, `--label` and `--tolerate` on
  `hub run dispatch`, `plan` and `author`; `worker_id` and the placement fields in the API bodies (the hub answers 422
  with a hint); the worker select on the web dispatch, plan-run and author-run dialogs; `--worker` on triage rerun.
- Settings that name a worker or a pool today name an agent instead: the Curator charter, `loop.worker` and
  `loop.pool`, `judge.worker`, and the workers of an agent type. The run goes to that agent's pool.
- Chat picks a node of the mentioned agent's pool. The next turn of the same chat prefers the node that ran the last
  one, to keep the worktree warm, and moves to another node of the pool when that one is gone.
- A browser identity of an agent lives on a node of its pool.
- A pool admin may cordon and drain a node, but not pin a run.
- A pool with no ready node keeps the run queued, and the hub tells the pool admin and the sponsor.
- A pool declares the tools its nodes need (`python>=3.12`, `node22`, `docker`, a project CLI). A node reports its
  tools in its heartbeat as labels; a node that lacks one is not ready. The run waits for a ready node instead of
  failing with `missing_tool`.

### Model accounts and capacity

- An admin creates an account pool, puts Claude tokens, provider accounts and other env accounts into it, sorts them
  into tiers, and binds it to one or more agents. One agent has one account pool.
- The agent's model policy says which tier each run kind uses: plan and step runs `deep`, chat `standard`, triage,
  questions and probes `fast`. `effort` moves from a worker environment variable to the profile.
- Capacity has four limits per agent: concurrent runs, requests and tokens per minute at the gateway, budget per day,
  week, run and sub-agent tree, and a ceiling on each account's usage window (for example 80% of `five_hour`).
- Within one agent, chats with a person waiting go first, then plan work, then work the agent started itself, then
  background work. One caller cannot hold more than a set number of the agent's runs.
- A run that hits a limit waits. The hub tells a spent quota (wait for the window) from a transient
  error (retry).

### Credentials

![Credential layers, preferred from the top](images/08-credential-layers.png)

- GitHub: one GitHub App for all agents. The installation token a run gets is narrowed to the agent's repositories and
  permissions, not to what the caller could push. Commits keep the agent as author, with a trailer naming its identity.
- SSH: the hub signs a per-run certificate for the agent's principal; target machines trust the hub's CA. Static SSH
  keys move to this.
- Cloud: the hub publishes an OIDC issuer, and cloud accounts trust tokens whose `sub` is the agent.
- HTTP keys (deploy APIs, model providers) move to the gateway. SSH, AWS SigV4 and other non-HTTP protocols cannot use
  it and go to layer 1 or 3.
- When a run asks for a credential it does not have, the answer is saved in the agent's vault and bound to its pool by
  default. "Lend mine" creates a grant instead.

### Permission when a member calls an agent

![Agent permissions, caller role and earlier hops intersected into the run's permission](images/09-effective-permission.png)

Without the intersection, a member with read access could mention an agent and use the agent's production deploy key.
A credential declares the minimum caller role, and may require the sponsor's approval, always or only when the run was
started by another agent.

### Sub-agents

![Three ways an agent hands off work](images/10-subagent-tree.png)

- Spawning sub-agents is a permission of the agent, off by default. The agent declares a maximum depth (3, as
  `MAX_HOPS` today), children per run, and children running at once.
- A child's token is the parent's token with extra caveats (repositories, tools, credentials, expiry), in the style of
  Biscuit or macaroons. The hub checks them at every lease; a child cannot ask for more than its parent has.
- The parent waits by parking, so it holds no worker, and the hub wakes it when the child finishes. The parent receives
  a summary of one or two thousand tokens and references (KG nodes, branches, outputs), not the transcript.
- Code-changing plan steps stay with one agent by default. Sub-agents research and review. When several children
  write, each has its own branch and its own files.
- An agent cannot create a lasting agent. Admins create agents, or the builder agent proposes one.

### Shared context

Agents no longer share a filesystem, so everything shared goes through the hub:

| Layer | Holds | Who reads | Who writes |
|---|---|---|---|
| Project | KG, shared memory, plans, SRS, docs, chat history | every agent of the project, by clearance | KG sources; memory through proposals; docs and SRS by version |
| Agent | its memory namespace, its home on the pool | that agent | that agent |
| Task | branch, thread, outputs, board items of a plan or a sub-agent tree | agents of that plan or tree | those agents, append only |

- Facts an agent writes into the KG carry agent, run, evidence, time and status (claimed or checked). Unchecked facts
  are not served as checked ones.
- A run reads within the agent's clearance intersected with the caller's audience, computed at read time.
- A parent hands a child references (KG node ids, paths, branches) and a brief.

### Autonomy

![How an agent picks up work without a person](images/11-autonomy-loop.png)

- Duties list the events an agent takes: a plan step it owns becomes ready, a Curator proposal, a failed run of its
  own, a pull request to review on its repositories, a red CI, a board item, a decision it may answer.
- Hub code turns events into work items, only when state changes, so the same event never makes two items. A scheduled
  patrol run on the fast tier reads the agent's area and posts items.
- The run token may create runs, replacing today's `refuse_new_run`, under checks of action class, budget, depth and
  rate.
- Initiative levels, separate from the autonomy levels A0 to A5 (which say what an agent may do without asking):
  I0 runs only when called; I1 takes work from its duties; I2 also patrols and posts work; I3 also writes plans from
  project goals and starts their runs. The main agent of each project aims for I3.
- The hub raises or lowers an agent's initiative level from measurements: how often people interrupt it, revert its
  changes, or see the Judge fail its work, and how many decisions it sends per hundred runs.
- Guards: an agent never approves its own work (the Judge runs on another model, and code computes the tier); agent
  branches carry the agent's prefix; a kill switch per agent stops its whole tree.

## Roadmap

![Phases in the order they can start](images/12-roadmap.png)

| Phase | Scope | Check |
|---|---|---|
| 1. Agent pool and account pool | pool per agent, placement fixed by the hub, every worker choice removed, account pool bound to agents, host bootstrap with one user per agent | every agent run lands on its pool; no agent run uses an account outside its account pool |
| 2. Environment | tools per pool, readiness by tools, persistent home, alert for a pool with no node | no run fails with `missing_tool` |
| 3. Identity | agent identity, run JWT and JWKS, hub API accepts it, GitHub App token narrowed to the agent's repos | hub calls from a run carry `sub` = agent |
| 4. Vault | agent-owned credentials bound to the pool, migration of current secrets, grants, credential requests into the vault | no member secret leased to an agent run without a grant |
| 5. Gateway, SSH CA, OIDC | general HTTP gateway, SSH certificates, OIDC issuer | layer-2 keys never reach a node |
| 6. Models and capacity | tiers, model policy, effort on the profile, four capacity limits, usage windows in account choice | every agent has a concurrency limit and a budget |
| 7. Sub-agents | spawn permission, child identity, narrowed tokens, tree budget, `spawned_by_run_id`, parent wake-up, tree cancel | a child never holds a permission its parent lacks |
| 8. Shared context | board, agent facts in the KG, read rights by agent and caller | every agent-written fact has provenance |
| 9. Autonomy | duties, event to work item, agents opening runs, I0 to I3, escalation order, decisions to sponsors | most runs started by the hub or an agent; fewer decisions sent to people |

## What changes for members

- You mention or dispatch an agent; you cannot choose its machine.
- Your own worker runs your local sessions only. Agents run on team machines.
- Your secrets no longer flow into agent runs. To let an agent use one, you lend it with an expiry.
- Decisions of an agent go to its sponsor, not to whoever owns the project.

## Risks

- Creating a Unix user per agent needs root on each host.
- Members lose the option of running an agent on their own machine with their own Claude login.
- The gateway becomes a point of failure on every HTTP call it covers, and adds latency.
- Root on a host can read layer-1 and layer-3 values while a run holds them. Moving HTTP keys to layer 2 removes that
  for them.
- Chats pinned to old workers have to move to the agent's pool when phase 1 ships.
- Multi-agent work spends several times more tokens than a single chat. Without a budget for the whole tree, cost grows
  faster than finished work.
- Agents opening runs can loop (bot calling bot) or duplicate work.
- Facts agents write into the KG can be poisoned.

## Decisions

Taken by the hub owner on 2026-10-31:

1. One pool per agent, not per project.
2. Members' machines (for example a member's own VPS) do not join agent pools.
3. One GitHub App shared by all agents.
4. An admin creates account pools and binds them to agents; agent runs use only those accounts.

## Sources

- SPIFFE and SPIRE concepts: https://spiffe.io/docs/latest/spire-about/spire-concepts/
- IETF WIMSE architecture: https://datatracker.ietf.org/doc/draft-ietf-wimse-arch/
- RFC 8693, OAuth 2.0 Token Exchange (the `act` claim): https://datatracker.ietf.org/doc/html/rfc8693
- Microsoft Entra Agent ID, agent blueprints: https://learn.microsoft.com/en-us/entra/agent-id/agent-blueprint
- Auth0 Token Vault: https://auth0.com/ai/docs/intro/token-vault.md
- Claude Managed Agents vaults: https://platform.claude.com/docs/en/managed-agents/vaults
- GitHub App installation tokens: https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/authenticating-as-a-github-app-installation
- Kubernetes taints and tolerations: https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/
- Biscuit tokens: https://doc.biscuitsec.org/getting-started/introduction.html
- Anthropic, how we built our multi-agent research system: https://www.anthropic.com/engineering/multi-agent-research-system
- Cemri et al., Why Do Multi-Agent LLM Systems Fail?: https://arxiv.org/abs/2503.13657
- Feng, McDonald, Zhang, Levels of Autonomy for AI Agents: https://arxiv.org/abs/2506.12469
- OWASP Top 10 for Agentic Applications 2026: https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/
