# Iconos de LibreOffice para reutilizar en mis programas (GPL 3)

## Propósito de este repositorio

Este repositorio contiene una copia de los **temas de iconos de LibreOffice** (The Document Foundation). Los he copiado aquí porque quiero reutilizarlos en varios programas que estoy desarrollando, los cuales están bajo la licencia **GPL v3**.

## Licencia de los iconos

Los iconos de este repositorio se distribuyen bajo la **Mozilla Public License 2.0 (MPL-2.0)**, que es la misma licencia del proyecto LibreOffice.

**MPL-2.0 es compatible con GPL-3.0**, por lo que puedes usar estos iconos en programas bajo GPLv3 sin conflicto de licencias.

### Obligaciones al usar estos iconos

Cuando uses o distribuyas estos iconos en tus propios programas, debes cumplir siempre lo siguiente:

1. **Incluye siempre la licencia**: Debe acompañar una copia de la MPL-2.0 (archivo `LICENSE`) junto con los iconos en tu distribución.
2. **Conserva los avisos originales**: No elimines los avisos de copyright ni los avisos de licencia de los archivos de iconos.
3. **Incluye el archivo NOTICE**: Mantén el archivo `NOTICE` con la atribución a The Document Foundation.
4. **No reclames autoría**: No afirmés que los iconos son tuyos ni que los creaste tú.
5. **No uses la marca indebidamente**: "LibreOffice" es una marca registrada de The Document Foundation. No uses el nombre de forma que sugiera que tu programa es oficial o está endorsado por ellos.
6. **Si modificas un icono**: Si alterás algún archivo de imagen cubierto por MPL-2.0, debés poner esa versión modificada a disposición bajo MPL-2.0.

## Temas incluidos

- `breeze`, `breeze_dark`, `breeze_svg`, `breeze_dark_svg`
- `colibre`, `colibre_dark`, `colibre_svg`, `colibre_dark_svg`
- `elementary`, `elementary_svg`
- `karasa_jaga`, `karasa_jaga_svg`
- `sifr`, `sifr_dark`, `sifr_svg`, `sifr_dark_svg`
- `sukapura`, `sukapura_dark`, `sukapura_svg`, `sukapura_dark_svg`

Cada tema está organizado por aplicación (calc, writer, impress, draw, base, framework, etc.) y contiene iconos en tamaños 16×16 px (`sc_*`), 24×24 px (`lc_*`) y 32 px (`cmd/`).

## Estructura del repositorio

```
libreoffice-icon-theme/
├── LICENSE          (MPL-2.0, incluir siempre al distribuir)
├── NOTICE           (atribución a The Document Foundation)
├── README.md
├── breeze/
├── colibre/
├── elementary/
├── ...
```

## Procedimiento para usar estos iconos en tus programas (GPL 3)

Sigue estos pasos para incorporar los iconos de forma correcta y legal:

1. **Copia el tema que necesites**
   Copia la carpeta del tema deseado (por ejemplo, `colibre/` o `breeze/`) dentro de tu propio proyecto, por ejemplo en `resources/icons/colibre/`.

2. **Agrega el archivo LICENSE**
   Incluye una copia del archivo `LICENSE` de este repositorio en tu proyecto, junto con los iconos. Esto es obligatorio bajo MPL-2.0.

3. **Agrega el archivo NOTICE**
   Copia también el archivo `NOTICE` para dar la atribución correspondiente a The Document Foundation.

4. **Conserva los nombres y avisos originales**
   No cambies los nombres de los archivos de icono ni elimines comentarios internos o avisos de licencia que contengan.

5. **Indica la origen en la documentación**
   En el README o la documentación de tu programa, indica que usa iconos de LibreOffice bajo MPL-2.0, por ejemplo:

   > Este programa utiliza temas de iconos de LibreOffice (The Document Foundation), distribuidos bajo la Mozilla Public License 2.0 (MPL-2.0).

6. **Licencia tu programa bajo GPLv3**
   Como MPL-2.0 es compatible con GPL-3.0, podés licenciar todo tu programa bajo GPLv3, siempre que cumplas los puntos anteriores respecto a los iconos.

7. **No uses la marca LibreOffice**
   No publiques tu programa diciendo "LibreOffice" en el nombre ni de forma que confunda a los usuarios sobre un respaldo oficial de The Document Foundation.

## Aviso de marca

"LibreOffice" es una marca registrada de The Document Foundation. Este repositorio no es un producto oficial ni está afiliado con The Document Foundation ni con LibreOffice.
