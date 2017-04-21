
```typescript
autocomplete: autocomplete;  
```

after `subbmited`, `changed`, `cancelled` destroy or not destroy html element
```typescript
destroy: DestroyInterface;  
```

html element should be disabled or not disabled
```typescript
disabled: disabled;  
```

html element you want to create [http://w3c.github.io/html-reference/elements.html](http://w3c.github.io/html-reference/elements.html)
```typescript
element: element;  
```

resolved component prepared to create
```typescript
elementComponent: component;  
```

hint, for example in input
```typescript
hint: any;  
```

primary model key
```typescript
key: string;  
```

model you want to display in newely created html element with specified `key`
```typescript
model: any  
```

can be used in html input element type `range` as maximum value
```typescript
max: number;  
```

can be used in html input element type `range` as minimum value
```typescript
min: number;  
```

can be used in html input element with hint defined to gives information about value maximum character length
```typescript
maxlength: number;  
```

can be used in html input element with hint defined to gives information about value minimum character length
```typescript
minlength: number;  
```
text that is displayed instead of real for example input value
```typescript
placeholder: string;  
```
attribute to have form element `required`
```typescript
required: required;
```
