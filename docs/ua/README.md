# Ng-Cron

Генератор cron-виразів Quartz і Unix для Angular.

[English](../en/README.md)

## Документація

- [Початок роботи](get-started.md)
- [Використання та демо](usage-demo.md)
- [Cron формат](cron-format.md)
- Налаштування
  - [Параметри відображення](customization/visibility-inputs.md)
  - [CSS стилізація](customization/css-styling.md)
- [Локалізація](localization.md)
- [API документація](api-reference.md)
- [Сумісність версій](compatibility.md)

## Поширені запитання

### Які версії Bootstrap підтримуються?

Для Bootstrap 4 використовуй `quartz-cron` або `unix-cron`. Для Bootstrap 5 використовуй `bs5-quartz-cron` або `bs5-unix-cron`. Підтримувані версії Angular і Ng-Cron наведено в [таблиці сумісності](compatibility.md).

### Як перекласти компонент?

Передай власні підписи через [параметр `localization`](localization.md). Для решти підписів компонент використає типові англійські значення.

### Чому в Unix cron немає вкладки секунд?

[Unix cron](cron-format.md#unix-cron) має п’ять полів: хвилини, години, день місяця, місяць і день тижня. [Quartz](cron-format.md#quartz-cron) також підтримує секунди й необов’язковий рік.

### Як налаштувати стилі?

Використовуй CSS-класи компонента з префіксом `c-` у глобальній таблиці стилів. Приклади є в розділі [CSS-стилізація](customization/css-styling.md).

### Як приховати вкладку року або іншу вкладку?

Передай список потрібних вкладок через [параметр `tabs`](customization/visibility-inputs.md#tabs-managing).

### Чи можна використовувати інший CSS-фреймворк?

Bootstrap CSS необов’язковий. [Приклад повної зміни стилів](customization/css-styling.md#whole-redesign) показує, як додати власні стилі.
