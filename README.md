# kineos

A minimal markup for tracing thought as motion.

---

## Overview

**kineos** is a lightweight ASCII markup designed to record thinking in real time.

It does not aim to structure ideas.
It captures the *movement of thought itself* — including jumps, returns, and incomplete reasoning.

---

## Core Idea

Thinking is not linear.

It consists of:

* diving deeper
* abstracting upward
* jumping sideways
* returning to earlier points

kineos represents these as simple directional triggers.

---

## Syntax

### Directions (movement)

```
v  descend (why, cause, grounding)
^  ascend (abstraction, summary)
>  lateral (analogy, mapping, association)
<  return (asynchronous backfill)
```

Directions act as **modes**.
Once set, they persist until changed.

---

### Roles (function)

```
?  question
!  answer / insight / conclusion
=  fact / given / external input
```

---

## Example

```
v
? Why is revenue not growing
! Awareness is low

? Why is awareness low
! Not enough advertising

^
! It's an acquisition problem

>
? What are competitors doing
! Using social media

v
? Why social media
! Because it spreads

<
! Budget is insufficient
```

---

## Inline Form (optional)

For speed, direction and role can be combined:

```
v? Why is revenue not growing
```

Use only when readability is preserved.

---

## Characteristics

* **Non-linear**: supports branching and returns
* **Asynchronous**: answers can appear later (`<`)
* **Low overhead**: minimal symbols, no references
* **Cognitive sync**: writing matches thinking speed

---

## What it avoids

* explicit references (no pointers or IDs)
* strict structure
* forced ordering of question → answer
* heavy syntax

Ambiguity is intentional.

---

## File Extension

```
.kns
```

A compressed, symbolic derivative of *kineos*.

---

## Philosophy

kineos prioritizes:

> writing at the speed of thought

over:

> perfectly reconstructing thought

It is not a map.
It is a trace.
