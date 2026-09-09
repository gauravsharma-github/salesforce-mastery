# Apex Mastery Roadmap
### From fundamentals to architect-level Apex

**Suggested duration:** 24–28 weeks at 8–10 hours/week
**Assumed starting point:** experienced enterprise developer, comfortable with OOP concepts, some Salesforce exposure

---

## How to use this roadmap

Each phase lists:

- **Topics** — what to learn
- **Bridge** — the existing knowledge that maps onto it, and where the mapping breaks. Bridges are drawn from whichever discipline actually explains the concept best: Java, operating systems, database theory, networking, web development, distributed systems, or prior enterprise platforms (Siebel, Pega).
- **Practice** — what to actually build
- **Checkpoint** — how you know you can move on

Do not skip the Practice items. Apex is a language you learn by hitting governor limits, not by reading about them.

---

# PHASE 0 — Language Foundation (Java)
**Duration:** 3–4 weeks | **Skip if:** you can already write a `Map<String, List<CustomObject>>` grouping routine from memory

Java is the right vehicle here purely because Apex's syntax and object model were modelled on it. If you already have C# or strongly-typed OOP fluency, that substitutes fully — C# maps to Apex nearly as well as Java does.

## Topics
- Core syntax, control flow, method overloading
- Classes, constructors, static vs instance, inheritance, abstract classes, interfaces, polymorphism, inner classes
- Collections: `ArrayList`, `HashSet`, `HashMap`, nested collections, `Comparable`/`Comparator`, `Iterator`/`Iterable`, `equals()`/`hashCode()`
- Exception handling: try/catch/finally, custom exceptions, exception hierarchy
- String methods, `Pattern`/`Matcher` regex
- Date/time using the older `java.util.Date`/`Calendar` style
- Recursion and Big-O intuition

## Deliberately excluded
Threads, lambdas, streams, `Optional`, file I/O, reflection, custom annotations, JVM internals, Maven/Gradle, `StringBuilder`, records, modules, Spring. None of these exist in Apex.

## Practice
- 30–40 LeetCode Easy problems using **only** `HashMap`, `ArrayList`, `HashSet`
- Exercism Java track — the OOP and collections exercises
- One small console app: a library or inventory system with abstract base class, two subclasses, an interface, and a `Comparator`-based sort

## Checkpoint
You can, without reference: define an interface, implement it in two classes, store instances in a `Map<String, List<T>>`, sort a list with a custom comparator, and explain why overriding `equals()` without `hashCode()` breaks a `HashSet`.

---

# PHASE 1 — Platform Context Before Code
**Duration:** 1 week

You cannot write good Apex without understanding *why* Apex is restricted.

## Topics
- Multi-tenant architecture and why one org's code cannot starve another's
- Governor limits: the full table (SOQL queries, DML statements, CPU time, heap size, query rows, callouts, future calls)
- Execution context — what starts one, what shares limits, what resets them
- Apex compilation, versioning, and metadata deployment model
- The org as a database: standard objects, custom objects, fields, relationships (lookup vs master-detail), record types
- Where Apex sits relative to declarative tools (Flow, Validation Rules) and when *not* to write code

## Bridge

**Operating systems — the strongest analogue.** Governor limits are resource quotas, and the reasoning is identical to OS resource management:

| OS concept | Apex equivalent |
|---|---|
| Process resource limits (`ulimit`, cgroups) | Governor limits |
| CPU time slice / scheduler quantum | 10s sync / 60s async CPU limit |
| Per-process memory cap | Heap size limit (6MB sync / 12MB async) |
| Shared hosting / noisy neighbour problem | Multi-tenancy; why the limits exist at all |
| Process boundary | Execution context |
| `fork()` creating fresh resource accounting | `Test.startTest()` resetting limits; async jobs getting their own limits |

If you have ever tuned a container's memory limit or debugged an OOM-killed process, you already have the correct mental model. Apex simply enforces the quota at compile-and-run time and throws a fatal error rather than degrading.

**Database systems.** Salesforce is a metadata-driven RDBMS with a code layer on top. The org's data model is a schema; sObjects are tables; lookup and master-detail are foreign keys with differing cascade and rollup semantics.

**Prior platforms.** If you've worked in Siebel or Pega, the "declarative first, code only when necessary" doctrine is familiar. Salesforce enforces it more strictly than either.

**Java.** No useful bridge here. In Java you optimize for wall-clock time and memory; in Apex you optimize against **fixed quotas**. Code that runs in 40ms in Java can fail in Apex not because it is slow but because it issued 101 queries.

## Practice
- Sign up for a free Developer Edition org
- In Developer Console → Anonymous Apex, deliberately blow each limit: a loop with SOQL inside it, a loop with DML inside it, a runaway CPU loop. Read every error message carefully.
- Print `Limits.getQueries()`, `Limits.getDmlStatements()`, `Limits.getCpuTime()` at several points in a script

## Checkpoint
You can recite the SOQL-101 and DML-151 limits and explain what a "transaction" means in Salesforce.

---

# PHASE 2 — Apex Language Core
**Duration:** 2 weeks

## Topics
- Primitive data types: `Integer`, `Long`, `Decimal`, `Double`, `String`, `Boolean`, `Date`, `Datetime`, `Time`, `Blob`, `ID`
- `Decimal` vs `Double` and why currency work must use `Decimal` (scale, rounding modes)
- sObject types and generic `SObject`
- Variables, casting, `instanceof`
- Control flow: if/else, `switch on`, for, for-each, while, do-while
- Case insensitivity of Apex — a genuine trap
- Null handling; everything is nullable, including `Integer`
- Safe navigation operator `?.`
- String methods, `String.format`, `String.join`, `String.escapeSingleQuotes`
- Regex via `Pattern`/`Matcher`
- Date/Datetime arithmetic, timezone behaviour
- Enums and their limitations

## Bridge

**Computer architecture / numeric representation.** The `Decimal` vs `Double` distinction is not an Apex quirk — it is IEEE 754 binary floating point versus fixed-point decimal. If you understand why `0.1 + 0.2 != 0.3` in binary floating point, you understand why financial code must never use `Double`. This is the same reason SQL has `DECIMAL`/`NUMERIC` and why COBOL packed decimal exists.

**Databases.** `Decimal` maps to SQL `NUMBER(p,s)`; scale and precision behave the same way. Apex's universal nullability matches SQL's — in a database every column is nullable unless constrained, and three-valued logic applies. Apex inherits that database mindset rather than Java's primitive/object split.

**Web development.** The safe navigation operator `?.` is the same construct as optional chaining in JavaScript, Kotlin, C#, and Swift. Identical semantics.

**SQL / legacy 4GLs.** Apex's case insensitivity comes from its database heritage, not from Java. SQL is case-insensitive for identifiers; so is Apex. Developers coming from PL/SQL or T-SQL find this natural; Java developers do not.

| Java | Apex | Difference |
|---|---|---|
| `int`, `Integer` | `Integer` only | No primitives; everything nullable |
| `BigDecimal` | `Decimal` | Default type for currency |
| `String` methods | Same names, same behaviour | Very high transfer |
| `Pattern`/`Matcher` | Same classes | Nearly identical |
| `StringBuilder` | Does not exist | Use `List<String>` + `String.join` |
| `enum` with fields/methods | Bare enum only | `values()`, `name()`, `ordinal()`, `valueOf()` only |
| Case-sensitive | Case-**insensitive** | Inherited from SQL, not Java |

## Practice
- Build a practice workbook per data type: for each, write anonymous Apex exercising every method
- Write a currency rounding utility handling `Decimal.setScale` across all `RoundingMode` values
- Write a date utility: business-days-between, end-of-fiscal-quarter, timezone-safe comparison

## Checkpoint
You can explain floating-point representation error and why it makes `Double` unsafe for money.

---

# PHASE 3 — Collections in Apex
**Duration:** 1.5 weeks

## Topics
- `List` — ordered, indexed, allows duplicates
- `Set` — unordered, unique
- `Map` — key/value, unique keys
- Nested collections: `Map<Id, List<Contact>>`, `Map<String, Map<String, Object>>`
- Collection methods: `add`, `addAll`, `contains`, `containsKey`, `get`, `put`, `remove`, `keySet`, `values`, `isEmpty`, `size`, `clear`
- `Map<Id, SObject>` constructor from a query result
- Sorting: `List.sort()`, `Comparable`, `Comparator`
- `Iterator` and `Iterable` interfaces
- Custom objects as Map keys — `equals()` and `hashCode()`

## Bridge

**Data structures and algorithms — the real foundation here.** This phase is not about Apex syntax; it is about hash tables. What you actually need:

- Hash table internals: hashing, buckets, collision resolution, load factor. This is *why* `equals()` and `hashCode()` must agree, in any language.
- Array vs hash table access cost: O(n) scan versus O(1) lookup
- The universal optimisation: replacing a nested loop (O(n×m)) with one hash build pass plus one lookup pass (O(n+m))

That last point is the single most important skill in Apex. In Java it is a performance nicety. In Apex, a nested loop over two 200-record collections with a query inside is a governor limit failure. The DSA knowledge is the load-bearing part; the Apex syntax is trivial once you have it.

**Databases.** A `Map<Id, SObject>` is an in-memory index. Building one before a loop is exactly what a database does when it builds a hash join instead of a nested-loop join. If you understand why a query planner prefers a hash join on large sets, you understand Apex bulkification.

**Java.**

| Java | Apex |
|---|---|
| `ArrayList<T>` | `List<T>` |
| `HashSet<T>` | `Set<T>` |
| `HashMap<K,V>` | `Map<K,V>` |
| `Comparable.compareTo()` | Same interface, same method |
| `Comparator` | Same concept, Apex `Comparator` interface |
| `Iterator<T>` | Same, and reused by Batch Apex |
| Generics you author | Not possible — consume only |
| Streams / lambdas | Do not exist; write explicit loops |

## Practice
- Take five nested-loop routines and rewrite each as a Map build pass plus a lookup pass
- Implement a `Comparator` sorting Opportunities by Amount desc, then CloseDate asc
- Build a wrapper class used as a `Map` key with correct `equals()`/`hashCode()`

## Checkpoint
Given "for each Account, sum its Opportunity amounts," you write the Map-based solution instinctively, with zero queries inside loops.

---

# PHASE 4 — SOQL and SOSL
**Duration:** 2 weeks

## Topics
- SELECT syntax, WHERE, ORDER BY, LIMIT, OFFSET
- Relationship queries: child-to-parent (dot notation), parent-to-child (subqueries)
- Aggregates: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING`, `AggregateResult`
- Date literals: `TODAY`, `LAST_N_DAYS:30`, `THIS_FISCAL_QUARTER`
- Semi-joins and anti-joins
- Bind variables
- Dynamic SOQL: `Database.query()`, `String.escapeSingleQuotes()`, SOQL injection
- SOQL For Loops and heap management
- `FOR UPDATE` and record locking
- SOSL for full-text search
- Query Plan tool, selective filters, indexed fields

## Bridge

**Relational database theory — this phase is 80% database knowledge.**

| DB concept | SOQL |
|---|---|
| SQL SELECT/WHERE/GROUP BY | Nearly identical syntax |
| Foreign key join | Relationship traversal via dot notation |
| Correlated subquery | Parent-to-child subquery |
| Semi-join / anti-join | `IN` / `NOT IN` with subquery |
| B-tree index | Salesforce standard and custom indexes |
| Query planner and cost estimation | Query Plan tool |
| Selectivity and cardinality | Selective filter thresholds (10%/30% rules) |
| Cursor / fetch size | SOQL For Loop chunking (200 records) |
| `SELECT ... FOR UPDATE` | Same keyword, same pessimistic locking semantics |
| Full-text search index | SOSL |

If you have tuned SQL queries by reading execution plans, that skill transfers directly and is rarer among Salesforce developers than you'd expect.

**Security — application security, not Java.** SOQL injection is SQL injection with a different dialect. The OWASP guidance applies unchanged: parameterise (bind variables) rather than concatenate; `String.escapeSingleQuotes` is the fallback, not the primary defence. Same threat model as a web application.

**What does not transfer.** JDBC. There is no connection, statement, result set, cursor object, or transaction handle. SOQL results come back as native collections. Knowing JDBC gives you nothing here; knowing SQL gives you almost everything.

## Practice
- Write 40+ queries covering every clause above
- Rewrite five multi-query routines as single relationship queries
- Build a dynamic query builder that safely accepts field lists and filter criteria
- Run the Query Plan tool on a slow query and improve its selectivity

## Checkpoint
You can write a parent-to-child subquery with an aggregate filter and explain when a SOQL For Loop is required.

---

# PHASE 5 — DML and the Database Class
**Duration:** 1.5 weeks

## Topics
- `insert`, `update`, `upsert`, `delete`, `undelete`, `merge`
- DML statements vs `Database` methods (`Database.insert(records, false)`)
- `Database.SaveResult`, `getErrors()`
- Partial success and `allOrNone`
- External IDs and upsert keys
- Transactions, `Database.setSavepoint()`, `Database.rollback()`
- `addError()` on records
- Order of execution — memorise this
- Bulkification as a discipline

## Bridge

**Database transaction theory.**

| DB concept | Apex |
|---|---|
| ACID transaction | The execution context is the transaction boundary |
| `SAVEPOINT` / `ROLLBACK TO` | `Database.setSavepoint()` / `Database.rollback()` |
| Autocommit | Apex commits automatically at context end — you never call `commit()` |
| Batch insert with error rows | `Database.insert(records, false)` returning per-row results |
| `MERGE` / upsert on natural key | `upsert` on External ID |
| Row-level locking, deadlock | Record locking, `UNABLE_TO_LOCK_ROW` |
| Trigger execution order | Order of Execution |

The autocommit behaviour is the biggest surprise. There is no `commit()` and no way to keep a transaction open across a user interaction. If you've worked with JTA, container-managed transactions, or Siebel's transaction model, note that Apex is *simpler and more restrictive* than all of them.

**ETL / data migration.** External IDs are natural keys, and upsert-on-external-ID is the idempotent load pattern from any ETL tool. Siebel EIM's user key concept is the same idea.

**Distributed systems.** There are no distributed transactions in Salesforce. If a callout succeeds and the subsequent DML fails, nothing rolls back on the remote side. This forces compensating-transaction design — the same constraint you'd face with microservices and the saga pattern.

## Practice
- Write a bulk-safe upsert handling partial failures with per-record error collection
- Build a savepoint/rollback demo where a downstream failure reverses earlier inserts
- Write out the order of execution from memory, then verify against the docs

## Checkpoint
You never write DML inside a loop, and you can explain a partially successful `Database.insert` with `allOrNone = false`.

---

# PHASE 6 — Object-Oriented Apex
**Duration:** 2 weeks

## Topics
- Classes, constructors, constructor overloading
- Access modifiers: `private`, `protected`, `public`, `global`
- Static vs instance; static variables as transaction-scoped state
- Static and instance initialization blocks
- Inheritance: `virtual`, `abstract`, `override`, `super`
- Interfaces and multiple implementation
- Polymorphism and dynamic dispatch
- Inner classes (one level only), wrapper classes
- `Type.forName()` / `newInstance()` — limited reflection
- Design patterns: Singleton, Factory, Strategy, Template Method, Builder
- Dependency injection via interfaces and Custom Metadata

## Bridge

**OOP theory generally** — SOLID principles, composition over inheritance, Liskov substitution, interface segregation. These are language-independent and apply to Apex unchanged. Your Siebel and Pega architecture experience counts here as much as Java does.

**Design patterns literature** — Gang of Four. Apex uses a narrow, well-defined subset: Strategy, Factory, Template Method, Singleton, Builder, Decorator. Study these language-agnostically (refactoring.guru) rather than in Java-specific form.

**Operating systems / memory model.** Apex static variables are transaction-scoped, not process-scoped. The right mental model is a request-scoped context in a web server, not a JVM static. Each transaction starts with statics reset. If you think of statics as process globals (the Java model), you will write bugs; if you think of them as request-local storage (the web model), you will write correct recursion guards.

| Java | Apex |
|---|---|
| Methods overridable by default | **Final by default**; need `virtual`/`abstract` |
| `public` visibility | `public` = within namespace; `global` = outside namespace |
| Unlimited nested classes | One level only |
| Full reflection API | Only `Type.forName`/`newInstance` |
| Interface default methods | Not supported |
| Generic classes you author | Not supported |
| Packages / imports | Namespaces; no import statements |
| Static = JVM lifetime | Static = transaction lifetime |

## Practice
- Build a Strategy pattern: a discount calculator with three implementations selected by Custom Metadata
- Build a Factory returning interface implementations via `Type.forName`
- Build a wrapper class for an LWC table with `isSelected` and a sortable `compareTo`

## Checkpoint
You can design a class hierarchy with an abstract base, an interface, and a factory — and explain why static variables persist across a trigger's multiple invocations within one transaction.

---

# PHASE 7 — Triggers and Trigger Frameworks
**Duration:** 2 weeks

## Topics
- Trigger syntax, `before`/`after`, all DML events
- Context variables: `Trigger.new`, `Trigger.old`, `Trigger.newMap`, `Trigger.oldMap`, context booleans
- Before vs after — field defaulting vs related-record work
- Bulkification and the 200-record batch reality
- Recursion control with static flags
- One trigger per object
- Handler framework: dispatcher, handler interface, virtual base class
- Bypass via Custom Settings or Custom Metadata
- Interaction with workflow, flow, roll-up summaries

## Bridge

**Database triggers — the direct analogue.** Apex triggers are RDBMS triggers with the same semantics you'd know from Oracle or SQL Server:

| Oracle / SQL Server | Apex |
|---|---|
| `BEFORE INSERT` row trigger | `before insert` |
| `AFTER UPDATE` trigger | `after update` |
| `:NEW` / `:OLD` (Oracle), `INSERTED`/`DELETED` (T-SQL) | `Trigger.new` / `Trigger.old` |
| Statement-level trigger | Apex triggers are always set-based — closer to statement-level |
| Mutating table error | Recursion and self-referencing update problems |
| Trigger firing order | Order of Execution |

One critical difference: Apex triggers are **always bulk**. There is no row-level trigger mode. Oracle developers who write `FOR EACH ROW` logic will produce broken Apex; the correct model is the statement-level trigger operating on a set.

**Web development middleware.** The handler framework is structurally a middleware pipeline — a dispatcher routing an event to ordered handlers, each able to short-circuit. If you've written Express middleware, servlet filters, or Pega activity chains, that is the shape.

**Event-driven programming.** Before/after hooks are the same lifecycle-hook concept as React's effects, Spring's `@PrePersist`/`@PostPersist`, or ORM lifecycle callbacks in Hibernate.

**Design patterns.** The framework itself is Template Method plus Strategy plus Chain of Responsibility.

## Practice
- Write a naive trigger that breaks under bulk load, then fix it
- Build a full trigger handler framework from scratch, then compare with Kevin O'Hara's open-source version
- Add a Custom Metadata-driven bypass switch

## Checkpoint
You have a reusable framework you wrote yourself and can defend every design decision in it.

---

# PHASE 8 — Exceptions, Debugging, and Logging
**Duration:** 1 week

## Topics
- try/catch/finally, exception hierarchy
- Built-ins: `DmlException`, `QueryException`, `NullPointerException`, `ListException`, `CalloutException`, `LimitException`
- Custom exceptions — must extend `Exception`, name must end in `Exception`
- `System.debug` and debug levels
- Developer Console, debug logs, log filters, Log Inspector
- Platform Event-based logging (Nebula Logger pattern)
- Error strategy: fail loud vs collect-and-continue

## Bridge

**Operating systems.** `LimitException` cannot be caught. The correct analogue is `SIGKILL` or the OOM killer — the runtime terminates you and there is no handler. You cannot try/catch your way out of a governor limit any more than a process can catch its own `SIGKILL`. This reframes the whole design approach: prevention, not recovery.

**Observability and SRE practice.** Apex ships with no logging framework. What you need is the discipline from production operations generally: structured logging, correlation IDs, log levels, retention, and alerting. The specific problem — that a log written with plain DML inside a failing transaction is rolled back and lost — is a durability problem, solved the way you'd solve it anywhere: write the log out-of-band. Platform Events are the out-of-band channel.

**Databases.** The rollback-loses-your-log problem is identical to logging inside a database transaction that aborts. The standard solution — an autonomous transaction in Oracle — has Platform Events as its Apex equivalent.

| Java | Apex |
|---|---|
| Checked exceptions, `throws` | **No checked exceptions** |
| Free custom exception naming | Must end in `Exception` |
| `OutOfMemoryError` | `LimitException` — **uncatchable** |
| SLF4J / Log4j / ELK | No framework; build it or use Nebula Logger |
| MDC / correlation IDs | Build your own |

## Practice
- Build a custom exception hierarchy for a domain
- Build an error-logging framework writing via Platform Events so logs survive rollback

## Checkpoint
You understand why logging to a custom object with plain DML inside a failing transaction loses your log.

---

# PHASE 9 — Testing
**Duration:** 2 weeks

## Topics
- `@isTest` classes and methods, 75% coverage requirement
- `Test.startTest()` / `Test.stopTest()` and fresh limit context
- `Assert` class methods
- `@TestSetup`
- Test data factories
- `seeAllData=true` and why to avoid it
- `System.runAs()`
- Bulk testing with 200+ records
- Negative testing and exception assertions
- `HttpCalloutMock`, `WebServiceMock`
- Stub API (`System.StubProvider`) and interface-based mocking
- Testing asynchronous Apex

## Bridge

**Testing theory generally** — the test pyramid, arrange-act-assert, test isolation, the F.I.R.S.T. principles, and the argument against testing implementation details. All language-independent, all applicable.

**Operating systems / process isolation.** `Test.startTest()` giving you a fresh set of governor limits is conceptually a new resource-accounting boundary — the same idea as spawning a child process with its own quota. Understanding it that way makes it obvious why the code under test belongs *between* start and stop.

**Database testing.** Test data isolation in Apex works like a transaction that always rolls back: test-created data never persists. This is the same pattern as `@Transactional` rollback tests in Spring or a test harness wrapping each case in a transaction it aborts.

**DevOps.** Coverage as a hard deployment gate is a CI/CD policy, not a language feature. If you have worked with quality gates in Jenkins or SonarQube, the concept is familiar — Salesforce simply makes it non-optional and non-configurable.

| Java | Apex |
|---|---|
| JUnit `@Test` | `@isTest` |
| `@Before` / `@BeforeEach` | `@TestSetup` |
| `assertEquals` | `Assert.areEqual` |
| Mockito | Stub API + `HttpCalloutMock` (or Apex Mocks / fflib) |
| WireMock | `HttpCalloutMock`, `MultiStaticResourceCalloutMock` |
| Coverage optional | Coverage **enforced at deploy** |

## Practice
- Build a reusable `TestDataFactory` for Account/Contact/Opportunity with related records
- Write bulk tests for the Phase 7 framework
- Write a callout test covering success, 404, and timeout paths
- Use the Stub API to unit-test a service class with zero DML

## Checkpoint
Your tests assert behaviour, run with 200 records, use no `seeAllData`, and cover negative paths.

---

# PHASE 10 — Asynchronous Apex
**Duration:** 2.5 weeks

## Topics
- Why async exists: separate limits, callout-after-DML restriction, long-running work
- `@future` — primitives only, no chaining, no return value
- `Queueable` — `System.enqueueJob`, chaining, sObject support, `Database.AllowsCallouts`
- `Batchable` — `start`/`execute`/`finish`, `QueryLocator` vs `Iterable`, scope size, `Database.Stateful`
- `Schedulable` — cron expressions, `System.schedule`
- Platform Events as an async mechanism
- Async limits, `AsyncApexJob`, Flex Queue
- Choosing between them

## Bridge

**Operating systems and job scheduling — the correct model.**

| OS / infrastructure concept | Apex |
|---|---|
| Job queue / work queue | Apex Flex Queue |
| `cron` / `crontab` | `Schedulable` + cron expression |
| Batch processing window | Batch Apex with scope size |
| Worker process with its own resource limits | Each async job gets fresh governor limits |
| `at`/`nohup` — fire and forget | `@future` |
| Task chaining / DAG | Queueable chaining |

**Distributed systems and message queues.** Async Apex is queued work, not concurrent threads. The right reference points are Celery, Sidekiq, SQS consumers, or Spring Batch — a job is serialised, enqueued, and executed later by a worker you do not control, in its own transaction.

**Java — and the trap.** `ExecutorService`, `Future`, and `CompletableFuture` are superficially similar and will actively mislead you. There is no thread you control, no `join()`, no shared memory, no way to block on a result, and no way to get a return value out of `@future`. Do not carry this model over.

**Data structures.** `Batchable` uses the `Iterable`/`Iterator` interfaces from Phase 3 directly — that part does transfer.

**Databases.** `Database.QueryLocator` is a server-side cursor. Batch Apex chunking is cursor-based pagination over a result set too large to materialise, exactly as you'd handle a large export in SQL.

## Practice
- Convert a synchronous cleanup routine into a Batch job with `Database.Stateful` accumulating a summary
- Build a Queueable chain processing records in stages, including a callout
- Schedule the batch nightly and monitor via `AsyncApexJob`
- Write a decision matrix across all four options: callouts allowed, volume, chaining, limits, monitoring

## Checkpoint
Given a requirement, you pick the right async mechanism and justify it in one sentence.

---

# PHASE 11 — Security in Apex
**Duration:** 1.5 weeks

## Topics
- `with sharing`, `without sharing`, `inherited sharing`
- Record-level security: OWD, role hierarchy, sharing rules, manual and Apex-managed sharing
- Object and field-level security: `isAccessible()`, `isCreateable()`, `isUpdateable()`, `isDeletable()`
- `WITH USER_MODE` / `WITH SYSTEM_MODE`, `WITH SECURITY_ENFORCED`
- `Security.stripInaccessible()`
- `as user` / `as system` on DML
- SOQL injection prevention
- Named Credentials for secrets
- Protected Custom Settings and Custom Metadata

## Bridge

**Operating system permission models.** Salesforce security is a layered access-control system with close OS parallels:

| OS concept | Salesforce |
|---|---|
| User / group / other permission bits | Profile / Permission Set / OWD |
| Directory traversal permission vs file read permission | Object access vs field access — one does not imply the other |
| `setuid` binary running with elevated privilege | `without sharing` class |
| Effective vs real UID | `as user` vs `as system` |
| Inherited ACLs | `inherited sharing` |
| Principle of least privilege | Integration user design |

The point that `with sharing` (record access) and FLS (field access) are independent is exactly the OS distinction between being able to open a directory and being able to read a file inside it. Developers who miss this ship security-review failures.

**Database security.** Row-level security in PostgreSQL or Oracle VPD is the direct analogue of Salesforce sharing. Column-level grants are FLS. `WITH USER_MODE` is running the query as the invoking principal rather than the definer — the same distinction as SQL's `SECURITY DEFINER` vs `SECURITY INVOKER` stored procedures.

**Application security / OWASP.** Injection prevention, broken access control, and sensitive-data exposure are the top OWASP categories and all three appear here unchanged. Secrets management — never hardcode, never store in plaintext config — is standard practice; Named Credentials are Salesforce's secrets manager.

## Practice
- Harden an existing class: `with sharing`, `USER_MODE` queries, `stripInaccessible` on DML
- Write `System.runAs` tests proving a restricted user cannot see records they shouldn't

## Checkpoint
You can explain why `with sharing` does not imply field-level security, using the directory/file permission analogy.

---

# PHASE 12 — Integration Apex
**Duration:** 2.5 weeks | **Expanded fully in the companion Integration roadmap**

## Topics
- `Http`, `HttpRequest`, `HttpResponse`, headers, timeouts, Named Credentials
- JSON: `JSON.serialize`, `deserialize`, `deserializeUntyped`, `JSONGenerator`, `JSONParser`, wrapper classes
- Callout limits, callout-after-DML restriction, `Database.AllowsCallouts`
- `@RestResource`, HTTP verb annotations, `RestContext`
- SOAP: WSDL2Apex
- Platform Events, Change Data Capture
- Integration patterns: request-reply, fire-and-forget, batch sync, remote call-in
- Retry design

## Bridge

**Networking and HTTP — the foundation.** Everything here rests on HTTP fundamentals: methods and their idempotency guarantees, status code semantics (why a 429 and a 400 demand different retry behaviour), headers, content negotiation, timeouts, TLS. Apex's `HttpRequest` is a thin wrapper over concepts you should already own. If HTTP is shaky, fix that first — it pays off far beyond Salesforce.

**Web development.** `@RestResource` is a controller. The design rules are the ones from any web framework: thin controller, service layer beneath, consistent response envelope, versioned URLs, meaningful status codes. Express, Django, Spring MVC, JAX-RS — same shape.

**Distributed systems.** Idempotency, at-least-once delivery, duplicate handling, and the absence of distributed transactions are the core concerns. Retry with exponential backoff and jitter, circuit breakers, and compensating transactions are distributed-systems patterns, not Salesforce ones.

**Message-oriented middleware.** Platform Events are a pub/sub topic. Replay ID is an offset. If you know Kafka or JMS, the model transfers almost completely — with the caveat that Salesforce retention is measured in days.

**Prior platforms.** Siebel EAI and Pega connectors solved the same problems: transformation, routing, guaranteed delivery, error queues. The vocabulary changes; the taxonomy does not.

| Elsewhere | Apex |
|---|---|
| `HttpClient` / OkHttp / `fetch` | `Http` + `HttpRequest` |
| Jackson / Gson / `JSON.parse` | `JSON.deserialize(body, Type.class)` |
| `@JsonProperty("name")` | No equivalent — rename or use `deserializeUntyped` |
| Resilience4j / Polly | Hand-built with Queueable + state |
| Servlets / JAX-RS / Express routes | `@RestResource` |
| Kafka topic + offset | Platform Event + Replay ID |

## Practice
- Consume a public REST API end to end with Named Credential, wrapper classes, error handling, mock tests
- Expose a versioned `@RestResource` with GET and POST, test from Postman
- Build a Platform Event publish/subscribe flow with retry

## Checkpoint
You can draw the four core integration patterns and name the Salesforce feature implementing each.

---

# PHASE 13 — Apex for the UI Layer
**Duration:** 1.5 weeks

## Topics
- `@AuraEnabled`, `cacheable=true`
- Returning wrapper classes and sObjects to LWC
- Cacheable vs imperative calls
- `AuraHandledException`
- Apex + Lightning Data Service — when *not* to write Apex
- Visualforce controllers, extensions, `StandardController`
- Pagination with `StandardSetController`

## Bridge

**Web development architecture.** This is client-server separation, unchanged. The Apex class is a backend endpoint; the LWC is a browser client. `cacheable=true` is HTTP caching semantics applied to a method — it means "this is a safe, side-effect-free read," exactly what GET means in REST. Marking a mutating method cacheable is the same category of error as using GET for a write.

**Frontend state management.** Lightning Data Service is a client-side normalised record cache — the same concept as Apollo Client's cache or Redux normalised state. Knowing that explains the guidance to avoid Apex for simple record CRUD: you'd be bypassing the cache and losing automatic UI updates, exactly as hand-rolling a fetch bypasses Apollo.

**MVC and layered architecture.** Thin controller, fat service. The rule is identical to Spring MVC, Rails, or Django. Business logic in an `@AuraEnabled` method is the same mistake as business logic in a servlet.

**Databases.** `StandardSetController` pagination is offset-based paging, with the same drawbacks — deep offsets are slow. Keyset pagination is the better pattern where the platform allows it.

## Practice
- Build an LWC datatable backed by an Apex controller with server-side sorting, filtering, and pagination

## Checkpoint
Your controller classes contain no business logic — they delegate to service classes.

---

# PHASE 14 — Enterprise Patterns and Architecture
**Duration:** 3 weeks

## Topics
- Separation of Concerns: Service, Domain, Selector, Unit of Work layers
- fflib Apex Common — read it, understand it, then decide if you need it
- Dependency injection and mockable architecture
- Stub API (`System.StubProvider`)
- Custom Metadata-driven configuration
- Reusability, constants management, naming conventions
- Static analysis: PMD, Apex PMD ruleset, Salesforce Code Analyzer
- Unlocked packages, `global` API surface, versioning

## Bridge

**Enterprise application architecture — this is the bridge.** fflib is an explicit port of Fowler's *Patterns of Enterprise Application Architecture*:

| Fowler pattern | fflib layer |
|---|---|
| Service Layer | `fflib_SObjectDomain` callers / service classes |
| Domain Model | `fflib_SObjectDomain` |
| Data Mapper / Repository | Selector layer |
| Unit of Work | `fflib_SObjectUnitOfWork` |
| Identity Map | Unit of Work registration |

If you've worked in Spring, .NET layered architecture, or any Repository/Service codebase, you already know this. Read the fflib source as a translation exercise, not as new material.

**Your prior platform experience.** Siebel and Pega both impose layered structures with configuration-driven behaviour. Custom Metadata-driven logic in Salesforce is the same instinct as Pega's rule resolution or Siebel's business services driven by declarative configuration. This is the phase where 13 years of enterprise work compresses into a few weeks.

**DevOps and code quality.** Static analysis, ruleset configuration, quality gates in a pipeline, and package versioning are standard practice. Salesforce Code Analyzer plays the role of SonarQube; unlocked packages play the role of versioned modules with a published API surface, with the same backwards-compatibility obligations.

**API design.** The `global` keyword creates a public contract you cannot break. Treat `global` members with the same caution as a published library API — semantic versioning discipline applies.

## Practice
- Refactor a monolithic 500-line trigger handler into Service/Domain/Selector layers
- Write a Stub API mock to unit-test a service class with zero DML
- Run Salesforce Code Analyzer and fix every high-severity finding

## Checkpoint
You can explain the Selector layer's purpose to a junior developer and justify when the fflib overhead is *not* worth it.

---

# PHASE 15 — Performance, Limits, and Large Data Volumes
**Duration:** 2 weeks

## Topics
- CPU time optimisation: loop reduction, avoiding repeated Map rebuilds, minimising string operations
- Heap management: SOQL For Loops, `transient`, releasing references
- Query selectivity, indexed fields, custom indexes, Query Plan
- Large Data Volumes: skinny tables, data skew (ownership, lookup, account), lock contention
- Platform Cache: org vs session cache, partitions, cache-aside pattern
- Async design for scale: chunking, chaining, batch scope tuning
- Lazy loading and memoisation
- Production monitoring: Event Monitoring, Apex Exception Email, custom instrumentation

## Bridge

**Operating systems / memory management.** Heap limits are a fixed memory budget. The techniques are the standard ones: stream rather than materialise (SOQL For Loops are chunked iteration, not loading everything), release references you no longer need, and mark data you don't need to survive a context as `transient` (Apex's version of excluding a field from serialisation). If you've reduced a process's resident set size, the reasoning is the same.

**Database performance tuning — the largest overlap.**

| DB tuning concept | Salesforce |
|---|---|
| Index selectivity, cardinality | Selective filter thresholds |
| Execution plan analysis | Query Plan tool |
| Materialised view | Skinny table |
| Table/row lock contention | `UNABLE_TO_LOCK_ROW`, parent record contention |
| Partition skew / hot partitions | Ownership, lookup, and account data skew |
| Cursor-based pagination | Batch Apex chunking |
| Query rewriting for index use | Avoiding negative filters, leading wildcards, nulls |

**Caching theory.** Platform Cache is a standard distributed cache. Cache-aside, TTL, invalidation strategy, cache stampede, and the org/session scope distinction map directly to Redis or Memcached usage. The hard part is the same as everywhere: invalidation.

**Distributed systems.** Data skew is the hot-partition problem. One account owning two million records behaves like a hot shard — the fix is the same conceptually (distribute the key) even though the mechanics differ.

**Performance engineering generally.** Measure, change one thing, measure again. Apex gives you far less tooling than you're used to — no profiler, only debug logs, `Limits` methods, and Event Monitoring — so disciplined measurement matters more, not less.

## Practice
- Take a class at 8000ms CPU and get it under 2000ms, documenting each change and its measured effect
- Load 500k records in a scratch scenario; observe query behaviour with and without a selective filter
- Implement a Platform Cache-backed configuration reader with a defined invalidation strategy

## Checkpoint
You can look at a piece of Apex and predict which limit it will hit first at 10x volume.

---

# Ongoing Tracks

### Certifications
1. **Platform Developer I** — around end of Phase 9
2. **Platform Developer II** — around end of Phase 14
3. **Application Architect** path (Data Architect, Sharing & Visibility Architect) — after Phase 15

### Capstone Projects
1. **Order Management System** — custom objects, trigger framework, service layer, batch invoicing, scheduled reminders, LWC UI
2. **External API Sync Engine** — Named Credential callouts, Platform Events, Queueable retry chains, error logging, full mock coverage
3. **Configurable Rules Engine** — Custom Metadata-driven Strategy pattern, no hardcoded rules, Stub API tests

### Reading
- **Trailhead** — Apex Specialist and Advanced Apex Specialist superbadges
- **Apex Developer Guide** — Governor Limits and Order of Execution pages, until memorised
- **Salesforce Well-Architected**
- **fflib-apex-common** on GitHub — read the source
- **Salesforce Stack Exchange** — answer questions, don't just read them

### Cross-discipline reinforcement
Worth strengthening in parallel, because it improves your Apex more than more Apex study would:
- **Database internals** — indexing, query planning, transaction isolation. Highest-return of any topic on this list.
- **Operating systems** — process isolation, scheduling, memory management, resource quotas. Explains governor limits, async, and heap.
- **HTTP and networking** — underpins all of Phase 12 and the entire Integration roadmap.
- **Distributed systems** — idempotency, eventual consistency, compensating transactions, the saga pattern.
- **Data structures** — hash tables above all. Phase 3 is really a DSA phase in disguise.

---

# The Trap List

Mistakes that specifically catch experienced developers new to Apex, grouped by where the wrong instinct comes from:

**From Java**
1. Forgetting `virtual` — assuming methods are overridable by default
2. Assuming `static` persists beyond the transaction (it is request-scoped, not process-scoped)
3. Reaching for streams or lambdas that don't exist, then writing awkward code instead of a clean loop
4. Building deep inner-class hierarchies Apex won't compile
5. Using `Double` for currency instead of `Decimal`
6. Assuming case sensitivity in identifiers

**From general programming**
7. Writing SOQL or DML inside a loop
8. Trying to catch a `LimitException`
9. Writing a service method that assumes a single record instead of a collection

**From database work**
10. Writing row-level trigger logic (`FOR EACH ROW` thinking) instead of set-based
11. Expecting to call `commit()` or hold a transaction open across a user interaction
12. Expecting distributed transactions across a callout boundary

**From web/enterprise development**
13. Putting business logic in an `@AuraEnabled` controller method
14. Assuming the framework handles security, and skipping sharing and FLS
15. Treating test coverage as a formality rather than a deployment gate

---

# Condensed Timeline

| Weeks | Phase |
|---|---|
| 1–4 | Language foundation |
| 5 | Platform context |
| 6–7 | Apex language core |
| 8–9 | Collections |
| 10–11 | SOQL / SOSL |
| 12–13 | DML |
| 14–15 | OOP in Apex |
| 16–17 | Triggers and frameworks |
| 18 | Exceptions and debugging |
| 19–20 | Testing |
| 21–23 | Asynchronous Apex |
| 24 | Security |
| 25–27 | Integration |
| 28 | UI-layer Apex |
| 29–31 | Enterprise patterns |
| 32–33 | Performance and LDV |

Phases 3, 4, 6, and 14 are worth over-investing in — collections, SOQL, OOP, and enterprise patterns compound into everything else.
