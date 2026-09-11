https://www.typescripttutorial.net/typescript-tutorial/
There are two main reasons to use TypeScript:
- TypeScript adds a type system to help you avoid many problems with dynamic types in JavaScript.
- TypeScript implements the future features of JavaScript a.k.a [ES Next](https://www.javascripttutorial.net/es-next/) so you can use them today.
Example with js 
```
function getProduct(id){

  return {

    id: id,

    name: `Awesome Gadget ${id}`,

    price: 99.5

  }

}

const product = getProduct(1);

console.log(`The product ${product.Name} costs $${product.price}`);
// output :  The product undefined costs $99.5

const showProduct = (name, price)  => {

  console.log(`The product ${name} costs $${price}.`);
// output : `The product 99.5 costs $Awesome Gadget 1`
};

showProduct(product.price, product.name);
```
note : 
===getProduct=== :The issue with this code is that the `product` object doesn’t have the `Name` property. It has the `name` property with the first letter `n` in lowercase.
===showProduct===

# How to solve this problem with ts
```
interface Product{ id: number, name: string, price: number };

function getProduct(id) : Product{
 return { id: id, name: `Awesome Gadget ${id}`, price: 99.5 }
  }
  
const product = getProduct(1); console.log(`The product ${product.Name} costs $${product.price}`);
```
When you reference a property that doesn’t exist, the code editor will inform you immediately:
The code editor highlighted the following error on the `Name` property:
![[Pasted image 20260825191027.png]]
![[Pasted image 20260825191042.png]]

To solve the problem of passing the arguments in the wrong order, you explicitly assign types to function parameters:
```
const showProduct = (name: string, price:number) => { 
console.log(`The product ${name} costs $${price}.`); 
};

const product = getProduct(1); 
showProduct(product.price, product.name);
```
![[Pasted image 20260825191220.png]]
#  What is Type Annotation in TypeScript
```
let name: string = 'John';
let age: number = 25;
let active: boolean = true;
```
### Arrays
```
let names: string[] = ['John', 'Jane', 'Peter', 'David', 'Mary'];
```
### Objects
```
let person: {
  name: string;
  age: number;
};

person = {
  name: 'John',
  age: 25,
}; // valid
```
### Function arguments & return types
```
let greeting : (name: string) => string;

greeting = function (name: string) 
{ 
return `Hi ${name}`; 
};
```
# TypeScript Type Inference
Type inference describes where and how TypeScript infers types when you don’t explicitly [annotate](https://www.typescripttutorial.net/typescript-tutorial/typescript-type-annotations/) them.
`let counter = 0;` == `let counter: number = 0;`
```
function increment(counter: number) {
    return counter++;
}
```
It is the same as:
```
function increment(counter: number) : number {
    return counter++;
}
```

```
let items = [1, 2, 3, null];  // type ( number | null)
```
It is the same as:
```
let items: (number | string)[] = [1, 2, 3, "Cheese"];
```

# TypeScript Number
```
let price: number = 9.95 ;
let big: bigint = 9007199254740991n;
```
# TypeScript String
```
let firstName: string = `John`;
let title: string = `Web Developer`;
let profile: string = `I'm ${firstName}. 
I'm a ${title}`;

console.log(profile);
/*  
output: 
I'm John. 
I'm a Web Developer.
*/
```
# TypeScript Boolean
```
// NOT operator
const pending: boolean = true;
const result = !pending; // false
console.log(result); // false

const hasError: boolean = false;
const completed: boolean = true;

// AND operator
let result = completed && hasError; 
console.log(result); // false

// OR operator
result = completed || hasError; 
console.log(result); // true
```
# TypeScript object Type
```
let employee: object;

employee = {
    firstName: 'John',
    lastName: 'Doe',
    age: 25,
    jobTitle: 'Web Developer'
};

console.log(employee);
```
Output:
```
{
  firstName: 'John',       
  lastName: 'Doe',
  age: 25,
  jobTitle: 'Web Developer'
}
```
If you reassign a primitive value to the `employee` object, you’ll get an error :
```
employee = "Jane";
```
error
```
`error TS2322: Type '"Jane"' is not assignable to type 'object'.`
```
The `employee` object is an `object` type with a fixed list of properties. If you attempt to access a property that doesn’t exist on the `employee` object, you’ll get an error:
```
console.log(employee.hireDate);
```
Error:
```
`error TS2339: Property 'hireDate' does not exist on type 'object'.`
```

```
let employee: {
    firstName: string;
    lastName: string;
    age: number;
    jobTitle: string;
} = {
    firstName: 'John',
    lastName: 'Doe',
    age: 25,
    jobTitle: 'Web Developer'
};
```
# object vs. Object
1. `object` — lowercase ✅
```
let user: object;

user = { name: "Rewan" }; // ✅
user = [1, 2, 3];         // ✅
user = function () {};    // ✅

user = 10;       // ❌
user = "hello";  // ❌
user = true;     // ❌
```

2. `Object` — uppercase ⚠️ ```

```
let x: Object;

x = { name: "Rewan" }; // ✅
x = [1, 2, 3];         // ✅
x = "hello";           // ✅
x = 10;                // ✅
x = true;              // ✅
```

![[Pasted image 20260825194752.png]]
# any vs unknown type

**`any` = "I don't care about the type."**  
**`unknown` = "I don't know the type yet, so check it before using it."**

# any
```
let value: any = "hello";

value.toUpperCase();  // ✅
value.toFixed();      // ✅ TypeScript allows it!
value.name;           // ✅
value();              // ✅
```
But this can cause runtime errors:
```
let value: any = "hello";

console.log(value.toFixed());
```
TypeScript says ✅, but JavaScript crashes because `"hello"` doesn't have `toFixed()`.
# unknown
```
So TypeScript **forces you to check the type** before using it.
```
So TypeScript **forces you to check the type** before using it.
```
let value: unknown = "hello";

value.toUpperCase(); // ❌
```
You need to check:
```
if (typeof value === "string") {
    console.log(value.toUpperCase()); // ✅
}
```
# void Type
```
function log(message): void {
    console.log(messsage);
}
```
# TypeScript String Literal Types
```
let mouseEvent: 'click' | 'dblclick' | 'mouseup' | 'mousedown';
mouseEvent = 'click'; // valid
mouseEvent = 'dblclick'; // valid
mouseEvent = 'mouseup'; // valid
mouseEvent = 'mousedown'; // valid
mouseEvent = 'mouseover'; // compiler error
```
# TypeScript Optional Parameters
```
function multiply(a: number, b: number, c?: number): number {

    if (typeof c !== 'undefined') {
        return a * b * c;
    }
    return a * b;
}
```

# TypeScript Default Parameters
```
function applyDiscount(price: number, discount: number = 0.05): number {
    return price * (1 - discount);
}

console.log(applyDiscount(100)); // 95
```
# TypeScript Class
```
class Person {
    ssn: string;
    firstName: string;
    lastName: string;

    constructor(ssn: string, firstName: string, lastName: string) {
        this.ssn = ssn;
        this.firstName = firstName;
        this.lastName = lastName;
    }

    getFullName(): string {
        return `${this.firstName} ${this.lastName}`;
    }
}
let person = new Person(171280926, 'John', 'Doe');

```
# TypeScript Access Modifiers

- TypeScript provides three access modifiers to class properties and methods: `private`, `protected`, and `public`.
- The `private` modifier allows access within the same class.
- The `protected` modifier allows access within the same class and subclasses.
- The `public` modifier allows access from any location.
- Properties and methods have `public` access if you omit the access modifiers.

```
class Person {
  protected ssn: string;
  private firstName: string;
  private lastName: string;

  constructor(ssn: string, firstName: string, lastName: string) {
    this.ssn = ssn;
    this.firstName = firstName;
    this.lastName = lastName;
  }

  getFullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }
}
```

# TypeScript readonly

TypeScript provides the `readonly` modifier that allows you to mark the properties of a class immutable. The assignment to a `readonly` property can only occur in one of two places:

- In the property declaration.
- In the constructor of the same class.

```
class Person {
    readonly birthDate: Date;

    constructor(birthDate: Date) {
        this.birthDate = birthDate;
    }
}
```

```
let person = new Person(new Date(1990, 12, 25));
person.birthDate = new Date(1991, 12, 25); // Compile error
```

![[Pasted image 20260825204140.png]]

# TypeScript Inheritance
```
class Person {
  constructor(private firstName: string, private lastName: string) {}
  getFullName(): string {
    return `${this.firstName} ${this.lastName}`;
  }
  describe(): string {
    return `This is ${this.firstName} ${this.lastName}.`;
  }
}
```

```
class Employee extends Person {
    constructor(
        firstName: string,
        lastName: string,
        private jobTitle: string) {
        
        // call the constructor of the Person class:
        super(firstName, lastName);
    }
}
```

```
let employee = new Employee('John', 'Doe', 'Web Developer');

console.log(employee.getFullName());
console.log(employee.describe());

```
output
```
John Doe
This is John Doe.
```
# Method overriding
```
class Employee extends Person {
    constructor(
        firstName: string,
        lastName: string,
        private jobTitle: string) {

        super(firstName, lastName);
    }

    describe(): string {
        return super.describe() + `I'm a ${this.jobTitle}.`;
    }
}
```

```
let employee = new Employee('John', 'Doe', 'Web Developer');
console.log(employee.describe());
```

output
```
This is John Doe.I'm a Web Developer.
```

# TypeScript Getters and Setters

```
class Person {
  private _age: number;
  private _firstName: string;
  private _lastName: string;

  constructor(age: number, firstName: string, lastName: string) {
    this._age = age;
    this._firstName = firstName;
    this._lastName = lastName;
  }

  public get age() {
    return this._age;
  }

  public set age(theAge: number) {
    if (theAge <= 0 || theAge >= 200) {
      throw new Error('The age is invalid');
    }
    this._age = theAge;
  }

  public get firstName() {
    return this._firstName;
  }

  public set firstName(theFirstName: string) {
    if (!theFirstName) {
      throw new Error('Invalid first name.');
    }
    this._firstName = theFirstName;
  }

  public get lastName() {
    return this._lastName;
  }

  public set lastName(theLastName: string) {
    if (!theLastName) {
      throw new Error('Invalid last name.');
    }
    this._lastName = theLastName;
  }

  public getFullName(): string {
    return `${this._firstName} ${this._lastName}`;
  }
}
```
# TypeScript generic classes
```
class Stack<T> {
    private elements: T[] = [];

    constructor(private size: number) {
    }
    isEmpty(): boolean {
        return this.elements.length === 0;
    }
    isFull(): boolean {
        return this.elements.length === this.size;
    }
    push(element: T): void {
        if (this.elements.length === this.size) {
            throw new Error('The stack is overflow!');
        }
        this.elements.push(element);

    }
    pop(): T {
        if (this.elements.length == 0) {
            throw new Error('The stack is empty!');
        }
        return this.elements.pop();
    }
}

```

```
let numbers = new Stack<number>(5);

while (!numbers.isFull()) {
    let n = randBetween(1, 10);
    console.log(`Push ${n} into the stack.`)
    numbers.push(n);
}

while (!numbers.isEmpty()) {
    let n = numbers.pop();
    console.log(`Pop ${n} from the stack.`);
}
```

Similarly, you can create a stack of strings. For example:
```
let words = 'The quick brown fox jumps over the lazy dog'.split(' ');

let wordStack = new Stack<string>(words.length);

// push words into the stack
words.forEach(word => wordStack.push(word));

// pop words from the stack
while (!wordStack.isEmpty()) {
    console.log(wordStack.pop());
}

```