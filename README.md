# pbrt Language Support

Visual Studio Code syntax highlighting for `.pbrt` scene files, including
[pbrt-v4](https://www.pbrt.org/fileformat-v4) and legacy pbrt-v3 scenes.

- Highlights scene directives, typed parameter names, strings, comments,
  booleans, and numbers in scalar values and multiline arrays.
- Recognizes v4 directives such as `ColorSpace`, `Option`, `Import`,
  `Attribute`, and `PixelFilter`.
- Provides square-bracket matching, `#` comment toggling, and folding markers
  for attribute and object blocks.

## Try it locally

Open this repository in Visual Studio Code and press **F5** to launch the
Extension Development Host. Open a `.pbrt` scene in that window. The extension
requires no build or runtime dependencies.

To install a packaged copy, run **Extensions: Install from VSIX…** in the
Command Palette and select the `.vsix` file.
