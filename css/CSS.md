## CSS Specificity
| Specificity |              |                           |     |
| ----------- | ------------ | ------------------------- | --- |
| 🥇 1        | `!important` | `color: red !important;`  |     |
| 🥈 2        | Inline CSS   | `<div style="color:red">` |     |
| 🥉 3        | ID           | `#box`                    |     |
| 4           | Class        | `.box`                    |     |
| 5           | Attribute    | `[type="text"]`           |     |
| 6           | Pseudo-class | `:hover`, `:focus`        |     |
| 7           | Element      | `div`, `p`, `h1`          |     |
| 8           | Universal    | `*`                       |     |
## Flex vs Grid
### flex 
🍎  🍌  🍊  🍇
Flex = One Dimension
.container {
    display: flex;
    flex-direction: row / column;
    justify-content: center / flex-start / flex-end;
    justify-content: space-between / space-evenly;
    align-items: center;
}
align-items :
دي بتتحكم في الاتجاه **العكسي للـ Main Axis**  
flex-direction: row;
Main Axis
──────────────→

Cross Axis
     ↓
 flex-direction: column;
 Cross Axis ← →

Main Axis
    ↓
    ↓
    ↓
    
### Grid
       Column
         ↓
   🍎   🍌   🍊
   🍇   🥝   🍉
   🍒   🍑   🍍
   
Grid = Two Dimensions
.container {
    display: grid;
    grid-template-columns: 100px 100px 100px;
    grid-template-columns: 1fr 1fr 1fr;
    grid-template-columns: 1fr 2fr;
    grid-template-rows: 100px 200px;
    
}
☕ Coffee     🍰 Cake      🥐 Croissant
🍕 Pizza     🍔 Burger    🌮 Taco
🍦 Ice Cream  🍩 Donut    🍪 Cookie
.products {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}
.page {
    display: grid;

    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";
}
```
<div class="header">Header</div>

<div class="sidebar">Sidebar</div>

<div class="main">Main</div>

<div class="footer">Footer</div>
```
```
.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main {
    grid-area: main;
}

.footer {
    grid-area: footer;
}
```
![[Pasted image 20260819223627.png]]

```
.page {
    height: 100vh;

    display: grid;

    grid-template-columns: 250px 1fr;

    grid-template-rows: 80px 1fr 60px;

    grid-template-areas:
        "header header"
        "sidebar main"
        "footer footer";
}

.header {
    grid-area: header;
}

.sidebar {
    grid-area: sidebar;
}

.main {
    grid-area: main;
}

.footer {
    grid-area: footer;
}

```
![[Pasted image 20260819223601.png]]

---

### display: none vs visibility: hidden
### display: none 
The element **disappears completely from the page as if it doesn't exist.**
### visibility: hidden
The element **disappears, but its space remains reserved.**

---
### Block vs  inline vs inline-block
### display: block
| Element         | Default display |     |
| --------------- | --------------- | --- |
| `<div>`         | `block`         |     |
| `<p>`           | `block`         |     |
| `<h1>` → `<h6>` | `block`         |     |
| `<section>`     | `block`         |     |
| `<article>`     | `block`         |     |
| `<header>`      | `block`         |     |
| `<footer>`      | `block`         |     |
| `<nav>`         | `block`         |     |
| `<main>`        | `block`         |     |
| `<aside>`       | `block`         |     |
| `<ul>`          | `block`         |     |
| `<ol>`          | `block`         |     |
| `<li>`          | `list-item`     |     |
| `<form>`        | `block`         |     |
###  display: inline
| Element    | Default display |     |
| ---------- | --------------- | --- |
| `<span>`   | `inline`        |     |
| `<a>`      | `inline`        |     |
| `<strong>` | `inline`        |     |
| `<b>`      | `inline`        |     |
| `<em>`     | `inline`        |     |
| `<i>`      | `inline`        |     |
| `<small>`  | `inline`        |     |
| `<mark>`   | `inline`        |     |
| `<label>`  | `inline`        |     |
| `<abbr>`   | `inline`        |     |
| `<code>`   | `inline`        |     |
| `<sub>`    | `inline`        |     |
| `<sup>`    | `inline`        |     |
### Inline-block
It makes the element:
- **Stay next to other elements** → like `inline`
- **Allow you to set `width` and `height`** → like `block`
---
### center elements
### Flexbox
```
.parent {
    display: flex;
    justify-content: center; /* أفقي */
    align-items: center;     /* رأسي */
}
<div class="parent">
    <div class="child">Hello</div>
</div>
```
The `.parent` **must have a height** for vertical centering to work, such as `height: 100vh`.
### Grid
```
.parent {
    display: grid;
    place-items: center;
}
or
.parent {
    display: grid;
    justify-items: center;
    align-items: center;
}
or
.parent {
    display: grid;
    place-content: center;
}
```
place-items: center;  It **centers the item itself** inside the grid area.
place-content: center; It **centers the entire grid content**.

---
### position: absolute 
===horizontal===
```
.parent {
    position: relative;
}

.child {
    position: absolute;
    left: 50%;
    top: 50%;
    transform: translate(-50%, -50%);
}
```
transform: translate(-50%, -50%);  So, we move it back by **half of its own size**
===vertical===
```
top: 50%;
transform: translateY(-50%);
```
---
## box-sizing: content-box vs border-box
### content-box
```
box-sizing: content-box;
.box {
    width: 300px;
    padding: 20px;
    border: 5px solid black;
}
```
The **actual width** becomes:

```
300px (content)
+ 40px (left + right padding)
+ 10px (left + right border)
= 350px
```
### border-box
```
.box {
    width: 300px;
    padding: 20px;
    border: 5px solid black;
    box-sizing: border-box;
}
```
Now the **total width stays 300px**.
The `300px` includes:
- Content
- Padding
- Border
## add this at the beginning of css
```
*,
*::before,
*::after {
    box-sizing: border-box;
}
```
---
