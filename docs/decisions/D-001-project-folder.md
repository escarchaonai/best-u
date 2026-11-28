# D-001 — Project folder

| Field | Value |
|---|---|
| Date | 2026-11-28 |
| Process | [Elicitation](../process/elicitation.md), question 1 of 3 |

**Question:** Where does the project live on the owner's computer?

**Options:**

| Option | Advantages | Disadvantages |
|---|---|---|
| A) `~\dev\recomp-app` (recommended) | Outside OneDrive. Short path. Common convention. | New folder. |
| B) `~\source\repos\recomp-app` | Folder exists. Visual Studio convention. | Longer path. Mixed with other Visual Studio projects. |
| C) `Documents\recomp-app` | Easy to find. | If OneDrive folder backup is on, OneDrive syncs `node_modules` and `.git`. This causes errors. |

**Selected:** Owner's own solution: `D:\src\best-u`.

**Reason:** Owner preference. The path is short and is outside OneDrive, so it has the advantages of option A.
