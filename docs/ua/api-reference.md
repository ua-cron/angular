# API документація

[Огляд](./README.md)

| Компонент | Модуль | Селектор | Bootstrap |
| --- | --- | --- | --- |
| `QuartzCronComponent` | `QuartzCronModule` | `quartz-cron` | 4 |
| `UnixCronComponent` | `UnixCronModule` | `unix-cron` | 4 |
| `Bs5QuartzCronComponent` | `Bs5QuartzCronModule` | `bs5-quartz-cron` | 5 |
| `Bs5UnixCronComponent` | `Bs5UnixCronModule` | `bs5-unix-cron` | 5 |

Усі чотири компоненти мають спільний API.

- [Вхідні параметри](#inputs)
- [Події](#outputs)
- [Методи](#methods)
- [Tab](#tab)
- [CronLocalization](#cron-localization)

<a id="inputs"></a>

## Вхідні параметри

| Параметр | Тип | Опис |
| --- | --- | --- |
| `cssClassPrefix` | `string` | Префікс для CSS-класів. Наприклад, `my-` перетворює `form-group` на `my-form-group`. Типове значення — порожній рядок. |
| `disabled` | `boolean` | Вимкнений стан. Типове значення — `false`. |
| `localization` | [`CronLocalization`](#cron-localization) | Об'єкт локалізації. |
| `tabs` | [`Tab[]`](#tab) | Список відображених вкладок. |
| `hideTabs` | `boolean` | Контроль видимості вкладок. Типове значення — `false`. |
| `activeTab` | [`Tab`](#tab) | Активна вкладка. |

<a id="outputs"></a>

## Події

| Подія | Тип | Опис |
| --- | --- | --- |
| `changed` | `string` | Подія викликається коли користувач змінює значення cron за допомогою інтерфейсу. |
| `tabChanged` | [`Tab`](#tab) | Подія викликається коли користувач змінює активну вкладку за допомогою інтерфейсу. |

<a id="methods"></a>

## Методи

`writeValue(cronValue: string): void` — Записує нове значення cron до компонента.

<a id="tab"></a>

## Tab

```typescript
enum Tab {
  SECONDS = 'SECONDS',
  MINUTES = 'MINUTES',
  HOURS = 'HOURS',
  DAY = 'DAY',
  MONTH = 'MONTH',
  YEAR = 'YEAR'
}
```

<a id="cron-localization"></a>

## CronLocalization

```typescript
type CronLocalization = {
  common?: {
    month?: {
      january?: string,
      february?: string,
      march?: string,
      april?: string,
      may?: string,
      june?: string,
      july?: string,
      august?: string,
      september?: string,
      october?: string,
      november?: string,
      december?: string
    },
    dayOfWeek?: {
      sunday?: string,
      monday?: string,
      tuesday?: string,
      wednesday?: string,
      thursday?: string,
      friday?: string,
      saturday?: string
    },
    dayOfMonth?: {
      '1st'?: string,
      '2nd'?: string,
      '3rd'?: string,
      '4th'?: string,
      '5th'?: string,
      '6th'?: string,
      '7th'?: string,
      '8th'?: string,
      '9th'?: string,
      '10th'?: string,
      '11th'?: string,
      '12th'?: string,
      '13th'?: string,
      '14th'?: string,
      '15th'?: string,
      '16th'?: string,
      '17th'?: string,
      '18th'?: string,
      '19th'?: string,
      '20th'?: string,
      '21st'?: string,
      '22nd'?: string,
      '23rd'?: string,
      '24th'?: string,
      '25th'?: string,
      '26th'?: string,
      '27th'?: string,
      '28th'?: string,
      '29th'?: string,
      '30th'?: string,
      '31st'?: string
    }
  },
  tabs?: {
    seconds?: string,
    minutes?: string,
    hours?: string,
    day?: string,
    month?: string,
    year?: string
  },
  quartz?: {
    day?: {
      every?: {
        label?: string
      },
      dayOfWeekIncrement?: {
        label1?: string,
        label2?: string
      },
      dayOfMonthIncrement?: {
        label1?: string,
        label2?: string,
        label3?: string
      },
      dayOfWeekAnd?: {
        label?: string
      },
      dayOfWeekRange?: {
        label1?: string,
        label2?: string
      },
      dayOfMonthAnd?: {
        label?: string
      },
      dayOfMonthLastDay?: {
        label?: string
      },
      dayOfMonthLastDayWeek?: {
        label?: string
      },
      dayOfWeekLastNTHDayWeek?: {
        label1?: string,
        label2?: string
      },
      dayOfMonthDaysBeforeEndMonth?: {
        label?: string
      },
      dayOfMonthNearestWeekDayOfMonth?: {
        label1?: string,
        label2?: string
      },
      dayOfWeekNTHWeekDayOfMonth?: {
        label1?: string,
        label2?: string
      }
    },
    month?: {
      every?: {
        label?: string
      },
      increment?: {
        label1?: string,
        label2?: string
      },
      and?: {
        label: string
      },
      range?: {
        label1?: string,
        label2?: string
      }
    },
    second?: {
      every?: {
        label?: string
      },
      increment?: {
        label1?: string,
        label2?: string,
      },
      and?: {
        label?: string
      },
      range?: {
        label1?: string,
        label2?: string
      }
    },
    minute?: {
      every?: {
        label?: string
      },
      increment?: {
        label1?: string,
        label2?: string
      },
      and?: {
        label?: string
      },
      range?: {
        label1?: string,
        label2?: string
      }
    },
    hour?: {
      every?: {
        label?: string
      },
      increment?: {
        label1?: string,
        label2?: string
      },
      and?: {
        label?: string
      },
      range?: {
        label1?: string,
        label2?: string
      }
    },
    year?: {
      every?: {
        label?: string
      },
      increment?: {
        label1?: string,
        label2?: string
      },
      and?: {
        label?: string
      },
      range?: {
        label1?: string,
        label2?: string
      }
    }
  },
  unix?: {
    day?: {
      every?: {
        label?: string
      },
      dayOfWeekIncrement?: {
        label1?: string,
        label2?: string
      },
      dayOfMonthIncrement?: {
        label1?: string,
        label2?: string
      },
      dayOfWeekAnd?: {
        label?: string
      },
      dayOfMonthAnd?: {
        label?: string
      }
    },
    month?: {
      every?: {
        label?: string
      },
      increment?: {
        label1?: string,
        label2?: string
      },
      and?: {
        label?: string
      },
      range?: {
        label1?: string,
        label2?: string
      }
    },
    minute?: {
      every?: {
        label?: string
      },
      increment?: {
        label1?: string,
        label2?: string
      },
      and?: {
        label?: string
      },
      range?: {
        label1?: string,
        label2?: string
      }
    },
    hour?: {
      every?: {
        label?: string
      },
      increment?: {
        label1?: string,
        label2?: string
      },
      and?: {
        label?: string
      },
      range?: {
        label1?: string,
        label2?: string
      }
    }
  }
};
```
