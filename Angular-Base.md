## Modifications
- Update TS Path Aliases in top-level ```tsconfig.json```
- Add stylesheet paths in ```angular.json```
- ```ng add @angular/material```
- ```npm i @angular/flex-layout```
- ```npm i bootstrap``` for bootstrap reset
- ```npm i @fortawesome/fontawesome-free```

## Create New Angular Project
```ng new my-new-project --style=scss --routing```

## TypeScript Path Aliases
##### tsconfig.json
```
"baseUrl": "./src",
"paths": {
  "@app/*": ["app/*"],
  "@shared/*": ["app/shared/*"],
  ...
},
```

## Style Sheet Paths
Allows using shorter "global" style sheet imports instead of relative ones.

For example, instead of ```@import '../../../styles/vars';``` in a component style sheet, you could instead just use ```@import 'vars'```.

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

## Add Material Design
Install
```
ng add @angular/material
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

##### app.module.ts
```
import { MaterialModule } from '@shared/modules/material/material.module';
...

@NgModule({
  ...
  imports: [ MaterialModule ],
  ...
});
```

## Material Custom Themes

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
```

## Add Flex Layout
```
npm i @angular/flex-layout
```
##### app.module.ts
```
import { FlexLayoutModule } from '@angular/flex-layout';
...

@NgModule({
  ...
  imports: [ FlexLayoutModule ],
  ...
});
```