# CSS styling

[Overview](../README.md)

Ng-Cron supports Bootstrap 4 and 5. You can also supply your own styles.

- [Some corrections](#some-corrections)
- [Whole redesign](#whole-redesign)

<a id="some-corrections"></a>

## Some corrections

To adjust individual elements, add rules for their CSS classes to the global `styles.scss` file.

<a id="highlight-elements"></a>

## Highlight elements

Let's highlight specific section and options "1" and "20"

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

## Vertical tabs

Let's make a vertical tabs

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

## Whole redesign

The template uses the bootstrap 4 css classes without any custom styling or overriding. To customize the ui by yourself you need to use the `cssClassPrefix` input and pass the class prefix. The prefix will be used in css classes generating, for example you passed `cssClassPrefix="my-"` as a result the bootstrap class will be transformed from `form-group` to `my-form-group`.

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
