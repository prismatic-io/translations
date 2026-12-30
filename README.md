<div align="center">
  <img src="https://prismatic.io/favicon-48x48.png" alt="Prismatic" />
  <h1>@prismatic-io/translations</h1>
</div>

This package contains the translatable phrases in [Prismatic](https://prismatic.io/docs/)'s embedded screens, with their default English text and TypeScript types. It's a dependency of the [embedded SDK](https://github.com/prismatic-io/embedded), so you don't need to install it yourself.

To translate the embedded marketplace, pass your translations to the embedded SDK as described in [Translations and internationalization](https://prismatic.io/docs/embed/translations-and-internationalization/).

## Find a phrase

- [`src/lib/shared`](https://github.com/prismatic-io/translations/tree/main/src/lib/shared): phrases that appear on several screens. You can override these for a single screen with a [namespace prefix](https://prismatic.io/docs/embed/translations-and-internationalization/#namespaced-phrases).
- [`src/lib/unique`](https://github.com/prismatic-io/translations/tree/main/src/lib/unique): phrases specific to one screen.

To see which key controls which text on screen, turn on [debug mode](https://prismatic.io/docs/embed/translations-and-internationalization/#i18n-debug-mode).

## License

This repository is [MIT licensed](https://github.com/prismatic-io/translations/blob/main/LICENSE).
