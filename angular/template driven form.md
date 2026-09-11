# two-way binding
===in .html==
```
 <h2>Hello {{ firstName }}!</h2>
 <input type="text" [(ngModel)]="firstName" />
```
==in .ts==
`firstName = 'Ada';`
==Import the FormsModule from @angular/forms===

---
# template-driven form
in .html
```
<label for="name">Name</label>

<input type="text" class="form-control" id="name" required [(ngModel)]="name" name="name" #firstname="ngModel">

<div [hidden]="name.valid || name.pristine" class="alert alert-danger">

    Name is required

</div>
```
===Pristine means the user hasn't changed the value since it was displayed in this form.===
- `touched` → user has focused and left the input.
- `pristine` → user has not changed the value.
- `dirty` → user has changed the value.
```
<div class="form-group">
 <label>First Name</label> 
 <input type="text" name="firstName" [(ngModel)]="firstName" #firstname="ngModel" minlength="2" maxlength="30" required placeholder="Enter your first name">
  @if (firstName.invalid && firstName.touched) { 
  <span class="error"> 
  @if (firstName.errors?.['required']) or firstName.hasErrors('required')
  { First name is required } 
  @if (firstName.errors?.['minlength'])
   { First name must be at least 2 characters }
    </span> } </div>
```
===Why the `?`===
This is the **optional chaining operator**.
`errors` can be `null` when there are **no validation errors**.
it will be `null['required']`
## select option
```
<div class="form-group">
  <label>Country</label>

  <select
    name="country"
    [(ngModel)]="user.country"
    #country="ngModel"
    required
  >
    <option value="">-- Select Country --</option>
    <option value="egypt">Egypt</option>
    <option value="saudi">Saudi Arabia</option>
    <option value="uae">UAE</option>
    <option value="usa">USA</option>
  </select>

  <div
    [hidden]="country.valid || country.pristine"
    class="text-red-500 text-sm mt-1"
  >
    Please select your country
  </div>
</div>
```

```
<!-- Country --> 
<div class="form-group">
 <label>Country</label> 
 <select name="country" [(ngModel)]="user.country" #country="ngModel" required>
  <option value="">-- Select Country --</option>
   <option value="egypt">Egypt</option> 
   <option value="saudi">Saudi Arabia</option> 
   <option value="uae">UAE</option> 
   <option value="usa">USA</option>
    </select>
     @if (country.invalid && country.touched)
      { <span class="error"> Please select your country </span> }
       </div>
```

```
<div class="form-group">
  <label>Email</label>

  <input
    type="email"
    name="email"
    [(ngModel)]="email"
    #emailmodel="ngModel"
    required
    email
    placeholder="example@gmail.com"
  >

  <div
    [hidden]="emailmodel.valid || emailmodel.pristine"
    class="text-red-500 text-sm mt-1"
  >
    <span [hidden]="!emailmodel.errors?.['required']">
      Email is required
    </span>

    <span [hidden]="!emailmodel.errors?.['email']">
      Please enter a valid email
    </span>
  </div>
</div>
```

===! if there is no error make span error hidden===
# put form
```
<form #registerForm="ngForm" (ngSubmit)="onSubmit(registerForm)" novalidate>

```
`novalidate` tells the **browser**:

> "Don't use the browser's built-in HTML validation. Let Angular handle the validation."

`#registerForm` is an **Angular template reference variable**.

It gives you a reference to the Angular `NgForm` object for that form.

in .ts
```
onSubmit(form: NgForm) {
 if (form.invalid) {
  // Mark all controls as touched 
   Object.values(form.controls).forEach(control => control.markAsTouched());   
     return; 
  }
   if (this.password !== this.confirmPassword) { 
   alert('Passwords do not match');
    return;
     }
    console.log('Registration successful'); 
     }
```

```
onSubmit(registerForm :NgForm) {

const email = registerForm.form.value.email;

console.log('Form Data:', email);

}
```
# radio button
```
<label>Gender</label>

  

  <div>

    <input

      type="radio"

      name="gender"

      value="male"

      [(ngModel)]="gender"

      #gendermodel="ngModel"

      required

    >

    <label>Male</label>

  

    <input

      type="radio"

      name="gender"

      value="female"

      [(ngModel)]="gender"

      required

    >

    <label>Female</label>

  </div>

  

  <div

    [hidden]="gendermodel.valid || gendermodel.pristine"

    class="text-red-500 text-sm mt-1"

  >

    Please select your gender

  </div>
```
error in radio button
```
@if (!gendermodel && registerForm.submitted) { 
<span class="error"> Please select your gender </span>
 }
```

ckeckbox
```
 <label>

    <input

      type="checkbox"

      name="java"

      [(ngModel)]="java">

    Java

  </label>

  

  <br>

  

  <label>

    <input

      type="checkbox"

      name="angular"

      [(ngModel)]="angular">

    Angular

  </label>

  

  <br>

  

  <label>

    <input

      type="checkbox"

      name="spring"

      [(ngModel)]="spring">

    Spring Boot

  </label>

  <br>

  <label>

    <input

      type="checkbox"

      name="typescript"

      [(ngModel)]="typescript">

    TypeScript

  </label>
```

in .ts
```
java: boolean = false;

angular: boolean = false;

spring: boolean = false;

typescript: boolean = false;

// check in forms for 
 if (!this.java &&

      !this.angular &&

      !this.spring &&

      !this.typescript) {

    return;

  }
```

show error if forms not valid
```
if (form.invalid) {

    form.control.markAllAsTouched();

    return;

  }
```
