01. Open in an Angular Project
>app.modules.ts

02. Add to Imports
```typescript
imports: [
    BrowserModule,
    AppRoutingModule,
    NgbModule,
    FormsModule
  ],
```

03. Example
```html
<input type="number" [(ngModel)]="num2" name="number2" placeholder="Second Number" />
```