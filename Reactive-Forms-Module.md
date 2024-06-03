01. Open in an Angular Project
>app.modules.ts

02. Add to Imports
```
imports: [
    BrowserModule,
    AppRoutingModule,
    NgbModule,
    ReactiveFormsModule
  ],
```

03. Example
```typescript
export class NameComponent implements OnInit {
  names: Name[] = [];
  nameFormGroup: FormGroup;

  constructor(
    private formBuilder: FormBuilder,
    private nameservice: NameService
  ) {
    this.nameFormGroup = formBuilder.group({
      id: [''],
      name: ['', [Validators.minLength(3), Validators.required]],
    });
  }
```