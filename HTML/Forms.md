## input text
```
 <label for="fname">First name:</label><br>
<input type="text" id="fname" name="fname" value="John">
```
## Radio Buttons 
```  
<form>
  <input type="radio" id="html" name="fav_language" value="HTML">
  <label for="html">HTML</label><br>
  <input type="radio" id="css" name="fav_language" value="CSS">
  <label for="css">CSS</label><br>
  <input type="radio" id="javascript" name="fav_language" value="JavaScript">
  <label for="javascript">JavaScript</label>
</form>
```

**Important:** All three radio buttons use the same `name="fav_language"`.  
This makes them belong to the **same radio group**, so the user can select only one.

## Checkboxes
```
<form action="/action_page.php" method="get or post" autocomplete="on" >
  <input type="checkbox" id="vehicle1" name="vehicle1" value="Bike">
  <label for="vehicle1"> I have a bike</label><br>
  <input type="checkbox" id="vehicle2" name="vehicle2" value="Car">
  <label for="vehicle2"> I have a car</label><br>
  <input type="checkbox" id="vehicle3" name="vehicle3" value="Boat">
  <label for="vehicle3"> I have a boat</label><br><br>
  <input type="submit" value="Submit">
</form> 
```
===autocomplete="on / off"===
Fill in and submit the form, then reload the page, start to fill in the form again - and see how autocomplete works.
## Password
```
<input type="password" id="pwd" name="pwd">
```
## reset
<p>The <strong>input type="reset"</strong> defines a reset button that resets all form values to their default values:</p>
```
  <input type="reset" value="Reset">

```
## color
```
  <input type="color" id="favcolor" name="favcolor">
```
## date
```
 <input type="date" id="birthday" name="birthday">
```
## datetime-local
```
 <input type="datetime-local" id="birthdaytime" name="birthdaytime">
```
## email
```
  <input type="email" id="email" name="email">
```
## image
```
<input type="image" src="img_submit.gif" alt="Submit" width="48" height="48">
```
## file
```
  <input type="file" id="myfile" name="myfile">
```
## hidden
```
  <input type="hidden" id="custId" name="custId" value="3487">
```
## tel
```
  <input type="tel" id="phone" name="phone" pattern="[0-9]{3}-[0-9]{2}-[0-9]{3}">
```
## range
```
  <input type="range" id="vol" name="vol" min="0" max="50">
```
## number
```
  <input type="number" id="quantity" name="quantity" min="0" max="100" step="10" value="30">
```
## selected Option
```
<label for="cars">Choose a car:</label>
  <select id="cars" name="cars">
    <option value="volvo">Volvo</option>
    <option value="saab">Saab</option>
    <option value="fiat" selected>Fiat</option>
    <option value="audi">Audi</option>
  </select>
```

```
<label for="cars">Choose a car:</label>
  <select id="cars" name="cars" size="3" multiple>
    <option value="volvo">Volvo</option>
    <option value="saab">Saab</option>
    <option value="fiat">Fiat</option>
    <option value="audi">Audi</option>
  </select>
```
![[Pasted image 20260822200717.png]]
## Textarea
```
<textarea name="message" rows="10" cols="30">The cat was playing in the garden.</textarea>
```
## Button
```
<button type="button" onclick="alert('Hello World!')">Click Me!</button>
```
## Fieldset
```
<fieldset>
    <legend>Personalia:</legend>
    <label for="fname">First name:</label><br>
    <input type="text" id="fname" name="fname" value="John" readonly disabled ><br>
    <label for="lname">Last name:</label><br>
    <input type="text" id="lname" name="lname" value="Doe"><br><br>
    <input type="submit" value="Submit">
  </fieldset>
```
![[Pasted image 20260822201044.png]]
## Attributes
### size
- The input `size` attribute specifies the visible width, in characters, of an input field.
- The default value for `size` is 20
### maxlength
maximum number of characters allowed in an input field
### min & max
The input `min` and `max` attributes specify the minimum and maximum values for an input field.
### multiple
```
<form>  
  <label for="files">Select files:</label>  
  <input type="file" id="files" name="files" multiple>  
</form>
```
### pattern
pattern="[A-Za-z]{3}"
### placeholder
### required
```
<input type="number" id="points" name="points" step="3">
```
step="3", legal numbers could be -3, 0, 3, 6, etc.
### autofocus


