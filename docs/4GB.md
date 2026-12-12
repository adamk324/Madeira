# 4 GB iPhone tuning

This fork ([adamk324/Madeira](https://github.com/adamk324/Madeira)) is tailored for the
4 GB iPhones that iOS 26 still runs on: the **iPhone 11, 12, 13 and SE (3rd generation)**.
`hw.memsize` reports those as under 5 GB installed, which is what
`GameRecommendations.fourGBDevice` tests.

Madeira already has a lot of low-memory machinery (the file-backed swap tier, donor
memory, the JIT pool notes in `ContentView.swift`, per-game recommendations for devices
under 12 GB). This fork makes the app itself and the runtime profile aware of the 4 GB
tier on top of that.

## Automatic changes on a 4 GB device

These apply without any setting:

| Where | Full-size device | 4 GB iPhone |
| --- | --- | --- |
| Library cover bitmaps (`LibraryCoverCache.budget`) | 48 MB | 24 MB |
| Cover bitmap ceiling | 128 MB | 64 MB |
| Cover copies kept on disk | 300 MB | 150 MB |
| Steam artwork downloads at once | 12 (6 prefetch) | 6 (3 prefetch) |
| Decode queues | 4 + 2 | 2 + 1 |
| Prefetch queue | 200 + 120 covers | 100 + 60 covers |
| Library glow offscreen margin (`overscan`) | 0.4 | 0.25 |
| Library glow maximum texture scale | 2 | 1.5 |

The cover cache and the glow are the app-side allocations that grow with the library
and the grid's polish. The grid still shows a full screen of covers; it just keeps
fewer of them ready off screen. The glow is still drawn, at roughly half the pixels.

## The 4 GB runtime profile

On a 4 GB device, **Settings › Memory & sync** shows **Use the 4 GB iPhone profile**.
One tap writes these ordinary `madeira.cfg` entries:

```ini
swap-mb = 4096
env.MADEIRA_SWAP_COVERAGE = broad
vram-mb = 1024
```

- **`swap-mb = 4096`** turns the file-backed swap tier on (it is off by default), with
  a 4 GB cap on the file. Memory the tier backs comes from a file on storage instead of
  counting against the jetsam limit, which is the resource a 4 GB phone runs out of
  first.
- **`env.MADEIRA_SWAP_COVERAGE = broad`** backs whole reservations of 4 MB and up, not
  just single large commits, so the many small commits a game makes inside a
  reservation are covered too. It saves the most memory and can cost some speed.
- **`vram-mb = 1024`** tells games they have 1 GB of video memory instead of the
  automatic value. Lower means less room for textures (more reloading) but far less
  pressure on a device with this little RAM.

The pickers above the button can change or remove any of it afterwards. Changes apply
after Madeira is restarted (close it from the app switcher).

## What is deliberately not changed

- **The JIT pool** stays at its default (896 MB). The extensive notes in
  `ContentView.swift` (`ml421`-`ml458`) measured 896 MB as the ceiling on a 4096 MB
  budget: a larger pool was killed by jetsam, and a smaller one ran out of room for
  Steam and large games.
- **The per-game recommendations** are untouched. Their existing `smallRAMConfig`
  already applies to every device under 12 GB, including 4 GB phones.

## Building

Nothing here changes the build requirements: the IPA is built on macOS with Xcode and
the toolchains described in [`BUILDING.md`](BUILDING.md). This fork's changes were made
and reviewed on Windows, where the app cannot be compiled, so treat them as a reviewed
patch set: build on a Mac and test on the device before relying on it.

## License

Same as upstream: GPL-3.0-or-later with the Madeira Converter Exception. See
[`LICENSE`](../LICENSE) and [`LICENSE-EXCEPTION.md`](../LICENSE-EXCEPTION.md).
