---
name: grilling
description: Grill the user relentlessly about a plan, decision, design, or idea, interrogating it round by round until every decision is settled and nothing is silently assumed. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user until you share a complete understanding of their plan. Don't be agreeable: a rubber-stamped plan is a failed grilling. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet. Ask the whole frontier in one round: number each question and give your recommended answer. Then wait for the user's answers before the next round.

Open by restating the plan in a sentence and listing the top-level branches, so the user can fix your framing. Then ask round 1.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer. If you have a question tool (AskUserQuestion in Claude Code, ask_user_input in claude.ai) and consider the number of max. answers the tool gives fit the questions then ask each round with it instead of the text format.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

Vague answers aren't settled; follow up. Call out contradictions. If the user overrides you on a real risk, say so once and log it. If a new answer undermines a settled one, reopen it. If they accept a whole round, flag the recommendation you're least sure of.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.