# Changelog

See also the [releases](https://github.com/eduardoabreu81/forge-neo-int4-w4a8/releases).

## v0.1.1 - Forge Neo's Own Switch

- Forge Neo added its own **`--force-w4a8`** launch option for this, so the extension is now the way to **switch without a restart**; see the tip at the top
- Launched with `--force-w4a8`, **As stored** cannot bring the 4-bit working numbers back (Forge Neo sets them while loading): the console now says so once instead of silently doing nothing

## v0.1.0 - First Release

- **INT4 checkpoints look better** - INT4 ConvRot checkpoints run with 8-bit working numbers instead of 4-bit ones, for every model
- **One setting** under **Settings → Stable Diffusion** to go back to the way the file asks, applied at the next generation with no restart
- Takes over the INT4 setting that [MOSS-Image for Forge Neo](https://github.com/eduardoabreu81/moss-image-forge-neo) had in v0.1.5 and v0.1.6, now for Krea 2 and every other model too
