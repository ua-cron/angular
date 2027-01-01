# Ng-Cron

A Quartz and Unix cron expression builder for Angular.

[Українська](../ua/README.md)

## Documentation

- [Get Started](get-started.md)
- [Usage & Demo](usage-demo.md)
- [Cron Format](cron-format.md)
- Customization
  - [Visibility inputs](customization/visibility-inputs.md)
  - [CSS styling](customization/css-styling.md)
- [Localization](localization.md)
- [API reference](api-reference.md)
- [Compatibility](compatibility.md)

## Frequently asked questions

### Which Bootstrap versions are supported?

Use `quartz-cron` or `unix-cron` with Bootstrap 4. Use `bs5-quartz-cron` or `bs5-unix-cron` with Bootstrap 5. The [compatibility table](compatibility.md) lists the supported Angular and Ng-Cron versions.

### How do I translate the component?

Pass your text overrides through the [`localization` input](localization.md). Unspecified labels use the English defaults.

### Why does Unix cron have no seconds tab?

[Unix cron](cron-format.md#unix-cron) has five fields: minute, hour, day of month, month, and day of week. [Quartz](cron-format.md#quartz-cron) also supports seconds and an optional year.

### Can I customize the styles?

Use the component’s `c-` classes in your global stylesheet. See [CSS styling](customization/css-styling.md) for examples.

### How do I hide the year or another tab?

Pass the tabs you want to display through the [`tabs` input](customization/visibility-inputs.md#tabs-managing).

### Can I use another CSS framework?

Bootstrap CSS is optional. [The redesign example](customization/css-styling.md#whole-redesign) shows how to use your own styles.
