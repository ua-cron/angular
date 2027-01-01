# Початок роботи

[Огляд](./README.md)

Ng-Cron — компонент Angular з відкритим кодом для створення та редагування cron-виразів у форматах Quartz і Unix.

## Встановлення

```bash
npm install @sbzen/ng-cron
# або
yarn add @sbzen/ng-cron
```

## Додай компонент до проєкту

Імпортуй модуль, що відповідає версії Bootstrap і формату cron. У прикладі використано Quartz для Bootstrap 5.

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

Якщо твій застосунок використовує `NgModule`, додай `Bs5QuartzCronModule` до його `imports`, а селектор — до шаблону компонента.

| Модуль | Селектор | Bootstrap |
| --- | --- | --- |
| `QuartzCronModule` | `quartz-cron` | 4 |
| `UnixCronModule` | `unix-cron` | 4 |
| `Bs5QuartzCronModule` | `bs5-quartz-cron` | 5 |
| `Bs5UnixCronModule` | `bs5-unix-cron` | 5 |

## Наступні кроки

[Використання та приклади](usage-demo.md)
