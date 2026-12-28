<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# wajiha

**Desktop applications: windows, controls and text, in Arabic and English**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

[العربية](../../README.md) · **English**

</div>

Builds desktop applications for Linux, Windows and macOS. A program writes one function that describes the window from the program's state, and it is called whenever something changes, so the interface keeps no second copy of the data. One option turns a window from right to left: its columns, menus, arrows and numbers. Light and dark colors are built in, and follow the system.

## Features

- Buttons, links, checkboxes, radio buttons, switches and sliders
- Text fields and text areas: selection, clipboard, undo, input methods, and text of mixed directions
- Lists and tables that make only the rows in sight, even of hundreds of thousands
- Menus, combo boxes, dialogs, tooltips and tabs
- Layout in rows, columns, grids and stacks, done again whenever the window changes its size
- A canvas for charts and shapes of the program’s own
- The keyboard reaches everything, and text has a contrast of at least 4.5
- The program can ask whether a key is held, as games need
- Arabic digits in the whole window with one option
- Windows are tested without a screen: click, type, and read what is shown
- All of it is written in SultanC

## Installation

With [Supax](https://github.com/sultan-language/supax), in the project's directory:

```sh
supax add wajiha
```

## Modules

| Module | Arabic name | Contents |
|---|---|---|
| `wajiha` | `واجهة` | The window, colors, styles and the names a program needs |
| `wajiha.application` | `واجهة.تطبيق` | The options of the window, and running it |
| `wajiha.builder` | `واجهة.بناء` | What the view function tells the interface |
| `wajiha.widgets` | `واجهة.ودجات` | The controls and containers, a file for each |
| `wajiha.layout` | `واجهة.تخطيط` | Rows, columns, grids and alignment |
| `wajiha.style` | `واجهة.نمط` | Colors, and sizes and weights of text |
| `wajiha.window` | `واجهة.نوافذ` | Events, keys and the pointer |
| `wajiha.testing` | `واجهة.اختبار` | Running a window without a screen |
| `wajiha.context` | `واجهة.سياق` | What stays between frames, and the passes of a frame |
| `wajiha.platform` | `واجهة.منصات` | The windows of each system |

## Systems

| System | What it uses |
|---|---|
| Linux | Wayland when there is one, X11 otherwise. `libX11` and `libxkbcommon` are opened at run time |
| Windows 10 (1703) and later | The libraries of the system |
| macOS 10.14 and later | The libraries of the system |

## Notes

- A program has one window.
- The package works with a mouse and a keyboard. Touch works only where the system turns it into a mouse.
- Not there yet: dragging between programs, the file dialogs of the system, emoji in color, and a clipboard for anything but text.
- The interface does not reach screen readers yet. Its description is in `wajiha.context.accessibility`.
- On X11 the window of an input method opens at its own place, not at the caret.
- Windows opens a console with every program SultanC compiles, and the package closes it when the window opens.
- The feature `default_fonts` puts three weights of a font for Arabic and Latin into the program, about 700 KB. Without it the fonts of the system are used.
- The package reads no image files. It shows an image from pixels that the program has read, with a package such as `png`.

## Dependencies

Installed automatically: [graphics](https://github.com/supax0/graphics), [text_layout](https://github.com/supax0/text_layout), [unicode_bidi](https://github.com/supax0/unicode_bidi)

## License

[MIT](../../LICENSE). The fonts in `src/fonts` are under the [SIL Open Font License 1.1](../../src/fonts/OFL.txt).
