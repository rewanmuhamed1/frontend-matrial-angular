```
<!DOCTYPE html>

<html>

<head>

<style>

table {

  font-family: arial, sans-serif;

  border-collapse: collapse;

  width: 100%;

}

  

td, th {

  border: 1px solid #dddddd;

  text-align: left;

  padding: 8px;

}

  

/*tr:nth-child(even) {

  background-color: #dddddd;

}*/

</style>

</head>

<body>

  

<h2>HTML Table</h2>

  

<table>

 <caption>Monthly savings</caption>

<colgroup>

    <col span="2" style="background-color:rgba(0, 128, 0, 0.464); color:#fff;">

    <col style="background-color:yellow">

  </colgroup>

<thead>

  <tr>

    <th>Company</th>

    <th>Contact</th>

    <th>Country</th>

  </tr>

  </thead>

  <tbody>

  <tr>

    <td>Alfreds Futterkiste</td>

    <td colspan="2">Maria Anders</td>

   <!--   <td>Germany</td>   -->

        <td>Germany</td>  

  </tr>

  <tr >

    <td rowspan="2">Centro comercial Moctezuma</td>

   <td rowspan="3">Francisco Chang</td>

    <td>Mexico</td>

  </tr>

  <tr>

     <td>Ernst Handel</td>
    <!-- <td>Roland Mendel</td> -->

      <td>Roland Mendel</td>

    <td>Austria</td>

  </tr>

  <tr>

    <td>Island Trading</td>

    <td>Helen Bennett</td>

    <td>UK</td>

  </tr>

  <tr>

    <td>Laughing Bacchus Winecellars</td>

    <td>Yoshi Tannamuri</td>

    <td>Canada</td>

  </tr>

  <tr>

    <td>Laughing Bacchus Winecellars</td>

    <td>Yoshi Tannamuri</td>

    <td>Canada</td>

  </tr>

  </tbody>

  <tfoot>

  <tr>

    <td>Magazzini Alimentari Riuniti</td>

    <td>Giovanni Rovelli</td>

    <td>Italy</td>

  </tr>

  </tfoot>

</table>

  

</body>

</html>

```
![[Pasted image 20260822162907.png]]

===colgroup===
- The `<colgroup>` tag specifies a group of one or more columns in a table for formatting.
- The `<colgroup>` tag is useful for applying styles to entire columns, instead of repeating the styles for each cell, for each row.
```
Note: The <colgroup> tag must be a child of a <table> element, after any <caption> elements and before any <thead>, <tbody>, <tfoot>, and <tr> elements.

```
![[Pasted image 20260822161924.png]]

---

===caption:===
must be inserted immediately after the `<table>` . 
===`colspan`===
merge columns horizontally 
===`rowspan`===
merge rows vertically

---













