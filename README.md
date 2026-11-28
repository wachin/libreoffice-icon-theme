# LibreOffice Icon Themes – Reuse in My GPLv3 Programs

## Purpose of this repository

This repository contains a copy of the **LibreOffice icon themes** (The Document Foundation). I have copied them here because I want to reuse them in several programs I am developing, which are licensed under **GPL v3**.

## License of the icons

The icons in this repository are distributed under the **Mozilla Public License 2.0 (MPL-2.0)**, the same license used by the LibreOffice project.

**MPL-2.0 is compatible with GPL-3.0**, so you can use these icons in GPLv3 programs without license conflicts.

### Obligations when using these icons

When you use or distribute these icons in your own programs, you must always comply with the following:

1. **Always include the license**: A copy of the MPL-2.0 (`LICENSE` file) must accompany the icons in your distribution.
2. **Preserve original notices**: Do not remove the copyright notices or license notices contained in the icon files.
3. **Include the NOTICE file**: Keep the `NOTICE` file with attribution to The Document Foundation.
4. **Do not claim authorship**: Do not claim the icons are yours or that you created them.
5. **Do not misuse the trademark**: "LibreOffice" is a registered trademark of The Document Foundation. Do not use the name in a way that suggests your program is official or endorsed by them.
6. **If you modify an icon**: If you alter any image file covered by MPL-2.0, you must make that modified version available under MPL-2.0.

## Themes included

- `breeze`, `breeze_dark`, `breeze_svg`, `breeze_dark_svg`
- `colibre`, `colibre_dark`, `colibre_svg`, `colibre_dark_svg`
- `elementary`, `elementary_svg`
- `karasa_jaga`, `karasa_jaga_svg`
- `sifr`, `sifr_dark`, `sifr_svg`, `sifr_dark_svg`
- `sukapura`, `sukapura_dark`, `sukapura_svg`, `sukapura_dark_svg`

Each theme is organized by application (calc, writer, impress, draw, base, framework, etc.) and contains icons in sizes 16×16 px (`sc_*`), 24×24 px (`lc_*`), and 32 px (`cmd/`).

## Repository structure

```
libreoffice-icon-theme/
├── LICENSE          (MPL-2.0, always include when distributing)
├── NOTICE           (attribution to The Document Foundation)
├── README.md
├── breeze/
├── colibre/
├── elementary/
├── ...
```

## Procedure to use these icons in your programs (GPLv3)

Follow these steps to incorporate the icons correctly and legally:

1. **Copy the theme you need**
   Copy the folder of the desired theme (for example, `colibre/` or `breeze/`) into your own project, e.g. `resources/icons/colibre/`.

2. **Add the LICENSE file**
   Include a copy of the `LICENSE` file from this repository in your project, together with the icons. This is mandatory under MPL-2.0.

3. **Add the NOTICE file**
   Copy the `NOTICE` file as well to give proper attribution to The Document Foundation.

4. **Preserve original names and notices**
   Do not rename the icon files or remove internal comments or license notices they contain.

5. **Indicate the origin in your documentation**
   In your program's README or documentation, state that it uses LibreOffice icons under MPL-2.0, for example:

   > This program uses icon themes from LibreOffice (The Document Foundation), distributed under the Mozilla Public License 2.0 (MPL-2.0).

6. **License your program under GPLv3**
   Since MPL-2.0 is compatible with GPL-3.0, you may license your entire program under GPLv3, provided you comply with the points above regarding the icons.

7. **Do not use the LibreOffice trademark**
   Do not publish your program with "LibreOffice" in its name or in a way that confuses users about official endorsement by The Document Foundation.

## Trademark notice

"LibreOffice" is a registered trademark of The Document Foundation. This repository is not an official product and is not affiliated with The Document Foundation or LibreOffice.

Source: https://github.com/LibreOffice/core/tree/master/icon-themes
