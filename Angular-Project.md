# Forms Module
01. Open in an Angular Project
>app.modules.ts

02. Add to Imports
>FormsModule
```TypeScript
imports: [
    BrowserModule,
    AppRoutingModule,
    NgbModule,
    FormsModule
  ],
```

# Reactive Forms Module
01. Open in an Angular Project
>app.modules.ts

03. Add to Imports
>ReactiveFormsModule
```TypeScript
imports: [
    BrowserModule,
    AppRoutingModule,
    NgbModule,
    ReactiveFormsModule
  ],
```

# Interface
01. Create a new File
>name.ts

02. Type in
```TypeScript
export interface Name {}
```

03. Add your variables
```TypeScript
export interface Name {
  id: number;
  name: string;
}
```

# RouterLink

01. Open in an Angular Project
>app-routing.module.ts

02. Add Components in the Routers 
```TypeScript
const routes: Routes = [
  {path: 'name', component: NamesComponent},
  {path: 'name2', component: Names2Component}
];
```

03. Add RouterLink to HTML
```html
<div class="collapse navbar-collapse" id="navbarNav">
    <ul class="navbar-nav">
        <li class="nav-item">
            <a class="nav-link active" aria-current="page" routerLink="name">Name</a>
        </li>
    </ul>
</div>
```
