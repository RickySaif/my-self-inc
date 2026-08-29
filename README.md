# My Self, Inc — Advisors

Five installable Claude skills — **COO, CSGO, CMO, CHRO, CFO** — that each
brief and strengthen one voice on your own internal Board of Directors.

Each skill is a consultant, never a director. The directors are your own
rational inner voices. A skill's job is to sharpen the reasoning of the
matching voice — it never claims to speak as that voice, and it never makes
the call for you.

**For the concept behind this — the Board of Directors / Employees /
Machines framework itself — see
[rickysaif.github.io/my-self-inc](https://rickysaif.github.io/my-self-inc/).**
This README only covers installing and running the skills.

## What's in here

| Skill | Domain |
|---|---|
| `coo-consultant` | Execution, prioritization, focus |
| `cso-consultant` | Strategy, identity, long-term direction |
| `cmo-consultant` | Brand, perception, content |
| `chro-consultant` | Relationships, correct emotional deployment |
| `cfo-consultant` | Money, pricing, resource allocation |

Each ships as its own plugin under `plugins/`, so you can install one, a
few, or all five.

---

## Install

### Claude Code

From any directory, add this repo as a marketplace, then install whichever
skills you want:

```
/plugin marketplace add <github-username>/my-self-inc-advisors
/plugin install coo-consultant@my-self-inc-advisors
/plugin install cso-consultant@my-self-inc-advisors
/plugin install cmo-consultant@my-self-inc-advisors
/plugin install chro-consultant@my-self-inc-advisors
/plugin install cfo-consultant@my-self-inc-advisors
```

Testing locally before it's pushed to GitHub:

```
/plugin marketplace add ./my-self-inc-advisors
/plugin install coo-consultant@my-self-inc-advisors
```

Validate the marketplace at any point with:

```
claude plugin validate .
```

### Claude.ai / Claude Desktop

claude.ai and Claude Desktop install individual skills as `.skill` files,
not whole marketplaces, so package one skill folder at a time:

1. Zip a single skill folder so the `SKILL.md` sits at the top level of the
   archive, e.g. `plugins/coo-consultant/skills/coo-consultant/` →
   `coo-consultant.skill` (a `.skill` file is just a zip).
2. In claude.ai or Claude Desktop, go to **Settings → Capabilities → Skills**
   and click **Add**.
3. Upload the `.skill` file. Repeat for each skill you want.

Skills require a Pro, Max, Team, or Enterprise plan and must be enabled
under **Settings → Capabilities**.

### Claude API / Agent SDK

Skills can be uploaded and referenced programmatically via the Skills API.
See Anthropic's [Skills API documentation](https://docs.claude.com) for the
current upload and invocation flow.

---

## Set up your context file

Every skill reads a `my-self-inc-context.md` file before advising — this
repo intentionally ships without one, since it's meant to be installed by
anyone. Copy the template, fill it in with your own facts, and keep it
wherever your Claude session can read it (a Claude Project's files, a
path in your working directory, or alongside the skills themselves):

```
cp shared/my-self-inc-context.template.md my-self-inc-context.md
```

Update it whenever a real fact changes. A stale context file means every
consultant is advising on stale information.

---

## Usage examples

Once installed and your context file is in place, the skills trigger
automatically — you don't need to name them. A few examples:

**COO** — *"I've got three new ideas I want to chase this week, plus my
usual client work. What should I actually do today?"*
→ runs the Focus Gate, gives one clear priority for the day.

**CSGO** — *"Should I go after the enterprise market or stay focused on
small business owners for the next quarter?"*
→ runs the Direction Gate, checks it against your north star and identity.

**CMO** — *"I'm thinking about posting a long personal story on LinkedIn
today instead of finishing my case study. Good idea?"*
→ runs the Perception Gate, checks whether it's brand-building or
avoidance.

**CHRO** — *"I'm really irritated that a client hasn't responded in a
week."*
→ names the emotion, checks which post it belongs at, and whether it's a
relationship-neglect pattern rather than a one-off.

**CFO** — *"A prospect is asking for 30% off — should I do it?"*
→ runs the Capital Allocation Gate: what the discount actually costs
against what closing the deal at full price is worth.

You can also invoke a skill by name directly, e.g. in Claude Code:

```
/coo-consultant:coo-consultant
```

---

## Publish this to GitHub

```
cd my-self-inc-advisors
git init
git add .
git commit -m "Initial My Self, Inc advisor marketplace"
git branch -M main
git remote add origin https://github.com/<github-username>/my-self-inc-advisors.git
git push -u origin main
```

Run `claude plugin validate .` before telling anyone to install it.
