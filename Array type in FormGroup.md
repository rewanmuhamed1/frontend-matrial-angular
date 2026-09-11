```
experiences: new FormArray<FormGroup<{
  companyName: FormControl<string | null>;
  position: FormControl<string | null>;
  fromDate: FormControl<string | null>;
  toDate: FormControl<string | null>;
}>>>([])
```

```
registerForm = new FormGroup({

  fullName: new FormControl<string>(''),

  email: new FormControl<string>(''),

  password: new FormControl<string>(''),

  experiences: new FormArray<
    FormGroup<{
      companyName: FormControl<string>;
      position: FormControl<string>;
      fromDate: FormControl<string>;
      toDate: FormControl<string>;
    }>
  >([])

});
```
create Experience 
```
createExperience(): FormGroup<{
  companyName: FormControl<string>;
  position: FormControl<string>;
  fromDate: FormControl<string>;
  toDate: FormControl<string>;
}> {

  return new FormGroup({

    companyName: new FormControl(
      '',
      {
        nonNullable: true,
        validators: Validators.required
      }
    ),

    position: new FormControl(
      '',
      {
        nonNullable: true,
        validators: Validators.required
      }
    ),

    fromDate: new FormControl(
      '',
      {
        nonNullable: true,
        validators: Validators.required
      }
    ),

    toDate: new FormControl(
      '',
      {
        nonNullable: true,
        validators: Validators.required
      }
    )

  });

}
```

cleaner way 
```
type ExperienceForm = FormGroup<{
  companyName: FormControl<string>;
  position: FormControl<string>;
  fromDate: FormControl<string>;
  toDate: FormControl<string>;
}>;
```
then in FormGroup
```
experiences: FormArray<ExperienceForm>
```