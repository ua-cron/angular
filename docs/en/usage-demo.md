# Usage & Demo

[Overview](./README.md)

- [Using without FormsModule](#without-forms-module)
- [Using with FormsModule](#with-forms-module)
- [Unix cron](#unix-cron)
- [Active tab](#active-tab)
- [Disabled state](#disabled)
- [Tabs managing](#tabs)
- [Tabs visibility](#hide-tabs)
- [How to translate the cron component?](#localization)
- [Highlight elements](#highlight-elements)
- [Vertical tabs](#vertical-tabs)

<a id="without-forms-module"></a>

## Using without FormsModule

### Quartz · Bootstrap 4

```ts
import { Component, ViewChild, AfterViewInit } from '@angular/core';
import { QuartzCronComponent, QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [QuartzCronModule],
  template: `
    <input
      class="form-control mb-4"
      readonly
      [value]="value">

    <quartz-cron (changed)="value = $event"></quartz-cron>
  `
})
export class MyComponent implements AfterViewInit {
  @ViewChild(QuartzCronComponent, { static: true, read: QuartzCronComponent }) cron!: QuartzCronComponent;

  value = '0,1,2 2/4 6/2 ? 2-7 SUN,MON 2019/1';

  ngAfterViewInit() {
    this.cron.writeValue(this.value);
  }
}
```

### Unix · Bootstrap 4

```ts
import { Component, ViewChild, AfterViewInit } from '@angular/core';
import { UnixCronComponent, UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [UnixCronModule],
  template: `
    <input
      class="form-control mb-4"
      readonly
      [value]="value">

    <unix-cron (changed)="value = $event"></unix-cron>
  `
})
export class MyComponent implements AfterViewInit {
  @ViewChild(UnixCronComponent, { static: true, read: UnixCronComponent }) cron!: UnixCronComponent;

  value = '0,1,2 */8 * JAN,FEB 1-5';

  ngAfterViewInit() {
    this.cron.writeValue(this.value);
  }
}
```

### Quartz · Bootstrap 5

```ts
import { Component, ViewChild, AfterViewInit } from '@angular/core';
import { Bs5QuartzCronComponent, Bs5QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5QuartzCronModule],
  template: `
    <input
      class="form-control mb-4"
      readonly
      [value]="value">

    <bs5-quartz-cron (changed)="value = $event"></bs5-quartz-cron>
  `
})
export class MyComponent implements AfterViewInit {
  @ViewChild(Bs5QuartzCronComponent, { static: true, read: Bs5QuartzCronComponent }) cron!: Bs5QuartzCronComponent;

  value = '0,1,2 2/4 6/2 ? 2-7 SUN,MON 2019/1';

  ngAfterViewInit() {
    this.cron.writeValue(this.value);
  }
}
```

### Unix · Bootstrap 5

```ts
import { Component, ViewChild, AfterViewInit } from '@angular/core';
import { Bs5UnixCronComponent, Bs5UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5UnixCronModule],
  template: `
    <input
      class="form-control mb-4"
      readonly
      [value]="value">

    <bs5-unix-cron (changed)="value = $event"></bs5-unix-cron>
  `
})
export class MyComponent implements AfterViewInit {
  @ViewChild(Bs5UnixCronComponent, { static: true, read: Bs5UnixCronComponent }) cron!: Bs5UnixCronComponent;

  value = '0,1,2 */8 * JAN,FEB 1-5';

  ngAfterViewInit() {
    this.cron.writeValue(this.value);
  }
}
```

<a id="with-forms-module"></a>

## Using with FormsModule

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

<a id="active-tab"></a>

## Active tab

Use `activeTab` input to manually activate tab you want. `tabChanged` event allows you to listen tabs activation. Unix cron supports next tabs: `Tab.MINUTES`, `Tab.HOURS`, `Tab.MONTH`, `Tab.DAY`.

### Quartz · Bootstrap 4

```ts
import { Component } from '@angular/core';
import { QuartzCronModule, Tab } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [QuartzCronModule],
  template: `
    <quartz-cron
      [activeTab]="activeTab"
      (tabChanged)="activeTab = $event">
    </quartz-cron>
  `
})
export class MyComponent {
  activeTab = Tab.SECONDS;
}
```

### Unix · Bootstrap 4

```ts
import { Component } from '@angular/core';
import { UnixCronModule, Tab } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [UnixCronModule],
  template: `
    <unix-cron
      [activeTab]="activeTab"
      (tabChanged)="activeTab = $event">
    </unix-cron>
  `
})
export class MyComponent {
  activeTab = Tab.MINUTES;
}
```

### Quartz · Bootstrap 5

```ts
import { Component } from '@angular/core';
import { Bs5QuartzCronModule, Tab } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5QuartzCronModule],
  template: `
    <bs5-quartz-cron
      [activeTab]="activeTab"
      (tabChanged)="activeTab = $event">
    </bs5-quartz-cron>
  `
})
export class MyComponent {
  activeTab = Tab.SECONDS;
}
```

### Unix · Bootstrap 5

```ts
import { Component } from '@angular/core';
import { Bs5UnixCronModule, Tab } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5UnixCronModule],
  template: `
    <bs5-unix-cron
      [activeTab]="activeTab"
      (tabChanged)="activeTab = $event">
    </bs5-unix-cron>
  `
})
export class MyComponent {
  activeTab = Tab.MINUTES;
}
```

<a id="disabled"></a>

## Disabled state

Use `disabled` input to control component's state.

### Quartz · Bootstrap 4

```ts
import { Component } from '@angular/core';
import { QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [QuartzCronModule],
  template: '<quartz-cron [disabled]="disabled"></quartz-cron>'
})
export class MyComponent {
  disabled = true;
}
```

### Unix · Bootstrap 4

```ts
import { Component } from '@angular/core';
import { UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [UnixCronModule],
  template: '<unix-cron [disabled]="disabled"></unix-cron>'
})
export class MyComponent {
  disabled = true;
}
```

### Quartz · Bootstrap 5

```ts
import { Component } from '@angular/core';
import { Bs5QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5QuartzCronModule],
  template: '<bs5-quartz-cron [disabled]="disabled"></bs5-quartz-cron>'
})
export class MyComponent {
  disabled = true;
}
```

### Unix · Bootstrap 5

```ts
import { Component } from '@angular/core';
import { Bs5UnixCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5UnixCronModule],
  template: '<bs5-unix-cron [disabled]="disabled"></bs5-unix-cron>'
})
export class MyComponent {
  disabled = true;
}
```

<a id="tabs"></a>

## Tabs managing

Use `tabs` input to pass tabs you want to show. The order of the tabs depends on the order of the tab list you specify.

**Available quartz values:** `Tab.SECONDS, Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH, Tab.YEAR`

**Available unix values:** `Tab.MINUTES, Tab.HOURS, Tab.DAY, Tab.MONTH`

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

<a id="hide-tabs"></a>

## Tabs visibility

Use `hideTabs` input to hide tab buttons.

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

<a id="localization"></a>

## How to translate the cron component?

Pass localization object to `localization` input to have translated texts. See this example of the translation of the "Seconds" tab into Ukrainian.

### Quartz · Bootstrap 4

```ts
import { Component } from '@angular/core';
import { QuartzCronModule, CronLocalization } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [QuartzCronModule],
  template: '<quartz-cron [localization]="localization"></quartz-cron>'
})
export class MyComponent {
  readonly localization: CronLocalization = {
    tabs: {
      seconds: 'Секунди'
    },
    quartz: {
      second: {
        every: {
          label: 'Кожна секунда'
        },
        increment: {
          label1: 'Кожні',
          label2: 'секунди, починаючи з секунди'
        },
        and: {
          label: 'Конкретна секунда (виберіть одну або кілька)'
        },
        range: {
          label1: 'Щосекунди між секундою',
          label2: 'і секундою'
        }
      }
    }
  };
}
```

### Quartz · Bootstrap 5

```ts
import { Component } from '@angular/core';
import { Bs5QuartzCronModule, CronLocalization } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5QuartzCronModule],
  template: '<bs5-quartz-cron [localization]="localization"></bs5-quartz-cron>'
})
export class MyComponent {
  readonly localization: CronLocalization = {
    tabs: {
      seconds: 'Секунди'
    },
    quartz: {
      second: {
        every: {
          label: 'Кожна секунда'
        },
        increment: {
          label1: 'Кожні',
          label2: 'секунди, починаючи з секунди'
        },
        and: {
          label: 'Конкретна секунда (виберіть одну або кілька)'
        },
        range: {
          label1: 'Щосекунди між секундою',
          label2: 'і секундою'
        }
      }
    }
  };
}
```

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
