<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/brand/banner-still.webp">
  <img src="docs/brand/banner.webp" width="100%" alt="Kecks Pixel">
</picture>

# Kecks Pixel

<p>
  <a href="https://github.com/KecksKruemmel/kecks-pixel/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/KecksKruemmel/kecks-pixel?logo=github&style=flat-square&labelColor=0c0b10&logoColor=white&color=f59a10"></a>
  <a href="https://github.com/KecksKruemmel/kecks-pixel/releases"><img alt="Downloads gesamt" src="https://img.shields.io/github/downloads/KecksKruemmel/kecks-pixel/total?label=Downloads&style=flat-square&labelColor=0c0b10&logoColor=white&color=f59a10"></a>
  <img alt="Lizenz OFL 1.1" src="https://img.shields.io/badge/Lizenz-OFL%201.1-f59a10?style=flat-square&labelColor=0c0b10&logoColor=white">
</p>

**A free pixel font with soft-rounded corners – for games, thumbnails, Minecraft edits and retro designs.**
Kostenlose Pixelschrift mit leicht abgerundeten Pixeln – für Games, Thumbnails, Minecraft-Edits und Retro-Designs.

![Kecks Pixel specimen](out/specimen.png)

<p align="center">
  <a href="https://keckskruemmel.github.io/kecks-pixel/"><img src="docs/brand/try.webp" height="46" alt="Try it online"></a>
  <a href="https://github.com/KecksKruemmel/kecks-pixel/releases/latest"><img src="docs/brand/dl_silver.webp" height="46" alt="Download"></a>
  <a href="https://discord.gg/bPB3p9ranD"><img src="docs/brand/discord.webp" height="46" alt="Discord"></a>
</p>

## Download

Get the ZIP from [Releases](https://github.com/KecksKruemmel/kecks-pixel/releases/latest) or download `out/KecksPixel-Regular.ttf` directly.
Install: double-click the `.ttf` and press **Install**.

Sharpest at sizes in steps of 10 px (10, 20, 30, 40 …) – one font pixel is exactly a tenth of the font size.

## License

**SIL Open Font License 1.1** (see [OFL.txt](OFL.txt)).

- ✅ Free for personal **and commercial** use (videos, thumbnails, logos, games, apps, websites, print)
- ✅ Embed, modify and redistribute
- ❌ Don't sell the font file on its own

Credit is appreciated but not required: *Font: Kecks Pixel by KecksKruemmel*

Kecks Pixel is an independent project and is not affiliated with, endorsed by or connected to Mojang Studios or Microsoft. "Minecraft" is a trademark of Mojang Synergies AB.

## Character set

`A–Z a–z Ä Ö Ü ä ö ü ß 0–9 . , : ; ! ? - _ + = / \ ( ) [ ] ' " # % & * @ < > ^ | € °`

## Build

```
python build.py
```

Requires Python with `fontTools` and `Pillow`. Every glyph is a small pixel grid in `glyphs.py`.
