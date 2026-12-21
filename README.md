# AtheriumExtra

Official extra libraries, language plugins, and themes for the **Atherium v0.35.0** programming language and **Atherium Studio**.

- Core language & essential core libraries: [Deadstillplays/Atherium](https://github.com/Deadstillplays/Atherium)
- Desktop IDE: [Deadstillplays/AtheriumStudio](https://github.com/Deadstillplays/AtheriumStudio)
- WebAtherium showcase: https://deadstillplays.github.io/AtheriumWeb/

## Contents

- `libs/` — **63 pure-Atherium domain, driver-kit, and extra libraries** (`android_pkg`, `archive`, `asn1_tls`, `audio`, `base64`, `bigint`, `binfmt_re`, `bitstream`, `btree`, `cache`, `cli`, `compress`, `control`, `crc_ecc`, `crypto_aead`, `crypto_ext`, `csv`, `datetime`, `decimal`, `deflate`, `disasm`, `dns`, `drv_bus`, `drv_pci`, `drv_storage`, `drv_virtio`, `ecs`, `elf`, `fft`, `font_vec2d`, `graph`, `http`, `image`, `ini`, `kv`, `log`, `mesh3d`, `noise`, `numerics`, `pe`, `physics`, `pkg`, `reactor`, `regex`, `ringbuf`, `serde`, `stats`, `template`, `tensor`, `tlsf`, `toml`, `ui`, `ui_draw`, `ui_theme`, `ui_widgets`, `unicode`, `url`, `uuid`, `vec`, `wire_fmt`, `ws`, `x64_emit`, `xml`)
- `plugins/` — **6 Atherium Studio language plugins** (`.athplugin`)
- `themes/` — **2 Atherium Studio color themes** (`.aththeme`)

## Usage

Copy any `.athlib` file into your project's `lib/` directory (or pass `--lib path/to/AtheriumExtra/libs`):

```bash
atherium run --lib /path/to/AtheriumExtra/libs app.ath
```

## License

Licensed under the [Atherium Source-Available License v2.0](LICENSE).
