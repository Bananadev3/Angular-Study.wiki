01. Open in an Angular Project
>app-routing.module.ts

02. Add Components in the Routers 
```typescript
const routes: Routes = [
  {path: 'name', component: NamesComponent},
  {path: 'name2', component: Names2Component}
];
```

03. Add RouterLink to Navbar
```html
<div class="collapse navbar-collapse" id="navbarNav">
    <ul class="navbar-nav">
        <li class="nav-item">
            <a class="nav-link active" aria-current="page" **routerLink="name"**>Name</a>
        </li>
    </ul>
</div>
```