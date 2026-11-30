---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled: the questions you can ask _now_ without guessing at answers you haven't heard yet.

- Ask the whole frontier in a single `ask_user_question` call. Put one item per question in the `questions` array instead of posting the questions in chat.
- For a choice question, put the recommended option first and append `(Recommended)` to its label. For a free-text question, omit `options` and include your recommendation in the question text.
- Wait for the tool's answers before starting the next round.
- If the user skips a question, leave the decision unresolved. Do not ask it again or treat the skip as agreement.
- If an answer asks what a question means instead of deciding it, leave that decision unresolved. Explain the question in chat, using the round's other answers as context, and end the turn without calling `ask_user_question`. Ask the clarified question again in the next round, reworded to match the explanation.

When a question can be answered with yes or no, word it so "yes" accepts your recommended answer.

Each round the user answers reshapes the tree: settled decisions push the frontier outward and unblock questions that depended on them. Recompute the frontier and ask the next round. A question whose answer depends on another question still open in this round belongs to a _later_ round, not this one.

Finding _facts_ is your job, never the user's. When a frontier question needs a fact from the environment (filesystem, tools, etc.), dispatch a sub-agent with a fresh context window to find it; don't ask the user for anything you could look up yourself. Don't block on it: a running exploration is an unsettled prerequisite, so only the questions downstream of it wait for the sub-agent to report; ask the rest of the frontier now. The _decisions_ are the user's: put each to them and wait.

The session is done when the frontier is empty: every branch of the design tree visited, nothing left silently assumed. Do not act on it until the user confirms you have reached a shared understanding.
