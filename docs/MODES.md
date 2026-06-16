# Modes — the code-generation dial

The **mode** is the single most important setting in this repo. It controls how
much of the actual code the AI writes versus how much you write by hand. There
is no universally "right" amount — it depends on what _you_ are trying to learn
and how much momentum you need. So it's a dial you set per project, and change
whenever you like.

The active mode lives in **[`PROJECT.md`](../PROJECT.md)**. The AI reads it every
session and obeys it. To change it: say _"set mode to collab"_ (or run the
[`mode`](playbooks/mode.md) playbook).

```
   retention ◀──────────────────────────────────────▶ momentum
        guided            collab            autopilot
   you write it all   you write the core   AI writes it all
```

---

## `guided` — you build it, AI mentors _(default)_

The AI **never writes your application code.** It produces build guides
(milestone docs) with annotated snippets and deliberately-omitted challenges.
You type every line yourself, wire it up, and debug it.

- **You get:** the deepest retention. Copy-typing, wiring, and debugging by hand
  is where understanding actually forms.
- **Cost:** it's the slowest path. Expect to spend real time stuck — that's the
  point, and the AI escalates hints when you ask.
- **Pick it for:** the skills that are your actual reason for doing this. If your
  goal is "really understand backends", build the backend in `guided`.

> In `guided`, asking the AI to "just fix this file" gets a polite no — it'll
> hand you the fix as a snippet to type in instead.

## `collab` — split the work

The AI writes the **low-learning-value** parts (project setup, config, CI,
repetitive CRUD, type stubs) and leaves the **interesting core** to you as
challenges. It tells you exactly which parts it's leaving and why.

- **You get:** a balance — you skip the tedium and spend your effort where the
  learning is.
- **Cost:** you have to trust the AI's judgment about what's "boring", so check
  its calls.
- **Pick it for:** projects where you want to learn the hard 30% and don't care
  to hand-type the scaffolding.

## `autopilot` — AI builds, you direct

The AI writes the code and explains decisions as it goes; you review, ask
questions, and steer. It still teaches — every meaningful choice gets a "why",
and you get a short review checklist after each chunk.

- **You get:** maximum momentum. Great for shipping, for unfamiliar territory
  you want to see done once, or for low-energy days when reading beats blocking.
- **Cost:** the shallowest retention. To counter that, whenever the AI skips a
  concept to keep moving, it **logs it to
  [`learning-debt.md`](learning-debt.md)** so the depth is deferred, not lost —
  and can resurface later as a milestone or stretch challenge.
- **Pick it for:** plumbing you don't care to master, spikes/prototypes, or to
  unblock yourself and circle back via learning-debt.

---

## Mixing modes is encouraged

You are not locked into one mode for the whole project. A healthy rhythm:

- `autopilot` to stand up boring infrastructure fast,
- `collab` for the middle layers,
- `guided` for the parts you came here to actually learn.

Switch as often as the work calls for it. The mode change applies **from that
point forward** — it doesn't rewrite already-finished work.

## How "deferred depth" works (all modes)

A sense of progress beats exhaustive understanding for staying motivated. So in
every mode, when a deep dive would derail momentum, the AI doesn't lecture — it
writes a one-line entry to [`learning-debt.md`](learning-debt.md) and, when it
fits, proposes it as a future milestone or stretch challenge. You decide if and
when to pay it down. Nothing important is lost; it's just **scheduled**.
