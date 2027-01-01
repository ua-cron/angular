# Cron Format

[Overview](./README.md)

This library supports quartz and unix cron expressions.

- [Quartz cron](#quartz-cron)
- [Unix cron](#unix-cron)

Quartz fields are seconds, minutes, hours, day of month, month, day of week, and an optional year. Unix fields are minutes, hours, day of month, month, and day of week.

<a id="quartz-cron"></a>

## Quartz cron

There is QuartzCronComponent to work with quartz cron format `quartz-cron`.

### Quartz · Bootstrap 4

```ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [QuartzCronModule, FormsModule],
  template: `
    <input
      class="form-control mb-4"
      readonly
      [value]="value">

    <quartz-cron
      name="cron"
      [(ngModel)]="value">
    </quartz-cron>
  `
})
export class MyComponent {
  value = '0,1,2 2/4 6/2 ? 2-7 SUN,MON 2019/1';
}
```

### Quartz · Bootstrap 5

```ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { Bs5QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5QuartzCronModule, FormsModule],
  template: `
    <input
      class="form-control mb-4"
      readonly
      [value]="value">

    <bs5-quartz-cron
      name="cron"
      [(ngModel)]="value">
    </bs5-quartz-cron>
  `
})
export class MyComponent {
  value = '0,1,2 2/4 6/2 ? 2-7 SUN,MON 2019/1';
}
```

<a id="unix-cron"></a>

## Unix cron

There is UnixCronComponent to work with unix cron format `unix-cron`.

### Unix · Bootstrap 4

```ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [UnixCronModule, FormsModule],
  template: `
    <input
      class="form-control mb-4"
      readonly
      [value]="value">

    <unix-cron
      name="cron"
      [(ngModel)]="value">
    </unix-cron>
  `
})
export class MyComponent {
  value = '0,1,2 */8 * JAN,FEB 1-5';
}
```

### Unix · Bootstrap 5

```ts
import { Component } from '@angular/core';
import { FormsModule } from '@angular/forms';
import { Bs5UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5UnixCronModule, FormsModule],
  template: `
    <input
      class="form-control mb-4"
      readonly
      [value]="value">

    <bs5-unix-cron
      name="cron"
      [(ngModel)]="value">
    </bs5-unix-cron>
  `
})
export class MyComponent {
  value = '0,1,2 */8 * JAN,FEB 1-5';
}
```
