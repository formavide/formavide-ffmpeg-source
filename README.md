# FFmpeg source used by Formavide

This repository exists to satisfy the GPLv3 corresponding-source requirement
(sections 4–6) for the FFmpeg binaries distributed with the Formavide desktop
application and the FFmpeg WebAssembly modules served by formavide.com.

## What FFmpeg version we ship

**FFmpeg 8.1 — unmodified upstream source.**

We apply no source patches. The only customization is the build configuration
(see `configure-flags.txt`), applied to the pristine upstream tree.

## Exact upstream source

- Official tag: https://github.com/FFmpeg/FFmpeg/tree/n8.1
- Upstream tarball: https://ffmpeg.org/releases/ffmpeg-8.1.tar.xz

Because the source is unmodified, the upstream n8.1 tree **is** the
corresponding source for our binaries. This repository pins that exact tag so
it cannot drift, and records the build configuration.

## Build configuration

Full configure flags: see [`configure-flags.txt`](configure-flags.txt).
Summary (all of it passed verbatim to FFmpeg's `./configure`):

```
--enable-gpl --enable-version3 --enable-libx264 --enable-libx265
--enable-libvpx --enable-libmp3lame --enable-libvorbis --enable-libopus
--enable-libass --enable-fontconfig --enable-libfreetype --enable-libharfbuzz
--enable-libfribidi --enable-ffnvcodec --enable-nvenc
```

Toolchain: MSYS2 / MinGW GCC 16.2 (32-bit target for the WebAssembly host
builds; 64-bit for the desktop build), static linking.

## License

FFmpeg, built with `--enable-gpl`, is licensed under the
**GNU General Public License version 3** — see
[`LICENSE.txt`](LICENSE.txt) (GPLv3 full text).

Notable GPL components pulled in by this configuration: libx264, libx265,
libass. Other components (libmp3lame — LGPL-2.1+; libvpx, libvorbis, libopus,
ffnvcodec headers — BSD/MIT family) remain GPLv3-compatible in this combined
work.
