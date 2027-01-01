# CSS стилізація

[Огляд](../README.md)

Ng-Cron підтримує Bootstrap 4 і 5. Можна також додати власні стилі.

- [Деякі корекції](#some-corrections)
- [Повний редизайн](#whole-redesign)

<a id="some-corrections"></a>

## Деякі корекції

Щоб змінити вигляд окремих елементів, додай правила для їхніх CSS-класів у глобальний файл `styles.scss`.

<a id="highlight-elements"></a>

## Виділення єлементів

Давай виділемо конкретну секцію та опції "1" та "20"

### Quartz · Bootstrap 4

```ts
// my.component.ts
import { Component } from '@angular/core';
import { QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [QuartzCronModule],
  template: '<quartz-cron class="my-cron"></quartz-cron>'
})
export class MyComponent {}
```

```scss
// styles.scss
.my-cron [tab-name="SECONDS"] {
  .c-and {
    border: 1px solid #ccc;
    padding: 1rem;
    border-radius: 5px;

    &-item[item-value="1"],
    &-item[item-value="20"] {
      .c-and-item-check {
        background-color: red;
        border-radius: 5px;
        color: #fff;
        padding-left: 1.5rem;
      }
    }
  }
}
```

### Unix · Bootstrap 4

```ts
// my.component.ts
import { Component } from '@angular/core';
import { UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [UnixCronModule],
  template: '<unix-cron class="my-cron"></unix-cron>'
})
export class MyComponent {}
```

```scss
// styles.scss
.my-cron [tab-name="MINUTES"] {
  .c-and {
    border: 1px solid #ccc;
    padding: 1rem;
    border-radius: 5px;

    &-item[item-value="1"],
    &-item[item-value="20"] {
      .c-and-item-check {
        background-color: red;
        border-radius: 5px;
        color: #fff;
        padding-left: 1.5rem;
      }
    }
  }
}
```

### Quartz · Bootstrap 5

```ts
// my.component.ts
import { Component } from '@angular/core';
import { Bs5QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5QuartzCronModule],
  template: '<bs5-quartz-cron class="my-cron"></bs5-quartz-cron>'
})
export class MyComponent {}
```

### Unix · Bootstrap 5

```ts
// my.component.ts
import { Component } from '@angular/core';
import { Bs5UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5UnixCronModule],
  template: '<bs5-unix-cron class="my-cron"></bs5-unix-cron>'
})
export class MyComponent {}
```

<a id="vertical-tabs"></a>

## Вертикальні вкладки

Давай зробимо вертикальні вкладки

### Quartz · Bootstrap 4

```ts
// my.component.ts
import { Component } from '@angular/core';
import { QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [QuartzCronModule],
  template: '<quartz-cron class="my-vertical-cron"></quartz-cron>'
})
export class MyComponent {}
```

```scss
// styles.scss
.my-vertical-cron .c-host {
  display: flex;
  flex-direction: row;

  .c-tabs {
    flex-direction: column;
    border: 0;
    border-right: 1px solid #ccc;

    .c-tab {
      text-align: left;
      border: 0;
      border-radius: 0;
    }
  }

  .c-tab-content {
    padding-top: .5rem;
    padding-left: 1rem;
  }
}
```

### Unix · Bootstrap 4

```ts
// my.component.ts
import { Component } from '@angular/core';
import { UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [UnixCronModule],
  template: '<unix-cron class="my-vertical-cron"></unix-cron>'
})
export class MyComponent {}
```

### Quartz · Bootstrap 5

```ts
// my.component.ts
import { Component } from '@angular/core';
import { Bs5QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5QuartzCronModule],
  template: '<bs5-quartz-cron class="my-vertical-cron"></bs5-quartz-cron>'
})
export class MyComponent {}
```

### Unix · Bootstrap 5

```ts
// my.component.ts
import { Component } from '@angular/core';
import { Bs5UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5UnixCronModule],
  template: '<bs5-unix-cron class="my-vertical-cron"></bs5-unix-cron>'
})
export class MyComponent {}
```

<a id="whole-redesign"></a>

## Повний редизайн

Компонент використовує bootstrap 4 css classes без будь-яких додаткових стилів або замін. Щоб самостійно налаштувати інтерфейс використовуй `cssClassPrefix` input та передай css class префікс. Префікс буде використаний при генерації css classes, наприклад ти передав `cssClassPrefix="my-"` та як результат bootstrap class буде трансформований з `form-group` в `my-form-group`.

### Quartz · Bootstrap 4

```ts
// my.component.ts
import { Component } from '@angular/core';
import { QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [QuartzCronModule],
  template: '<quartz-cron cssClassPrefix="my-"></quartz-cron>'
})
export class MyComponent {}
```

```scss
// styles.scss
$prefix: '.my';

#{$prefix}-row {
  overflow: hidden;

  #{$prefix}-col-1 {
    width: calc(100% / 12);
    float: left;
  }

  #{$prefix}-col-2 {
    width: calc(100% / 6);
    float: left;
  }
}

#{$prefix}-form-inline {
  display: flex;
  flex-direction: row;
}

#{$prefix}-form-control {
  margin: 0 .2rem;
}

#{$prefix}-form-check-label {
  padding-left: .4rem;
}
```

### Unix · Bootstrap 4

```ts
// my.component.ts
import { Component } from '@angular/core';
import { UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [UnixCronModule],
  template: '<unix-cron cssClassPrefix="my-"></unix-cron>'
})
export class MyComponent {}
```

### Quartz · Bootstrap 5

```ts
// my.component.ts
import { Component } from '@angular/core';
import { Bs5QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5QuartzCronModule],
  template: '<bs5-quartz-cron cssClassPrefix="my-"></bs5-quartz-cron>'
})
export class MyComponent {}
```

### Unix · Bootstrap 5

```ts
// my.component.ts
import { Component } from '@angular/core';
import { Bs5UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5UnixCronModule],
  template: '<bs5-unix-cron cssClassPrefix="my-"></bs5-unix-cron>'
})
export class MyComponent {}
```
