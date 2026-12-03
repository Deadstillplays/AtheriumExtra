# AtheriumExtra

Official extra libraries, language plugins, and themes for the **Atherium** programming language and **Atherium Studio**.

- Core language & essential core libraries: [Deadstillplays/Atherium](https://github.com/Deadstillplays/Atherium)
- Desktop IDE: [Deadstillplays/AtheriumStudio](https://github.com/Deadstillplays/AtheriumStudio)
- WebAtherium showcase: https://deadstillplays.github.io/AtheriumWeb/

## Contents

- `libs/` — **30 pure-Atherium domain & extra libraries** (`audio`, `base64`, `bigint`, `bitstream`, `cli`, `compress`, `csv`, `datetime`, `ecs`, `graph`, `http`, `image`, `ini`, `log`, `noise`, `pkg`, `regex`, `ringbuf`, `stats`, `template`, `tensor`, `toml`, `ui`, `ui_draw`, `ui_theme`, `ui_widgets`, `url`, `uuid`, `vec`, `xml`)
- `plugins/` — **6 Atherium Studio language plugins** (`.athplugin`)
- `themes/` — **2 Atherium Studio color themes** (`.aththeme`)

## Usage

Copy any `.athlib` file into your project's `lib/` directory (or pass `--lib path/to/AtheriumExtra/libs`):

```bash
atherium run --lib /path/to/AtheriumExtra/libs app.ath
```

## License

Licensed under the [Atherium Source-Available License v2.0](LICENSE).
