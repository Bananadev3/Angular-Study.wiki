# Constructor
01. Into names.component.ts
02. Prepare Constructor
```typescript
@Component({
  selector: 'app-names',
  templateUrl: './names.component.html',
  styleUrl: './names.component.css'
})
export class NamesComponent implements OnInit {
  arrayName: Name[] = [];
  nameFormGroup: FormGroup;

  constructor(
    private formBuilder: FormBuilder,
    private nameService: NameService
  ) {
    this.nameFormGroup = formBuilder.group({
      id: [''],
      name: [''],
      name2: [''],
      prize: [false]
    })
  }
```

# OnInit
01. Create Function
>loadName()
```typescript
loadName() {
    thisnameService.getName().subscribe({
      next: data => this.arrayName = data,
    });
  }
```
02. Create Function OnInit
```typescript
ngOnInit(): void {
    this.loadName();
  }
```

# save && update
01. in the class Create
```typescript
isEditing: boolean = false;
submitted: boolean = false;
```

02. Create update
```typescript
update(variable: Name) {
    this.isEditing = true;
    this.nameFormGroup.setValue(variable);
  }
}
```

03. Create save
```typescript
save() {
    this.submitted = true;
    
    if (this.authorFormGroup.valid) {
      if (this.isEditing) {
        this.authorService.update(this.authorFormGroup.value).subscribe({
          next: () => {
            this.loadAuthor();
            this.isEditing = false;
            this.submitted = false;
            this.authorFormGroup.reset();
          },
        });
      } else {
        this.authorService.save(this.authorFormGroup.value).subscribe({
          next: data => {
            this.arrayAuthor.push(data);
            this.authorFormGroup.reset();
            this.submitted = false;
          },
        });
      }
    }
  }
```

# delete
01. Create delete
```typescript
delete(variable: Author) {
    this.authorService.delete(variable).subscribe({
      next: () => this.loadAuthor(),
    });
  }
```

# Catch Variables From Another Array
01. change name2 to name2Id
>In the Interface, change name2: string -> name2id: number

02. Add Array Name2
```typescript
export class NamesComponent implements OnInit {
  arrayName: Name[] = [];
  arrayName2: Name2[] = [];
  nameFormGroup: FormGroup;

  constructor(
    private formBuilder: FormBuilder,
    private nameService: NameService,
    private name2Service: Name2Service
  ) {
    this.nameFormGroup = formBuilder.group({
      id: [''],
      name: [''],
      name2id: [''],
      prize: [false]
    })
  }
```

03. Add Name2 OnInit 
```typescript
ngOnInit(): void {
    this.loadName();
    this.loadName2();
  }

loadName2() {
    this.name2Service.getName2().subscribe({
      next: data => this.arrayName2 = data,
    });
  }
```

04. Add getName2 and CompareName2
```typescript
getName2name(name2Id: number): Name2 | undefined {
    return this.arrayName2.find(n => n.id === name2Id);
  }

  compareNames(name2.1: Name2, name2.2: Name2): boolean {
    return name2.1 && name2.2 ? name2.1.id === name2.2.id : name2.1 === name2.2;
  }
```
