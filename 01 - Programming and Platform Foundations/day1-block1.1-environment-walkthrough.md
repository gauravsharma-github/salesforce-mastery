# Day 1, Block 1.1 — Environment
### Sprint 01 · Apex Phase 0 · 1 hour

Work through this at the keyboard. By the end you will have a working Java toolchain, a running
program, and — the part people skip — real fluency with the debugger.

---

## Part 1 — The mental model (10 min, reading)

Three acronyms cause endless confusion. Here is the whole picture:

**You write `.java` files.** Plain text. Human-readable source code.

**`javac` (the compiler) turns them into `.class` files.** These contain *bytecode* — not machine
code for your Mac's chip, but instructions for an imaginary machine.

**The JVM (Java Virtual Machine) runs the bytecode.** It translates those imaginary-machine
instructions into real instructions for whatever chip it happens to be running on.

That indirection is why Java runs unchanged on Mac, Windows and Linux: the bytecode is identical
everywhere, and only the JVM differs.

```
HelloWorld.java  --javac-->  HelloWorld.class  --JVM-->  runs on your Mac
   (you write)                  (bytecode)              (machine code)
```

And the three acronyms:

| Term | What it is | Do you need it? |
|---|---|---|
| **JVM** | The thing that runs bytecode | Yes, comes inside the others |
| **JRE** | JVM + core libraries. Runs Java, can't compile it | No — for users, not developers |
| **JDK** | JRE + `javac` + tooling. Compiles *and* runs | **Yes, install this** |

**Install the JDK.** It contains everything else.

### Why this matters for Apex

Apex compiles to bytecode too — but on Salesforce's servers, not your machine. There is no
`javac` on your laptop for Apex, no local build, and no way to run Apex outside an org. When you
save an Apex class, it is compiled remotely and the result is stored in the org.

That's worth noticing now, while you have a fast local loop, because Apex's cycle is slower and
you will miss this.

---

## Part 2 — Install the JDK (10 min)

Open Terminal (`Cmd + Space`, type `Terminal`, Enter).

```bash
brew install openjdk@21
```

Java 21 is a Long Term Support release — well documented and universally supported. Version
genuinely does not matter for anything in this phase; if you already have 17 or 25 installed,
use that and skip ahead.

Homebrew installs it in a place the system doesn't look by default, so link it:

```bash
sudo ln -sfn /opt/homebrew/opt/openjdk@21/libexec/openjdk.jdk \
  /Library/Java/JavaVirtualMachines/openjdk-21.jdk
```

It asks for your Mac password. Typing shows nothing — that's normal.

*(On an Intel Mac, the path is `/usr/local/opt/...` rather than `/opt/homebrew/opt/...`.)*

### Verify

```bash
java -version
javac -version
```

Expected:

```
openjdk version "21.0.x" ...
javac 21.0.x
```

**If `javac` is not found but `java` works**, you have a JRE, not a JDK. Re-run the install.

**If neither is found**, the symlink didn't take. Check the path exists:
`ls /opt/homebrew/opt/openjdk@21` — if it doesn't, the `brew install` failed. Scroll back and
read the error.

---

## Part 3 — Install IntelliJ IDEA Community Edition (10 min)

```bash
brew install --cask intellij-idea-ce
```

Or download from jetbrains.com/idea/download and take the **Community** edition (free).

### Why IntelliJ and not VS Code or Eclipse

VS Code is a fine editor with adequate Java support. IntelliJ is a Java IDE, and for learning
specifically it is better in three ways:

- **Inspections teach you.** It flags questionable code as you type with an explanation. You will learn things you didn't know to ask about.
- **Refactoring is trustworthy.** Rename, extract method, extract interface — all safe. You will use extract-method constantly on Day 3.
- **The debugger is the best of the three**, and Part 6 depends on it.

You are not learning IntelliJ as a career skill. You are using it because it will teach you Java
faster.

---

## Part 4 — Create the project (10 min)

Open IntelliJ. On first launch it offers a theme and plugins — accept defaults.

**New Project**, then set these exactly:

| Field | Value | Why |
|---|---|---|
| Name | `java-foundation` | |
| Location | `~/dev/java-foundation` | Keep it out of Downloads |
| Language | Java | |
| **Build system** | **IntelliJ** | **Not Maven, not Gradle** |
| JDK | the 21 you installed | |
| Add sample code | unchecked | Write it yourself |

**On build system:** Maven and Gradle are dependency and build managers. They're on the
deliberately-excluded list — Apex has no equivalent, and you need zero external dependencies in
this phase. Choosing "IntelliJ" avoids a layer of config that would teach you nothing useful
here.

Click **Create**.

### What you're looking at

```
java-foundation/
├── .idea/          IntelliJ's own config. Ignore it.
├── src/            Your source code lives here.
└── out/            Compiled .class files appear here. Ignore it.
```

**Create a package.** Right-click `src` → **New → Package** → type:

```
com.gaurav.foundation
```

Packages are namespaces. The convention is reverse domain name, so two libraries can both have a
`Utils` class without colliding. The dots become folders on disk.

*Apex note:* Apex has no packages or imports in this sense. It has **namespaces**, but within
your own org every class shares one flat namespace — which is why Salesforce naming conventions
are so verbose. `AccountTriggerHandler`, not `handlers.account.Handler`.

---

## Part 5 — Your first program (10 min)

Right-click your package → **New → Java Class** → name it `HelloWorld`.

Type this. **Do not paste it** — typing is the point, and IntelliJ's autocomplete will teach you
as you go.

```java
package com.gaurav.foundation;

public class HelloWorld {

    public static void main(String[] args) {
        System.out.println("Hello, Java.");
    }
}
```

### Every word of that, explained

```java
package com.gaurav.foundation;
```
Which namespace this class belongs to. Must match the folder structure.

```java
public class HelloWorld {
```
`public` — visible from anywhere. `class` — declaring a class. `HelloWorld` — its name, which
**must match the filename** `HelloWorld.java`. That's a hard rule for public classes.

```java
public static void main(String[] args) {
```
This is the entry point. The JVM looks for exactly this signature. Each part matters:

| Part | Meaning |
|---|---|
| `public` | The JVM calls this from outside your class, so it must be visible |
| `static` | Belongs to the class, not an instance — so the JVM can call it without creating an object first. There is no object yet when the program starts. |
| `void` | Returns nothing |
| `main` | The name the JVM looks for. Not configurable. |
| `String[] args` | Command-line arguments, as an array of strings |

If any part is wrong the program compiles but won't run, with an error about no main method.
Worth understanding now rather than being puzzled later.

```java
System.out.println("Hello, Java.");
```
`System` is a built-in class. `out` is its standard-output stream. `println` prints and adds a
newline. Semicolons end statements — Java does not care about line breaks or indentation, only
semicolons and braces.

### Run it

Click the green ▶ in the left gutter next to `main`, or press `Ctrl + Shift + R`.

The Run panel opens at the bottom:

```
Hello, Java.

Process finished with exit code 0
```

**Exit code 0 means success.** Any other number means something went wrong.

### Deliberately break it

Do all three. Read each error message properly — learning to read compiler errors is a real
skill and you will spend hours on it.

1. Delete the semicolon → `';' expected`
2. Change `main` to `Main` → compiles, but `no main method found`
3. Change the class name to `Hello` but leave the file as `HelloWorld.java` → `class Hello is public, should be declared in a file named Hello.java`

Fix each one before moving on.

---

## Part 6 — The debugger (20 min)
### The most valuable part of this block

Most people learn `System.out.println` debugging and stop. Don't. The debugger lets you pause a
running program and inspect everything, which is faster and shows you things printing never will.

**Learn it now specifically because Apex's debugging story is worse.** In Apex you mostly read
debug logs after the fact. There is an Apex Replay Debugger and an Interactive Debugger, but
neither is as immediate as this. Appreciate the good tooling while you have it — and know what
you're missing so you can compensate later.

### Set up a program worth stepping through

New class `DebugPractice`:

```java
package com.gaurav.foundation;

import java.util.ArrayList;
import java.util.List;

public class DebugPractice {

    public static void main(String[] args) {
        List<String> names = new ArrayList<>();
        names.add("Gaurav");
        names.add("Priya");
        names.add("Sam");

        int totalLength = 0;

        for (String name : names) {
            int length = measure(name);
            totalLength = totalLength + length;
            System.out.println(name + " has " + length + " characters");
        }

        System.out.println("Total: " + totalLength);
    }

    private static int measure(String value) {
        int result = value.length();
        return result;
    }
}
```

Run it normally first. Confirm it prints three lines and a total of 15.

### Now debug it

**1. Set a breakpoint.** Click in the gutter to the left of this line:

```java
int length = measure(name);
```

A red dot appears. Execution will pause *before* this line runs.

**2. Start debugging.** Click the green bug icon, or `Ctrl + Shift + D`. The Debug panel opens
and execution stops at your red dot, with the line highlighted.

**3. Read the Variables pane** (bottom of the Debug panel). You should see:

```
args = {String[0]@...}
names = {ArrayList@...} size = 3
totalLength = 0
name = "Gaurav"
length = 0
```

Expand `names` by clicking the arrow. You can see all three strings inside. **This is the thing
printing can't easily give you** — the full state of every object, live.

**4. Step Over** — `F8`. Runs the current line and moves to the next, *without* going inside
`measure()`. Watch `length` change from `0` to `6`.

**5. Step Into** — `F7`. Press it on the `measure(name)` line and you jump *inside* the
`measure` method. Now you can see its local `value` and `result`.

**6. Step Out** — `Shift + F8`. Finishes the current method and returns to the caller.

**7. Resume** — `F9`. Runs until the next breakpoint, or to the end. Press it twice and watch
the loop go round again with `name = "Priya"`.

### The three tricks worth knowing

**Evaluate Expression** (`Alt + F8`) — while paused, type any Java expression and run it against
the current state. Try:

```java
names.size()
name.toUpperCase()
totalLength * 2
```

This is the single most useful debugger feature. You can test a hypothesis without editing and
re-running.

**Conditional breakpoint** — right-click the red dot, enter a condition:

```java
name.equals("Sam")
```

Now it only pauses on the third iteration. Essential when a loop runs 200 times and only one
iteration is wrong.

**Watches** — the Watches pane holds expressions evaluated continuously as you step. Add
`totalLength` and watch it climb.

### Do this before moving on

1. Breakpoint inside `measure()`, step through all three calls
2. Conditional breakpoint that only fires for `"Priya"`
3. Use Evaluate Expression to call `names.get(0).length()`
4. Add a watch on `totalLength` and observe it at each iteration

If you can do those four without looking them up, this block is done.

---

## Part 7 — IntelliJ shortcuts worth memorising (5 min)

Learn these five now. Ignore the rest until you need them.

| Shortcut | Does |
|---|---|
| `Ctrl + Shift + R` | Run |
| `Ctrl + Shift + D` | Debug |
| `Cmd + B` | Jump to the definition of whatever the cursor is on |
| `Cmd + /` | Comment / uncomment the line |
| `Cmd + Alt + L` | Reformat the file |

Two more that will earn their keep from Day 2:

- `sout` then `Tab` → expands to `System.out.println();`
- `psvm` then `Tab` → expands to the whole `main` method signature

Type `sout` and press Tab now, so you believe it.

---

## Block checkpoint

Before starting Block 1.2, confirm all of these:

- [ ] `java -version` and `javac -version` both report 21 (or your chosen JDK)
- [ ] Project `java-foundation` exists with package `com.gaurav.foundation`
- [ ] `HelloWorld` runs and prints, exit code 0
- [ ] You broke it three ways and could read each error
- [ ] You can explain what `public static void main(String[] args)` means, each word
- [ ] You set a breakpoint, stepped over, stepped into, stepped out
- [ ] You used Evaluate Expression to run code against a paused program
- [ ] You set a conditional breakpoint

If the debugger items aren't solid, spend another 15 minutes there rather than moving on. It
pays back across the next four days — every time something behaves unexpectedly, the debugger
answers it faster than reasoning about it will.

---

## Troubleshooting

**`zsh: command not found: brew`** — Homebrew isn't installed. See `STEP-BY-STEP-SETUP.md`, Step 2.

**`java -version` works, `javac` doesn't** — you have a JRE, not a JDK. Re-run `brew install openjdk@21`.

**IntelliJ says "No JDK specified"** — File → Project Structure → Project → SDK → Add SDK →
Download JDK, and pick 21. IntelliJ can install one itself, which sidesteps the whole Homebrew
route.

**Red squiggles everywhere but the code looks right** — the project didn't index. File →
Invalidate Caches → Invalidate and Restart.

**"Cannot resolve symbol String"** — the JDK isn't attached. Same fix as "No JDK specified".

**The green ▶ doesn't appear next to `main`** — the method signature is wrong. Compare it
character by character with Part 5.

---

## What you have now, and what's next

A working local Java loop: write, compile, run, debug — in seconds. That fast feedback is what
makes the next four days productive.

**Block 1.2 (3 hours)** starts the actual language: primitive types, `==` vs `.equals()`,
control flow, arrays, and method overloading. You'll write everything in this project, in this
package, and debug it with what you just learned.
