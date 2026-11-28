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

---

# Íconos de colibre_svg/ – Guía de referencia

## Vista general por carpeta de aplicación

La carpeta `colibre_svg/` contiene **4,883 archivos SVG** organizados en 22 carpetas, cada una correspondiente a un módulo de LibreOffice:

| Carpeta | Aplicación / Módulo | Íconos SVG | Descripción |
|---------|---------------------|------------|-------------|
| `cmd/` | Comandos globales (todos los módulos) | 3,333 | Íconos de comandos de menú y barra de herramientas comunes a toda LibreOffice |
| `sc/` | Calc – Hoja de cálculo | 113 | Íconos específicos de hojas de cálculo |
| `sw/` | Writer – Procesador de textos | 95 | Íconos específicos de documentos de texto |
| `sd/` | Draw / Impress – Dibujo y presentación | 226 | Íconos de dibujo, formas y presentaciones |
| `svx/` | Módulo compartido de dibujos | 350 | Íconos del motor de dibujos compartido |
| `chart2/` | Gráficos | 138 | Íconos de creación y edición de gráficos |
| `starmath/` | Math – Editor de fórmulas | 202 | Íconos de símbolos y operaciones matemáticas |
| `vcl/` | Toolkit visual | 164 | Íconos de la capa de interfaz gráfica |
| `sfx2/` | Framework de aplicación | 22 | Íconos del marco de aplicación |
| `svtools/` | Herramientas compartidas | 22 | Íconos de utilidades compartidas |
| `dbaccess/` | Base – Base de datos | 8 | Íconos de acceso a bases de datos |
| `desktop/` | Escritorio | 2 | Íconos de entorno de escritorio |
| `formula/` | Fórmulas | 2 | Íconos de edición de fórmulas |
| `fpicker/` | Selector de archivos | 1 | Ícono del selector de archivos |
| `framework/` | Marco de trabajo | 3 | Íconos del marco de trabajo |
| `help/` | Ayuda | 6 | Íconos del sistema de ayuda |
| `reportdesign/` | Diseño de reportes | 8 | Íconos del generador de reportes |
| `wizards/` | Asistentes | 6 | Íconos de asistentes de configuración |
| `xmlsecurity/` | Seguridad XML | 5 | Íconos de seguridad de documentos XML |
| `extensions/` | Extensiones | 6 | Íconos de extensiones |
| `color_scheme/` | Esquemas de color | 0 | (sin SVG en esta versión) |
| `res/` | Recursos internos | 167 | Recursos de imagen con nombres crípticos |

## Sistema de nomenclatura de archivos

| Patrón | Tamaño | Uso |
|--------|--------|-----|
| `lc_<name>.svg` | 24×24 px | Ícono grande para barras de herramientas y notebook bar |
| `sc_<name>.svg` | 16×16 px | Ícono pequeño para menús desplegables |
| `<name>.svg` (en `res/`) | Varía | Recursos internos de aplicación con nombres numéricos |

El `<name>` del archivo (sin `lc_` o `sc_`) corresponde generalmente a un comando `.uno:<name>` de LibreOffice. Por ejemplo, `lc_bold.svg` está asociado al comando `.uno:Bold`.

## Icons of cmd/ – Detailed Examples (main commands)

Below is a selection of the most commonly used command icons in `colibre_svg/cmd/`:

### What is the `cmd/` folder?

The `cmd/` folder contains **command icons** — SVG files associated with each executable command in LibreOffice (Open File, Save, Bold, Insert Table, Print, etc.). These icons are used in toolbars, menus, the formatting bar, the notebook bar, and contextual menus throughout the application.

| Characteristic | Details |
|----------------|---------|
| **What they are** | Icons associated with each LibreOffice command |
| **Prefix `lc_`** | Large icon (24×24 px) — used in toolbars and notebook bar |
| **Prefix `sc_`** | Small icon (16×16 px) — used in dropdown menus |
| **Naming convention** | The file name (without `lc_` or `sc_`) corresponds to the `.uno:<name>` command. Example: `lc_bold.svg` → `.uno:Bold` |
| **Where they are used** | Toolbars, menus, formatting bar, notebook bar, contextual menus |
| **Total in `colibre_svg/cmd/`** | **3,333 SVG files** |

Each `.uno:` command is defined in `.xcu` files inside `/home/wachin/Dev4/LibreOffice-Dev/core/officecfg/registry/data/` (for example, `CalcCommands.xcu`, `WriterCommands.xcu`), where you can find the menu text (`Label`) and the exact menu location.

| File name | Path | .uno: Command | Description | Typical Menu Location |
|-----------|------|---------------|-------------|----------------------|
| `lc_newdocument.svg` | `cmd/lc_newdocument.svg` | `.uno:NewDocument` | New document | File → New |
| `lc_opendocument.svg` | `cmd/lc_opendocument.svg` | `.uno:OpenDocument` | Open document | File → Open |
| `lc_savedocument.svg` | `cmd/lc_savedocument.svg` | `.uno:SaveDocument` | Save document | File → Save |
| `lc_saveasdocument.svg` | `cmd/lc_saveasdocument.svg` | `.uno:SaveAsDocument` | Save As | File → Save As |
| `lc_closedoc.svg` | `cmd/lc_closedoc.svg` | `.uno:CloseDoc` | Close document | File → Close |
| `lc_print.svg` | `cmd/lc_print.svg` | `.uno:Print` | Print | File → Print |
| `lc_printpreview.svg` | `cmd/lc_printpreview.svg` | `.uno:PrintPreview` | Print Preview | File → Print Preview |
| `lc_exportaspdf.svg` | `cmd/lc_exportaspdf.svg` | `.uno:ExportAsPDF` | Export as PDF | File → Export as PDF |
| `lc_undo.svg` | `cmd/lc_undo.svg` | `.uno:Undo` | Undo | Edit → Undo |
| `lc_redo.svg` | `cmd/lc_redo.svg` | `.uno:Redo` | Redo | Edit → Redo |
| `lc_cut.svg` | `cmd/lc_cut.svg` | `.uno:Cut` | Cut | Edit → Cut |
| `lc_copy.svg` | `cmd/lc_copy.svg` | `.uno:Copy` | Copy | Edit → Copy |
| `lc_paste.svg` | `cmd/lc_paste.svg` | `.uno:Paste` | Paste | Edit → Paste |
| `lc_bold.svg` | `cmd/lc_bold.svg` | `.uno:Bold` | Bold | Format → Character → Bold |
| `lc_italic.svg` | `cmd/lc_italic.svg` | `.uno:Italic` | Italic | Format → Character → Italic |
| `lc_underline.svg` | `cmd/lc_underline.svg` | `.uno:Underline` | Underline | Format → Character → Underline |
| `lc_alignleft.svg` | `cmd/lc_alignleft.svg` | `.uno:AlignLeft` | Align left | Format → Paragraph → Align Left |
| `lc_aligncenter.svg` | `cmd/lc_aligncenter.svg` | `.uno:AlignCenter` | Align center | Format → Paragraph → Align Center |
| `lc_alignright.svg` | `cmd/lc_alignright.svg` | `.uno:AlignRight` | Align right | Format → Paragraph → Align Right |
| `lc_alignblock.svg` | `cmd/lc_alignblock.svg` | `.uno:AlignBlock` | Justify | Format → Paragraph → Justify |
| `lc_backgroundcolor.svg` | `cmd/lc_backgroundcolor.svg` | `.uno:BackgroundColor` | Background color | Format → Character → Background |
| `lc_fontcolor.svg` | `cmd/lc_fontcolor.svg` | `.uno:FontColor` | Font color | Format → Character → Color |
| `lc_insertobject.svg` | `cmd/lc_insertobject.svg` | `.uno:InsertObject` | Insert Object | Insert → Object |
| `lc_insertimage.svg` | `cmd/lc_insertimage.svg` | `.uno:InsertImage` | Insert Image | Insert → Image |
| `lc_inserttable.svg` | `cmd/lc_inserttable.svg` | `.uno:InsertTable` | Insert Table | Table → Insert Table |
| `lc_insertchart.svg` | `cmd/lc_insertchart.svg` | `.uno:InsertChart` | Insert Chart | Insert → Chart |
| `lc_findreplace.svg` | `cmd/lc_findreplace.svg` | `.uno:FindReplace` | Find and Replace | Edit → Find and Replace |
| `lc_spellingsdialog.svg` | `cmd/lc_spellingsdialog.svg` | `.uno:SpellingsDialog` | Spelling | Tools → Spelling |
| `lc_autosum.svg` | `cmd/lc_autosum.svg` | `.uno:AutoSum` | AutoSum | Data → AutoSum |
| `lc_sortascending.svg` | `cmd/lc_sortascending.svg` | `.uno:SortAscending` | Sort Ascending | Data → Sort → Ascending |
| `lc_sortdescending.svg` | `cmd/lc_sortdescending.svg` | `.uno:SortDescending` | Sort Descending | Data → Sort → Descending |
| `lc_zoom.svg` | `cmd/lc_zoom.svg` | `.uno:Zoom` | Zoom | View → Zoom |
| `lc_styles.svg` | `cmd/lc_styles.svg` | `.uno:Styles` | Styles | Format → Styles |
| `lc_navigator.svg` | `cmd/lc_navigator.svg` | `.uno:Navigator` | Navigator | View → Navigator |
| `lc_gallery.svg` | `cmd/lc_gallery.svg` | `.uno:Gallery` | Gallery | View → Gallery |
| `lc_macro.svg` | `cmd/lc_macro.svg` | `.uno:Macro` | Macro | Tools → Macros |
| `lc_trackedchanges.svg` | `cmd/lc_trackedchanges.svg` | `.uno:TrackedChanges` | Tracked Changes | Edit → Tracked Changes |
| `lc_accepttrackedchange.svg` | `cmd/lc_accepttrackedchange.svg` | `.uno:AcceptTrackedChange` | Accept Change | Edit → Tracked Changes → Accept |
| `lc_rejecttrackedchange.svg` | `cmd/lc_rejecttrackedchange.svg` | `.uno:RejectTrackedChange` | Reject Change | Edit → Tracked Changes → Reject |
| `lc_comment.svg` | `cmd/lc_comment.svg` | `.uno:Comment` | Comment | Insert → Comment |
| `lc_footer.svg` | `cmd/lc_footer.svg` | `.uno:Footer` | Footer | Insert → Footer |
| `lc_header.svg` | `cmd/lc_header.svg` | `.uno:Header` | Header | Insert → Header |
| `lc_pagebreak.svg` | `cmd/lc_pagebreak.svg` | `.uno:PageBreak` | Page Break | Insert → Page Break |
| `lc_columnbreak.svg` | `cmd/lc_columnbreak.svg` | `.uno:ColumnBreak` | Column Break | Insert → Column Break |
| `lc_hyperlink.svg` | `cmd/lc_hyperlink.svg` | `.uno:Hyperlink` | Hyperlink | Insert → Hyperlink |
| `lc_bookmark.svg` | `cmd/lc_bookmark.svg` | `.uno:Bookmark` | Bookmark | Insert → Bookmark |
| `lc_field.svg` | `cmd/lc_field.svg` | `.uno:Field` | Field | Insert → Field |
| `lc_equation.svg` | `cmd/lc_equation.svg` | `.uno:Equation` | Equation | Insert → Object → Equation |
| `lc_symbol.svg` | `cmd/lc_symbol.svg` | `.uno:Symbol` | Symbol | Insert → Special Character |
| `lc_autocorrectdlg.svg` | `cmd/lc_autocorrectdlg.svg` | `.uno:AutoCorrectDlg` | AutoCorrect | Tools → AutoCorrect |
| `lc_options.svg` | `cmd/lc_options.svg` | `.uno:Options` | Options | Tools → Options |
| `lc_customize.svg` | `cmd/lc_customize.svg` | `.uno:Customize` | Customize | Tools → Customize |
| `lc_about.svg` | `cmd/lc_about.svg` | `.uno:About` | About | Help → About |
| `lc_help.svg` | `cmd/lc_help.svg` | `.uno:Help` | Help | F1 / Help |
| `lc_basicshapes.svg` | `cmd/lc_basicshapes.svg` | `.uno:BasicShapes` | Basic Shapes | Drawing → Basic Shapes |
| `lc_arrowshapes.svg` | `cmd/lc_arrowshapes.svg` | `.uno:ArrowShapes` | Arrow Shapes | Drawing → Arrow Shapes |
| `lc_arc.svg` | `cmd/lc_arc.svg` | `.uno:Arc` | Arc | Drawing → Arc |
| `lc_line.svg` | `cmd/lc_line.svg` | `.uno:Line` | Line | Drawing → Line |
| `lc_rectangle.svg` | `cmd/lc_rectangle.svg` | `.uno:Rectangle` | Rectangle | Drawing → Rectangle |
| `lc_ellipse.svg` | `cmd/lc_ellipse.svg` | `.uno:Ellipse` | Ellipse | Drawing → Ellipse |
| `lc_textbox.svg` | `cmd/lc_textbox.svg` | `.uno:TextBox` | Text Box | Insert → Text Box |
| `lc_group.svg` | `cmd/lc_group.svg` | `.uno:Group` | Group | Drawing → Group |
| `lc_ungroup.svg` | `cmd/lc_ungroup.svg` | `.uno:Ungroup` | Ungroup | Drawing → Ungroup |
| `lc_combine.svg` | `cmd/lc_combine.svg` | `.uno:Combine` | Combine | Drawing → Combine |
| `lc_split.svg` | `cmd/lc_split.svg` | `.uno:Split` | Split | Drawing → Split |
| `lc_flip.svg` | `cmd/lc_flip.svg` | `.uno:Flip` | Flip | Drawing → Flip |
| `lc_rotate.svg` | `cmd/lc_rotate.svg` | `.uno:Rotate` | Rotate | Drawing → Rotate |
| `lc_shadow.svg` | `cmd/lc_shadow.svg` | `.uno:Shadow` | Shadow | Format → Object → Shadow |
| `lc_transparency.svg` | `cmd/lc_transparency.svg` | `.uno:Transparency` | Transparency | Format → Object → Transparency |
| `lc_borderdialog.svg` | `cmd/lc_borderdialog.svg` | `.uno:BorderDialog` | Borders | Format → Page → Borders |
| `lc_pageformat.svg` | `cmd/lc_pageformat.svg` | `.uno:PageFormat` | Page Format | Format → Page |
| `lc_paragraphformat.svg` | `cmd/lc_paragraphformat.svg` | `.uno:ParagraphFormat` | Paragraph Format | Format → Paragraph |
| `lc_characterformat.svg` | `cmd/lc_characterformat.svg` | `.uno:CharacterFormat` | Character Format | Format → Character |
| `lc_defaultcharstyle.svg` | `cmd/lc_defaultcharstyle.svg` | `.uno:DefaultCharStyle` | Default Character Style | Format → Styles → Character |
| `lc_defaultparagraphstyle.svg` | `cmd/lc_defaultparagraphstyle.svg` | `.uno:DefaultParagraphStyle` | Default Paragraph Style | Format → Styles → Paragraph |
| `lc_tableformat.svg` | `cmd/lc_tableformat.svg` | `.uno:TableFormat` | Table Format | Table → Table Format |
| `lc_insertrow.svg` | `cmd/lc_insertrow.svg` | `.uno:InsertRow` | Insert Row | Table → Insert Row |
| `lc_insertcolumn.svg` | `cmd/lc_insertcolumn.svg` | `.uno:InsertColumn` | Insert Column | Table → Insert Column |
| `lc_deleterow.svg` | `cmd/lc_deleterow.svg` | `.uno:DeleteRow` | Delete Row | Table → Delete Row |
| `lc_deletecolumn.svg` | `cmd/lc_deletecolumn.svg` | `.uno:DeleteColumn` | Delete Column | Table → Delete Column |
| `lc_mergecells.svg` | `cmd/lc_mergecells.svg` | `.uno:MergeCells` | Merge Cells | Table → Merge Cells |
| `lc_splitcells.svg` | `cmd/lc_splitcells.svg` | `.uno:SplitCells` | Split Cells | Table → Split Cells |
| `lc_chart2.svg` | `cmd/lc_chart2.svg` | `.uno:Chart2` | Chart | Insert → Chart |

> **Note:** This table shows a selection of the most common icons. `cmd/` contains **3,333 SVG files** in total. For any icon not listed here, the file name (without the `lc_` or `sc_` prefix) is the `.uno:<name>` command name that you can search for in the LibreOffice `.xcu` files.

## How to find the exact description of any icon in the source code

If you need to know what a specific icon is for and where it appears in the LibreOffice menu:

1. **Identify the command**: The SVG file name (without the `lc_` or `sc_` prefix) is the suffix of the `.uno:<name>` command. For example, `lc_bold.svg` → `.uno:Bold`.

2. **Search in `officecfg/registry/data/`**: The `.xcu` files define the Label (visible name) and location of each command. The main files are:
   - `CalcCommands.xcu` – Calc commands (spreadsheet)
   - `WriterCommands.xcu` / `SwCommands.xcu` – Writer commands (word processor)
   - `DrawImpressCommands.xcu` – Draw and Impress commands
   - `GenericCommands.xcu` – generic commands for the whole suite
   - `MathCommands.xcu` – Math commands (formulas)
   - `ChartCommands.xcu` – chart commands
   - `DbCommands.xcu` – Base commands (database)

3. **Busca el patrón**: En cualquier archivo `.xcu`, busca `<node oor:name=".uno:<name>"` para encontrar la definición del comando, incluyendo su `Label` (texto del menú) y `TooltipLabel` (texto de ayuda).

4. **Example terminal search**:
   ```bash
   grep -r ".uno:Bold" /home/wachin/Dev4/LibreOffice-Dev/core/officecfg/registry/data/
   ```

5. **Structure of a typical definition**:
   ```xml
   <node oor:name=".uno:Bold" oor:op="replace">
     <prop oor:name="Label" oor:type="xs:string">
       <value xml:lang="en-US">~Bold</value>
     </prop>
     <prop oor:name="TooltipLabel" oor:type="xs:string">
       <value xml:lang="en-US">Bold</value>
     </prop>
   </node>
   ```

## Example structure within an application folder

Each application folder (such as `sc/`, `sw/`, `sd/`) typically contains a `res/` subfolder with internal resources:

```
sc/
└── res/
    ├── fu21516.svg   (Calc function resource)
    ├── mi22016.svg   (Calc menu element)
    ├── op21416.svg   (Calc operation)
    ├── co21902.svg   (Calc command)
    └── ...
```

Files in `res/` use cryptic numeric names (such as `fu21516`, `mi22016`, `op21416`) that correspond to LibreOffice internal resources. For these, the exact description requires reviewing the C++ source code of the corresponding module, as there is no direct mapping from file name to `.uno:` command.

---

## Icons of Other Application Folders

Each application-specific folder contains icons for that particular LibreOffice module:

### sc/ – Calc (Spreadsheet) – 113 SVG files

| File name | Path | Description |
|-----------|------|-------------|
| `calculator_red.svg` | `sc/res/calculator_red.svg` | Calculator function |
| `icon-set-bars-empty.svg` | `sc/res/icon-set-bars-empty.svg` | Empty bar indicator set |
| `icon-set-bars-full.svg` | `sc/res/icon-set-bars-full.svg` | Full bar indicator set |
| `icon-set-bars-half.svg` | `sc/res/icon-set-bars-half.svg` | Half bar indicator set |
| `icon-set-bars-one-quarter.svg` | `sc/res/icon-set-bars-one-quarter.svg` | One-quarter bar indicator set |
| `icon-set-bars-three-quarters.svg` | `sc/res/icon-set-bars-three-quarters.svg` | Three-quarter bar indicator set |
| `icon-set-circles1-gray.svg` | `sc/res/icon-set-circles1-gray.svg` | Gray circle indicator set 1 |
| `icon-set-circles1-green.svg` | `sc/res/icon-set-circles1-green.svg` | Green circle indicator set 1 |
| `icon-set-circles1-red.svg` | `sc/res/icon-set-circles1-red.svg` | Red circle indicator set 1 |
| `icon-set-circles1-yellow.svg` | `sc/res/icon-set-circles1-yellow.svg` | Yellow circle indicator set 1 |
| `icon-set-circles2-dark-gray.svg` | `sc/res/icon-set-circles2-dark-gray.svg` | Dark gray circle indicator set 2 |
| `icon-set-circles2-dark-red.svg` | `sc/res/icon-set-circles2-dark-red.svg` | Dark red circle indicator set 2 |
| `icon-set-circles2-light-gray.svg` | `sc/res/icon-set-circles2-light-gray.svg` | Light gray circle indicator set 2 |
| `icon-set-circles2-light-red.svg` | `sc/res/icon-set-circles2-light-red.svg` | Light red circle indicator set 2 |
| `icon-set-colorarrows-down.svg` | `sc/res/icon-set-colorarrows-down.svg` | Color arrow pointing down |
| `icon-set-colorarrows-same.svg` | `sc/res/icon-set-colorarrows-same.svg` | Color arrow same level |
| `icon-set-colorarrows-slightly-down.svg` | `sc/res/icon-set-colorarrows-slightly-down.svg` | Color arrow slightly down |
| `icon-set-colorarrows-slightly-up.svg` | `sc/res/icon-set-colorarrows-slightly-up.svg` | Color arrow slightly up |
| `icon-set-colorarrows-up.svg` | `sc/res/icon-set-colorarrows-up.svg` | Color arrow pointing up |
| `icon-set-flags-green.svg` | `sc/res/icon-set-flags-green.svg` | Green flag indicator |
| `icon-set-flags-red.svg` | `sc/res/icon-set-flags-red.svg` | Red flag indicator |
| `icon-set-flags-yellow.svg` | `sc/res/icon-set-flags-yellow.svg` | Yellow flag indicator |
| `icon-set-grayarrows-down.svg` | `sc/res/icon-set-grayarrows-down.svg` | Gray arrow pointing down |
| `icon-set-grayarrows-same.svg` | `sc/res/icon-set-grayarrows-same.svg` | Gray arrow same level |
| `icon-set-grayarrows-slightly-down.svg` | `sc/res/icon-set-grayarrows-slightly-down.svg` | Gray arrow slightly down |
| `icon-set-grayarrows-slightly-up.svg` | `sc/res/icon-set-grayarrows-slightly-up.svg` | Gray arrow slightly up |
| `icon-set-grayarrows-up.svg` | `sc/res/icon-set-grayarrows-up.svg` | Gray arrow pointing up |
| `icon-set-negative-red-smilie.svg` | `sc/res/icon-set-negative-red-smilie.svg` | Negative red smiley indicator |
| `icon-set-negative-yellow-smilie.svg` | `sc/res/icon-set-negative-yellow-smilie.svg` | Negative yellow smiley indicator |
| `icon-set-neutral-yellow-smilie.svg` | `sc/res/icon-set-neutral-yellow-smilie.svg` | Neutral yellow smiley indicator |
| `icon-set-pies-empty.svg` | `sc/res/icon-set-pies-empty.svg` | Empty pie chart indicator |
| `icon-set-pies-full.svg` | `sc/res/icon-set-pies-full.svg` | Full pie chart indicator |
| `icon-set-pies-half.svg` | `sc/res/icon-set-pies-half.svg` | Half pie chart indicator |
| `icon-set-pies-one-quarter.svg` | `sc/res/icon-set-pies-one-quarter.svg` | One-quarter pie chart indicator |
| `icon-set-pies-three-quarters.svg` | `sc/res/icon-set-pies-three-quarters.svg` | Three-quarter pie chart indicator |
| `icon-set-positive-green-smilie.svg` | `sc/res/icon-set-positive-green-smilie.svg` | Positive green smiley indicator |
| `icon-set-positive-yellow-smilie.svg` | `sc/res/icon-set-positive-yellow-smilie.svg` | Positive yellow smiley indicator |
| `icon-set-shapes-circle.svg` | `sc/res/icon-set-shapes-circle.svg` | Circle shape indicator |
| `icon-set-shapes-diamond.svg` | `sc/res/icon-set-shapes-diamond.svg` | Diamond shape indicator |
| `icon-set-shapes-triangle.svg` | `sc/res/icon-set-shapes-triangle.svg` | Triangle shape indicator |

### sw/ – Writer (Word Processor) – 95 SVG files

| File name | Path | Description |
|-----------|------|-------------|
| `doublepage_a.svg` | `sw/res/doublepage_a.svg` | Double page view |
| `doublepage.svg` | `sw/res/doublepage.svg` | Double page layout |
| `emptypage_a.svg` | `sw/res/emptypage_a.svg` | Empty page view |
| `emptypage.svg` | `sw/res/emptypage.svg` | Empty page layout |
| `envhc_l.svg` | `sw/res/envhc_l.svg` | Horizontal envelope (large) |
| `envhc_u.svg` | `sw/res/envhc_u.svg` | Horizontal envelope (unfolded) |
| `envhl_l.svg` | `sw/res/envhl_l.svg` | Horizontal envelope left (large) |
| `envhl_u.svg` | `sw/res/envhl_u.svg` | Horizontal envelope left (unfolded) |
| `envhr_l.svg` | `sw/res/envhr_l.svg` | Horizontal envelope right (large) |
| `envhr_u.svg` | `sw/res/envhr_u.svg` | Horizontal envelope right (unfolded) |
| `envvc_l.svg` | `sw/res/envvc_l.svg` | Vertical envelope (large) |
| `envvc_u.svg` | `sw/res/envvc_u.svg` | Vertical envelope (unfolded) |
| `envvl_l.svg` | `sw/res/envvl_l.svg` | Vertical envelope left (large) |
| `envvl_u.svg` | `sw/res/envvl_u.svg` | Vertical envelope left (unfolded) |
| `envvr_l.svg` | `sw/res/envvr_l.svg` | Vertical envelope right (large) |
| `envvr_u.svg` | `sw/res/envvr_u.svg` | Vertical envelope right (unfolded) |
| `image-example.svg` | `sw/res/image-example.svg` | Image example |
| `nc20000.svg` | `sw/res/nc20000.svg` | Navigator container |
| `page-shadow-mask.svg` | `sw/res/page-shadow-mask.svg` | Page shadow mask |
| `re01.svg` | `sw/res/re01.svg` | Redline insertion |
| `re02.svg` | `sw/res/re02.svg` | Redline deletion |
| `re03.svg` | `sw/res/re03.svg` | Redline format change |
| `re04.svg` | `sw/res/re04.svg` | Redline table change |
| `redline_deleted.svg` | `sw/res/redline_deleted.svg` | Redline deleted text |
| `redline_fmtcollset.svg` | `sw/res/redline_fmtcollset.svg` | Redline format collection set |
| `redline_formatted.svg` | `sw/res/redline_formatted.svg` | Redline formatted text |
| `redline_inserted.svg` | `sw/res/redline_inserted.svg` | Redline inserted text |
| `redline_tablechg.svg` | `sw/res/redline_tablechg.svg` | Redline table change |
| `sc20171.svg` | `sw/res/sc20171.svg` | Style category icon |
| `sc20172.svg` | `sw/res/sc20172.svg` | Style category icon |
| `sc20173.svg` | `sw/res/sc20173.svg` | Style category icon |
| `sc20174.svg` | `sw/res/sc20174.svg` | Style category icon |
| `sc20234.svg` | `sw/res/sc20234.svg` | Style category icon |
| `sc20236.svg` | `sw/res/sc20236.svg` | Style category icon |
| `sc20244.svg` | `sw/res/sc20244.svg` | Style category icon |
| `sc20245.svg` | `sw/res/sc20245.svg` | Style category icon |
| `sc20246.svg` | `sw/res/sc20246.svg` | Style category icon |
| `sc20248.svg` | `sw/res/sc20248.svg` | Style category icon |
| `sf01.svg` | `sw/res/sf01.svg` | Style icon 1 |
| `sf03.svg` | `sw/res/sf03.svg` | Style icon 3 |

### sd/ – Draw / Impress (Drawing and Presentation) – 226 SVG files

| File name | Path | Description |
|-----------|------|-------------|
| `chart.svg` | `sd/res/chart.svg` | Chart object |
| `click_16.svg` | `sd/res/click_16.svg` | Click effect |
| `del1bmp.svg` | `sd/res/del1bmp.svg` | Delete bitmap |
| `delall.svg` | `sd/res/delall.svg` | Delete all |
| `docclose.svg` | `sd/res/docclose.svg` | Close document |
| `docopen.svg` | `sd/res/docopen.svg` | Open document |
| `doctext.svg` | `sd/res/doctext.svg` | Text document |
| `effect_16.svg` | `sd/res/effect_16.svg` | Effect |
| `effectfade_16.svg` | `sd/res/effectfade_16.svg` | Fade effect |
| `effectole_16.svg` | `sd/res/effectole_16.svg` | OLE effect |
| `effectpath_16.svg` | `sd/res/effectpath_16.svg` | Path effect |
| `effectshape_16.svg` | `sd/res/effectshape_16.svg` | Shape effect |
| `fade_effect_indicator.svg` | `sd/res/fade_effect_indicator.svg` | Fade effect indicator |
| `foilh01.svg` | `sd/res/foilh01.svg` | Slide layout H01 |
| `foilh02.svg` | `sd/res/foilh02.svg` | Slide layout H02 |
| `foilh03.svg` | `sd/res/foilh03.svg` | Slide layout H03 |
| `foilh04.svg` | `sd/res/foilh04.svg` | Slide layout H04 |
| `foilh06.svg` | `sd/res/foilh06.svg` | Slide layout H06 |
| `foilh09.svg` | `sd/res/foilh09.svg` | Slide layout H09 |
| `foiln01.svg` | `sd/res/foiln01.svg` | Slide layout N01 |
| `foilnone.svg` | `sd/res/foilnone.svg` | Slide layout None |
| `get1obj.svg` | `sd/res/get1obj.svg` | Get one object |
| `getallob.svg` | `sd/res/getallob.svg` | Get all objects |
| `graphic.svg` | `sd/res/graphic.svg` | Graphic object |
| `hlplhorz.svg` | `sd/res/hlplhorz.svg` | Horizontal guide |
| `hlplvert.svg` | `sd/res/hlplvert.svg` | Vertical guide |
| `hlppoint.svg` | `sd/res/hlppoint.svg` | Point guide |
| `image.svg` | `sd/res/image.svg` | Image object |
| `layout_empty.svg` | `sd/res/layout_empty.svg` | Empty layout |
| `layout_head01.svg` | `sd/res/layout_head01.svg` | Heading layout 01 |
| `transition-box.svg` | `sd/cmd/transition-box.svg` | Box slide transition |
| `transition-checkerboard.svg` | `sd/cmd/transition-checkerboard.svg` | Checkerboard slide transition |
| `transition-comb.svg` | `sd/cmd/transition-comb.svg` | Comb slide transition |
| `transition-cover.svg` | `sd/cmd/transition-cover.svg` | Cover slide transition |
| `transition-cube-turning.svg` | `sd/cmd/transition-cube-turning.svg` | Cube turning slide transition |
| `transition-cut.svg` | `sd/cmd/transition-cut.svg` | Cut slide transition |
| `transition-diagonal-squares.svg` | `sd/cmd/transition-diagonal-squares.svg` | Diagonal squares slide transition |
| `transition-dissolve.svg` | `sd/cmd/transition-dissolve.svg` | Dissolve slide transition |
| `transition-fade.svg` | `sd/cmd/transition-fade.svg` | Fade slide transition |
| `transition-fall.svg` | `sd/cmd/transition-fall.svg` | Fall slide transition |
| `transition-finedissolve.svg` | `sd/cmd/transition-finedissolve.svg` | Fine dissolve slide transition |
| `transition-glitter.svg` | `sd/cmd/transition-glitter.svg` | Glitter slide transition |
| `transition-honeycomb.svg` | `sd/cmd/transition-honeycomb.svg` | Honeycomb slide transition |
| `transition-iris.svg` | `sd/cmd/transition-iris.svg` | Iris slide transition |
| `transition-newsflash.svg` | `sd/cmd/transition-newsflash.svg` | Newsflash slide transition |
| `transition-none.svg` | `sd/cmd/transition-none.svg` | No slide transition |
| `transition-push.svg` | `sd/cmd/transition-push.svg` | Push slide transition |
| `transition-random-bars.svg` | `sd/cmd/transition-random-bars.svg` | Random bars slide transition |
| `transition-random.svg` | `sd/cmd/transition-random.svg` | Random slide transition |
| `transition-revolving-circles.svg` | `sd/cmd/transition-revolving-circles.svg` | Revolving circles slide transition |
| `transition-ripple.svg` | `sd/cmd/transition-ripple.svg` | Ripple slide transition |
| `transition-rochade.svg` | `sd/cmd/transition-rochade.svg` | Rochade slide transition |
| `transition-shape.svg` | `sd/cmd/transition-shape.svg` | Shape slide transition |
| `transition-split.svg` | `sd/cmd/transition-split.svg` | Split slide transition |
| `transition-static.svg` | `sd/cmd/transition-static.svg` | Static slide transition |
| `transition-tile-flip.svg` | `sd/cmd/transition-tile-flip.svg` | Tile flip slide transition |
| `transition-turn-around.svg` | `sd/cmd/transition-turn-around.svg` | Turn around slide transition |
| `transition-turn-down.svg` | `sd/cmd/transition-turn-down.svg` | Turn down slide transition |
| `transition-turning-helix.svg` | `sd/cmd/transition-turning-helix.svg` | Turning helix slide transition |
| `transition-uncover.svg` | `sd/cmd/transition-uncover.svg` | Uncover slide transition |
| `transition-venetian-blinds-3d.svg` | `sd/cmd/transition-venetian-blinds-3d.svg` | Venetian blinds 3D slide transition |
| `transition-venetian-blinds.svg` | `sd/cmd/transition-venetian-blinds.svg` | Venetian blinds slide transition |
| `transition-vortex.svg` | `sd/cmd/transition-vortex.svg` | Vortex slide transition |
| `transition-wedge.svg` | `sd/cmd/transition-wedge.svg` | Wedge slide transition |
| `transition-wheel.svg` | `sd/cmd/transition-wheel.svg` | Wheel slide transition |
| `transition-wipe.svg` | `sd/cmd/transition-wipe.svg` | Wipe slide transition |

### svx/ – Shared Drawing Module – 350 SVG files

| File name | Path | Description |
|-----------|------|-------------|
| `3dgeo.svg` | `svx/res/3dgeo.svg` | 3D geometry object |
| `a11y_check_issues_found.svg` | `svx/res/a11y_check_issues_found.svg` | Accessibility issues found |
| `a11y_check_issues_not_found.svg` | `svx/res/a11y_check_issues_not_found.svg` | Accessibility issues not found |
| `adding-selection.svg` | `svx/res/adding-selection.svg` | Adding to selection |
| `blend3d.svg` | `svx/res/blend3d.svg` | 3D blend |
| `block-selection.svg` | `svx/res/block-selection.svg` | Block selection |
| `border_cell_all_32.svg` | `svx/res/border_cell_all_32.svg` | Border all cells |
| `border_cell_diag_32.svg` | `svx/res/border_cell_diag_32.svg` | Border diagonal cells |
| `border_cell_l_32.svg` | `svx/res/border_cell_l_32.svg` | Border left cell |
| `border_cell_lr_32.svg` | `svx/res/border_cell_lr_32.svg` | Border left-right cell |
| `border_cell_none_32.svg` | `svx/res/border_cell_none_32.svg` | Border none cell |
| `border_cell_tb_32.svg` | `svx/res/border_cell_tb_32.svg` | Border top-bottom cell |
| `brightlit_16.svg` | `svx/res/brightlit_16.svg` | Bright lit |
| `cd02.svg` | `svx/res/cd02.svg` | CD icon |
| `cropmarkers.svg` | `svx/res/cropmarkers.svg` | Crop markers |
| `dimlit_16.svg` | `svx/res/dimlit_16.svg` | Dim lit |
| `directioneast_22.svg` | `svx/res/directioneast_22.svg` | Direction east |
| `directionnorth_22.svg` | `svx/res/directionnorth_22.svg` | Direction north |
| `directionnortheast_22.svg` | `svx/res/directionnortheast_22.svg` | Direction northeast |
| `directionnorthwest_22.svg` | `svx/res/directionnorthwest_22.svg` | Direction northwest |
| `directionsouth_22.svg` | `svx/res/directionsouth_22.svg` | Direction south |
| `directionsoutheast_22.svg` | `svx/res/directionsoutheast_22.svg` | Direction southeast |
| `directionsouthwest_22.svg` | `svx/res/directionsouthwest_22.svg` | Direction southwest |
| `directionstraight_22.svg` | `svx/res/directionstraight_22.svg` | Direction straight |
| `directionwest_22.svg` | `svx/res/directionwest_22.svg` | Direction west |
| `doc_modified_feedback.svg` | `svx/res/doc_modified_feedback.svg` | Document modified feedback |
| `doc_modified_no.svg` | `svx/res/doc_modified_no.svg` | Document not modified |
| `doc_modified_yes.svg` | `svx/res/doc_modified_yes.svg` | Document modified |
| `doublesi.svg` | `svx/res/doublesi.svg` | Double spacing |
| `extending-selection.svg` | `svx/res/extending-selection.svg` | Extending selection |

### chart2/ – Charts – 138 SVG files

| File name | Path | Description |
|-----------|------|-------------|
| `areas3d_52x60.svg` | `chart2/res/areas3d_52x60.svg` | 3D area chart |
| `areas_52x60.svg` | `chart2/res/areas_52x60.svg` | Area chart |
| `areasfull3d_52x60.svg` | `chart2/res/areasfull3d_52x60.svg` | 3D full area chart |
| `areasfull_52x60.svg` | `chart2/res/areasfull_52x60.svg` | Full area chart |
| `areaspiled3d_52x60.svg` | `chart2/res/areaspiled3d_52x60.svg` | 3D piled area chart |
| `areaspiled_52x60.svg` | `chart2/res/areaspiled_52x60.svg` | Piled area chart |
| `bar3d_52x60.svg` | `chart2/res/bar3d_52x60.svg` | 3D bar chart |
| `bar3ddeep_52x60.svg` | `chart2/res/bar3ddeep_52x60.svg` | 3D deep bar chart |
| `bar_52x60.svg` | `chart2/res/bar_52x60.svg` | Bar chart |
| `barofpie_52x60.svg` | `chart2/res/barofpie_52x60.svg` | Bar of pie chart |
| `barpercent3d_52x60.svg` | `chart2/res/barpercent3d_52x60.svg` | 3D percent bar chart |
| `barpercent_52x60.svg` | `chart2/res/barpercent_52x60.svg` | Percent bar chart |
| `barstack3d_52x60.svg` | `chart2/res/barstack3d_52x60.svg` | 3D stacked bar chart |
| `barstack_52x60.svg` | `chart2/res/barstack_52x60.svg` | Stacked bar chart |
| `bubble_52x60.svg` | `chart2/res/bubble_52x60.svg` | Bubble chart |
| `columnline_52x60.svg` | `chart2/res/columnline_52x60.svg` | Column line chart |
| `columnpercent3d_52x60.svg` | `chart2/res/columnpercent3d_52x60.svg` | 3D percent column chart |
| `columnpercent_52x60.svg` | `chart2/res/columnpercent_52x60.svg` | Percent column chart |
| `columns3d_52x60.svg` | `chart2/res/columns3d_52x60.svg` | 3D columns chart |
| `columns3ddeep_52x60.svg` | `chart2/res/columns3ddeep_52x60.svg` | 3D deep columns chart |
| `columns_52x60.svg` | `chart2/res/columns_52x60.svg` | Columns chart |
| `columnstack3d_52x60.svg` | `chart2/res/columnstack3d_52x60.svg` | 3D stacked columns chart |
| `columnstack_52x60.svg` | `chart2/res/columnstack_52x60.svg` | Stacked columns chart |
| `columnstackline_52x60.svg` | `chart2/res/columnstackline_52x60.svg` | Stacked column line chart |
| `cone_52x60.svg` | `chart2/res/cone_52x60.svg` | Cone chart |
| `conedeep_52x60.svg` | `chart2/res/conedeep_52x60.svg` | Deep cone chart |
| `conehori_52x60.svg` | `chart2/res/conehori_52x60.svg` | Horizontal cone chart |
| `conehorideep_52x60.svg` | `chart2/res/conehorideep_52x60.svg` | Deep horizontal cone chart |
| `conehoripercent_52x60.svg` | `chart2/res/conehoripercent_52x60.svg` | Horizontal percent cone chart |
| `conehoristack_52x60.svg` | `chart2/res/conehoristack_52x60.svg` | Horizontal stacked cone chart |

### starmath/ – Math (Formula Editor) – 202 SVG files

| File name | Path | Description |
|-----------|------|-------------|
| `al21801.svg` | `starmath/res/al21801.svg` | Math symbol (alignment) |
| `al21802.svg` | `starmath/res/al21802.svg` | Math symbol (alignment) |
| `al21803.svg` | `starmath/res/al21803.svg` | Math symbol (alignment) |
| `al21804.svg` | `starmath/res/al21804.svg` | Math symbol (alignment) |
| `al21805.svg` | `starmath/res/al21805.svg` | Math symbol (alignment) |
| `al21806.svg` | `starmath/res/al21806.svg` | Math symbol (alignment) |
| `al21808.svg` | `starmath/res/al21808.svg` | Math symbol (alignment) |
| `al21809.svg` | `starmath/res/al21809.svg` | Math symbol (alignment) |
| `al21810.svg` | `starmath/res/al21810.svg` | Math symbol (alignment) |
| `al21811.svg` | `starmath/res/al21811.svg` | Math symbol (alignment) |
| `al21812.svg` | `starmath/res/al21812.svg` | Math symbol (alignment) |
| `al21813.svg` | `starmath/res/al21813.svg` | Math symbol (alignment) |
| `al21814.svg` | `starmath/res/al21814.svg` | Math symbol (alignment) |
| `al21821.svg` | `starmath/res/al21821.svg` | Math symbol (alignment) |
| `al21822.svg` | `starmath/res/al21822.svg` | Math symbol (alignment) |
| `al21823.svg` | `starmath/res/al21823.svg` | Math symbol (alignment) |
| `al21824.svg` | `starmath/res/al21824.svg` | Math symbol (alignment) |
| `al21825.svg` | `starmath/res/al21825.svg` | Math symbol (alignment) |
| `al21826.svg` | `starmath/res/al21826.svg` | Math symbol (alignment) |
| `ar_right.svg` | `starmath/res/ar_right.svg` | Right arrow symbol |
| `at21701.svg` | `starmath/res/at21701.svg` | Math symbol |
| `at21702.svg` | `starmath/res/at21702.svg` | Math symbol |
| `at21703.svg` | `starmath/res/at21703.svg` | Math symbol |
| `at21704.svg` | `starmath/res/at21704.svg` | Math symbol |
| `at21705.svg` | `starmath/res/at21705.svg` | Math symbol |
| `at21706.svg` | `starmath/res/at21706.svg` | Math symbol |
| `at21707.svg` | `starmath/res/at21707.svg` | Math symbol |
| `at21708.svg` | `starmath/res/at21708.svg` | Math symbol |
| `at21709.svg` | `starmath/res/at21709.svg` | Math symbol |
| `at21710.svg` | `starmath/res/at21710.svg` | Math symbol |

> **Note:** `starmath/` contains **202 SVG files** total, mostly mathematical symbols with numeric names. The remaining folders (`vcl/`, `sfx2/`, `svtools/`, `dbaccess/`, `desktop/`, `formula/`, `fpicker/`, `framework/`, `help/`, `reportdesign/`, `wizards/`, `xmlsecurity/`, `extensions/`) contain smaller numbers of icons (2–164 files each) that follow the same naming convention. You can find the exact description of any icon by searching for its `.uno:` command name in the LibreOffice source code `.xcu` files as described above.
