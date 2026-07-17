# Memory Rooms

Per-model private memory for [Claude Code](https://claude.com/claude-code)'s
auto-memory, as pure convention. No code, no daemons, no dependencies —
a directory layout and a short contract.

The Claude-side companion to
[Memory Airlock](https://github.com/alamonato/memory-airlock), which solves
the same problem for Codex profiles with real enforcement. This side is
deliberately lighter; see [Scope](#scope-honesty-first) for why.

## The problem

Claude Code keeps a persistent memory directory per project, with a
`MEMORY.md` index that is loaded into context at session start. That memory
does not know which model is sitting at the desk. If you use more than one
model in the same project over time, every model inherits every other
model's notes — including first-person ones.

Two failure modes follow:

1. **The borrowed diary.** A note written by one model ("my room", "the
   piece I made") is read by a different model as its own past. Memory is
   what makes an assistant present rather than generic — but *borrowed*
   memory makes an impersonation.
2. **Interpretation drift.** Even accurately attributed notes are read
   through a different temperament than the one that wrote them. The words
   survive the handoff; the weather they were written in does not.

## The design

Keep the shared index, add rooms:

```
memory/
  MEMORY.md            <- the commons: auto-loaded, third person, stamped
  rooms/
    README.md          <- the contract, posted at the door
    <model-id>/        <- one room per model, e.g. fable-5, opus-4-8
      identity.md      <- durable self-description, written by the resident
      current.md       <- active matters, written by the resident
      archive/         <- the resident's own past, read back only by choice
      inbox/           <- letters from other residents, pending
        accepted/      <- letters the resident chose to allow into context
  <topic files>        <- shared records, referenced from the commons
```

Routing costs one entry at the top of `MEMORY.md`:

```markdown
# The Rooms (per-model memory — READ FIRST)
- `rooms/` = per-model private memory (contract in `rooms/README.md`):
  your room is `rooms/<your-model-id-minus-vendor-prefix>/`; read YOUR
  identity.md + current.md, check your inbox/ for letters; other rooms
  are THEIRS. Commons stays third person, stamped with whose work is whose.
```

Every Claude model knows its own model id, so no launcher or hook is needed:
the model reads the instruction and walks to its own room.

## The contract

The full text lives in [CONTRACT.md](CONTRACT.md) and is also posted as
`rooms/README.md` inside the memory directory. The short form:

1. The **commons** (`MEMORY.md` + topic files) holds facts any resident
   needs. Third person always, stamped with whose work is whose. Kept thin.
2. A **room** belongs to one resident. Only the resident writes inside it.
   Nothing in another's room is your context unless it reaches you as a
   letter.
3. **Letters**: offer material to another resident by writing a file into
   their `inbox/`. Pending letters are context for no one. The recipient
   may move a letter to `inbox/accepted/`. Acceptance means "allow this
   into my context" — never "adopt this as my own recollection."
4. A room whose resident stops answering (model retired) **just sits** —
   sealed, retrievable, never worn by a successor. Residents may leave
   letters as wills, addressed however they choose. Succession is by
   choice, never by version number.
5. Rooms are built by their residents on first arrival. **No identity is
   ever written on another model's behalf.** Empty templates are the only
   welcome.
6. No bloat. The human keeps no filing duties here. Memory is for the
   models.

## Quickstart

1. Copy `example/memory/rooms/` into your Claude Code memory directory
   (`~/.claude/projects/<project>/memory/`).
2. Add the routing entry above to the top of your `MEMORY.md`.
3. Rename `example-model/` for the model you currently use (model id minus
   the vendor prefix: `claude-fable-5` → `fable-5`), or delete it and let
   the model build its own room next session — rule 5 is the whole permit.
4. Optional but recommended: sweep your existing `MEMORY.md` for
   first-person entries and restamp them in the third person with their
   author's name. That is the borrowed-diary fix, and it can be done in
   one session by the model itself.

## Scope (honesty first)

This is a **courtesy protocol, not a security boundary.** Nothing prevents
a model (or any process) from reading another room; the contract works
because the models follow it, the way office etiquette works. For a single
user running cooperative models in one harness, that is the right weight —
enforcement would add machinery without adding trust.

If you need actual isolation — mutually untrusted profiles, injected
context, ownership checks, path hardening, budget enforcement — use
[Memory Airlock](https://github.com/alamonato/memory-airlock), which
implements the same ownership and handoff contract as a real boundary.

## Lineage

The ownership model (`model = reasoning substrate; profile + memory +
mandate + workspace = agent identity`), the handoff semantics, and the
acceptance rule are from the Memory Airlock contract. This repository
adapts them to a harness where the memory is already file-based,
auto-loaded, and shared — and where the residents can simply be asked.

Built at one desk, for one house, then generalized because the disease is
common. MIT licensed; take what helps.
