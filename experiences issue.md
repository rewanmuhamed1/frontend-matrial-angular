when using index in for loop of experiences when add company1 and company 2 remove comany 1 , company 1 appear in html not company 2

reason
Ah, I understand now. You have:

```text
Company 1
Company 2
```

You remove **Company 1**, but the HTML still shows **Company 1** instead of **Company 2**.

This is usually caused by the `@for` tracking strategy. With reactive forms, use a stable control identity rather than `$index`.

Try this:

```html
<div formArrayName="experiences">

  @for (experience of experiences.controls; track experience) {

    <div [formGroup]="experience">

      <h3>Experience</h3>

      <input
        type="text"
        formControlName="companyName"
      >

      <input
        type="text"
        formControlName="position"
      >

      <input
        type="date"
        formControlName="fromDate"
      >

      <input
        type="date"
        formControlName="toDate"
      >

      <button
        type="button"
        (click)="removeExperience($index)"
      >
        Remove
      </button>

    </div>

  }

</div>
```

Notice the important change:

```html
@for (experience of experiences.controls; track experience)
```

and:

```html
<div [formGroup]="experience">
```

instead of:

```html
@for (...; track $index)
```

with:

```html
<div [formGroupName]="$index">
```

### Why?

Suppose:

```text
Array:
[ Company 1 FormGroup, Company 2 FormGroup ]
```

You remove index `0`:

```typescript
this.experiences.removeAt(0);
```

Now the actual array is:

```text
[ Company 2 FormGroup ]
```

Using:

```html
track experience
```

tells Angular:

> "Track this actual FormGroup, not just its position."

So Angular knows that **Company 2 is the same FormGroup that already existed**, and displays its values correctly.

Your TypeScript can stay:

```typescript
removeExperience(index: number): void {
  this.experiences.removeAt(index);
}
```

So the recommended Angular v20 pattern for your dynamic experiences is:

```html
@for (experience of experiences.controls; track experience) {

  <div [formGroup]="experience">

    <input formControlName="companyName">
    <input formControlName="position">
    <input type="date" formControlName="fromDate">
    <input type="date" formControlName="toDate">

    <button
      type="button"
      (click)="removeExperience($index)"
    >
      Remove
    </button>

  </div>

}
```

If this **still shows Company 1**, then there is likely another issue in your current code. Paste your current **`register.component.ts` + the experiences part of your HTML**, and I'll fix the exact line.
