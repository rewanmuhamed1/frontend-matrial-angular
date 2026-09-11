### Callback Function vs Higher-Order Function
```
function processUser(callback) {
    callback("Rawan");
}

function greet(name) {
    console.log("Hello " + name);
}

processUser(greet);
```
===processUser=== -> Higher-Order Function ( I am a function being passed. )
===greet=== -> Callback Function ( I am a function receiving or returning another function )

---
```
const users = [
    {
        id: 1,
        name: "Ahmed",
        age: 25,
        salary: 8000,
        department: "IT",
        active: true,

        posts: [
            {
                id: 101,
                title: "Learning Java",
                likes: 120,
                published: true
            },
            {
                id: 102,
                title: "Spring Boot Basics",
                likes: 85,
                published: true
            }
        ]
    },

    {
        id: 2,
        name: "Sara",
        age: 30,
        salary: 12000,
        department: "HR",
        active: true,

        posts: [
            {
                id: 103,
                title: "How to Write a CV",
                likes: 200,
                published: true
            },
            {
                id: 104,
                title: "Interview Tips",
                likes: 150,
                published: false
            }
        ]
    },

    {
        id: 3,
        name: "Omar",
        age: 28,
        salary: 10000,
        department: "IT",
        active: false,

        posts: [
            {
                id: 105,
                title: "JavaScript Basics",
                likes: 300,
                published: true
            },
            {
                id: 106,
                title: "Learning Angular",
                likes: 180,
                published: true
            },
            {
                id: 107,
                title: "CSS Tricks",
                likes: 90,
                published: false
            }
        ]
    },

    {
        id: 4,
        name: "Mona",
        age: 35,
        salary: 15000,
        department: "Finance",
        active: true,

        posts: [
            {
                id: 108,
                title: "Financial Planning",
                likes: 250,
                published: true
            }
        ]
    },

    {
        id: 5,
        name: "Youssef",
        age: 22,
        salary: 6000,
        department: "IT",
        active: true,

        posts: [
            {
                id: 109,
                title: "HTML Basics",
                likes: 70,
                published: true
            },
            {
                id: 110,
                title: "CSS Flexbox",
                likes: 110,
                published: true
            }
        ]
    }
];
```

**forEach**
Loop through objects
print user name , department ,posts
```
users.forEach( (user) => {

    console.log( "username :" + user.name + " "  + " department :"+ user.department) ;

    user.posts.forEach((post , i)=>{

    console.log( `post title ${i}:`  + post.title ) ;

    })

} );
```

**`find()` vs `filter()`**
`find()` returns **the first element** that matches the condition.
```
const users = [
  { id: 1, name: "Ali" },
  { id: 2, name: "Sara" },
  { id: 3, name: "Omar" }
];

const user = users.find(user => user.id === 2);

console.log(user);
```
`filter()` returns **ALL elements** that match the condition, inside a **new array**.
```
const users = [
  { id: 1, name: "Ali", age: 20 },
  { id: 2, name: "Sara", age: 25 },
  { id: 3, name: "Omar", age: 20 }
];

const result = users.filter(user => user.age === 20);

console.log(result);
```
![[Pasted image 20260823213212.png]]
find()   → "Find me ONE"
filter() → "Give me ALL that match"

---
**map**
`map()` → Create a new array , add more info to array field
transform an array by applying a callback function to each element.
```
const n = [1, 2, 3, 4, 5];
const square = n.map((num) => num * num);
console.log(square);
```
**some**
checks if at least one array element satisfies a condition.
```
const n = [1, 2, 3, 4, 5];
const hasNeg = n.some((num) => num < 0);
console.log(hasNeg); //false
```
**every**
checks if all array elements satisfy a condition
```
const n = [1, 2, 3, 4, 5];
const allPos = n.every((num) => num > 0);
console.log(allPos)
```
**reduce**
 reduce an array to a single value.
```
const n = [1, 2, 3, 4, 5];
const sum = n.reduce(function(acc, curr) {
    return acc + curr;
}, 0);
console.log(sum); //15
```
## continue to users examples

Get Ahmed's posts
```
const ahmed =  users.find(( user) => user.id === 1);
console.log(ahmed.posts);

```

Get all post titles for Ahmed
```
const ahmedposts = users.find(user =>  user.id === 1 ).posts.map(

    (post) => post.title );

console.log("ahmed posts : " + ahmedposts)
```

Get Ahmed's posts with more than 100 likes
```
const popular_post = users.find( (user) => user.id === 1 ).posts.filter((post)=>post.likes > 100);

console.log(  popular_post);
```





