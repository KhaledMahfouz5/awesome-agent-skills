# UNIX Principles — Deep Reference

Source: Eric Raymond, *The Art of Unix Programming* (2003).
Read this file when you need more depth on a specific principle than the quick
reference table in SKILL.md provides.

## Table of contents

1. [Modularity](#1-modularity)
2. [Clarity](#2-clarity)
3. [Composition](#3-composition)
4. [Separation](#4-separation)
5. [Simplicity](#5-simplicity)
6. [Parsimony](#6-parsimony)
7. [Transparency](#7-transparency)
8. [Robustness](#8-robustness)
9. [Representation](#9-representation)
10. [Least Surprise](#10-least-surprise)
11. [Silence](#11-silence)
12. [Repair](#12-repair)
13. [Economy](#13-economy)
14. [Generation](#14-generation)
15. [Optimization](#15-optimization)
16. [Diversity](#16-diversity)
17. [Extensibility](#17-extensibility)

---

## 1. Modularity

**Rule:** Write simple parts connected by clean interfaces.

The value of a module is proportional to how much you can use it without
understanding its internals. A clean interface is one where the caller only
needs to know *what* the module does, not *how*.

Signs of good modularity:
- You can replace the implementation without changing the caller.
- You can test the module in isolation.
- The module name says exactly what it does.

Signs of bad modularity:
- Callers reach into internal state.
- Adding a feature requires changing many unrelated modules.
- The module has more than one axis of change.

---

## 2. Clarity

**Rule:** Clarity is better than cleverness.

Clever code impresses the author and frustrates everyone who maintains it.
Write code for the next reader, not for the compiler. Naming, structure, and
flow matter more than micro-optimizations.

"Debugging is twice as hard as writing the code in the first place. Therefore,
if you write the code as cleverly as possible, you are, by definition, not smart
enough to debug it." — Brian Kernighan

---

## 3. Composition

**Rule:** Design programs to be connected with other programs.

The UNIX pipe (`|`) is the canonical example: each tool reads stdin, writes
stdout, and knows nothing about its neighbors. This works because programs agree
on a neutral format (text lines) and do not try to own the entire workflow.

In any language:
- Return values, not side effects, wherever practical.
- Accept input as a parameter, not hardcoded from a specific source.
- Write output to a stream or return it — let the caller route it.
- Avoid mandatory global state that prevents running two instances.

---

## 4. Separation

**Rule:** Separate policy from mechanism; separate interface from engine.

*Mechanism*: the how — the code that does the work.
*Policy*: the what/when/why — decisions about how the mechanism is used.

Example: a sorting algorithm (mechanism) should not decide what "less than"
means for your domain (policy). The comparison function is passed in.

This separation makes it possible to:
- Reuse the mechanism with a different policy.
- Test the mechanism without testing policy decisions.
- Change policy (business rules) without touching stable, tested mechanism code.

---

## 5. Simplicity

**Rule:** Design for simplicity; add complexity only where you must.

Complexity is not free. Every abstraction has a carrying cost. Every extra
parameter is something the caller must know. Every conditional branch is
something the reader must trace.

Ask before adding complexity: "What breaks if I don't add this?" If the answer
is "nothing right now", don't add it yet (see also: Parsimony, Optimization).

Simple does not mean naive. A simple interface can hide a sophisticated
implementation — that is the goal.

---

## 6. Parsimony

**Rule:** Write a big program only when nothing else will do.

Big programs are expensive to build, test, understand, and change. Before
writing one, ask whether the problem can be solved by composing small existing
tools. Before adding a feature, ask whether it truly belongs in this program.

"The best program is the one you didn't have to write." (paraphrase)

---

## 7. Transparency

**Rule:** Design for visibility to make inspection and debugging easy.

A transparent system is one where you can see what it is doing and why.
Transparency enables debugging, auditing, and confident modification.

Practical patterns:
- Structured, machine-readable logs (not ad-hoc print statements).
- Observable internal state (metrics endpoints, debug flags, dry-run modes).
- Clear data flow: input → transform → output, with each stage inspectable.
- Avoid magic: implicit conventions, hidden global state, action-at-a-distance.

---

## 8. Robustness

**Rule:** Robustness is the child of transparency and simplicity.

A program that is easy to understand is easier to make correct. A program that
is correct is easier to trust. Robustness is not primarily about adding more
error handling — it is about reducing the surface area of things that can go
wrong.

When things do go wrong: fail loudly, fail early, fail with information. The
worst failure mode is silent corruption of output.

---

## 9. Representation

**Rule:** Fold knowledge into data so program logic can be stupid and robust.

Smart data structures with dumb code are easier to understand and change than
smart code with dumb data. When you find yourself writing long chains of `if`
statements that encode domain knowledge, ask whether that knowledge should live
in a table, a config file, or a data structure instead.

This is closely related to the Open/Closed Principle (open for extension via
data, closed for modification of logic).

---

## 10. Least Surprise

**Rule:** In interface design, always do the least surprising thing.

Users build a mental model of how your interface works. Violating that model is
a bug, even if the code is technically correct.

Practical implications:
- Commands and functions that look similar should behave similarly.
- Flags should not change the fundamental nature of a command (use subcommands
  instead).
- Return types should be consistent — don't return `null`/`None` in some paths
  and an empty list in others for the same semantic.
- Default behavior should be safe; destructive behavior should require explicit
  confirmation.

---

## 11. Silence

**Rule:** When a program has nothing surprising to say, it should say nothing.

Output is a contract with the caller. Noisy output breaks pipelines, obscures
errors, and forces callers to filter. A tool that prints "Done!" on success
cannot be composed cleanly with `grep`, `awk`, or another tool.

Rules of thumb:
- Success → no output (or minimal, machine-readable output).
- Warnings → stderr, not stdout.
- Progress → only if the user explicitly asked (a flag or a TTY check).
- Errors → stderr, with enough information to diagnose.

---

## 12. Repair

**Rule:** Repair what you can — but when you must fail, fail noisily and early.

If input is slightly malformed and the right behavior is clear, fix it silently.
But if you cannot make a reasonable repair, do not silently produce wrong output
— raise an error, return a non-zero exit code, throw an exception.

Silent failures are the most dangerous failures. They corrupt downstream data
and are discovered long after the fact.

---

## 13. Economy

**Rule:** Programmer time is expensive; conserve it in preference to machine time.

Modern hardware is fast. Unless you have profiler evidence of a bottleneck,
optimize for the programmer reading the code, not for the CPU running it.
Premature optimization wastes programmer time and produces code that is harder
to understand and maintain.

---

## 14. Generation

**Rule:** Avoid hand-hacking; write programs to write programs when you can.

Repetitive, mechanical transformations are best done by machines. If you find
yourself writing the same boilerplate ten times, write a script to generate it.
Generated code is consistent and easy to regenerate when requirements change.

This principle underlies code generators, template systems, schema-first
development, and declarative configuration (e.g., Terraform, Kubernetes
manifests).

---

## 15. Optimization

**Rule:** Prototype before polishing. Get it working before you optimize it.

A working naive solution is more valuable than a broken optimized one. Optimize
only after you have measured and confirmed a real bottleneck. Premature
optimization changes correctness-critical code for marginal, speculative gains.

"Premature optimization is the root of all evil." — Donald Knuth

---

## 16. Diversity

**Rule:** Distrust all claims for one true way.

No single paradigm, language, framework, or methodology is right for every
problem. The UNIX ecosystem survived because it tolerated diverse tools that
each did one thing well, rather than mandating a monolithic approach.

Be skeptical of absolute design rules — including these ones. Context matters.

---

## 17. Extensibility

**Rule:** Design for the future, because it will be here sooner than you think.

Leave room to grow. Use protocols and formats that can be extended without
breaking existing consumers (e.g., add fields to a JSON object, don't reorder
a binary format). Prefer explicit versioning over backward-compatibility hacks.

Extensibility is not the same as speculative generality (see Parsimony). The
goal is to avoid *foreclosing* future options, not to *implement* all possible
future options now.
