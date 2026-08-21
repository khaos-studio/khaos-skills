---
name: readme-author
description: >
  Write or repair a README for a Khaos repository. Use when a README is being
  created, is stale, has drifted into open-source-template shape (What is X /
  Why X / Features), duplicates inventories that live elsewhere, or names files,
  schemas and commands that do not exist. Classifies the repository's role
  first, because a contract repo, a CLI, a library, a client and an installer
  each need a different README — a single template serves none of them. Every
  factual claim must be verified against the tree before it ships.
---

# README Author

A README is a **router**, not a manual and not a pitch. It answers one question
for one reader: *what is this, and where do I go next?* Everything else is a
link.

This skill exists because a stale README is not a cosmetic problem. In KSPD, a
README documenting four schemas with no files and a package layout removed two
schema versions earlier sent two issues chasing evidence that did not exist, and
they stayed open six days. **A confident document describing something untrue is
worse than no document**, because a reader reasons from it.

## Step 1 — Classify the role. Do not skip this.

The role decides the shape. Get this wrong and every later choice is wrong.

| Role | Reader arrives to… | README leads with |
| --- | --- | --- |
| **Contract / spec** (KSPD) | implement against it, or check what a field means | the inventory: what a package contains, which schema governs what |
| **CLI / engine** (khaos-tools) | run a command | install, then the three commands that matter |
| **Library** (`kspdprotocol`) | import it | the import path, the version, the two or three entry points |
| **Client / UI** (khaos-app, khaotik-ui) | run it locally or consume a component | how to run it, and what it talks to |
| **Installer / packaging** (khaos-foundation) | ship or debug a build | the release lane and where artifacts land |
| **Workspace root** (khaos.machine) | find the right submodule | the component map and nothing else |

If the repo has more than one role, it has more than one audience — say so in one
line and route, rather than interleaving.

**A repo whose readers are all engineers implementing against it does not get a
benefits section.** Adoption copy belongs on the product site.

## Step 2 — Inventory before writing

Enumerate what actually exists. Never write the inventory from memory or from
the previous README.

- files and directories a real artifact contains
- schemas, types, or commands the repo actually declares
- the entry points a consumer imports or invokes
- the version or tag a consumer pins

Every one of these is a claim you will have to defend in Step 4.

## Step 3 — Draft against the shape

**Required, in order:**

1. **One line** saying what this is and who it is for. Not what it aspires to.
2. **Status that affects the reader** — the version to pin, whether it is
   private/proprietary, whether it is stable. Only if it changes their next move.
3. **The role's lead content** from the Step 1 table.
4. **Where to go next** — the canonical documents, linked, not summarised.

**Forbidden unless the role genuinely calls for it:**

- `## What is X?` followed by `## Why X?` followed by `## Overview` — three
  sections saying the same thing, which is the template's signature.
- A features or benefits list in an engineering repo.
- Badges beyond ones a reader acts on (build, version). Decoration is noise.
- An inventory that also lives somewhere canonical. **Link to the canonical
  source instead** — a schema README, an RFC, the type definitions.
- The same content twice. Two sections with the same heading is the tell.
- Emoji headings, taglines, "Made with love", contribution boilerplate nobody
  follows.

**Length:** if it is over roughly 150 lines, something in it belongs elsewhere.
The test is not "is this true" but "does a reader need this *here*, rather than
one link away".

## Step 4 — Verify every claim, mechanically

Non-negotiable, and the reason this skill exists.

- Every file, directory, schema and command named in the README **must exist**.
  Check them; do not trust the draft.
- Every command shown **must run**. A snippet that fails as written is worse than
  no snippet — KSPD's README carried an `ajv` invocation that could not work
  because it lacked the plugin flag `info.json`'s `date-time` format requires.
- Every link must resolve.
- Every version, count, or figure must be re-measured at the moment of writing.

```bash
# the shape of it — adapt per repo
for p in $(grep -oE '`[a-zA-Z0-9._/-]+\.(json|go|ts|md|yml)`' README.md | tr -d '`' | sort -u); do
  [ -e "$p" ] || echo "MISSING: $p"
done
```

## Step 5 — Gate what will go stale

A README fixed once does not stay fixed. KSPD's was corrected, then went stale
again eight RFCs later, inside a day.

Order of preference, and the order matters:

1. **Link to the canonical source.** A link cannot drift. This is almost always
   the right answer for an inventory.
2. **If a copy is genuinely unavoidable, gate it** — a check that the copy and
   the canonical source agree, in the repo's default gate.

Do not invert these. KSPD briefly had a gate requiring `README.md` to list every
schema — which forced the README to carry the copy in order to pass, so the gate
was enforcing exactly the duplication that had made the README go stale twice.
The gate now checks the two canonical inventories and the README links to one of
them.

**A gate that mandates duplication is worse than no gate**, because it makes the
wrong shape the only passing shape.

This step is what separates a repair from a fix.

## Anti-patterns, with what they cost

| Pattern | Why it is wrong |
| --- | --- |
| Two sections with the same heading | Duplicated content that will diverge. One of them is already wrong. |
| "For Writers / For Developers" benefit lists | Product copy in an engineering repo. Belongs on the marketing site. |
| A schema or file list copied from elsewhere | Guaranteed to drift. Link or gate it. |
| A command that has never been run | It will be wrong, and a reader will believe it. |
| "Coming soon", "TODO", `[Add X here]` | A placeholder shipped is a promise broken. Fill it or cut it. |
| Describing the intended format rather than the shipped one | The failure that cost KSPD two issues and six days. |

## Done means

- The role is named and the shape matches it.
- Every claim verified against the tree, not recalled.
- Every command executed as written.
- No duplicated inventory, or a gate that keeps duplicates honest.
- Nothing a reader does not need *here*.
