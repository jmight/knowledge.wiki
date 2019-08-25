## Classic Top Navbar
Navbar is part of the normal flow and will scroll out of view when moving down the page.
```
<mat-toolbar color="primary">
  <h1>My Classic Navbar</h1>
</mat-toolbar>
```

## Fixed Top Navbar
Navbar will always stay at the top of the screen and scroll over any content.
```
<mat-toolbar color="primary" style="position: fixed; top:0; z-index: 999">
  <h1>Fixed Navbar</h1>
</mat-toolbar>

<div style="margin-top: 70px">
  Content should have a small top margin to prevent overlap.
</div>
```

## Side Navbar
