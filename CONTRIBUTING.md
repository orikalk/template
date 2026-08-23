# Contributing

## Starting a port

Create the repository from this template, named after the app in lower-kebab-case, then:

1. Replace `App` and the example links in `README.md`.
2. Pin the palette release in `orikalk.toml`.
3. Write a Jinja2 template under `templates/`, one output per theme (`Orikalk <Theme>`) where the app pairs dark and light itself, or per theme and mode (`Orikalk <Theme> Dark`, `Orikalk <Theme> Light`) where it shows one at a time. Syntax and context are documented in [gild](https://github.com/orikalk/gild).
4. Render and commit the outputs under `themes/`, unless the app dictates its own layout (an extension manifest, a plugin tree), then follow the app and drop `themes/`.
5. Add a preview per mode to `assets/`, `.webp` preferred, and reference it from the README.
6. Add yourself under `Thanks to`.

## Rendering

```sh
uvx --from git+https://github.com/orikalk/gild gild render
uvx --from git+https://github.com/orikalk/gild gild check
```

Colours come from the pinned palette release. No hex is written by hand. Changing a colour means editing [palette.json](https://github.com/orikalk/palette/blob/master/palette.json) in the palette repo, releasing, and bumping the pin here. The check workflow fails when the committed outputs do not match the template.

## Commits

Conventional Commits, subject line only: `type: subject`, lowercase, imperative. Types: feat, fix, docs, style, refactor, chore, ci.
