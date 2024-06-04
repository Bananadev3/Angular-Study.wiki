# ReactiveFormsModule

01. Open in an Angular Project
>app.modules.ts

02. Add to Imports
>ReactiveFormsModule
```TypeScript
imports: [
    BrowserModule,
    AppRoutingModule,
    NgbModule,
    ReactiveFormsModule
  ],
```

# HttpClient
01. Open in an Angular Project
>app.modules.ts

02. Add to Imports
>HttpClientModule
```TypeScript
imports: [
    BrowserModule,
    AppRoutingModule,
    NgbModule,
    ReactiveFormsModule,
    HttpClientModule
  ],
```

***

# How To Use HttpClientModule

01. Open your Service
>name.service.ts

02. In the service make [Service](https://github.com/Bananadev3/Angular-Study/wiki/Service)

03. Implement the functions into Component [Functions](https://github.com/Bananadev3/Angular-Study/wiki/names.Component.ts)

04. In the Component.html make a table
```html
<table class="table table-striped">
        <thead>
            <tr>
                <th scope="col">ID</th>
                <th scope="col">Name</th>
                <th scope="col">Name2</th>
                <th scope="col">Prize</th>
                <th scope="col">Options</th>
            </tr>
        </thead>
        <tbody>
            <tr *ngFor="let var of arrayName">
                <th scope="row">{{ var.id }}</th>
                <td>{{ var.name }}</td>
                <td>{{ getName2(name.Name2Id)?.name }}</td>
                <td>
                  <span *ngIf="var.prize" class="badge text-bg-primary">Has a Prize</span>
                  <span *ngIf="!var.prize" class="badge text-bg-secondary">Has not a Prize</span>
                </td>
                <td>
                    <button class="btn btn-success me-2" (click)="update(var)">Update</button>
                    <button class="btn btn-danger" (click)="delete(var)">Delete</button>
                </td>
            </tr>
        </tbody>
    </table>
```
