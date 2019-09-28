## Setup New Angular Project
Create new project
```
ng new my-new-project --style=scss --routing
```

Install FlexLayout, Bootstrap (for Bootstrap Reset), and FontAwesome
```
npm i @angular/flex-layout bootstrap @fortawesome/fontawesome-free
```

Install Angular Material
```
ng add @angular/material
```

## Path Aliases

Allow for shorter "global" paths instead of needing to use relative ones.

### TypeScript
##### tsconfig.json
```
"baseUrl": "./src",
"paths": {
  "@app/*": ["app/*"],
  "@shared/*": ["app/shared/*"]
},
```

### Style Sheets
##### angular.json
```
"styles": [
  "src/styles.scss"
],
"stylePreprocessorOptions": {
  "includePaths": [
    "src/styles"
  ]
},
```

## Configure Material Design
### Shared Material Module
```
ng g m shared/modules/material/material --flat
```

##### shared/modules/material/material.module.ts
```
import { NgModule } from '@angular/core';

import {
  MatButtonModule,
  MatCardModule,
  MatCheckboxModule,
  MatDialogModule,
  MatExpansionModule,
  MatFormFieldModule,
  MatIconModule,
  MatInputModule,
  MatListModule,
  MatPaginatorModule,
  MatProgressSpinnerModule,
  MatSidenavModule,
  MatSortModule,
  MatTableModule,
  MatToolbarModule
} from '@angular/material';

@NgModule({
  declarations: [],
  imports: [
    MatButtonModule,
    MatCardModule,
    MatCheckboxModule,
    MatDialogModule,
    MatExpansionModule,
    MatFormFieldModule,
    MatIconModule,
    MatInputModule,
    MatListModule,
    MatPaginatorModule,
    MatProgressSpinnerModule,
    MatSidenavModule,
    MatSortModule,
    MatTableModule,
    MatToolbarModule
  ],
  exports: [
    MatButtonModule,
    MatCardModule,
    MatCheckboxModule,
    MatDialogModule,
    MatExpansionModule,
    MatFormFieldModule,
    MatIconModule,
    MatInputModule,
    MatListModule,
    MatPaginatorModule,
    MatProgressSpinnerModule,
    MatSidenavModule,
    MatSortModule,
    MatTableModule,
    MatToolbarModule
  ]
})
export class MaterialModule { }
```

### Custom Material themes

##### src/styles/_vars.scss
```
@import '~@angular/material/theming';

$app-primary: mat-palette($mat-blue, A400);
$app-accent: mat-palette($mat-pink, A200, A100, A400);
$app-warn: mat-palette($mat-red);

$primary: mat-color($app-primary);
$accent: mat-color($app-accent);
$warn: mat-color($app-warn);

$text: rgb(33, 37, 41);
$background: rgb(210,210,210);
```

##### src/styles.scss
```
@import 'vars';

@include mat-core();

$app-theme: mat-light-theme($app-primary, $app-accent, $app-warn);

@include angular-material-theme($app-theme);

html, body { height: 100%; }
body { margin: 0; font-family: Roboto, "Helvetica Neue", sans-serif; }
```

## Update App Module
##### app.module.ts
```typescript
import { NgModule } from '@angular/core'

import { BrowserAnimationsModule } from '@angular/platform-browser/animations'
import { BrowserModule } from '@angular/platform-browser'
import { FlexLayoutModule } from '@angular/flex-layout'
import { ReactiveFormsModule } from '@angular/forms'

import { AppRoutingModule } from './app-routing.module'
import { AppComponent } from './app.component'

import { MaterialModule } from '@shared/modules/material/material.module'


@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserAnimationsModule,
    BrowserModule,
    FlexLayoutModule,
    ReactiveFormsModule,
    AppRoutingModule,
    MaterialModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

## Folder Structure
### Small Apps
```
src/app
|-- core
    |-- auth
    |-- guards
    |-- services
    |-- core.module.ts
|-- components
|-- directives
|-- models
|-- pages
|-- app-routing.module.ts
|-- app.component.*
|-- app.module.ts
|-- material.module.ts
```

### Large Apps
```
src/app
|-- core
    |-- auth
    |-- components
    |-- guards
    |-- services
    |-- core.module.ts
|-- modules
    |-- client
        |-- components
        |-- pages
        |-- client.module.ts
|-- shared
    |-- components
    |-- directives
    |-- mocks
    |-- models
    |-- modules
        |-- material.module.ts
    |-- pipes
|-- app-routing.module.ts
|-- app.component.*
|-- app.module.ts
```