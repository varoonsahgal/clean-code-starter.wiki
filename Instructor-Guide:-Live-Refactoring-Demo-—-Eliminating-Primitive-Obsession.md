# Instructor Guide: Live Refactoring Demo — Eliminating Primitive Obsession (Suit → Enum)

Audience: Senior Engineers / Leads
Format: Instructor-led live coding walkthrough
Goal: Demonstrate **safe, incremental refactoring** from a primitive (`String`) to a **domain type** (`enum`) using IntelliJ refactorings, tests, and scaffolding.

---

## 🎯 Framing the Demo (Set Expectations)

**Instructor callout:**

> “This demo is not about typing fast. It’s about *how professionals refactor safely*.”

Key message up front:

* Replacing a primitive with a real type is a **structural change**
* Structural changes **ripple outward**
* Our goal is to **control the blast radius**

---

## 🧠 Big Idea: Why This Refactor Is Different

Explain:

* Internal-only changes:

  * affect only one class
  * usually don’t break callers
* Structural changes (new types, new APIs):

  * affect constructors
  * affect tests
  * affect production code

**Instructor callout:**

> “If we do this carelessly, we’ll drown in compiler errors.”

---

## 🧭 Strategy: Divide and Conquer

Bad approach:

* Change everything at once
* Fix compiler errors until it works

Better approach:

* **Contain change**
* Keep code compiling
* Keep tests passing
* Move from one *safe point* to the next

**Instructor callout:**

> “Refactoring is about *minimizing time in a broken state*.”

---

## 🧪 Step 1: Start From the Outside (Tests)

Why start here:

* Constructors are the *public surface area*
* Callers reveal how the type is used

### Demo steps

* Highlight `Card` class
* `Cmd + B` on constructor
* Open `CardTest`
* Show test using `"don't care"` string

**Instructor callout:**

> “This tells us Suit is not important *to the test*, but the type system doesn’t know that yet.”

---

## 🧱 Step 2: Plan Backward Compatibility

Explain the danger:

* Changing constructor signature breaks *everything*

### Safer approach: Scaffolding

* Keep the existing constructor
* Add a **new constructor** later
* Mark old one as temporary

### Demo

In `Card.java`, above constructor:

```java
// Backwards compatible — GOAL: remove this constructor
```

**Instructor callout:**

> “This constructor is scaffolding. It is *not* the destination.”

---

## 🔄 Step 3: Change Internal Representation First

### Demo

* Change field from `String suit` → `Suit suit`
* Highlight `Suit`
* IntelliJ → Create enum `Suit`

**Instructor callout:**

> “We’ve changed how Card *stores* Suit — not how the world *talks* to Card.”

---

## 🌉 Step 4: Build the Bridge (String → Enum)

We still receive a `String` from callers.

### Demo

In constructor:

```java
this.suit = Suit.fromSymbol(suit);
```

Explain:

* Static method
* No instance required

Create method in enum:

```java
// Scaffolding — temporary — GOAL: remove
public static Suit fromSymbol(String symbol) {
    return null;
}
```

Rename parameter to `symbol`.

**Instructor callout:**

> “This method exists only to let us move forward safely.”

---

## 🖨 Step 5: Don’t Abuse toString()

When display logic breaks:

```java
Ansi.Color cardColor = "♥♦".contains(suit) ? ...
```

Fix to:

```java
Ansi.Color cardColor = "♥♦".contains(suit.symbol()) ? ...
```

Create method in enum:

```java
public String symbol() {
    return null;
}
```

**Instructor callout:**

> “`toString()` is for debugging, not domain behavior. Never rely on it.”

Explain real-world failure story: changing `toString()` breaks production logic.

---

## 🧬 Step 6: Build the Enum Properly

### Demo

Define enum values:

```java
public enum Suit {
    HEARTS("♥"),
    CLUBS("♣"),
    DIAMONDS("♦"),
    SPADES("♠");

    private final String symbol;

    Suit(String symbol) {
        this.symbol = symbol;
    }

    public String symbol() {
        return symbol;
    }
}
```

---

## 🔁 Step 7: Implement fromSymbol()

Explain:

* `Suit.values()` gives all enum constants

### Demo

```java
// Scaffolding — temporary — GOAL: remove
public static Suit fromSymbol(String symbol) {
    for (Suit suit : Suit.values()) {
        if (suit.symbol().equals(symbol)) {
            return suit;
        }
    }

    // What should we do here?
    // 1. throw IllegalArgumentException
    // 2. return null
    // 3. return a default
}
```

### Discussion

* `valueOf()` doesn’t work (expects enum name, not symbol)
* Throwing exception breaks tests
* Returning default keeps tests passing

**Instructor decision:**
Return a default (temporary):

```java
return HEARTS;
```

**Instructor callout:**

> “Our goal right now is not perfection — it’s getting back to green.”

---

## ✅ Safe Point #1

* Code compiles
* Tests pass

**Instructor callout:**

> “This is a checkpoint. We can stop here and nothing is broken.”

---

## 🧪 Step 8: Fix Tests to Use Enum

### Demo

In `CardTest`:

* Replace `"don't care"` with `Suit.HEARTS`

Problem:

* Loses intent (“we don’t care”)

### Improve clarity

Create constant:

```java
private static final Suit DUMMY_SUIT = Suit.HEARTS;
```

Replace usages.

**Instructor callout:**

> “Names matter more than values.”

Repeat same process in other tests (`HandValueAceTest`).

---

## 🧩 Step 9: Introduce the Real Constructor

Add new constructor:

```java
// GOAL: this should be the only constructor
public Card(Suit suit, String rank) {
    this.suit = suit;
    this.rank = rank;
}
```

**Instructor callout:**

> “This is the future API.”

---

## 🏗 Step 10: Fix Production Code Last (Deck)

### Demo

Replace:

```java
for (String suit : Suit.SUIT_SYMBOLS)
```

With:

```java
for (Suit suit : Suit.values())
```

Explain:

* Enum gives us the domain set
* No more scattered constants

Remove unused constructor.

---

## 🧹 Step 11: Remove Scaffolding

Delete:

* `fromSymbol`
* old constructor
* unused constants

**Instructor callout:**

> “Scaffolding is only good if you tear it down.”

---

## 🎨 Step 12: Move Behavior to the Right Place (Feature Envy)

Original code:

```java
"♥♦".contains(suit.symbol())
```

### Demo

* Extract method `isRed`
* Move instance method to `Suit`
* Make it public

Explain:

* Behavior belongs with data
* Feature Envy smell fixed

Improve design:

```java
HEARTS("♥", true),
CLUBS("♣", false),
DIAMONDS("♦", true),
SPADES("♠", false);
```

Add field:

```java
private final boolean isRed;
```

Expose:

```java
public boolean isRed() {
    return isRed;
}
```

**Instructor callout:**

> “We made the code *slightly worse* to make it *much better*.”

---

## 🧪 Bonus: Testability Win

* `isRed()` is now public
* Can generate `SuitTest`

**Instructor callout:**

> “Moving behavior made it testable. That’s not an accident.”

---

## 🏁 Final Takeaways (Repeat These)

* Structural refactors require scaffolding
* Always move from safe point to safe point
* Tests are your safety net
* Types eliminate entire categories of bugs
* IntelliJ refactorings reduce risk
* Good design improves testability naturally

**Closing line:**

> “Primitive obsession isn’t just ugly — it makes change dangerous. Today, we made change safe.”
