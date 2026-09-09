# Apex Phase 0 — Java Foundation: detailed delivery plan

**Source:** `apex-mastery-roadmap.md > Phase 0`
**Sprint:** 01 (7–20 Sep 2026) · **Budget:** 36 hours
**Position in sprint:** largest of four features. The other 36 h go to DevOps Phase 0 (18 h),
Apex Phase 1 (9 h) and Sharing Phase 0 (9 h).

---

## A note on the 36 hours before you start

The source roadmap lists three practice items: 30–40 LeetCode problems, the Exercism OOP and
collections track, and a console app. **All three will not fit in 36 hours** alongside the
study time — 40 problems in the leftover 8 hours is 12 minutes each, which is not a realistic
pace for someone writing their first Java in years.

How I've allocated it:

| | Hours |
|---|---|
| Study and guided coding | 22 |
| Drills (20 LeetCode problems, 6 Exercism exercises) | 9 |
| Capstone console app | 5 |
| **Total** | **36** |

The remaining 20 LeetCode problems become a **daily 30-minute warm-up during Sprints 2–3**,
which is better practice anyway — spaced repetition beats a single block, and by then you'll be
writing Apex and can compare the two directly.

If you finish early, pull problems forward. If you're behind at the end of Day 5, cut LeetCode
count before cutting the capstone — the capstone is what proves the Checkpoint.

---

## The single most important framing

You are not learning Java to write Java. You are learning it because **Apex's syntax and object
model were modelled on it**, and every hour here pays off for the next 30 sprints.

That changes what "good enough" means. You do not need idiomatic modern Java. You need the
subset that maps to Apex, learned well enough to write it without reference. Everything in the
"deliberately excluded" list below is not laziness — those features genuinely do not exist in
Apex, and learning them now means learning habits you will have to break in Sprint 6.

**Excluded on purpose:** threads, lambdas, streams, `Optional`, file I/O, reflection, custom
annotations, JVM internals, Maven/Gradle, `StringBuilder`, records, sealed classes, modules,
Spring. If a tutorial reaches for these, skip that section.

The one exception worth knowing about: `StringBuilder` is excluded because Apex has none, but
you should understand *why* string concatenation in a loop is expensive, because the same
performance reasoning applies in Apex — you just solve it with `List<String>` + `String.join`.

---

# Day 1 — Setup and core syntax
**7 hours** · Story: *Study — Java & OOP foundation for Apex*

## Block 1.1 — Environment (1 h)

```bash
brew install openjdk@21
brew install --cask intellij-idea-ce
```

IntelliJ Community Edition, not Eclipse or VS Code. Its inspections and refactoring tools teach
you things while you work, and its debugger is the best of the three.

Create a project `java-foundation`, package `com.gaurav.foundation`. Write and run a Hello
World to confirm the toolchain works.

**Learn the debugger today, not later.** Set a breakpoint, step over, step into, inspect
variables, evaluate an expression. You will use this constantly, and Apex's debugging story is
considerably worse — appreciate this while you have it.

## Block 1.2 — Core syntax (3 h)

- Primitive types (`int`, `long`, `double`, `boolean`, `char`) vs reference types
- `String` as a reference type, and `==` vs `.equals()`
- Type casting, implicit widening, explicit narrowing
- Operators, precedence, integer division, modulo
- `if`/`else`, `switch` (both classic and arrow form)
- `for`, enhanced `for`, `while`, `do-while`, `break`, `continue`
- Arrays: declaration, initialisation, iteration, `array.length`
- Methods: signature, parameters, return types, `void`
- **Method overloading** and how the compiler resolves it
- `static` vs instance methods — first exposure, revisited Day 2

## Block 1.3 — Guided coding (2 h)

Write these from scratch, no copy-paste:

1. FizzBuzz, then refactor to return a `String` rather than printing
2. A method overloaded four ways: `area(int)`, `area(int, int)`, `area(double)`, `area(double, double)`
3. Array statistics: min, max, mean, and a second-largest that handles duplicates
4. A number-guessing loop reading from `Scanner`
5. A method that reverses an array in place

## Block 1.4 — Apex-forward notes (1 h)

Write these into your notes file — you will refer back to them in Sprint 6:

| Java | Apex | Consequence |
|---|---|---|
| `int` primitive, cannot be null | `Integer` only, always nullable | Every numeric needs a null check in Apex |
| Case-sensitive identifiers | **Case-insensitive** | `myVar` and `MYVAR` collide in Apex |
| `==` on Strings compares references | `==` compares value, case-insensitively | The Java habit is wrong in Apex |
| `switch` on many types | `switch on` with `when` blocks, no fall-through | Different syntax, learn Apex's separately |
| `double` for decimals | `Decimal` for money, `Double` unsafe | Learn `BigDecimal` reasoning now |

### Checkpoint
You can write a class with several overloaded methods, iterate an array four different ways,
and explain why `==` on two equal Strings can return `false`.

---

# Day 2 — Object-oriented fundamentals
**7 hours** · Story: *Study — Java & OOP foundation for Apex*

## Block 2.1 — Classes and objects (3 h)

- Class declaration, fields, methods
- Constructors, constructor overloading, `this()` chaining
- `this` keyword
- Access modifiers: `private`, `protected`, `public`, package-private
- Encapsulation: private fields, public getters/setters, and when a setter is a mistake
- **Static vs instance**: static fields, static methods, static initialisation blocks
- Instance initialisation blocks
- Constants: `static final`
- `toString()` override
- Inner classes: static nested, inner (non-static), and why Apex allows only one level

## Block 2.2 — Guided coding (2.5 h)

Build a `BankAccount` class:
- Private `balance`, `accountNumber`, `holderName`
- Three overloaded constructors chained with `this()`
- `deposit`, `withdraw`, `getBalance`
- A `static int accountCount` incremented in the constructor
- A `static final double MINIMUM_BALANCE`
- `toString()` override
- A static nested class `TransactionRecord`

Then: instantiate five accounts, print the static count, and confirm you understand why it is
shared rather than per-instance.

## Block 2.3 — Exercism (1.5 h)

Complete on the Java track:
- **Bob** — conditionals and string handling
- **High Scores** — a class holding a list, with methods over it

Use the mentored mode if available; the feedback is worth the wait.

## Apex-forward notes

| Java | Apex |
|---|---|
| Static lives for the JVM's lifetime | Static lives for the **transaction** — think request-scoped, not global |
| Unlimited nested classes | One level of inner classes only |
| `public` = visible everywhere | `public` = within namespace; `global` = outside it |
| Static blocks run on class load | Apex has them too, same syntax |

The static-lifetime difference is the one that produces real Apex bugs. Java statics feel like
process globals; Apex statics are closer to a per-request context object. Write that down.

### Checkpoint
You can write a class with private state, chained constructors, static counters and a
`toString()` override, and explain when static is appropriate versus instance.

---

# Day 3 — Inheritance, interfaces, polymorphism
**7 hours** · Story: *Study — Java & OOP foundation for Apex*

This is the highest-value day in the phase. Apex's object model is almost identical here.

## Block 3.1 — Inheritance and abstraction (3 h)

- `extends`, single inheritance, the `Object` root
- `super` for constructors and method calls
- Method overriding, `@Override`, and how it differs from overloading
- `abstract` classes and `abstract` methods
- When abstract class beats interface, and vice versa
- `final` classes and methods
- Polymorphism: reference type vs object type, dynamic dispatch
- `instanceof` and casting down the hierarchy
- Composition over inheritance — and why you should reach for it first

## Block 3.2 — Interfaces (2 h)

- `interface` declaration, implementing, multiple implementation
- Interfaces as contracts
- Programming to an interface: `List<String> x = new ArrayList<>();`
- Why this matters for testability — this is the seed of the mocking you'll do in Sprint 11

Skip default methods and static interface methods entirely. Apex has neither.

## Block 3.3 — Guided coding (2 h)

Build a shape hierarchy:
- `abstract class Shape` with abstract `area()` and `perimeter()`, concrete `describe()`
- `Circle`, `Rectangle`, `Triangle` extending it
- `interface Drawable` with `draw()`, implemented by all three
- `interface Resizable` with `resize(double)`, implemented by only two
- A `List<Shape>` iterated polymorphically calling `area()`
- One method taking `Drawable` and one taking `Shape`, demonstrating the difference

Then answer in writing: why does `List<Shape>` calling `area()` invoke the right subclass
implementation? If you cannot explain dynamic dispatch, revisit before moving on.

## Apex-forward notes

**The single biggest Java-to-Apex trap:**

| Java | Apex |
|---|---|
| Methods are overridable by default | Methods are **final by default** |
| `final` to prevent overriding | `virtual` or `abstract` to *permit* overriding |

In Java you opt out of overriding. In Apex you opt in. Forgetting `virtual` is the most common
compile error for Java developers writing their first Apex class.

Also: interface default methods do not exist in Apex, and you cannot author generic classes —
you can only consume the built-in generic collections.

### Checkpoint
You can design a three-class hierarchy with an abstract base and two interfaces, explain
dynamic dispatch, and articulate when you would choose composition instead.

---

# Day 4 — Collections
**8 hours** · Story: *Build — Java & OOP foundation for Apex*

The most directly transferable day. Apex's `List`, `Set` and `Map` are near one-to-one with
Java's, and this material is what makes Apex bulkification obvious later.

## Block 4.1 — The three collection types (2.5 h)

- `List` interface, `ArrayList` implementation — ordered, indexed, duplicates allowed
- `Set` interface, `HashSet` — unordered, unique
- `Map` interface, `HashMap` — key/value, unique keys
- Core methods: `add`, `addAll`, `get`, `put`, `remove`, `contains`, `containsKey`, `keySet`, `values`, `entrySet`, `size`, `isEmpty`, `clear`
- Iterating each: enhanced for, `entrySet()` for maps
- Generics as a consumer: `List<String>`, `Map<String, Integer>`
- **Nested collections**: `Map<String, List<String>>` — build one by hand

## Block 4.2 — equals() and hashCode() (2 h)

This deserves its own block. It is on the Checkpoint and it is genuinely subtle.

- How `HashMap` works internally: hashing, buckets, collision resolution
- The `equals`/`hashCode` contract
- What breaks when you override one but not the other
- Writing both correctly for a value class
- Why mutable fields in a hash key are dangerous

**Do this experiment yourself, don't just read about it:**

1. Write a `Person` class with `name` and `age`, no overrides
2. Add two `Person` objects with identical values to a `HashSet` — observe size is 2
3. Override `equals()` only — add both again, observe size is *still* 2
4. Override `hashCode()` as well — observe size is now 1
5. Explain in writing why step 3 failed

That experiment is the Checkpoint item. Do not skip it.

## Block 4.3 — Ordering and iteration (1.5 h)

- `Comparable<T>` and `compareTo()` — natural ordering
- `Comparator<T>` and `compare()` — external ordering
- `Collections.sort()` with and without a comparator
- Sorting by multiple fields
- `Iterator<T>`: `hasNext()`, `next()`, `remove()`
- `Iterable<T>` and what makes a class usable in an enhanced for loop
- `ConcurrentModificationException` — cause it deliberately, then fix it with `Iterator.remove()`

## Block 4.4 — The grouping drill (2 h)

This is the skill the Checkpoint names, and the single most useful pattern in Apex.

Write, without reference:

```java
// Given a List<Employee>, produce a Map<String, List<Employee>> keyed by department
```

Then do four more:
- Group words by first letter
- Group orders by customer ID
- Group `Map<String, List<String>>` of anagrams (this is LeetCode 49)
- Count occurrences into a `Map<String, Integer>`

Then the transformation that matters most for Apex: take a nested-loop routine (for each A, loop
all B to find matches — O(n×m)) and rewrite it as one Map-build pass plus one lookup pass
(O(n+m)). Do this three times with different data.

**In Java this is a performance nicety. In Apex it is the difference between working code and a
governor limit failure.** Everything in Apex Phase 3 assumes this reflex.

### Checkpoint
You write `Map<String, List<T>>` grouping from memory, sort with a custom `Comparator`, and can
explain why overriding `equals()` without `hashCode()` breaks a `HashSet`.

---

# Day 5 — Exceptions, strings, dates, recursion
**7 hours** · Story: *Study/Build — Java & OOP foundation for Apex*

## Block 5.1 — Exception handling (2 h)

- The exception hierarchy: `Throwable` → `Error` / `Exception` → `RuntimeException`
- Checked vs unchecked — and note that **Apex has no checked exceptions**
- `try` / `catch` / `finally`, multi-catch
- Custom exceptions extending `Exception`
- `throw` vs `throws`
- Try-with-resources — know it exists, skip it, Apex has no equivalent
- Common runtime exceptions: `NullPointerException`, `IndexOutOfBoundsException`, `ClassCastException`, `NumberFormatException`

**Apex note:** custom exceptions in Apex must extend `Exception` and the class name must end in
`Exception`. And `LimitException` cannot be caught at all — the closest Java analogue is
`OutOfMemoryError`, but it is stricter still.

## Block 5.2 — Strings and regex (2 h)

- `String` immutability and what that implies
- Methods: `length`, `charAt`, `substring`, `indexOf`, `contains`, `startsWith`, `endsWith`, `replace`, `split`, `trim`, `strip`, `toUpperCase`, `toLowerCase`, `equalsIgnoreCase`, `isEmpty`, `isBlank`, `join`, `format`
- `String.valueOf` and parsing with `Integer.parseInt`
- Concatenation in a loop and why it is O(n²) — understand the reasoning, skip `StringBuilder`
- `Pattern` and `Matcher`: `compile`, `matcher`, `matches`, `find`, `group`
- Common patterns: email validation, extracting numbers, named groups

**Apex note:** Apex's `String` methods mirror Java's almost exactly, and `Pattern`/`Matcher` are
the same two classes. This is the highest-transfer material in the phase.

## Block 5.3 — Date and time (1.5 h)

Deliberately learn the **old** API — `java.util.Date` and `Calendar` — not `java.time`.

- `Date`, `Calendar`, `SimpleDateFormat`
- Adding and subtracting days, months
- Comparing dates
- Timezone handling and why it causes bugs
- Formatting and parsing

This feels wrong as modern Java, and it is. But Apex's `Date`, `Datetime` and `Time` are much
closer to the old API than to `java.time`, so the older mental model transfers better.

## Block 5.4 — Recursion and Big-O (1.5 h)

- Recursion: base case, recursive case, call stack
- Factorial, Fibonacci, sum of a list, binary search
- `StackOverflowError` — cause it deliberately
- When recursion is clearer than iteration, and when it isn't
- Big-O notation: O(1), O(log n), O(n), O(n log n), O(n²)
- Cost of common operations: array index vs list search vs map lookup
- Why nested loops are O(n²) and why a map lookup replaces the inner loop

**Apex note:** recursion matters in Apex specifically for trigger recursion control. Big-O
matters because a nested loop over two 200-record collections with a query inside is a
governor limit failure, not just slow code.

### Checkpoint
You can write a custom exception hierarchy, extract data with a regex, do date arithmetic, and
state the Big-O of a nested loop versus a map-based rewrite.

---

# Capstone — Inventory Management console app
**5 hours** · Story: *Build — Java & OOP foundation for Apex*

The Checkpoint deliverable. Everything from Days 2–4 in one artifact.

## Requirements

**Class hierarchy**
- `abstract class Product` — `id`, `name`, `price` (use `BigDecimal`), `quantity`; abstract `getCategory()` and `calculateStorageCost()`; concrete `toString()`
- `class PerishableProduct extends Product` — adds `expiryDate`, storage cost varies by days to expiry
- `class ElectronicProduct extends Product` — adds `warrantyMonths`, flat storage cost

**Interfaces**
- `interface Discountable` — `applyDiscount(double percent)`, implemented by both subclasses
- `interface Reportable` — `generateReport()`, implemented by the inventory class only

**Collections**
- `Map<String, List<Product>>` grouping products by category
- `Set<String>` of unique supplier names
- `List<Product>` as the main store

**Ordering**
- `Product implements Comparable<Product>` — natural order by name
- Three separate `Comparator` implementations: by price descending, by quantity ascending, by name then price

**Correctness**
- `equals()` and `hashCode()` on `Product`, keyed on `id`
- Prove it: add two `Product` objects with the same id to a `HashSet`, assert size 1

**Exceptions**
- `class InsufficientStockException extends Exception`
- `class ProductNotFoundException extends Exception`
- Thrown and handled meaningfully, not swallowed

**Operations**
- Add, remove, update quantity
- Search by name (regex-based partial match)
- Group by category and print
- Sort by each comparator and print
- Report total inventory value and per-category breakdown
- Flag perishables expiring within 30 days (date arithmetic)

**Console menu** — a `Scanner` loop driving all of the above.

## Definition of Done

- Compiles and runs with no exceptions on the happy path
- All three comparators demonstrably produce different orderings
- The `HashSet` deduplication is proven by an assertion or printed size
- Committed to your learning repo with a README explaining the design
- You can walk through any class and explain why it is structured that way

This artifact goes in your GitHub learning repo. It is not portfolio-grade — the Sprint 12
capstone is — but it is evidence of the Checkpoint, and the repo history matters at G2.

---

# Drills — 9 hours, distributed

## LeetCode — 20 problems in-phase

Constraint: **use only `ArrayList`, `HashSet`, `HashMap`**. No streams, no clever library calls.
The point is collection fluency, not puzzle-solving.

**Warm-up (Day 1–2, ~5)**
1. Two Sum (1)
2. Contains Duplicate (217)
3. Valid Anagram (242)
4. Jewels and Stones (771)
5. Number of Good Pairs (1512)

**Map-heavy (Day 3–4, ~8)**
6. Majority Element (169)
7. First Unique Character in a String (387)
8. Intersection of Two Arrays (349)
9. Word Pattern (290)
10. Isomorphic Strings (205)
11. Ransom Note (383)
12. Subdomain Visit Count (811)
13. **Group Anagrams (49)** — the `Map<String, List<String>>` problem. If you do one, do this.

**Logic and recursion (Day 5, ~7)**
14. Valid Parentheses (20)
15. Roman to Integer (13)
16. Move Zeroes (283)
17. Merge Sorted Array (88)
18. Best Time to Buy and Sell Stock (121)
19. Fibonacci Number (509) — recursive, then iterative, compare
20. Climbing Stairs (70)

**Deferred to Sprints 2–3 as 30-min daily warm-up**
Missing Number (268), Find All Numbers Disappeared (448), Happy Number (202), Single Number
(136), Contains Duplicate II (219), Longest Common Prefix (14), Length of Last Word (58),
Remove Duplicates from Sorted Array (26), Plus One (66), Reverse String (344), Power of Two
(231), Unique Email Addresses (929), How Many Numbers Are Smaller (1365), Sort the People
(2418), Distribute Candies (575), Design HashMap (706), Two Sum II (167), Keyboard Row (500),
Intersection of Two Arrays II (350), Valid Palindrome (125).

## Exercism — 6 exercises

Java track, in this order:
1. **Bob** — conditionals, strings
2. **High Scores** — class holding a list
3. **Word Count** — `Map<String, Integer>`
4. **Grade School** — `Map<Integer, List<String>>`, the grouping pattern again
5. **Clock** — the `equals`/`hashCode` exercise, directly on the Checkpoint
6. **Matching Brackets** — stack logic using `ArrayList`

---

# Resources

**Primary reference** — *Head First Java*, 3rd edition. Chapters 1–11 and 13. Skip the
lambdas, streams and concurrency chapters entirely.

**Video** — Java Brains on YouTube: the *Java Basics* and *Object Oriented* playlists. His
collections material is the right depth. Telusko's Java series if you prefer faster pacing.

**Lookup** — Baeldung for anything specific; the official Oracle Java Tutorials for the
collections framework. Avoid W3Schools, it is too shallow for the OOP material.

**Do not use** — anything titled "Modern Java", "Java 21 Features", or "Functional Java". They
teach exactly the excluded list.

---

# Common failure modes in this phase

1. **Learning modern idiomatic Java.** Streams and lambdas are excellent Java and useless here. Every hour spent on them is an hour you'll spend unlearning in Sprint 6.
2. **Reading instead of writing.** The Checkpoint says "without reference." Reading about `equals`/`hashCode` does not produce that. The experiment does.
3. **Copy-pasting the guided coding.** Type everything. The muscle memory is the point.
4. **Skipping the `equals`/`hashCode` experiment** because it seems academic. It is on the Checkpoint and it explains an entire class of Apex Set and Map bugs.
5. **Treating the capstone as optional** when time gets short. Cut LeetCode instead — the capstone is the Checkpoint evidence.
6. **Not writing the Apex-forward notes.** The value of this phase is partly the deltas. You will want them in Sprint 6.

---

# End-of-feature verification

Before marking the Feature done in Azure DevOps, do this cold, no reference, in a blank file:

1. Define an interface with two methods
2. Implement it in two classes, one extending an abstract base
3. Create ten instances, store them in a `Map<String, List<T>>` grouped by a property
4. Sort one of the lists with a custom `Comparator` on two fields
5. Add two equal-by-value instances to a `HashSet` and get size 1
6. Write, in prose, why step 5 requires both `equals()` and `hashCode()`

If any step needs a lookup, that topic is not done. Log it as a gap item and re-drill it before
moving to Apex Phase 1.
