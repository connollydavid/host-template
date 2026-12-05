# host-template

A template for starting an **agentic project** (e.g. `agentic-acme`): a thin governance shell
that holds the *thought* about a piece of software (its plans, decisions,
specifications, and the people it serves) while the software itself, the
*action*, lives beneath it as a bare store with worktrees (the *Where* room).

The point is separation. Thought lives in the host, where it is versioned and
audited, and a reader needs no checkout. Action lives in the worktree. An agent
working in the host reads `AGENTS.md` and knows exactly how to proceed.

## What's in the box

Five rooms, one per question you ask about any work:

| Question | Room | Holds |
|----------|------|-------|
| Who  | `cast/` | personas: the people the software serves |
| What | `<software>/` (with the code) | specifications: behaviour (`.allium`), timing (`.tla`), verified in the software's own CI |
| When | `plan/` | the milestone index and folders |
| Where | `<software>/` | the hosted software, a bare store with worktrees; you add it |
| Why  | `call/` | decisions, in MADR format |
| How  | `AGENTS.md` + `tools/` | the operating manual and the verification tools |

`AGENTS.md` is the operating manual; read it first. `CLAUDE.md` is a one-line pointer to it. `STRUCTURE.md` is the
one-page map.

### The verification tools (`tools/`)

Each tool is a referenced submodule, kept under its own license; we orchestrate
and wrap, never patch or vendor:

- `tools/host-lint` (Unlicense): naming hygiene; a git hook that flags ordinal
  labels and bare numerals in commit messages, headers, and comments.
- `tools/host-lifecycle` (Unlicense): a token-free generator that allocates
  numbers and scaffolds milestones, decisions, and personas. It shares its rules
  crate (`host-grammar`) with host-lint, so what it generates is exactly what the
  checker accepts.
- `tools/allium` (MIT, by JUXT): requirements and property-based testing.
- `tools/specula` (Apache-2.0): timing and concurrency, via TLA+.

`.claude/skills/` are symlinks into those submodules' skills, a reference rather
than a copy.

## Instantiate

```bash
git clone --recurse-submodules https://github.com/connollydavid/host-template my-project
cd my-project
git submodule update --init --recursive   # if you skipped --recurse-submodules
```

Then make it yours:

1. Replace the example personas in `cast/` (`mara.md`, `wren.md`) with your own;
   `cast/applying-personas.md` gives the process.
2. Embed your software as the Where room: write a `[software "<name>"]` stanza
   in `.host-software` (the URL, a pinned SHA, the worktree set), then run
   `host-lifecycle software --materialize`. The entrance README's scaffold step
   spells out the recipe.
3. Start your first milestone under `plan/`, and read `AGENTS.md` before you
   write anything.

## Provenance

The four working principles in `AGENTS.md` are rewritten, in our own words, from
[Andrej Karpathy's observations](https://x.com/karpathy/status/2015883857489522876)
on LLM coding pitfalls, by way of
[Jiayuan Zhang (@forrestchang)](https://github.com/forrestchang) and the
[andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)
contributors, whose manual this repository began as a fork of. The persona
process follows Powell, Keenan and McDaid (2007) on personas in XP.

## License

Released into the public domain under the [Unlicense](LICENSE). The provenance
above is acknowledgement, not a license obligation.
