🌐 [Español](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/es/abstract-architectures/nodo-logico.md) · **English** · [Deutsch](https://github.com/AbstractBike/SilvioMaciasSanchez/blob/de/abstract-architectures/nodo-logico.md)

# Pattern: Logical Node

> **In one sentence:** many physical machines, a single working tree at the same absolute path on all of them, so that people and agents don't need to know which one they're on.

| | |
| --- | --- |
| **Problem** | Each machine keeps the work in a different place. An agent's instructions work on one and fail on another, there are three copies of the same repo and nobody knows which is the good one, and two agents step on each other in the same folder. |
| **Solution** | A single tree, declared in the system configuration and identical on every machine, that separates the source of truth, the canonical and the ephemeral, with a written contract that the agent finds at the root. |
| **Use it for** | Two or more machines where several AI agents work, alone or in parallel, on the same repositories. |
| **Don't use it for** | Live file sharing between machines: the logical node makes paths match, it doesn't sync content. |
| **Measured by** | Paths that exist on only one machine (should be zero), work lost when emptying the ephemeral area (zero) and dirty canonical checkouts (zero). |

## The idea

An agent works with paths. It reads them in its instructions, writes them into its scripts and repeats them in every command. If the same repository is at `~/gits/web` on the laptop and at `/srv/code/web` on the server, everything the agent learns on one machine stops being valid on the other.

The logical node turns this around: **the path is the identity and the machine is a detail**. All the working material hangs from a single root, `/logical-node`, with the same tree everywhere. An instruction, a script or a note written on one machine works on any of them.

The root is deliberately not under `/home`. The home directory changes with the user and with the system; a path of its own doesn't.

The second half of the idea is that **each zone says how much its contents are worth**. There is a source of truth that nobody touches, a canonical copy that is always clean and a work zone that can be emptied without warning. With that, the agent knows where it can make a mess without asking.

The logical node is just the structure. [Purpose over Personality](proposito-sobre-personalidad.md) puts the names on top: what is called what, what you see when you arrive and what stays hidden. If the purpose changes, the names change and the zones stay the same.

## A quick example

You have a laptop, a tower and a server. Two agents work at the same time on the `tienda` repo:

1. The first one clones into `/logical-node/work/tienda--claude-pagos`. The second one, into `/logical-node/work/tienda--claude-buscador`. Each one makes its own mess.
2. Meanwhile, `/logical-node/src/tienda` stays clean and on the main branch: that's where you look, and where any other agent that only needs to read looks.
3. The first one finishes, integrates the commits the other has already pushed and pushes its own.
4. The next day, an agent on the server gets the instruction "read `/logical-node/src/tienda/README.md`". The path is the same, even though the machine is different.
5. Someone empties `work/`. Nothing is lost, because nothing lived only there.

## When to apply it (and when not to)

Apply it when the work is spread across machines or across agents, and especially when both happen. The more agents working in parallel, the more the separation between canonical and ephemeral is worth.

**Don't** apply it if you have a single machine and work alone: a tidy folder is enough. And don't expect from it what it doesn't give. It's not a distributed file system, or a cluster, or a backup. Two machines share the shape of the tree; the content travels through git.

## How it works

```mermaid
flowchart LR
    D["📐 Declaration<br/><i>one module, in git</i>"] -->|"applied to"| M1["💻 Laptop<br/>/logical-node"]
    D -->|"applied to"| M2["🖥️ Tower<br/>/logical-node"]
    D -->|"applied to"| M3["☁️ Server<br/>/logical-node"]
    P["🧑 Person or 🤖 agent"] -->|"the same path"| M1
    P -->|"the same path"| M2
    P -->|"the same path"| M3
```

### The tree

This is the tree of a node with the purpose `logical`: reasoning, building and operating.

```
/logical-node/
├── AGENTS.md     the contract: what each folder is and what you can do there
├── src/          the canonical: one clean checkout per repo, src/<repo>
├── work/         the ephemeral: <repo>--<agent>[-<task>]
├── .bare/        the truth: bare repos
└── .archive/     the retired, read-only
```

### Two layers: the structure and the purpose

The structure fixes the zones. The purpose names them:

| Zone (the structure) | What it's worth | In a `logical` node | In a `winner` node |
| --- | --- | --- | --- |
| **The truth** | Never touched by hand. | `.bare/` | `.bare/` |
| **The canonical** | Always clean. | `src/` | `strategies/` |
| **The ephemeral** | Emptied without warning. | `work/` | `work/` |

The purpose can add folders of its own, such as `docs/` or `results/`, but it doesn't change what each zone is worth. **If a name or a level of the path clashes with the purpose, the purpose wins.** That's why the path doesn't carry the license, the client or the year: they are facts about the repo, not zones, and they live in its metadata.

### Four components

| Component | What it does | Why |
| --- | --- | --- |
| **The single path** | The same absolute root on every machine, outside the home directory. | An agent's instructions, scripts and notes work on any machine without translating them. |
| **The declaration** | The system configuration, versioned in git, creates the tree. Nobody creates it by hand. | A new machine is born with the complete tree, and the existing ones don't drift apart. |
| **The three zones** | They separate the truth, the canonical and the ephemeral. In a `logical` node they are `.bare/`, `src/` and `work/`. | You know what a file is worth by where it is, and several agents work at once without stepping on each other. |
| **The contract** | An `AGENTS.md` at the root, the same file on every machine and also declared. | The agent reads it on arrival. If a rule changes, it changes everywhere with one commit. |

### The rules of the contract

- **The canonical is sacred.** `src/` holds only clean checkouts of the main branch. No experiments and no worktrees.
- **Work happens in `work/`,** in a folder named after the repo and the agent. It can be emptied without warning: **nothing that only exists there is a result.**
- **Commit early and integrate.** Other agents' commits get integrated, not fought.
- **The license is verified, never guessed.** Read it from the repo's `LICENSE` file before copying a single line. If you can't read it, ask. To see them all at a glance, generate an index from those files; don't write it by hand.
- **Archive, don't delete.** A dead repo leaves the canonical area, keeps its bare repo and has a written record of what it was, when it was retired and why.

## How to implement it

1. **Choose the root** and don't change it: short, absolute, outside `/home` and named after the purpose, not after you.
2. **Declare it.** On NixOS a few `systemd.tmpfiles` rules in a module shared by all machines are enough:

   ```nix
   systemd.tmpfiles.rules = map (d: "d /logical-node${d} 0755 logical users -") [
     ""
     "/.bare"
     "/src"
     "/.archive"
     "/work"
   ] ++ [
     "L+ /logical-node/AGENTS.md - - - - ${./AGENTS.md}"
   ];
   ```

   Without NixOS, any tool that applies the same state to all machines works just as well.
3. **Write the contract** in `AGENTS.md`: the tree, the rules and nothing else. It should fit on one screen.
4. **Migrate in stages.** The canonical first, repo by repo. Leave a symbolic link from the old path and remove it when nobody uses it.
5. **Set up the backup separately.** Have it push snapshots of the repos outward. Don't put the working tree on top of a remote mount.

## Risks and safeguards

| Risk | What happens | Safeguard |
| --- | --- | --- |
| **Believing it syncs** | You look on the server for a file that's only on the laptop. | The contract says so: whatever hasn't been pushed to git doesn't exist for the other machines. |
| **Work that lives in the ephemeral area** | Someone empties `work/` and takes two days of uncommitted work with it. | Commit and push early. Before emptying, check that nothing is left unpushed. |
| **An agent dirties the canonical** | The others read a half-done state believing it's the good one. | The rule in the contract and a check that warns about dirty checkouts. |
| **`work/` grows endlessly** | Each task leaves a clone and nobody removes them. | Emptying it is part of the design: do it periodically. |
| **A remote mount underneath** | A network outage leaves processes hanging or corrupts git's object database. | The tree always goes on local disk. Remote things get copied, not mounted. |
| **The root as a single point** | A mistake in the declaration reaches every machine. | Apply it machine by machine, starting with the least critical one. |
| **Two repos with the same name** | A flat tree has no room for both. | Rename one after what it does. Its git remote still says where it comes from. |

## The underlying tension

Making the machines the same has a cost: you give up having each one organized its own way. In exchange, you stop thinking about them. The logical node doesn't hide that there are several, because the content still travels through git and it's worth knowing that. What it removes is the part that added nothing: remembering where each thing is in each place.

Taking the license out of the path also has a cost: you no longer see the permission before opening the repo. In return, paths are short and don't move if a repo changes its license. It's the price of letting the purpose win, and the rule of reading the `LICENSE` before copying pays it.

## See also

- [Purpose over Personality](proposito-sobre-personalidad.md): the layer on top. It names the user, the machine and the zones of this tree, and decides what stays hidden.
- [Secretary of War](secretario-de-guerra.md): the logical node says where the agent works; the levels, how far it can reach.
- [Cost Tracking](seguimiento-de-costes.md): with several agents on the same repos, each commit says which one wrote it and how much it cost.

---

© 2026 Silvio Macías Sánchez. All rights reserved. Free for non-profit research and teaching, citing the author; for commercial use, write to silvio.macias.sanchez@abstract.bike or info@abstractarchitectures.ltd. See [COPYRIGHT.md](../COPYRIGHT.md).
