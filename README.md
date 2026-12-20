# AtheriumExtra

Official extra libraries, language plugins, and themes for the **Atherium** programming language and **Atherium Studio**.

- Core language & essential core libraries: [Deadstillplays/Atherium](https://github.com/Deadstillplays/Atherium)
- Desktop IDE: [Deadstillplays/AtheriumStudio](https://github.com/Deadstillplays/AtheriumStudio)
- WebAtherium showcase: https://deadstillplays.github.io/AtheriumWeb/

## Contents

- `libs/` — **54 pure-Atherium domain, driver-kit, and extra libraries** (`archive`, `audio`, `base64`, `bigint`, `bitstream`, `btree`, `cache`, `cli`, `compress`, `crc_ecc`, `crypto_aead`, `crypto_ext`, `csv`, `datetime`, `deflate`, `disasm`, `dns`, `drv_bus`, `drv_pci`, `drv_storage`, `drv_virtio`, `ecs`, `elf`, `fft`, `graph`, `http`, `image`, `ini`, `kv`, `log`, `noise`, `numerics`, `pe`, `physics`, `pkg`, `reactor`, `regex`, `ringbuf`, `serde`, `stats`, `template`, `tensor`, `tlsf`, `toml`, `ui`, `ui_draw`, `ui_theme`, `ui_widgets`, `url`, `uuid`, `vec`, `ws`, `x64_emit`, `xml`)
- `plugins/` — **6 Atherium Studio language plugins** (`.athplugin`)
- `themes/` — **2 Atherium Studio color themes** (`.aththeme`)

## Usage

Copy any `.athlib` file into your project's `lib/` directory (or pass `--lib path/to/AtheriumExtra/libs`):

```bash
atherium run --lib /path/to/AtheriumExtra/libs app.ath
```

## License

Licensed under the [Atherium Source-Available License v2.0](LICENSE).
