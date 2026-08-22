Basic → SEO → Links → CSS → Social Media → JavaScript
```html
<!DOCTYPE html>
<html lang="en">

<head>

    <!-- =========================
         BASIC HTML
    ========================== -->

    <!-- Character Encoding -->
    <meta charset="UTF-8">

    <!-- Responsive Design -->
    <meta name="viewport" content="width=device-width, initial-scale=1.0">


    <!-- ====== SEO ======= -->

    <!-- Page Title -->
    <title>My Website | Home</title>

    <!-- Page Description -->
    <meta name="description"
          content="This is a description of my website.">

    <!-- Keywords - less important for modern SEO -->
    <meta name="keywords"
          content="HTML, CSS, JavaScript, Web Development">

    <!-- Author blog -->
    <meta name="author"
          content="Your Name">

    <!-- Search Engine Instructions -->
    <meta name="robots"
          content="index, follow">


    <link rel="canonical"
          href="https://www.example.com/">


    <!-- ======= FAVICON ========= -->

    <link rel="icon"
          href="/images/favicon.ico"
          type="image/x-icon">


    <!-- ========= EXTERNAL CSS ========== -->

    <link rel="stylesheet"
          href="https://cdn.example.com/style.css">


    <!-- ========= INTERNAL CSS ========== -->

    <style>

        body {
            margin: 0;
            font-family: Arial, sans-serif;
        }

        header {
            padding: 20px;
        }

    </style>


    <!-- ==== OPEN GRAPH  ( Facebook / WhatsApp / LinkedIn) ==== -->

    <meta property="og:title"
          content="My Website | Home">

    <meta property="og:description"
          content="This is my website description.">

    <meta property="og:image"
          content="https://www.example.com/images/share-image.jpg">

    <meta property="og:url"
          content="https://www.example.com/">

    <meta property="og:type"
          content="website">

    <meta property="og:site_name"
          content="My Website">


    <!-- ====== TWITTER / X CARD ============ -->

    <meta name="twitter:card"
          content="summary_large_image">

    <meta name="twitter:title"
          content="My Website | Home">

    <meta name="twitter:description"
          content="This is my website description.">

    <meta name="twitter:image"
          content="https://www.example.com/images/share-image.jpg">


    <!-- ===== EXTERNAL JAVASCRIPT ========= -->

    <script src="https://cdn.example.com/script.js"
            defer>
    </script>

</head>


<body>

    <!-- ===  PAGE CONTENT ====== -->

    <header>
        <h1>My Website</h1>
    </header>

    <main>

        <h2>Welcome</h2>

        <p>
            This is my website.
        </p>

    </main>


    <!-- === INTERNAL JAVASCRIPT ===== -->

    <script>

        console.log("Page loaded");

    </script>

</body>

</html>
```
==<!DOCTYPE>==
- declaration represents the document type, and helps browsers to display web pages correctly.
- not case sensitive
===Canonical URL ===
- This is the main/preferred URL for this page.
Imagine you have:
https://example.com/products
https://example.com/products?category=all
https://example.com/products?sort=price
tell Google that the main URL is `<link rel="canonical" href="https://example.com/products">`
===defer===
The browser generally:
1. Starts parsing HTML.
2. Finds the `<script>`.
3. **Stops parsing HTML.**
4. Downloads the JavaScript.
5. Executes the JavaScript.
6. Continues parsing the HTML.
The browser when using defer :
7. Starts parsing HTML.
8. Finds the `<script>`.
9. **Downloads the JavaScript in the background.**
10. Continues parsing the HTML.
11. Finishes parsing the HTML.
12. Executes the JavaScript.
Download now, execute later — after HTML parsing is finished.
===og:url===
specific page being shared
Ex: share on whatsapp
https://www.eclipse.org/
https://ntgegypt.com/
https://www.w3schools.com/html/html_styles.asp
https://rawabita.com/

===favicon.ico===
    ↓
16×16
32×32
48×48
<link rel="icon"
      href="/images/favicon-32.png"
      type="image/png"
      sizes="32x32">

<link rel="icon"
      href="/images/favicon-16.png"
      type="image/png"
      sizes="16x16">
      
 sizes tells browser there is imge with size (16x16)  
 ===robots===
    ![[Pasted image 20260820081038.png]]
## Tags
### Heading   
from h1 big font to h6 small font 
```
<h1></h1>
<h2></h2>
.....
<h6></h6>
```   
### Paragraph
`<p>This is a paragraph.</p>`
### HTML Links
```
<img 
  src="w3schools.jpg"
  alt="W3Schools.com"
  width="104"
  height="142"
  srcset="
    w3schools-small.jpg 480w,
    w3schools-medium.jpg 800w,
    w3schools-large.jpg 1200w
  "
  sizes="(max-width: 600px) 100vw, 50vw"
  loading="lazy"  or eager
>
```
===lazy===  Loads the image when it is **near the viewport**, usually as the user scrolls toward it 
===eager=== Loads the image **immediately** when the page loads. **Default behavior.** 

Screen 400px
      ↓
w3schools-small.jpg

Screen 800px
      ↓
w3schools-medium.jpg

Screen 1200px
      ↓
w3schools-large.jpg

## Formatting Elements
- `<b>` - Bold text  
<p><b>This text is bold</b></p>
- `<strong>` - Important text
  <p><strong>This text is important!</strong></p>
- `<i>` - Italic text
<p><i>This text is italic.</i></p>
- `<em>` - Emphasized text
<p><em>This text is emphasized.</em></p>
- `<mark>` - Marked text
<p>Do not forget to buy <mark>milk</mark> today.</p>
- `<small>` - Smaller text
<p><small>This is some smaller text.</small></p>
- `<del>` - Deleted text
<p>My favorite color is <del>blue</del> red.</p>
- `<ins>` - Inserted text
<p>My favorite color is <del>blue</del> <ins>red</ins>.</p>
- `<sub>` - Subscript text under
<p>This is <sub>subscripted</sub> text.</p>
- `<sup>` - Superscript text front 
<p>This is <sup>superscripted</sup> text.</p>
![[Pasted image 20260820101656.png]]
----
- `_self` - Default. Opens the document in the same window/tab as it was clicked
- `_blank` - Opens the document in a new window or tab
- `_parent` - Opens the document in the parent frame
- `_top` - Opens the document in the full body of the window
```
<a href="https://www.w3schools.com/" target="_blank">Visit W3Schools!</a>
```
Picture
```
<picture>

  <source media="(min-width:650px)" srcset="images/img_pink_flowers.jpg">

  <source media="(min-width:465px)" srcset="images/img_white_flower.jpg">

  <img src="images/img_orange_flowers.jpg" alt="Flowers" style="width:auto;">

</picture>
```
### semantic html
![[Pasted image 20260819214458.png]]

| Tag            | Purpose                                                                   |
| :------------- | :------------------------------------------------------------------------ |
| `<header>`     | Introductory content, logos, or site navigation.                          |
| `<nav>`        | A block containing navigation links.                                      |
| `<main>`       | The central, unique content of the document. (Only one per page).         |
| `<section>`    | A standalone section of a page (e.g., "Services", "Testimonials").        |
| `<article>`    | Self-contained content that could be reused elsewhere (e.g., blog posts). |
| `<aside>`      | Content indirectly related to the main content (e.g., sidebars, ads).     |
| `<figure>`     | Encapsulates media like images, diagrams, or code snippets.               |
| `<figcaption>` | A caption/description for a `<figure>`.                                   |
| `<footer>`     | The footer for a page or a section (copyright, links).                    |
| `<details>`    | A disclosure widget the user can open/close.                              |
| `<summary>`    | The visible heading for a `<details>` element.                            |
| `<time>`       | Represents a specific period in time or a date.                           |
| `<mark>`       | Highlighted text for reference or usage.                                  |
```
<details>  
  <summary>Epcot Center</summary>  
  <p>Epcot is a theme park at Walt Disney World Resort featuring exciting attractions, international pavilions, award-winning fireworks and seasonal special events.</p>  
</details>
```
