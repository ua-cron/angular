# Get Started

[Overview](./README.md)

Ng-Cron is an open-source Angular component for creating and editing Quartz and Unix cron expressions.

## Installation

```bash
npm install @sbzen/ng-cron
# or
yarn add @sbzen/ng-cron
```

## Display the cron component

Import the module for your Bootstrap version and cron format. This example uses Quartz with Bootstrap 5.

```typescript
import { Component } from '@angular/core';
import { Bs5QuartzCronModule } from '@sbzen/ng-cron';

@Component({
  standalone: true,
  imports: [Bs5QuartzCronModule],
  selector: 'app-cron-editor',
  template: '<bs5-quartz-cron></bs5-quartz-cron>'
})
export class CronEditorComponent {}
```

If your app uses an `NgModule`, add `Bs5QuartzCronModule` to its `imports` and put the selector in your component template.

| Module | Selector | Bootstrap |
| --- | --- | --- |
| `QuartzCronModule` | `quartz-cron` | 4 |
| `UnixCronModule` | `unix-cron` | 4 |
| `Bs5QuartzCronModule` | `bs5-quartz-cron` | 5 |
| `Bs5UnixCronModule` | `bs5-unix-cron` | 5 |

## Next steps

[Usage & Demo](usage-demo.md)
