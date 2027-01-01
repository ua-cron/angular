# Cron формат

[Огляд](./README.md)

Ця бібліотека підтримує quartz та unix cron формати.

- [Quartz формат](#quartz-cron)
- [Unix формат](#unix-cron)

Порядок полів Quartz: секунди, хвилини, години, день місяця, місяць, день тижня, необов’язковий рік. Порядок полів Unix: хвилини, години, день місяця, місяць, день тижня.

<a id="quartz-cron"></a>

## Quartz формат

Для роботи з quartz cron форматом використовуй QuartzCronComponent `quartz-cron`.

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

## Unix формат

Для роботи з unix cron форматом використовуй UnixCronComponent `unix-cron`.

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
