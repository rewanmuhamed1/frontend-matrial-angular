`{ nonNullable: true }` tells Angular:

> **This FormControl should never have a `null` value.**

### Without `nonNullable`

```ts
const name = new FormControl('');
```

Angular's type is effectively:

```ts
FormControl<string | null>
```

So Angular allows:

```ts
name.setValue(null); // ✅ allowed
```

because the control can contain either a `string` or `null`.

---

### With `nonNullable: true`

```ts
const name = new FormControl('', {
  nonNullable: true
});
```

Now the type is:

```ts
FormControl<string>
```

And:

```ts
name.setValue(null); // ❌ error
```

Only strings are allowed.

---

### In your code

You have:

```ts
languages.push(
  new FormControl(checkbox.value, {
    nonNullable: true
  })
);
```

`checkbox.value` is a string, so you're saying:

```text
This FormControl contains a string
and it must always remain a string.
```

Therefore your `FormArray`:

```ts
language: new FormArray<FormControl<string>>([])
```

fits perfectly with:

```ts
new FormControl(checkbox.value, {
  nonNullable: true
})
```

### One important detail

`nonNullable` also affects `reset()`.

Without it:

```ts
const name = new FormControl('John');

name.reset();

console.log(name.value);
```

Result:

```text
null
```

With it:

```ts
const name = new FormControl('John', {
  nonNullable: true
});

name.reset();

console.log(name.value);
```

Result:

```text
John
```

So `nonNullable: true` means **don't allow `null`, and reset back to the initial value instead of `null`**.