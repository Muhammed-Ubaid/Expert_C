# Embedded C Learning — Note Templates
> One folder per module. Each module gets: 1 Concept Note + N Lab Logs + 1 Revision Card.
> Trap Journal and Weekly Reflection are single running files across all modules.

---

# TEMPLATE 1 — MODULE CONCEPT NOTE
> Fill this during and immediately after studying a module.
> File naming: `M{n}_concept_{topic}.md` e.g. `M01_concept_ub_idb.md`

---

## Module {N} — {Name}
**Date started:** `YYYY-MM-DD`
**Date completed:** `YYYY-MM-DD`
**Status:** [ ] In progress  [ ] Done  [ ] Needs revisit

---

### In One Sentence (your words — no copying)
> Write what this module is fundamentally about.
> If you can't do this yet, leave blank and return after the lab.

```
[Write here]
```

---

### Core Concepts

#### Concept 1: {Name}
**What it is:**
```
[One paragraph, your own words]
```

**The key rule / guarantee:**
```
[What the standard / compiler / hardware ACTUALLY promises]
```

**What surprised me:**
```
[The thing that wasn't obvious before doing the lab]
```

---

#### Concept 2: {Name}
*(duplicate block as needed)*

---

### The Mental Model
> Draw or describe how you picture this working.
> A rough ASCII diagram is better than no diagram.

```
[Diagram or description]

Example for Module 3 (linker/startup):

FLASH                          RAM
┌────────────────┐             ┌────────────────┐
│  .text         │             │  .data  ◄──────┼── copied from flash at boot
│  .rodata       │             │  .bss   ◄──────┼── zeroed at boot
│  [.data copy]──┼─────────────┘  .stack        │
└────────────────┘             └────────────────┘
```

---

### When To Use This
> The judgment call — when would you reach for this in real work?

| Situation | Reach for this because |
|---|---|
| [situation 1] | [reason] |
| [situation 2] | [reason] |

### When NOT To Use This / Common Misuse
```
[The trap most people fall into]
```

---

### Key Code Patterns
> Minimal, annotated. Not copy-paste from tutorial — write it yourself.

```c
// Pattern: [name]
// When: [situation]
// Why this way and not the obvious way:

[code]
```

---

### Connections to Other Modules
> Explicitly link concepts — this is what makes revision non-linear.

- **Feeds into →** Module {n}: because {reason}
- **Depends on ←** Module {n}: because {reason}
- **Contrast with ↔** Module {n}: {what's different}

---

### Feynman Summary (5 lines max)
> Explain this to a smart colleague who doesn't know it.
> If you can't write 5 lines from memory, you need more time with the material.

```
[Write here — no looking at notes]
```

---

### Open Questions
> Things you don't understand yet. Review after next lab.

- [ ] {question}
- [ ] {question}

---

### Book / Reference Checkpoints
> Sections you read — tick off.

- [ ] {Book}: {Chapter/Section}
- [ ] {Blog post / doc}

---
---

# TEMPLATE 2 — LAB / EXPERIMENT LOG
> One file per project. Fill in BEFORE starting (hypothesis), DURING (observations), AFTER (conclusions).
> File naming: `M{n}_lab_{project_name}.md` e.g. `M04_lab_uart_polling.md`

---

## Lab: {Project Name}
**Module:** {N} — {Module Name}
**Date:** `YYYY-MM-DD`
**Board / Tools:** {e.g. STM32F446 Nucleo, Godbolt arm-none-eabi-gcc 12.2}

---

### Objective
> One sentence: what am I trying to build or prove?

```
[Write here]
```

---

### Hypothesis
> Before writing any code: what do you expect to happen?
> Being wrong is fine — that's the point.

```
[Write here]
```

---

### Setup
> Minimal description of configuration: board, clock speed, peripheral config, relevant flags.

```
[e.g. USART2, PA2/PA3, 84MHz PCLK1, 115200 baud, no HAL]
```

---

### Key Code Written
> Only the parts that matter — the non-obvious decisions.

```c
// Decision: why did you do it this way?
[code snippet]
```

---

### Observations
> What you actually saw — measurements, serial output, assembly output, logic analyser trace.
> Be specific. "It worked" is useless. "LDRB at 0x08000234, single cycle" is useful.

| What I observed | Expected? | Notes |
|---|---|---|
| [observation 1] | Y / N | [detail] |
| [observation 2] | Y / N | [detail] |

---

### What Broke (and Why)
> Every bug encountered during this lab. This section is mandatory — if nothing broke, you didn't push hard enough.

**Bug 1:**
- *Symptom:* `[what you saw]`
- *Root cause:* `[what was actually wrong]`
- *Fix:* `[what you changed]`
- *Why I'll remember this:* `[the insight]`

---

### Conclusion
> Did the result match your hypothesis? What does this prove?

```
[Write here]
```

---

### The One Thing I'll Always Remember From This Lab
> Force yourself to write one sentence. This is your future self's revision anchor.

```
[Write here]
```

---

### Photo / Screenshot
> Attach: logic analyser screenshot, Godbolt assembly output, oscilloscope trace.
> Even a phone photo of the breadboard is useful.

`[attach or link]`

---
---

# TEMPLATE 3 — QUICK REVISION CARD
> Fill this AFTER completing a module. This is your primary revision tool.
> Should take < 5 minutes to read during spaced review.
> File naming: `M{n}_revision_card.md`

---

## M{N} Revision Card — {Module Name}

**Completed:** `YYYY-MM-DD`
**Spaced reviews:** [ ] Day 3  [ ] Day 7  [ ] Day 21  [ ] Day 60

---

### The Concept (1–2 sentences)
```
[Your Feynman summary from the concept note]
```

---

### The Key Rule
> The one thing that, if forgotten, causes a bug.

```
[e.g. "volatile prevents caching but does NOT prevent reordering or provide atomicity"]
```

---

### The Trap
> The mistake you made or almost made during the lab.

```
[e.g. "Forgetting __attribute__((used)) — --gc-sections silently deletes the registration"]
```

---

### Quick-Recall Questions
> Cover the answers and try to answer from memory. Tick when you can answer fluently.

- [ ] Q: {question}
      A: {answer}

- [ ] Q: {question}
      A: {answer}

- [ ] Q: {question}
      A: {answer}

---

### The Code Pattern (from memory — don't paste)
```c
/* [write the key pattern without looking] */
```

---

### Connected To
> Module numbers only — follow the link if you need the full concept.

```
→ M{n}  ← M{n}  ↔ M{n}
```

---

### Still Fuzzy
> Anything not fully clear yet. Revisit on next review.

```
[or "nothing — fully clear"]
```

---

#### Example: Completed Revision Card for Module 1

## M01 Revision Card — C Correctness at the Edges

**Completed:** 2024-03-01
**Spaced reviews:** [x] Day 3  [x] Day 7  [ ] Day 21  [ ] Day 60

### The Concept
The C standard defines three categories: defined, implementation-defined, and undefined behaviour.
Compilers treat UB as a correctness contract — they assume it never happens and optimise accordingly,
which can silently delete safety-critical code.

### The Key Rule
UB is not "anything can happen at runtime" — the compiler uses it as a licence to optimise
AT COMPILE TIME. A null-check after a dereference can be deleted because "if UB doesn't happen,
the pointer was never null."

### The Trap
Assuming -O0 "safe" behaviour is how your code will behave in production at -O2.
The safety-check deletion only appears under optimisation. Test at production flags always.

### Quick-Recall Questions
- [x] Q: What does the compiler assume about undefined behaviour?
       A: That it never occurs — allowing optimisations that delete code guarding against it.

- [x] Q: Why does `uint32_t *p = (uint32_t *)&f` violate strict aliasing?
       A: float and uint32_t are incompatible types — accessing same memory through both is UB.
          Correct fix: memcpy.

- [ ] Q: Which GCC flag disables strict aliasing optimisation?
       A: -fno-strict-aliasing

### The Code Pattern
```c
// Safe type-punning — the ONLY correct way
float f = 3.14f;
uint32_t bits;
memcpy(&bits, &f, sizeof(bits));  // compiler knows this means "copy bytes"
```

### Connected To
→ M06 (volatile also doesn't prevent UB-based optimisations)
← M02 (compiler flags that expose/suppress UB-related optimisations)

### Still Fuzzy
What exactly qualifies as a "constant expression" in §6.6 — revisit in M16.

---
---

# TEMPLATE 4 — TRAP & BUG JOURNAL
> One running file for the entire curriculum. Add an entry every time something breaks.
> This is your most valuable long-term reference — production bugs are always in here.
> File naming: `trap_journal.md`

---

# Trap & Bug Journal

---

## Entry Format

---

### TRAP-{NNN} | M{module} | {date} | {short title}
> e.g. TRAP-001 | M03 | 2024-03-05 | .data copy — wrong LMA symbol name

**Context:**
```
[What were you trying to do?]
```

**Symptom:**
```
[What did you observe? Be specific — register value, output, crash address.]
```

**What I assumed:**
```
[The mental model that was wrong]
```

**Root cause:**
```
[What was actually happening]
```

**Fix:**
```c
// [The corrected code or config]
```

**The rule I now carry:**
```
[One sentence that encodes the lesson permanently]
```

**Likely to recur in:** Module(s) `{n, n}`

---

## Example Entries

---

### TRAP-001 | M03 | 2024-03-05 | Global variable garbage at boot

**Context:**
Writing startup.c from scratch. Blink LED worked but global `uint32_t counter = 100`
read as 0 at runtime.

**Symptom:**
counter == 0 in debugger despite initialiser. .bss zeroing was running fine.

**What I assumed:**
Linker puts initialised globals in flash and they're just... there at runtime.

**Root cause:**
.data section LMA (load address in flash) was not correctly set in linker script.
AT(__data_load_start) was wrong symbol name — used __data_lma by mistake.
Copy loop was copying from address 0x00000000 (wrong) → filled counter with flash content at address 0.

**Fix:**
```ld
.data : AT(__data_load) {   /* must match exactly what startup.c uses */
    __data_start = .;
    *(.data*)
    __data_end = .;
} > RAM
__data_load = LOADADDR(.data);
```

**The rule I now carry:**
The symbol name used in the linker script AT() and the symbol extern'd in startup.c must match
exactly — linker will not warn you if they don't, it just produces address 0.

**Likely to recur in:** M13 (custom section placement)

---

### TRAP-002 | M04 | 2024-03-12 | SPI reads all 0xFF

**Context:**
BME280 chip ID register (0xD0) should return 0x60. Returning 0xFF.

**Symptom:**
All SPI reads return 0xFF. Write seems to succeed (no fault).

**What I assumed:**
CPOL=0, CPHA=0 is SPI mode 0 — seemed the natural default.

**Root cause:**
BME280 requires SPI mode 0 (CPOL=0, CPHA=0) but STM32 SPI was configured CPOL=1 by
mistake (CR1 CPOL bit left at reset value for that peripheral). MISO line stays high
when clock polarity is wrong → 0xFF.

**Fix:**
```c
SPI1->CR1 &= ~(SPI_CR1_CPOL | SPI_CR1_CPHA);  // Mode 0: CPOL=0, CPHA=0
```

**The rule I now carry:**
First thing to verify with any new SPI device: read the chip ID register.
If it returns 0xFF, SPI mode (CPOL/CPHA) is wrong. If it returns 0x00, CS line isn't working.

**Likely to recur in:** Any new SPI sensor bringup.

---
---

# TEMPLATE 5 — WEEKLY REFLECTION
> Fill every Sunday evening. Takes 10 minutes. Keeps momentum honest.
> File naming: `weekly_reflection.md` (running file, append each week)

---

# Weekly Reflections

---

## Week {N} — {date range}
**Modules worked on:** M{n}, M{n}
**Total hours logged:** {n} hrs (target: 14 hrs)

---

### What I covered
> 2–3 sentences. Not a list of tasks — what knowledge do you now have that you didn't Monday?

```
[Write here]
```

---

### The moment it clicked
> One specific moment, experiment, or observation where something became clear.
> If there was no such moment this week, that's important data — write why.

```
[Write here]
```

---

### What's still unclear
> Be honest. Unresolved confusion left unacknowledged compounds.

```
[Write here]
```

---

### Traps logged this week
> List TRAP IDs added to the trap journal.

- TRAP-{NNN}: {one line summary}

---

### Revision cards due this week
> Check your spaced review schedule.

- [ ] M{n} — Day {n} review
- [ ] M{n} — Day {n} review

---

### Pace check
> Are you on track? Curriculum estimates are at 2h/day = 14h/week.

| | Target days | Actual days | Delta |
|---|---|---|---|
| This week | {n} | {n} | {+/-n} |
| Cumulative | {n} | {n} | {+/-n} |

---

### One thing to do differently next week
```
[Write here — specific, not generic]
```

---
---

# QUICK REFERENCE — NOTE-TAKING RULES FOR THIS CURRICULUM

1. **Write the hypothesis BEFORE the lab** — being wrong is the point
2. **Document the bug, not just the fix** — the fix without the bug is useless in 6 months
3. **Feynman summary without looking** — if you can't, you need more time with the material
4. **Every concept note must have "when to use" and "when NOT to use"** — otherwise it's just a definition
5. **Spaced review is non-negotiable** — Day 3 / Day 7 / Day 21 / Day 60 for each revision card
6. **One trap journal entry per significant failure** — minimum 1 per lab
7. **Connections section in every concept note** — isolated knowledge doesn't transfer
8. **Write in your own words always** — if you can copy from the book, the book is better than your notes
