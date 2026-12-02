🌐 [Español](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/es/abstract-architectures/secretario-de-guerra.md) · **English** · [Deutsch](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/de/abstract-architectures/secretario-de-guerra.md)

# Pattern: Secretary of War

> **In one sentence:** the AI prepares everything and acts on its own up to its level; above that, the decision and the trigger stay with you.

| | |
| --- | --- |
| **Problem** | Either the agent runs on its own and an irreversible action goes out without anyone looking at it, or you ask permission at every step and end up doing the work yourself. |
| **Solution** | Action levels written in advance: what the agent does on its own (look, restore, fix what can be reverted) and what it leaves you as a ready order, with its diagram, for you to read, sign and execute. |
| **Use it for** | Agents that operate real systems: infrastructure on-call, deployments, data, money, email to people. |
| **Don't use it for** | An agent that can't check what it does: without verification, no level is safe and everything should go through you. |
| **Measured by** | Actions above its level (they should be zero), incidents it closes on its own and verified, orders you sign unchanged, and time to resolve. |

## The idea

A secretary of war gathers the reports, counts the troops, plans the retreat and drafts the order. What falls within his remit he handles himself, without bothering the general: supplies, reliefs, repairing what breaks. What changes the war he brings to the general's table already drafted. The general reads it in a minute, because everything needed to decide is in the order, and signs it or sends it back.

It's the same with an AI agent. Most of the work is **preparation**, and preparation is reversible: reading, building, computing a diff, writing a command. A good part of the action is reversible too: restarting a service that went down, reapplying a configuration that was already approved, a small fix that a commit undoes. Only a small part can't be undone or has a price.

The line isn't drawn by difficulty, but by **reversibility**. What's hard and reversible, the agent does; what's easy and irreversible, you do. The action levels write that line down before it's needed.

## A quick example

The **War meeting** is a chat group where the alerts from a fleet of servers land. An agent picks them up, fixes them, and asks right there about whatever it shouldn't do on its own:

1. An alert arrives: the backup service on a node is failing. The agent looks at the logs (level 0), sees that the destination disk was unmounted, mounts it again with the configuration already declared and restarts the service (level 1). It checks that the backup is running and closes with **✅ RESOLVED**.
2. Another alert: a service won't start after an update because of a renamed option. The agent fixes the option in the repository, commits, deploys that node and verifies (level 2). It reports in four lines and closes with **✅**.
3. A third one: a node's disk is at 95% because of a data volume it didn't create. Deleting it is level 3, so it doesn't touch it. It leaves the order prepared, with its diagram, and closes with a question:

   ```
   ORDER    delete the media-cache volume on web-2 (180 GB)
   WHY      disk at 95%; that volume is cache, it regenerates
   SEEN     nobody has mounted it for 12 days; there's yesterday's backup
   UNKNOWN  whether someone uses it by hand
   SIGN     reply "yes" and I delete it; or "no" and I grow the disk
   UNDO     restore from yesterday's backup (≈40 min)
   VALID IF the volume is still unmounted
   ❓ Do I delete media-cache or grow the disk?
   ```

   ```mermaid
   flowchart LR
       subgraph before["web-2 today · 95%"]
           D1["💾 data · 60%"] ~~~ C1["🗑️ media-cache · 35%"]
       end
       subgraph after["web-2 once signed · 60%"]
           D2["💾 data · 60%"]
       end
       before -->|"SIGN: delete"| after
       C1 -.->|"UNDO: yesterday's backup"| B["🗄️ backup"]
   ```

4. You answer "yes" from your phone. Your reply is the signature, and the agent executes and verifies.

## When to apply it (and when not to)

Apply it to any agent that touches real systems. It's worth more the more often the agent acts: with clear levels, most incidents close without you, and the few that reach you arrive already prepared.

Do **not** apply it with a single level. If everything goes through your signature, the pattern turns into bureaucracy and you end up signing without reading, which is worse than not signing. And if nothing goes through, it isn't a secretary: it's a general with nobody watching.

## How it works

```mermaid
flowchart LR
    A["🚨 Alert or order"] --> S["🗂️ Secretary<br/><i>investigates · prepares</i>"]
    S -->|"level 0–2"| X["⚡ Acts alone"]
    X --> V["✅ Verifies and reports"]
    S -->|"level 3"| O["📜 Ready order<br/><i>order · why · seen · unknown<br/>sign · undo · valid if<br/>diagram</i>"]
    O --> G{"🎖️ You"}
    G -->|"sign"| X
    G -->|"send back"| S
    S -->|"level 4"| T["🙋 You do it"]
```

### The action levels

| Level | What | Examples | How it acts |
| --- | --- | --- | --- |
| **0. Look** | Everything that changes nothing. | Read logs, metrics and configuration; check whether the fault fixed itself. | Alone, always. |
| **1. Restore** | Go back to a state that was already approved. | Restart a service or container that went down; reapply the configuration already committed. | Alone, verifies and reports. |
| **2. Fix** | Small, obvious changes that a commit undoes. | Correct an option, raise a limit, adjust an alert; with commit, deployment and verification. | Alone, verifies and reports what changed and how to undo it. |
| **3. Propose** | What's irreversible, what affects several services or what it doesn't fully understand. | Delete data it didn't create, touch partitions, restart or shut down a node, touch secrets, architecture changes. | Prepares the order, asks and waits for the signature. |
| **4. Off-limits** | What it won't do even with a signature. | Move real money, nodes it never touches, the last step of anything that requires an identity (a hardware token, a legal signature). | It doesn't have the keys: you do it, with the order it prepared. |

When it hesitates between two levels, it applies the higher one. And a level isn't earned mid-incident: it's changed in writing, in the policy, when experience justifies it.

### Four components

| Component | What it does | Why |
| --- | --- | --- |
| **The policy** | The levels in writing, with examples, in the agent's instructions. | The agent knows what it can do on its own without asking every time, and you know what to expect from it. |
| **Guardrails and keys** | The most common dangerous commands (delete, format, restart a node, force a push) blocked in the tool; and level 4, without credentials. | A guardrail turns a slip into an error the agent can see, and the policy tells it to ask then. It isn't a perimeter: an agent with admin access goes around it. What's off-limits is protected by removing the key. |
| **The diagram** | Every order carries a diagram of what changes: the before and after, or the affected flow and where it can be undone. So does the report of a level 2 fix. **Without a diagram, it is not complete.** | A diagram reads at a glance, on a phone too, and shows what text hides: what depends on what and what the change drags along. If the agent can't draw it, it hasn't understood it. |
| **The close of every turn** | Every turn ends with a verdict: ✅ resolved and verified, ❓ a concrete question with its options, ⏳ something that takes time and needs another look, 🆘 can't make progress. | You see at a glance what's yours to do: the ✅ you read whenever you like; the ❓ are the orders waiting for your signature. |

### What counts as preparing

Preparing is everything that **can't be seen from outside and can be thrown away**: reading, building, computing, writing to a branch or a draft, simulating, running on paper. If an action leaves a trace outside (an email sent, a cloud resource created, an order on a market, a DNS record), it is already acting, however small, and it has its level.

## How to implement it

1. **List what's irreversible** in your system: which nodes, which accounts, which actions. That is level 3; what it must never do is level 4.
2. **Write the levels into the agent's policy**, with examples from your system, not generic ones. Put at the top what it does without asking; otherwise it will ask too much.
3. **Put guardrails** on the most common level 3 commands and **take away the keys** for level 4. The credential for what's off-limits lives where only you can reach it.
4. **Fix the format of the close and of the order, diagram included.** An order without a diagram goes back unread. With a template, reviewing ten orders costs what reviewing one does. Have every order say when it stops being valid, and have the agent check that before executing it.
5. **Review the levels with data.** If you always sign one class of orders untouched, it may drop a level. If a ✅ turned out not to be resolved, that class goes up one.

## Risks and safeguards

| Risk | What happens | Safeguard |
| --- | --- | --- |
| **Signing without reading** | A hundred perfect orders, and the hundred and first you sign out of habit. | Few orders, because levels 0–2 don't go through you; short ones, with what changes and what's unknown at the top. |
| **A misplaced level** | Something that looked reversible wasn't (a data migration, an email that goes out on restart). | When in doubt, the higher level; and every ✅ reports what changed, so the mistake shows early. |
| **Expired order** | It was prepared against a state that is no longer the current one. | The `VALID IF` field, which the agent checks before acting. |
| **Going around the guardrail** | The agent gets with a script what the tool blocks. | The policy forbids it and the guardrail makes it visible; what can't be allowed goes without a key, at level 4. |
| **A back door** | The agent finds the credential in a file, an environment variable or a history. | Keys off its machine; and, if you want to know whether it looks for them, a [honey key](llaves-de-miel.md) where it shouldn't look. |
| **Atrophy** | You only sign, and one day you can't judge what you sign. | The order explains the why; from time to time, prepare one yourself and compare it with the agent's. |

## The underlying tension

Delegating execution is comfortable until the day something goes wrong and nobody decided it. Delegating nothing is safe, but slow. The secretary of war puts the line where it matters: the agent handles on its own what can be undone, which is almost everything, and brings you drafted what can't, so you keep that part and, with it, the responsibility.

## See also

- [Motivation Inversion](../motivacion/inversion-de-motivacion.md): the same idea for learning; the AI prepares, but the capability to act stays yours.
- [Cost Tracking](seguimiento-de-costes.md): every commit by the agent carries its cost; that's how you know what it costs for it to act on its own.
- [Honey Keys](llaves-de-miel.md): they watch that the level 4 keys still haven't gotten out.
- [Purpose over Personality](proposito-sobre-personalidad.md): one user per purpose makes it easier for the one who prepares not to hold the keys of the one who executes.

---

© 2026 Silvio Macías Sánchez. All rights reserved. Free for non-profit research and teaching, citing the author; for commercial use, write to silvio.macias.sanchez@abstract.bike or info@abstractarchitectures.ltd. See [COPYRIGHT.md](../COPYRIGHT.md).
