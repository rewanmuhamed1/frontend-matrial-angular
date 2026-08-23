# **variables**
https://www.geeksforgeeks.org/javascript/javascript-variables/
```
// Old style
var a = 10    

// Prferred for non-const
let b = 20;    

// Preferred for const (cannot be changed)
const c = 30;  

console.log(a);
console.log(b);
console.log(c);
```

```
var x = 10;
let y = 20;
const z = 30;

console.log(window.x); // 10
console.log(window.y); // undefined
console.log(window.z); // undefined
```

```
let userName = "Suman";  // Valid
let $price = 100;         // Valid
let _temp = 0;            // Valid
let 123name = "Ajay";    // Invalid
let function = "gfg"; // Invalid
let rewan-name = nn; // Invalid
```
> **`window` = the top-level object provided by the browser**
![[Pasted image 20260823092908.png]]
### example
```
<body>
    <h1 id="title">Hello</h1>
    <button id="btn">Click</button>
</body>
```
![[Pasted image 20260823093048.png]]
***scoped***
- ***function scoped***
- ***block scoped***
```
function test() {
    var name = "Rewan";

    console.log(name); // Rewan
}

test();

console.log(name); // ReferenceError
```

```
function test() {

    if (true) {
        var name = "Rewan";
    }

    console.log(name); //Rewan
}

test();
```

```
if (true) {
    var x = 10;
    let y = 20;
}

console.log(x);  // 10 (var is function-scoped)
console.log(y);  // Error (let is block-scoped)
```


## **Difference between var, let and const keywords in JavaScript**
- ****var:**** Declares variables with function or global scope and allows re-declaration and updates within the same scope.
- ****let:**** Declares variables with block scope, allowing updates but not re-declaration within the same block.
- ****const:**** Declares block-scoped variables that cannot be reassigned after their initial assignment.

https://www.geeksforgeeks.org/javascript/javascript-variables/

https://www.geeksforgeeks.org/javascript/difference-between-var-let-and-const-keywords-in-javascript/
---
# **data-types**
https://www.geeksforgeeks.org/javascript/javascript-data-types/
![[Pasted image 20260823094226.png]]
```
let n1 = 2;
let n2 = 1.3;
let s1 = "Hello There";
let s3 = `can embed ${s1}`;
let b1 = true;
let age = null;
let a;

let s1 = Symbol("Geeks");
let s2 = Symbol("Geeks");
console.log(s1 == s2);
const obj = {
    type: "Company",
    location: "Noida"
}
const  a1 = [1, 2, 3, 4, 5];
const a2 = [
	1,
	"two",
	{ name: "Object" }, 
	[3, 4, 5]
  ];
  
  function greet(name) { 
	  return "Hello, " + name + "!";
   }
   
   let currentDate = new Date(); //"2026-08-23T06:59:01.242Z"
   Regular Expression

```
## `NaN` means “Not a Number”
Usually when JavaScript tries to perform a mathematical operation that doesn't make sense.
```
console.log("hello" / 2);
```
## `NaN` is a Number
```
console.log(typeof NaN); // number
console.log(NaN === NaN); // false
```
## check for `NaN`
```
let x = "hello" / 2; nan

console.log(Number.isNaN(x)); // true
```
## `isNaN()` vs `Number.isNaN()`
```
isNaN("hello"); // true
Number.isNaN("hello"); // false
```
because `"hello"` itself is a string, not the actual `NaN` value.
```
let x = "hello" / 2;

console.log(x);                  // NaN
console.log(Number.isNaN(x));    // true
console.log(isNaN(x));           // true
```

```
let x = Number("abc");

console.log(x); // NaN
```

```
let x = Number("123");

console.log(x); // 123
```

```
let x = Number(""); 
console.log(x); // 0
```

```
typeof NaN;              // "number"

Number.isNaN(NaN);       // true
NaN === NaN;             // false
```

```
console.log(0 / 0);          // NaN
console.log(Math.sqrt(-1));  // NaN
console.log(Number("abc"));  // NaN
console.log("abc" * 5);      // NaN
console.log("abc" - 10);     // NaN
```

```
console.log(0 / 0);          // NaN
console.log(Math.sqrt(-1));  // NaN
console.log(Number("abc"));  // NaN
console.log("abc" * 5);      // NaN
console.log("abc" - 10);     // NaN
```

## Null
```
let age = null;
console.log(age) // null
```

```
console.log(typeof null); // object
typeof null === "object" // true
console.log(null == undefined); // true
console.log(null === undefined); //  false
```

```
let currentUser = null;

// Later, after login
currentUser = {
    name: "Rewan"
};
```
The programmer intentionally says: “there is no value.”
Here, `selectedUser` exists, but you've intentionally given it **no value**.
initialized with a value
## Undefined
A variable that has been declared but not initialized with a value is automatically assigned the [undefined](https://www.geeksforgeeks.org/javascript/undefined-vs-null-in-javascript/) value. It means the variable exists, but it has no value assigned to it.
Usually means **value was not assigned**
```
console.log(typeof undefined); // undefined
```

## `==` vs `===`

`==` compares values **after JavaScript may convert their types**.
```
console.log(5 == "5"); // true
```

`===` compares **both the value AND the type**.
```
console.log(5 === "5");
```


# **Hoisting**
JavaScript execution
- **Creation Phase**
- **Execution Phase**
Before executing the statements, the JavaScript engine first **prepares the execution environment**.
![[Pasted image 20260823001917.png]]
An **Execution Context** is basically the environment in which JavaScript executes a piece of code.
For example, when JavaScript starts your program:

```
var x = 10;

console.log(x);
```

it creates a **Global Execution Context**.

When you call a function:

```
function test() {
    var x = 20;
}

test();
```

JavaScript creates another execution context for `test()`.

So you can think of:

```
Global Execution Context
        │
        ├── Creation Phase
        └── Execution Phase

        ↓ test()

Function Execution Context
        │
        ├── Creation Phase
        └── Execution Phase
```
Now look at:

```
console.log(x);

var x = 10;
```

You might think:

> "How can JavaScript know about `x` when I haven't reached `var x = 10` yet?"

Because during the **Creation Phase**, JavaScript already prepared `x`.

For `var`, conceptually:

```
var x = 10;
```

is treated during preparation approximately as:

```
var x;
```

So the creation phase has:

```
x → undefined
```

Then execution starts:

```
console.log(x);
```

At this point:

```
x → undefined
```

Therefore:

```
undefined
```

Then:

```
x = 10;
```

Now:

```
x → 10
```
# Important: Hoisting does NOT literally move your code

This is a very common misunderstanding.

People sometimes say:

> "JavaScript moves variables to the top."

That's a useful beginner analogy, but technically **JavaScript doesn't physically move your code**.

Your source code remains:

```
console.log(x);

var x = 10;
```

The engine prepares the binding during the creation phase.

A better mental model is:

```
Creation Phase:

x → undefined

Execution Phase:

console.log(x) → undefined

x = 10
```
---
# Now let's understand `let`

Consider:

```
console.log(x);

let x = 10;
```

The result is:

```
ReferenceError
```

But here's the interesting part:

**`let` is also created during the Creation Phase.**

The difference is that it is **not initialized to `undefined`** in the way `var` is.

Conceptually:

```
Creation Phase:

x → uninitialized
```

Then execution starts:

```
console.log(x);
```

JavaScript says:

> `x` exists, but it has not been initialized yet.

Therefore:

```
ReferenceError
```

This period is called the:

## Temporal Dead Zone (TDZ)

---

# Compare `var` and `let`

### `var`

```
console.log(x);

var x = 10;
```

Creation Phase:

```
x → undefined
```

Execution:

```
console.log(x)
       ↓
undefined

x = 10
```

---

### `let`

```
console.log(x);

let x = 10;
```

Creation Phase:

```
x → uninitialized
```

Execution:

```
console.log(x)
       ↓
ReferenceError
```

Then:

```
x = 10;
```

would initialize it, but execution never gets there because of the error.

const Same basic idea of let 

---
# **Variable Shadowing**
Variable Shadowing in JavaScript occurs when the inner variable hides or overrides the outer variable within the local scope. In this situation
- Variable Shadowing occurs when we declare the same name for the variable in the inner and outer scope.
- The inner variable will hide or override the outer variable.
- The outer variable will become inaccessible until the code exists in the inner scope.
```
let n = 5;  // Outer variable
function a() {
    let n = 10;  // Inner variable that shadows the outer one
    console.log(n);  // 10 (inner n is used here)
}
a(); 
console.log(n);  // 5 (outer n is still used here)
```

```
let n = 10;

if (true) {
    let n = 20;  // Shadows the outer 'a'
    console.log(n);  // 20
}

console.log(n);  // 10
```
## How to Avoid Issues with Variable Shadowing?

- ****Use Descriptive Variable Names:**** Choose meaningful names to reduce the chances of accidental shadowing.
- ****Minimize Variable Scope:**** Declare variables in the smallest scope possible to limit their visibility.
- ****Enable Strict Mode:**** Use 'use strict'; to catch common mistakes, including some shadowing issues.

https://www.geeksforgeeks.org/javascript/variable-shadowing-in-javascript/
---

