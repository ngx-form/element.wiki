You can import them from `@ngx-form/core`

**component** type:
```typescript
import { Type } from '@angular/core';

export type component = Type<{}>;
```

**element** type holds an information about what kind of html element we can provide, for now we have as you can see below but it depends also on `FormsElementModule` configuration:
```typescript
export type element = 'checkbox' | 'input' | 'select';
```

If your element is input then you have to choose its type:
```typescript
export type input = 'date' | 'datetime' | 'datetime-local' | 'email' | 'month' | 'password' | 'range' | 'tel' | 'text' | 'time' | 'url' |`
  `'week';
```

Below common html element attributes in typescript type:
```typescript
export type autocomplete = 'on' | 'off';
```

```typescript
export type autofocus = 'autofocus' | '';
```

```typescript
export type disabled = 'disabled' | '';
```

```typescript
export type readonly = 'readonly' | '';
```

```typescript
export type required = 'required' | '';
```
