
In Angular, a **Reactive Form** is a way to create and manage forms where the **form structure, controls, and validation are defined in TypeScript**, rather than mainly in the HTML template.

```
import{ FormControl, FormGroup, ReactiveFormsModule, Validators, }from '@angular/forms';

imports: [ReactiveFormsModule],
```
## Reactive Form vs Template-Driven Form
![[Pasted image 20260906213059.png]]
Template-Driven Form : The **HTML controls the form**.
Reactive Form : The **TypeScript controls the form**.

---

