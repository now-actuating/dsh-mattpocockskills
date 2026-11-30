---
"mattpocock-skills": patch
---

`grilling` now treats an answer that asks what a question means as unresolved: the agent explains the question in chat, ends the turn without opening `ask_user_question`, and asks the reworded question in the next round.
