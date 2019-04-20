## TypeScript Path Aliases
```
# top-level tsconfig.json

"baseUrl": "./src",
"paths": {
  "@app/*": ["app/*"],
  "@core/*": ["app/core/*"],
  "@corp/*": ["app/modules/corp/*"],
  "@shared/*": ["app/shared/*"]
},
```

## Folder Structure
```
src/app
|-- core
    |-- auth
    |-- components
    |-- guards
    |-- services
    |-- core.module.ts
|-- modules
    |-- corp
        |-- components
        |-- pages
        |-- corp.module.ts
|-- shared
    |-- components
    |-- directives
    |-- mocks
    |-- models
    |-- pipes
|-- app-routing.module.ts
|-- app.component.*
|-- app.module.ts
```
```
cd src/app
mkdir -p core/{auth,components,guards,services} 
mkdir -p modules/corp/{components,pages}
mkdir -p shared/{components,directives,mocks,models,pipes}
ng g m core
ng g m modules/corp
```

## Add Angular Material
```
ng add @angular/material
```