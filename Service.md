01. To create a Service
```
ng g s nameservice
```
02. Prepare Service
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';
import { Author } from '../interfaces/author';

@Injectable({
  providedIn: 'root'
})
export class AuthorService {
apiUrl = 'http://localhost:3000/names'
}
```

# getNames
01. Get your Array
```typescript
getNames(): Observable<Name[]>{
    return this.httpClient.get<Name[]>(this.apiUrl)
  }
```

# save
01. Save your Variables into the Array
```typescript
save(name: Name): Observable<Name>{
    return this.httpClient.post<Name>(this.apiUrl, name)
  }
```

# update
01. Update your Variables
```typescript
update(name: Name): Observable<Name>{
    return this.httpClient.put<Name>(`${this.apiUrl}/${name.id}`, name)
  }
```

# delete
01. Delete your Variables
```typescript
delete(name: Name): Observable<void>{
    return this.httpClient.delete<void>(`${this.apiUrl}/${name.id}`)
  }
```

# getNameHttp ID
01. Get Variables from Http-Link
```typescript
getName(id: number): Observable<Name> {
    return this.http.get<Name>(`${this.url}/${id}`);
  }
```