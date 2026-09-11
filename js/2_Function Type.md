### Named Function
```
function greet() {
  return "Hello!";
}
console.log(greet());
```

### Anonymous Function
```
const greet = function() {
  return "Hi there!";
};
console.log(greet());
```
### Function Expression
```
const add = function(a, b) {
  return a + b;
};
console.log(add(2, 3));
```
### Arrow Function (ES6)
```
const square = n => n * n;
console.log(square(4));
```
###  Immediately Invoked Function Expression (IIFE)
```
(function () {
    console.log("This runs immediately!");
})();
```
### Callback Functions
A **callback function** is a function that you **give to another function**, so that the other function can **call it later**.
Callbacks are widely used in
- API requests (fetching data)
- Reading files (Node.js file system)
- Event listeners (clicks, keyboard inputs)
- Database queries (retrieving data)
```
function num(n, callback) {
    return callback(n);
}

const double = (n) => n * 2;

console.log(num(5, double  ));
```
Ex:
```
document.getElementById("myButton").addEventListener("click", function () {
    console.log("Button clicked!");
});
```
### Rest ...
```
function sum(...numbers) {
    console.log(numbers);
}

sum(10, 20, 30, 40);

output : [10, 20, 30, 40]
```

```
function sum(...numbers) {
    let result = 0;

    for (let number of numbers) {
        result += number;
    }

    return result;
}

console.log(sum(10, 20, 30));
```

```
function student(name, ...grades) {
    console.log(name);
    console.log(grades);
}

student("Rewan", 90, 80, 95);
```
## Array Destructuring
```
const numbers = [10, 20, 30, 40, 50];

const [first, ...rest] = numbers;

console.log(first);
console.log(rest);

output : 
10
[20, 30, 40, 50]
```
## Object Destructuring
```
const user = {
    name: "Rewan",
    age: 30,
    city: "Alexandria"
};

const { name, ...rest } = user;
==
const name = user.name;

const rest = {
    age: user.age,
    city: user.city
};

console.log(name);
console.log(rest);

outuput :
Rewan
{
    age: 30,
    city: "Alexandria"
}
```

## Spread ...
Merge Array
```
const a = [1, 2];
const b = [3, 4];

const result = [a, b];

console.log(result);

output: [[1, 2], [3, 4]]
```

```
const result = [...a, ...b];

console.log(result);
output : [1, 2, 3, 4]
```

add element to array 
```
const numbers = [2, 3, 4];

const newNumbers = [1, ...numbers, 5];

console.log(newNumbers);
output : [1, 2, 3, 4, 5]
```
copy array 
```
const original = [10, 20, 30];

const copy = [...original];

output :
original → [10, 20, 30]
copy     → [10, 20, 30]
```

add Property  in object 
```
const user = {
    name: "Rewan",
    age: 30
};

const newUser = {
    ...user,
    city: "Alexandria"
};
```

edit Property
```
const user = {
    name: "Rewan",
    age: 30
};

const updatedUser = {
    ...user,
    age: 31
};
```

### Callback Hell (Nested Callbacks)
