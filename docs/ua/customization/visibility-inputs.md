# Параметри відображення

[Огляд](../README.md)

Кілька inputs для керуванням відображення елементів.

- [Керування вкладками](#tabs-managing)
- [Видимість вкладок](#tabs-visibility)

<a id="tabs-managing"></a>

## Керування вкладками

Використовуй `tabs` input щоб передати вкладки які хочеш відобразити. Порядок вкладок залежить від вказаного тобою порядку.

**Доступні quartz значення:** `Tab.SECONDS, Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH, Tab.YEAR`

**Доступні unix значення:** `Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH`

### Quartz · Bootstrap 4

```ts
import { Component } from '@angular/core';
import { QuartzCronModule, Tab } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [QuartzCronModule],
  template: '<quartz-cron [tabs]="tabs"></quartz-cron>'
})
export class MyComponent {
  readonly tabs = [Tab.SECONDS, Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH, Tab.YEAR];
}
```

### Unix · Bootstrap 4

```ts
import { Component } from '@angular/core';
import { UnixCronModule, Tab } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [UnixCronModule],
  template: '<unix-cron [tabs]="tabs"></unix-cron>'
})
export class MyComponent {
  readonly tabs = [Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH];
}
```

### Quartz · Bootstrap 5

```ts
import { Component } from '@angular/core';
import { Bs5QuartzCronModule, Tab } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5QuartzCronModule],
  template: '<bs5-quartz-cron [tabs]="tabs"></bs5-quartz-cron>'
})
export class MyComponent {
  readonly tabs = [Tab.SECONDS, Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH, Tab.YEAR];
}
```

### Unix · Bootstrap 5

```ts
import { Component } from '@angular/core';
import { Bs5UnixCronModule, Tab } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5UnixCronModule],
  template: '<bs5-unix-cron [tabs]="tabs"></bs5-unix-cron>'
})
export class MyComponent {
  readonly tabs = [Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH];
}
```

<a id="tabs-visibility"></a>

## Видимість вкладок

Використовуй `hideTabs` input щоб сховати вкладки.

### Quartz · Bootstrap 4

```ts
import { Component } from '@angular/core';
import { QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [QuartzCronModule],
  template: '<quartz-cron [hideTabs]="hideTabs"></quartz-cron>'
})
export class MyComponent {
  hideTabs = true;
}
```

### Unix · Bootstrap 4

```ts
import { Component } from '@angular/core';
import { UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [UnixCronModule],
  template: '<unix-cron [hideTabs]="hideTabs"></unix-cron>'
})
export class MyComponent {
  hideTabs = true;
}
```

### Quartz · Bootstrap 5

```ts
import { Component } from '@angular/core';
import { Bs5QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5QuartzCronModule],
  template: '<bs5-quartz-cron [hideTabs]="hideTabs"></bs5-quartz-cron>'
})
export class MyComponent {
  hideTabs = true;
}
```

### Unix · Bootstrap 5

```ts
import { Component } from '@angular/core';
import { Bs5UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5UnixCronModule],
  template: '<bs5-unix-cron [hideTabs]="hideTabs"></bs5-unix-cron>'
})
export class MyComponent {
  hideTabs = true;
}
```
