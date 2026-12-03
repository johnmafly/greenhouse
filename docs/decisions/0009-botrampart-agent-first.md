# 0009: BotRampart goes agent-first: the Warden, cases and an agent-run loop with earned autonomy

Date: 2026-12-03. Source: the owner, relayed word for word by VC Joe. Applies to the BotRampart
intake ([portfolio/botrampart/intake.yaml](../../portfolio/botrampart/intake.yaml)) and to the
BotRampart package (johnmafly/botrampart-site).

## Context: the owner's words

On reading ClickHouse's "Introducing ClickHouse Security" (the agentic SIEM post):

> "I think we need to re-strategises our product, push AI agent to the front, backed by a ai managed
> workflow for bot management, rather than keep telling the old story (polices, rate limits, risk
> signals), brainstorm about it, draft a detailed plan for me to review."

On the plan VC Joe drafted ([BotRampart: the agent-first plan](https://reasonmachines.com/agents/d174bcf2-4f04-4967-bf62-c37f167ce2a4?page=fe4fc90b-fbad-4104-bc3b-63de8441711c)):

> "Agreed, go ahead to implement the new version, include intro site, docs site, architecture design,
> user guide, developer guide, sdk reference, split the task into multiple sub agent sessions, audit
> their work in the fable session, strictly follow this plan and my UI/UX tastes. Ship with
> screenshots evidence."

The intake of 2026-11-18 described the agent as a read-only explainer, required a person to approve
every policy change, listed policy drafts from the agent as a first-build non-goal and made request
economics an add-on. The plan moves all four.

## Options

The plan compared five (its section 4): A, the agent on the cover with nothing changed underneath;
B, an agent-run loop with earned autonomy; C, headless bot defense a customer's own agents operate;
D, fully autonomous and hosted only; E, fronting the other agent story (governing AI-agent traffic).

Chosen: B, with C's interfaces (MCP server, CLI, API) inside it. D is held as a later opt-in rung and
is not offered now; E stays a solution page. A was rejected as a stepping stone: a site that says
"agent" over a product that only answers questions is the one gap a reader would remember.

## Decision

The plan's fifteenth section asked the owner thirteen questions, each with a recommendation. The
owner's "Agreed" is read as accepting the recommendations:

1. **The agent leads.** BotRampart is "bot defense run by an agent". The agent is named the Warden;
   "AI agents" means traffic; "agentic" is not used.
2. **The unit of work is the case**, and the loop is detect, investigate, draft, apply, verify, roll
   back. The model works in two stages (investigate, draft); code does the other four, including
   every step that touches traffic.
3. **Autonomy ladder.** L0 explain; L1 the agent drafts and a named person approves (default); L2
   unattended changes inside an envelope the customer wrote, opt-in, bounded, temporary and
   self-reverting. Permanent unattended change is not offered. The model never blocks or allows a
   client.
4. **Request economics** is the agent's dial and the floor that holds without it: not the headline,
   no longer an add-on.
5. **First build:** the read-only half of the loop enters it (cases, investigation, changes drafted
   in shadow). Nothing that writes.
6. **Pricing:** the unit stays the protected session; never per case; the agent is in every edition
   with every rung of the ladder; no agent price or case allowance until cost per case is measured.
   No price on the site changes.
7. **Wording on the site.** The product-voice gate (decision 0005) bans "propose" and "proposal", so
   the third stage reads "Draft" and the object is a "change". Decision 0008 (vision-first) stands:
   the site shows every part of the loop as working, so the plan's suggestion to mark the envelope
   "Coming next" is not taken; the envelope is described exactly as off until the customer turns it
   on.
8. **Headline:** the plan's first draft, "The bot defense that runs itself."

Unchanged: the benchmark grid with its eight named vendors and sample figures (owner decision of
2026-11-24), budget, exposure and `approved_by_owner`.

## Evidence

- `node cli/src/main.ts validate portfolio/botrampart/intake.yaml` passes on the updated intake.
- `npm test` passes.
