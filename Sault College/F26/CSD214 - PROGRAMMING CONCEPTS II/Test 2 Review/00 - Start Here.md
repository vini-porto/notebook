---
tags: [csd214, test2, review]
---

# CSD214 Test 2 Review: Start Here

> [!info] What this folder is
> Short, plain-English review notes for **Test 2** (week 15, 36 questions, 150 points). They contain **only the content after Test 1**: Lectures 05–09 and Labs 4–6. Everything comes from the professor's lecture and lab files.

## How to use these notes
1. Read the notes **in order**. Each lecture builds on the one before. The whole course follows a single story: *"Where do the bookstore's products live, and who is allowed to touch them?"*
2. After each lecture note, read its **lab note**. The labs are where the ideas turn into real code.
3. Use [[99 - Memorize Sheet]] the day before the test.
4. In each note, the boxes marked **🎯 Exam traps** list the wrong answers the test likes to use.

| # | Note | Lecture | Lab |
|---|---|---|---|
| 1 | [[01 - Repository Pattern]] | 05 | [[Lab 4 - Repositories and JDBC]] (Parts 1–3) |
| 2 | [[02 - JDBC]] | 06 | [[Lab 4 - Repositories and JDBC]] (Parts 4–6) |
| 3 | [[03 - JPA and Hibernate]] | 07 | [[Lab 5 - JPA and Hibernate]] |
| 4 | [[04 - Spring Boot and Spring MVC]] | 08 | [[Lab 6 - Spring MVC Web App]] (Part 2) |
| 5 | [[05 - Web Security]] | 09 | [[Lab 6 - Spring MVC Web App]] (Part 1) |
| ★ | [[99 - Memorize Sheet]] | all | all |

## The story in one picture

```mermaid
flowchart LR
  A["Lab 3<br>products in a List<br>(lost on quit)"] --> B["Lecture 05<br>hide storage behind<br>ProductRepository"]
  B --> C["Lecture 06 / Lab 4<br>JDBC: write the SQL<br>by hand"]
  C --> D["Lecture 07 / Lab 5<br>JPA: annotations,<br>Hibernate writes SQL"]
  D --> E["Lecture 08 / Lab 6<br>Spring writes the repo,<br>wires objects, web pages"]
  E --> F["Lecture 09 / Lab 6<br>who you are and<br>what you may do"]
```

Each step **removes code you had to write by hand**, but the **ideas stay the same**:
- the interface stays;
- "change it, then save it" stays;
- transactions stay.

## What Test 1 taught us about how the professor writes questions

> [!important] Test 1 did NOT ask you to repeat slides
> Test 1 used **new stories** that never appeared in class (a gym app, a theatre, a game-rental shop, a playlist, a temperature sensor) to check whether you **understand the mechanism** behind each idea. None of those examples were in the lectures. The concepts were.

What actually came up on Test 1, compared with what was taught:

| Taught (Lectures 01–04 + Labs 1–3) | How it appeared on Test 1 |
|---|---|
| Passing references, constructors, `super()` | "This code prints X. **Why?**" with 6–10 lines of code |
| Records, `equals`/`hashCode` (Labs 1–2) | "A developer converts the class to a record. **Why does that break** the rule?" |
| Sealed classes + `switch` (Lab 3) | "This switch has no default, yet it compiles. **Why?**" |
| CRC, analysis is iterative | True/False with an absolute word: "the model should be treated as **final**" → **False** |
| SOLID | Matching: "Match each situation to the SOLID principle" |
| UML relationships | Matching: code fragment → association / composition / ... |
| Collections | "Which collection type expresses that best?" from a short requirement |
| Testing | "Which features make this class **hard to unit test**? Select all" and "Which bug would this test **miss**?" |

### Question types (Test 2 will have the same structure)
- **About 24 multiple choice** with 4 options, mostly **"why?"** or **"what happens?"** about a short code snippet.
- **5 True/False**, often a confident absolute claim plus a "because…". A false mechanism makes it False.
- **3 "Select all that apply"**, scored per option. Judge **each option alone** as true or false.
- **4 matching**, in the form "Match each X to Y", with **the same number of answers as boxes**.

### How the wrong answers are built
The wrong options are **believable mechanisms that don't exist**. These are real distractors from Test 1:
- "Constructors are inherited"
- "The declared type decides which override runs"
- "The new ArrayList is garbage-collected as soon as it is created"
- "Records compare only their first component"

> [!tip] Rule that cost the most points on Test 1
> **An option is right only if *every* part of it is true.** Read to the end of the option. Be suspicious of: *always, never, every, final, automatically, the compiler/Spring/the browser does it for you.*

### What this means for Test 2
Expect questions like:
- "**Why** does this code lose the change?" (detached objects, a missing `save`)
- "**What is in the database** after this exception?" (transactions)
- "**Why** doesn't the app start?" (Flyway checksum, a missing column, rule order)
- "**Why** didn't `@PreAuthorize` stop Bob?" (IDOR)
- "**Which bug** would this test miss?" (contract tests, fakes, MockMvc has no browser)
- **Matching:** error message → cause, annotation → meaning, layer → job, cookie flag → effect

You don't need to memorize lab steps word for word. You need to know **what each piece does and why it is there**.
