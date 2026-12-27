# Resonance Glass

A look for [Resonance](https://resonance.aperturesyndicate.com) on Windows and Linux. The sidebar and the player become floating glass panes, macOS style, and your theme and covers show through them.

It is a `.res` package with styles only: no code, no programs, no network access.

## Install

1. Download `resonance-glass.res` from [Releases](https://github.com/APERTURESyndicate/resonance-glass/releases/latest).
2. Open it with a double click, or go to Settings, Desktop, Packages and choose Install package.

The look turns on right away. To turn it off or remove it, go back to Packages. If the app ever becomes hard to read, press Ctrl + Shift + Backspace and the usual look returns.

If the app says the package needs a newer Resonance, update it first.

## Files

| File | What is inside |
|---|---|
| `package.synx` | Name, version, author |
| `look.synx` | Layout, default window buttons, card style |
| `look.css` | All the styles, split into numbered sections |
| `icon.png` | Package icon |

## Build it yourself

A `.res` file is a plain zip with the files in its root:

```sh
zip -X resonance-glass.res package.synx look.synx look.css icon.png
```

On Windows, select the four files, compress them to a zip and rename it to `resonance-glass.res`.

## Make it yours

Change `id`, `name` and `author` in `package.synx` first, so your version installs next to this one instead of over it. Then edit `look.css` and build.

- `--gl-pane-bg` and `--gl-pane-blur` in section 1 set how solid the glass is and how much it blurs.
- Section 2 is the line of light around the panes. Delete it for flat ones.
- Colours come from theme variables that start with `--mi-`. Keep using them and every theme will work.

Resonance refuses styles over 256 KB, `@import`, backslashes, `image-set()`, and any `url()` that isn't a built-in PNG, JPEG or WebP (`data:image/png;base64,…`).

## License

[MIT](LICENSE)
