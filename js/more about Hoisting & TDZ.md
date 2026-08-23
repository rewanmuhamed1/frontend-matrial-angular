# Example from beginning to end

Consider:

```
var a = 10;
let b = 20;

function test() {
    var c = 30;
    let d = 40;

    console.log(c);
    console.log(d);
}

test();
```

## Step 1 — Global Creation Phase

JavaScript prepares the global environment.

Conceptually:

```
a → undefined
b → uninitialized
test → function
```

Notice:

```
a → undefined
b → uninitialized
test → function
```

---

#  Global Execution Phase

Now JavaScript executes:

```
var a = 10;
```

So:

```
a → 10
```

Then:

```
let b = 20;
```

So:

```
b → 20
```

Then JavaScript reaches:

```
test();
```

Now something important happens.

---

#  Calling a function creates a new Execution Context

When:

```
test();
```

is executed, JavaScript creates a **new Function Execution Context**.

So now we have:

```
Global Execution Context
        │
        └── test() Execution Context
```

And again, the function gets:

```
Creation Phase
        ↓
Execution Phase
```

---

#  Function Creation Phase

Inside:

```
function test() {
    var c = 30;
    let d = 40;

    console.log(c);
    console.log(d);
}
```

JavaScript prepares:

```
c → undefined
d → uninitialized
```

So:

```
test() Execution Context

c → undefined
d → uninitialized
```

---

#  Function Execution Phase

Now execution begins:

```
var c = 30;
```

So:

```
c → 30
```

Then:

```
let d = 40;
```

So:

```
d → 40
```

Then:

```
console.log(c);
```

Output:

```
30
```

Then:

```
console.log(d);
```

Output:

```
40
```

---

# The complete picture

You can visualize the whole process like this:
```
                JavaScript Program
                       │
                       ▼
             Global Execution Context
                       │
              ┌────────┴────────┐
              ▼                 ▼
        Creation Phase     Execution Phase
              │                 │
              │                 ├── a = 10
              │                 ├── b = 20
              │                 └── test()
              │
              ├── a → undefined
              ├── b → uninitialized
              └── test → function
                                  │
                                  ▼
                         Function Execution Context
                                  │
                         ┌────────┴────────┐
                         ▼                 ▼
                   Creation Phase    Execution Phase
                         │                 │
                         ├── c → undefined ├── c = 30
                         └── d → uninitialized
                                           │
                                           ├── d = 40
                                           ├── console.log(c)
                                           └── console.log(d)
```
---

## **Temporal Dead Zone (TDZ)**

**TDZ (Temporal Dead Zone)** is the period **between entering the scope where a `let`/`const` variable is declared and the point where the variable's declaration is initialized**.
- **Declaration:** `let x`
- **Initialization:** `x = 10`
-
Imagine JavaScript has a **room**.

You write:

```
console.log(name);

let name = "Rewan";
```

You might think:

> "JavaScript hasn't created `name` yet."

But that's **not exactly true**.

JavaScript actually knows that `name` exists **before** it reaches:

```
let name = "Rewan";
```

But JavaScript says:

> "I know `name` exists, but you are **not allowed to use it yet**."

That forbidden period is the **Temporal Dead Zone**.

# When does the TDZ end?

Look at:

```
console.log(name); // ❌ TDZ

let name = "Rewan"; // ✅ TDZ ends here

console.log(name); // ✅ "Rewan"
```

The TDZ lasts from:

```
Beginning of the scope
        ↓
     TDZ starts
        ↓
console.log(name) ❌
        ↓
let name = "Rewan"
        ↓
     TDZ ends
        ↓
console.log(name) ✅
```

So the important moment is:

```
let name = "Rewan";
```

Once JavaScript executes the declaration/initialization, `name` can be accessed.

---


```
nameg(); // TypeError: nameg is not a function

var nameg = function() {
    console.log(33);
};
```

### What happens?

You might think:

> "`nameg` is a function, so why can't JavaScript call it?"

Because this is **not a Function Declaration**. It's a **Function Expression assigned to a `var` variable**.

During the **Creation Phase**, JavaScript does approximately:

```
var nameg;
```

So the memory looks like:

```
nameg → undefined
```

Then JavaScript enters the **Execution Phase**.

It reaches:

```
nameg();
```

But at this moment:

```
nameg → undefined
```

So JavaScript is effectively trying to do:

```
undefined();
```

That's why you get:

```
TypeError: nameg is not a function
```

---

### Then this line executes:

```
var nameg = function() {
    console.log(33);
};
```

Now the function is assigned:

```
nameg → function
```

After this line, you can call it:

```
nameg();
```

and you'll get:

```
33
```

---

## Think about the two phases

### ① Creation Phase

JavaScript sees:

```
var nameg = function() {
    console.log(33);
};
```

and prepares:

```
nameg → undefined
```

**It does NOT put the function itself into `nameg` yet.**

---

### ② Execution Phase

First:

```
nameg();
```

At this moment:

```
nameg → undefined
```

❌ Error:

```
TypeError: nameg is not a function
```

The next line is never successfully reached because the error stops execution.

---

## Compare it with a Function Declaration

This works:

```
nameg();

function nameg() {
    console.log(33);
}
```

Because during the Creation Phase:

```
nameg → function
```

not:

```
nameg → undefined
```

So when execution reaches:

```
nameg();
```

the function is already available.

### The key difference

```
// Function Declaration
function nameg() {}
```

➡️ Function itself is available during creation.

```
// Function Expression
var nameg = function() {}
```

➡️ `nameg` is initially `undefined`; the function is assigned only during execution