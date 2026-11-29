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

Each `.uno:` command is defined in `.xcu` files in the LibreOffice source repository (for example, `CalcCommands.xcu`, `WriterCommands.xcu`), where you can find the menu text (`Label`) and the exact menu location. Source: https://github.com/LibreOffice/core/tree/master/officecfg/registry/data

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

## How to find the exact description of any icon

If you need to know what a specific icon is for and where it appears in the LibreOffice menu:

1. **Identify the command**: The SVG file name (without the `lc_` or `sc_` prefix) is the suffix of the `.uno:<name>` command. For example, `lc_bold.svg` → `.uno:Bold`.

2. **Search in the LibreOffice source repository**: The `.xcu` files define the Label (visible name) and location of each command. You can browse them at: https://github.com/LibreOffice/core/tree/master/officecfg/registry/data

   The main command files are:
   - `CalcCommands.xcu` – Calc commands (spreadsheet)
   - `WriterCommands.xcu` / `SwCommands.xcu` – Writer commands (word processor)
   - `DrawImpressCommands.xcu` – Draw and Impress commands
   - `GenericCommands.xcu` – generic commands for the whole suite
   - `MathCommands.xcu` – Math commands (formulas)
   - `ChartCommands.xcu` – chart commands
   - `DbCommands.xcu` – Base commands (database)

3. **Search for the pattern**: In any `.xcu` file, search for `<node oor:name=".uno:<name>"` to find the command definition, including its `Label` (menu text) and `TooltipLabel` (tooltip text).
4. **Example**:
   Search for `.uno:Bold` in the LibreOffice source repository at https://github.com/LibreOffice/core/tree/master/officecfg/registry/data to find its menu label and location.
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

Files in `res/` use cryptic numeric names (such as `fu21516`, `mi22016`, `op21416`) that correspond to LibreOffice internal resources. For these, browse https://github.com/LibreOffice/core/tree/master/icon-themes to find more details, as there is no direct mapping from file name to `.uno:` command.

---

## Icons of Other Application Folders

Each application-specific folder contains icons for that particular LibreOffice module:

### sc/ – Calc (Spreadsheet) – 113 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `calculator_red.svg` | `sc/res/calculator_red.svg` | Calculator function | Calc → Tools → Calculator |
| `icon-set-bars-empty.svg` | `sc/res/icon-set-bars-empty.svg` | Empty bar indicator set | Calc → Format → Conditional Formatting → Data Bars |
| `icon-set-bars-full.svg` | `sc/res/icon-set-bars-full.svg` | Full bar indicator set | Calc → Format → Conditional Formatting → Data Bars |
| `icon-set-bars-half.svg` | `sc/res/icon-set-bars-half.svg` | Half bar indicator set | Calc → Format → Conditional Formatting → Data Bars |
| `icon-set-bars-one-quarter.svg` | `sc/res/icon-set-bars-one-quarter.svg` | One-quarter bar indicator set | Calc → Format → Conditional Formatting → Data Bars |
| `icon-set-bars-three-quarters.svg` | `sc/res/icon-set-bars-three-quarters.svg` | Three-quarter bar indicator set | Calc → Format → Conditional Formatting → Data Bars |
| `icon-set-circles1-gray.svg` | `sc/res/icon-set-circles1-gray.svg` | Gray circle indicator set 1 | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-circles1-green.svg` | `sc/res/icon-set-circles1-green.svg` | Green circle indicator set 1 | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-circles1-red.svg` | `sc/res/icon-set-circles1-red.svg` | Red circle indicator set 1 | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-circles1-yellow.svg` | `sc/res/icon-set-circles1-yellow.svg` | Yellow circle indicator set 1 | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-circles2-dark-gray.svg` | `sc/res/icon-set-circles2-dark-gray.svg` | Dark gray circle indicator set 2 | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-circles2-dark-red.svg` | `sc/res/icon-set-circles2-dark-red.svg` | Dark red circle indicator set 2 | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-circles2-light-gray.svg` | `sc/res/icon-set-circles2-light-gray.svg` | Light gray circle indicator set 2 | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-circles2-light-red.svg` | `sc/res/icon-set-circles2-light-red.svg` | Light red circle indicator set 2 | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-circles2-dark-gray.svg` | `sc/res/icon-set-circles2-dark-gray.svg` | Dark gray circle indicator set 2 |
| `icon-set-circles2-dark-red.svg` | `sc/res/icon-set-circles2-dark-red.svg` | Dark red circle indicator set 2 |
| `icon-set-circles2-light-gray.svg` | `sc/res/icon-set-circles2-light-gray.svg` | Light gray circle indicator set 2 |
| `icon-set-circles2-light-red.svg` | `sc/res/icon-set-circles2-light-red.svg` | Light red circle indicator set 2 |
| `icon-set-colorarrows-down.svg` | `sc/res/icon-set-colorarrows-down.svg` | Color arrow pointing down | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-colorarrows-same.svg` | `sc/res/icon-set-colorarrows-same.svg` | Color arrow same level | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-colorarrows-slightly-down.svg` | `sc/res/icon-set-colorarrows-slightly-down.svg` | Color arrow slightly down | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-colorarrows-slightly-up.svg` | `sc/res/icon-set-colorarrows-slightly-up.svg` | Color arrow slightly up | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-colorarrows-up.svg` | `sc/res/icon-set-colorarrows-up.svg` | Color arrow pointing up | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-flags-green.svg` | `sc/res/icon-set-flags-green.svg` | Green flag indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-flags-red.svg` | `sc/res/icon-set-flags-red.svg` | Red flag indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-flags-yellow.svg` | `sc/res/icon-set-flags-yellow.svg` | Yellow flag indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-grayarrows-down.svg` | `sc/res/icon-set-grayarrows-down.svg` | Gray arrow pointing down | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-grayarrows-same.svg` | `sc/res/icon-set-grayarrows-same.svg` | Gray arrow same level | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-grayarrows-slightly-down.svg` | `sc/res/icon-set-grayarrows-slightly-down.svg` | Gray arrow slightly down | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-grayarrows-slightly-up.svg` | `sc/res/icon-set-grayarrows-slightly-up.svg` | Gray arrow slightly up | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-grayarrows-up.svg` | `sc/res/icon-set-grayarrows-up.svg` | Gray arrow pointing up | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-negative-red-smilie.svg` | `sc/res/icon-set-negative-red-smilie.svg` | Negative red smiley indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-negative-yellow-smilie.svg` | `sc/res/icon-set-negative-yellow-smilie.svg` | Negative yellow smiley indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-neutral-yellow-smilie.svg` | `sc/res/icon-set-neutral-yellow-smilie.svg` | Neutral yellow smiley indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-pies-empty.svg` | `sc/res/icon-set-pies-empty.svg` | Empty pie chart indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-pies-full.svg` | `sc/res/icon-set-pies-full.svg` | Full pie chart indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-pies-half.svg` | `sc/res/icon-set-pies-half.svg` | Half pie chart indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-pies-one-quarter.svg` | `sc/res/icon-set-pies-one-quarter.svg` | One-quarter pie chart indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-pies-three-quarters.svg` | `sc/res/icon-set-pies-three-quarters.svg` | Three-quarter pie chart indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-positive-green-smilie.svg` | `sc/res/icon-set-positive-green-smilie.svg` | Positive green smiley indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-positive-yellow-smilie.svg` | `sc/res/icon-set-positive-yellow-smilie.svg` | Positive yellow smiley indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-shapes-circle.svg` | `sc/res/icon-set-shapes-circle.svg` | Circle shape indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-shapes-diamond.svg` | `sc/res/icon-set-shapes-diamond.svg` | Diamond shape indicator | Calc → Format → Conditional Formatting → Icon Sets |
| `icon-set-shapes-triangle.svg` | `sc/res/icon-set-shapes-triangle.svg` | Triangle shape indicator | Calc → Format → Conditional Formatting → Icon Sets |

### sw/ – Writer (Word Processor) – 95 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `doublepage_a.svg` | `sw/res/doublepage_a.svg` | Double page view | Writer → View → Page Layout → Two Pages |
| `doublepage.svg` | `sw/res/doublepage.svg` | Double page layout | Writer → View → Page Layout → Two Pages |
| `emptypage_a.svg` | `sw/res/emptypage_a.svg` | Empty page view | Writer → Insert → Page Break / View → Page Layout |
| `emptypage.svg` | `sw/res/emptypage.svg` | Empty page layout | Writer → Insert → Page Break / View → Page Layout |
| `envhc_l.svg` | `sw/res/envhc_l.svg` | Horizontal envelope (large) | Writer → Insert → Envelope |
| `envhc_u.svg` | `sw/res/envhc_u.svg` | Horizontal envelope (unfolded) | Writer → Insert → Envelope |
| `envhl_l.svg` | `sw/res/envhl_l.svg` | Horizontal envelope left (large) | Writer → Insert → Envelope |
| `envhl_u.svg` | `sw/res/envhl_u.svg` | Horizontal envelope left (unfolded) | Writer → Insert → Envelope |
| `envhr_l.svg` | `sw/res/envhr_l.svg` | Horizontal envelope right (large) | Writer → Insert → Envelope |
| `envhr_u.svg` | `sw/res/envhr_u.svg` | Horizontal envelope right (unfolded) | Writer → Insert → Envelope |
| `envvc_l.svg` | `sw/res/envvc_l.svg` | Vertical envelope (large) | Writer → Insert → Envelope |
| `envvc_u.svg` | `sw/res/envvc_u.svg` | Vertical envelope (unfolded) | Writer → Insert → Envelope |
| `envvl_l.svg` | `sw/res/envvl_l.svg` | Vertical envelope left (large) | Writer → Insert → Envelope |
| `envvl_u.svg` | `sw/res/envvl_u.svg` | Vertical envelope left (unfolded) | Writer → Insert → Envelope |
| `envvr_l.svg` | `sw/res/envvr_l.svg` | Vertical envelope right (large) | Writer → Insert → Envelope |
| `envvr_u.svg` | `sw/res/envvr_u.svg` | Vertical envelope right (unfolded) | Writer → Insert → Envelope |
| `image-example.svg` | `sw/res/image-example.svg` | Image example | Writer → Insert → Image |
| `nc20000.svg` | `sw/res/nc20000.svg` | Navigator container | Writer → View → Navigator |
| `page-shadow-mask.svg` | `sw/res/page-shadow-mask.svg` | Page shadow mask | Writer → Format → Page → Shadow |
| `re01.svg` | `sw/res/re01.svg` | Redline insertion | Writer → Edit → Track Changes → Insert |
| `re02.svg` | `sw/res/re02.svg` | Redline deletion | Writer → Edit → Track Changes → Delete |
| `re03.svg` | `sw/res/re03.svg` | Redline format change | Writer → Edit → Track Changes → Format |
| `re04.svg` | `sw/res/re04.svg` | Redline table change | Writer → Edit → Track Changes → Table |
| `redline_deleted.svg` | `sw/res/redline_deleted.svg` | Redline deleted text | Writer → Edit → Track Changes |
| `redline_fmtcollset.svg` | `sw/res/redline_fmtcollset.svg` | Redline format collection set | Writer → Edit → Track Changes |
| `redline_formatted.svg` | `sw/res/redline_formatted.svg` | Redline formatted text | Writer → Edit → Track Changes |
| `redline_inserted.svg` | `sw/res/redline_inserted.svg` | Redline inserted text | Writer → Edit → Track Changes |
| `redline_tablechg.svg` | `sw/res/redline_tablechg.svg` | Redline table change | Writer → Edit → Track Changes |
| `sc20171.svg` | `sw/res/sc20171.svg` | Style category icon | Writer → Format → Styles |
| `sc20172.svg` | `sw/res/sc20172.svg` | Style category icon | Writer → Format → Styles |
| `sc20173.svg` | `sw/res/sc20173.svg` | Style category icon | Writer → Format → Styles |
| `sc20174.svg` | `sw/res/sc20174.svg` | Style category icon | Writer → Format → Styles |
| `sc20234.svg` | `sw/res/sc20234.svg` | Style category icon | Writer → Format → Styles |
| `sc20236.svg` | `sw/res/sc20236.svg` | Style category icon | Writer → Format → Styles |
| `sc20244.svg` | `sw/res/sc20244.svg` | Style category icon | Writer → Format → Styles |
| `sc20245.svg` | `sw/res/sc20245.svg` | Style category icon | Writer → Format → Styles |
| `sc20246.svg` | `sw/res/sc20246.svg` | Style category icon | Writer → Format → Styles |
| `sc20248.svg` | `sw/res/sc20248.svg` | Style category icon | Writer → Format → Styles |
| `sf01.svg` | `sw/res/sf01.svg` | Style icon 1 | Writer → Format → Styles |
| `sf03.svg` | `sw/res/sf03.svg` | Style icon 3 | Writer → Format → Styles |

### sd/ – Draw / Impress (Drawing and Presentation) – 226 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `chart.svg` | `sd/res/chart.svg` | Chart object | Draw/Impress → Insert → Chart |
| `click_16.svg` | `sd/res/click_16.svg` | Click effect | Draw/Impress → Slide Show → Custom Animation → Click |
| `del1bmp.svg` | `sd/res/del1bmp.svg` | Delete bitmap | Draw/Impress → Edit → Delete → Bitmap |
| `delall.svg` | `sd/res/delall.svg` | Delete all | Draw/Impress → Edit → Delete All |
| `docclose.svg` | `sd/res/docclose.svg` | Close document | Draw/Impress → File → Close |
| `docopen.svg` | `sd/res/docopen.svg` | Open document | Draw/Impress → File → Open |
| `doctext.svg` | `sd/res/doctext.svg` | Text document | Draw/Impress → Insert → Text Box |
| `effect_16.svg` | `sd/res/effect_16.svg` | Effect | Draw/Impress → Slide Show → Custom Animation → Effects |
| `effectfade_16.svg` | `sd/res/effectfade_16.svg` | Fade effect | Draw/Impress → Slide Show → Custom Animation → Fade |
| `effectole_16.svg` | `sd/res/effectole_16.svg` | OLE effect | Draw/Impress → Slide Show → Custom Animation → OLE |
| `effectpath_16.svg` | `sd/res/effectpath_16.svg` | Path effect | Draw/Impress → Slide Show → Custom Animation → Path |
| `effectshape_16.svg` | `sd/res/effectshape_16.svg` | Shape effect | Draw/Impress → Slide Show → Custom Animation → Shape |
| `fade_effect_indicator.svg` | `sd/res/fade_effect_indicator.svg` | Fade effect indicator | Draw/Impress → Slide Show → Slide Transition → Fade |
| `foilh01.svg` | `sd/res/foilh01.svg` | Slide layout H01 | Draw/Impress → Slide → Slide Layout → H01 |
| `foilh02.svg` | `sd/res/foilh02.svg` | Slide layout H02 | Draw/Impress → Slide → Slide Layout → H02 |
| `foilh03.svg` | `sd/res/foilh03.svg` | Slide layout H03 | Draw/Impress → Slide → Slide Layout → H03 |
| `foilh04.svg` | `sd/res/foilh04.svg` | Slide layout H04 | Draw/Impress → Slide → Slide Layout → H04 |
| `foilh06.svg` | `sd/res/foilh06.svg` | Slide layout H06 | Draw/Impress → Slide → Slide Layout → H06 |
| `foilh09.svg` | `sd/res/foilh09.svg` | Slide layout H09 | Draw/Impress → Slide → Slide Layout → H09 |
| `foiln01.svg` | `sd/res/foiln01.svg` | Slide layout N01 | Draw/Impress → Slide → Slide Layout → N01 |
| `foilnone.svg` | `sd/res/foilnone.svg` | Slide layout None | Draw/Impress → Slide → Slide Layout → None |
| `get1obj.svg` | `sd/res/get1obj.svg` | Get one object | Draw/Impress → Edit → Select Object |
| `getallob.svg` | `sd/res/getallob.svg` | Get all objects | Draw/Impress → Edit → Select All Objects |
| `graphic.svg` | `sd/res/graphic.svg` | Graphic object | Draw/Impress → Insert → Graphic |
| `hlplhorz.svg` | `sd/res/hlplhorz.svg` | Horizontal guide | Draw/Impress → View → Guides → Horizontal |
| `hlplvert.svg` | `sd/res/hlplvert.svg` | Vertical guide | Draw/Impress → View → Guides → Vertical |
| `hlppoint.svg` | `sd/res/hlppoint.svg` | Point guide | Draw/Impress → View → Guides → Point |
| `image.svg` | `sd/res/image.svg` | Image object | Draw/Impress → Insert → Image |
| `layout_empty.svg` | `sd/res/layout_empty.svg` | Empty layout | Draw/Impress → Slide → Master Slide → Empty |
| `layout_head01.svg` | `sd/res/layout_head01.svg` | Heading layout 01 | Draw/Impress → Slide → Master Slide → Heading 01 |
| `transition-box.svg` | `sd/cmd/transition-box.svg` | Box slide transition | Draw/Impress → Slide → Slide Transition → Box |
| `transition-checkerboard.svg` | `sd/cmd/transition-checkerboard.svg` | Checkerboard slide transition | Draw/Impress → Slide → Slide Transition → Checkerboard |
| `transition-comb.svg` | `sd/cmd/transition-comb.svg` | Comb slide transition | Draw/Impress → Slide → Slide Transition → Comb |
| `transition-cover.svg` | `sd/cmd/transition-cover.svg` | Cover slide transition | Draw/Impress → Slide → Slide Transition → Cover |
| `transition-cube-turning.svg` | `sd/cmd/transition-cube-turning.svg` | Cube turning slide transition | Draw/Impress → Slide → Slide Transition → Cube Turning |
| `transition-cut.svg` | `sd/cmd/transition-cut.svg` | Cut slide transition | Draw/Impress → Slide → Slide Transition → Cut |
| `transition-diagonal-squares.svg` | `sd/cmd/transition-diagonal-squares.svg` | Diagonal squares slide transition | Draw/Impress → Slide → Slide Transition → Diagonal Squares |
| `transition-dissolve.svg` | `sd/cmd/transition-dissolve.svg` | Dissolve slide transition | Draw/Impress → Slide → Slide Transition → Dissolve |
| `transition-fade.svg` | `sd/cmd/transition-fade.svg` | Fade slide transition | Draw/Impress → Slide → Slide Transition → Fade |
| `transition-fall.svg` | `sd/cmd/transition-fall.svg` | Fall slide transition | Draw/Impress → Slide → Slide Transition → Fall |
| `transition-finedissolve.svg` | `sd/cmd/transition-finedissolve.svg` | Fine dissolve slide transition | Draw/Impress → Slide → Slide Transition → Fine Dissolve |
| `transition-glitter.svg` | `sd/cmd/transition-glitter.svg` | Glitter slide transition | Draw/Impress → Slide → Slide Transition → Glitter |
| `transition-honeycomb.svg` | `sd/cmd/transition-honeycomb.svg` | Honeycomb slide transition | Draw/Impress → Slide → Slide Transition → Honeycomb |
| `transition-iris.svg` | `sd/cmd/transition-iris.svg` | Iris slide transition | Draw/Impress → Slide → Slide Transition → Iris |
| `transition-newsflash.svg` | `sd/cmd/transition-newsflash.svg` | Newsflash slide transition | Draw/Impress → Slide → Slide Transition → Newsflash |
| `transition-none.svg` | `sd/cmd/transition-none.svg` | No slide transition | Draw/Impress → Slide → Slide Transition → None |
| `transition-push.svg` | `sd/cmd/transition-push.svg` | Push slide transition | Draw/Impress → Slide → Slide Transition → Push |
| `transition-random-bars.svg` | `sd/cmd/transition-random-bars.svg` | Random bars slide transition | Draw/Impress → Slide → Slide Transition → Random Bars |
| `transition-random.svg` | `sd/cmd/transition-random.svg` | Random slide transition | Draw/Impress → Slide → Slide Transition → Random |
| `transition-revolving-circles.svg` | `sd/cmd/transition-revolving-circles.svg` | Revolving circles slide transition | Draw/Impress → Slide → Slide Transition → Revolving Circles |
| `transition-ripple.svg` | `sd/cmd/transition-ripple.svg` | Ripple slide transition | Draw/Impress → Slide → Slide Transition → Ripple |
| `transition-rochade.svg` | `sd/cmd/transition-rochade.svg` | Rochade slide transition | Draw/Impress → Slide → Slide Transition → Rochade |
| `transition-shape.svg` | `sd/cmd/transition-shape.svg` | Shape slide transition | Draw/Impress → Slide → Slide Transition → Shape |
| `transition-split.svg` | `sd/cmd/transition-split.svg` | Split slide transition | Draw/Impress → Slide → Slide Transition → Split |
| `transition-static.svg` | `sd/cmd/transition-static.svg` | Static slide transition | Draw/Impress → Slide → Slide Transition → Static |
| `transition-tile-flip.svg` | `sd/cmd/transition-tile-flip.svg` | Tile flip slide transition | Draw/Impress → Slide → Slide Transition → Tile Flip |
| `transition-turn-around.svg` | `sd/cmd/transition-turn-around.svg` | Turn around slide transition | Draw/Impress → Slide → Slide Transition → Turn Around |
| `transition-turn-down.svg` | `sd/cmd/transition-turn-down.svg` | Turn down slide transition | Draw/Impress → Slide → Slide Transition → Turn Down |
| `transition-turning-helix.svg` | `sd/cmd/transition-turning-helix.svg` | Turning helix slide transition | Draw/Impress → Slide → Slide Transition → Turning Helix |
| `transition-uncover.svg` | `sd/cmd/transition-uncover.svg` | Uncover slide transition | Draw/Impress → Slide → Slide Transition → Uncover |
| `transition-venetian-blinds-3d.svg` | `sd/cmd/transition-venetian-blinds-3d.svg` | Venetian blinds 3D slide transition | Draw/Impress → Slide → Slide Transition → Venetian Blinds 3D |
| `transition-venetian-blinds.svg` | `sd/cmd/transition-venetian-blinds.svg` | Venetian blinds slide transition | Draw/Impress → Slide → Slide Transition → Venetian Blinds |
| `transition-vortex.svg` | `sd/cmd/transition-vortex.svg` | Vortex slide transition | Draw/Impress → Slide → Slide Transition → Vortex |
| `transition-wedge.svg` | `sd/cmd/transition-wedge.svg` | Wedge slide transition | Draw/Impress → Slide → Slide Transition → Wedge |
| `transition-wheel.svg` | `sd/cmd/transition-wheel.svg` | Wheel slide transition | Draw/Impress → Slide → Slide Transition → Wheel |
| `transition-wipe.svg` | `sd/cmd/transition-wipe.svg` | Wipe slide transition | Draw/Impress → Slide → Slide Transition → Wipe |

### svx/ – Shared Drawing Module – 350 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `3dgeo.svg` | `svx/res/3dgeo.svg` | 3D geometry object | Draw/Impress → Insert → Shape → 3D |
| `a11y_check_issues_found.svg` | `svx/res/a11y_check_issues_found.svg` | Accessibility issues found | Tools → Accessibility Check |
| `a11y_check_issues_not_found.svg` | `svx/res/a11y_check_issues_not_found.svg` | Accessibility issues not found | Tools → Accessibility Check |
| `adding-selection.svg` | `svx/res/adding-selection.svg` | Adding to selection | Draw → Edit → Select → Add to Selection |
| `blend3d.svg` | `svx/res/blend3d.svg` | 3D blend | Draw → Format → Object → 3D Effects |
| `block-selection.svg` | `svx/res/block-selection.svg` | Block selection | Draw → Edit → Select → Block Selection |
| `border_cell_all_32.svg` | `svx/res/border_cell_all_32.svg` | Border all cells | Table → Format → Borders → All |
| `border_cell_diag_32.svg` | `svx/res/border_cell_diag_32.svg` | Border diagonal cells | Table → Format → Borders → Diagonal |
| `border_cell_l_32.svg` | `svx/res/border_cell_l_32.svg` | Border left cell | Table → Format → Borders → Left |
| `border_cell_lr_32.svg` | `svx/res/border_cell_lr_32.svg` | Border left-right cell | Table → Format → Borders → Left-Right |
| `border_cell_none_32.svg` | `svx/res/border_cell_none_32.svg` | Border none cell | Table → Format → Borders → None |
| `border_cell_tb_32.svg` | `svx/res/border_cell_tb_32.svg` | Border top-bottom cell | Table → Format → Borders → Top-Bottom |
| `brightlit_16.svg` | `svx/res/brightlit_16.svg` | Bright lit | Draw → Format → Fill → Bright |
| `cd02.svg` | `svx/res/cd02.svg` | CD icon | Insert → Object → CD |
| `cropmarkers.svg` | `svx/res/cropmarkers.svg` | Crop markers | Draw → Format → Picture → Crop Markers |
| `dimlit_16.svg` | `svx/res/dimlit_16.svg` | Dim lit | Draw → Format → Fill → Dim |
| `directioneast_22.svg` | `svx/res/directioneast_22.svg` | Direction east | Draw → Format → Position → East |
| `directionnorth_22.svg` | `svx/res/directionnorth_22.svg` | Direction north | Draw → Format → Position → North |
| `directionnortheast_22.svg` | `svx/res/directionnortheast_22.svg` | Direction northeast | Draw → Format → Position → Northeast |
| `directionnorthwest_22.svg` | `svx/res/directionnorthwest_22.svg` | Direction northwest | Draw → Format → Position → Northwest |
| `directionsouth_22.svg` | `svx/res/directionsouth_22.svg` | Direction south | Draw → Format → Position → South |
| `directionsoutheast_22.svg` | `svx/res/directionsoutheast_22.svg` | Direction southeast | Draw → Format → Position → Southeast |
| `directionsouthwest_22.svg` | `svx/res/directionsouthwest_22.svg` | Direction southwest | Draw → Format → Position → Southwest |
| `directionstraight_22.svg` | `svx/res/directionstraight_22.svg` | Direction straight | Draw → Format → Position → Straight |
| `directionwest_22.svg` | `svx/res/directionwest_22.svg` | Direction west | Draw → Format → Position → West |
| `doc_modified_feedback.svg` | `svx/res/doc_modified_feedback.svg` | Document modified feedback | Status Bar → Document Modified |
| `doc_modified_no.svg` | `svx/res/doc_modified_no.svg` | Document not modified | Status Bar → Document Modified |
| `doc_modified_yes.svg` | `svx/res/doc_modified_yes.svg` | Document modified | Status Bar → Document Modified |
| `doublesi.svg` | `svx/res/doublesi.svg` | Double spacing | Format → Paragraph → Line Spacing → Double |
| `extending-selection.svg` | `svx/res/extending-selection.svg` | Extending selection | Edit → Select → Extend Selection |

### chart2/ – Charts – 138 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `areas3d_52x60.svg` | `chart2/res/areas3d_52x60.svg` | 3D area chart | Insert → Chart → Area → 3D |
| `areas_52x60.svg` | `chart2/res/areas_52x60.svg` | Area chart | Insert → Chart → Area |
| `areasfull3d_52x60.svg` | `chart2/res/areasfull3d_52x60.svg` | 3D full area chart | Insert → Chart → Area → Full → 3D |
| `areasfull_52x60.svg` | `chart2/res/areasfull_52x60.svg` | Full area chart | Insert → Chart → Area → Full |
| `areaspiled3d_52x60.svg` | `chart2/res/areaspiled3d_52x60.svg` | 3D piled area chart | Insert → Chart → Area → Piled → 3D |
| `areaspiled_52x60.svg` | `chart2/res/areaspiled_52x60.svg` | Piled area chart | Insert → Chart → Area → Piled |
| `bar3d_52x60.svg` | `chart2/res/bar3d_52x60.svg` | 3D bar chart | Insert → Chart → Bar → 3D |
| `bar3ddeep_52x60.svg` | `chart2/res/bar3ddeep_52x60.svg` | 3D deep bar chart | Insert → Chart → Bar → Deep → 3D |
| `bar_52x60.svg` | `chart2/res/bar_52x60.svg` | Bar chart | Insert → Chart → Bar |
| `barofpie_52x60.svg` | `chart2/res/barofpie_52x60.svg` | Bar of pie chart | Insert → Chart → Bar of Pie |
| `barpercent3d_52x60.svg` | `chart2/res/barpercent3d_52x60.svg` | 3D percent bar chart | Insert → Chart → Bar → Percent → 3D |
| `barpercent_52x60.svg` | `chart2/res/barpercent_52x60.svg` | Percent bar chart | Insert → Chart → Bar → Percent |
| `barstack3d_52x60.svg` | `chart2/res/barstack3d_52x60.svg` | 3D stacked bar chart | Insert → Chart → Bar → Stacked → 3D |
| `barstack_52x60.svg` | `chart2/res/barstack_52x60.svg` | Stacked bar chart | Insert → Chart → Bar → Stacked |
| `bubble_52x60.svg` | `chart2/res/bubble_52x60.svg` | Bubble chart | Insert → Chart → Bubble |
| `columnline_52x60.svg` | `chart2/res/columnline_52x60.svg` | Column line chart | Insert → Chart → Column Line |
| `columnpercent3d_52x60.svg` | `chart2/res/columnpercent3d_52x60.svg` | 3D percent column chart | Insert → Chart → Column → Percent → 3D |
| `columnpercent_52x60.svg` | `chart2/res/columnpercent_52x60.svg` | Percent column chart | Insert → Chart → Column → Percent |
| `columns3d_52x60.svg` | `chart2/res/columns3d_52x60.svg` | 3D columns chart | Insert → Chart → Columns → 3D |
| `columns3ddeep_52x60.svg` | `chart2/res/columns3ddeep_52x60.svg` | 3D deep columns chart | Insert → Chart → Columns → Deep → 3D |
| `columns_52x60.svg` | `chart2/res/columns_52x60.svg` | Columns chart | Insert → Chart → Columns |
| `columnstack3d_52x60.svg` | `chart2/res/columnstack3d_52x60.svg` | 3D stacked columns chart | Insert → Chart → Columns → Stacked → 3D |
| `columnstack_52x60.svg` | `chart2/res/columnstack_52x60.svg` | Stacked columns chart | Insert → Chart → Columns → Stacked |
| `columnstackline_52x60.svg` | `chart2/res/columnstackline_52x60.svg` | Stacked column line chart | Insert → Chart → Columns → Stacked Line |
| `cone_52x60.svg` | `chart2/res/cone_52x60.svg` | Cone chart | Insert → Chart → Cone |
| `conedeep_52x60.svg` | `chart2/res/conedeep_52x60.svg` | Deep cone chart | Insert → Chart → Cone → Deep |
| `conehori_52x60.svg` | `chart2/res/conehori_52x60.svg` | Horizontal cone chart | Insert → Chart → Cone → Horizontal |
| `conehorideep_52x60.svg` | `chart2/res/conehorideep_52x60.svg` | Deep horizontal cone chart | Insert → Chart → Cone → Horizontal → Deep |
| `conehoripercent_52x60.svg` | `chart2/res/conehoripercent_52x60.svg` | Horizontal percent cone chart | Insert → Chart → Cone → Horizontal → Percent |
| `conehoristack_52x60.svg` | `chart2/res/conehoristack_52x60.svg` | Horizontal stacked cone chart | Insert → Chart → Cone → Horizontal → Stacked |

### starmath/ – Math (Formula Editor) – 202 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `al21801.svg` | `starmath/res/al21801.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Left |
| `al21802.svg` | `starmath/res/al21802.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Center |
| `al21803.svg` | `starmath/res/al21803.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Right |
| `al21804.svg` | `starmath/res/al21804.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Top |
| `al21805.svg` | `starmath/res/al21805.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Bottom |
| `al21806.svg` | `starmath/res/al21806.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Centered |
| `al21808.svg` | `starmath/res/al21808.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Decimal |
| `al21809.svg` | `starmath/res/al21809.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Character |
| `al21810.svg` | `starmath/res/al21810.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Word |
| `al21811.svg` | `starmath/res/al21811.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Justify |
| `al21812.svg` | `starmath/res/al21812.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Distributed |
| `al21813.svg` | `starmath/res/al21813.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Justify All |
| `al21814.svg` | `starmath/res/al21814.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Block |
| `al21821.svg` | `starmath/res/al21821.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Baseline |
| `al21822.svg` | `starmath/res/al21822.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Superscript |
| `al21823.svg` | `starmath/res/al21823.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Subscript |
| `al21824.svg` | `starmath/res/al21824.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Superscript Left |
| `al21825.svg` | `starmath/res/al21825.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Subscript Left |
| `al21826.svg` | `starmath/res/al21826.svg` | Math symbol (alignment) | Insert → Object → Formula → Alignment → Center Line |
| `ar_right.svg` | `starmath/res/ar_right.svg` | Right arrow symbol | Insert → Object → Formula → Operators → Right Arrow |
| `at21701.svg` | `starmath/res/at21701.svg` | Math symbol | Insert → Object → Formula → Operators → Plus |
| `at21702.svg` | `starmath/res/at21702.svg` | Math symbol | Insert → Object → Formula → Operators → Minus |
| `at21703.svg` | `starmath/res/at21703.svg` | Math symbol | Insert → Object → Formula → Operators → Multiplication |
| `at21704.svg` | `starmath/res/at21704.svg` | Math symbol | Insert → Object → Formula → Operators → Division |
| `at21705.svg` | `starmath/res/at21705.svg` | Math symbol | Insert → Object → Formula → Operators → Plus-Minus |
| `at21706.svg` | `starmath/res/at21706.svg` | Math symbol | Insert → Object → Formula → Operators → Minus-Plus |
| `at21707.svg` | `starmath/res/at21707.svg` | Math symbol | Insert → Object → Formula → Operators → Dot |
| `at21708.svg` | `starmath/res/at21708.svg` | Math symbol | Insert → Object → Formula → Operators → Circle Dot |
| `at21709.svg` | `starmath/res/at21709.svg` | Math symbol | Insert → Object → Formula → Operators → Circle Plus |
| `at21710.svg` | `starmath/res/at21710.svg` | Math symbol | Insert → Object → Formula → Operators → Circle Minus |

### vcl/ – Visual Component Layer – 164 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `autoscroll_e.svg` | `vcl/res/autoscroll_e.svg` | Auto-scroll east | View → Scroll → East |
| `autoscroll_ne.svg` | `vcl/res/autoscroll_ne.svg` | Auto-scroll north-east | View → Scroll → North-East |
| `autoscroll_ns.svg` | `vcl/res/autoscroll_ns.svg` | Auto-scroll north-south | View → Scroll → North-South |
| `autoscroll_n.svg` | `vcl/res/autoscroll_n.svg` | Auto-scroll north | View → Scroll → North |
| `autoscroll_nswe.svg` | `vcl/res/autoscroll_nswe.svg` | Auto-scroll all directions | View → Scroll → All Directions |
| `autoscroll_nw.svg` | `vcl/res/autoscroll_nw.svg` | Auto-scroll north-west | View → Scroll → North-West |
| `autoscroll_se.svg` | `vcl/res/autoscroll_se.svg` | Auto-scroll south-east | View → Scroll → South-East |
| `autoscroll_s.svg` | `vcl/res/autoscroll_s.svg` | Auto-scroll south | View → Scroll → South |
| `autoscroll_sw.svg` | `vcl/res/autoscroll_sw.svg` | Auto-scroll south-west | View → Scroll → South-West |
| `autoscroll_we.svg` | `vcl/res/autoscroll_we.svg` | Auto-scroll west-east | View → Scroll → West-East |
| `autoscroll_w.svg` | `vcl/res/autoscroll_w.svg` | Auto-scroll west | View → Scroll → West |
| `chain_not_allowed.svg` | `vcl/res/chain_not_allowed.svg` | Chain not allowed | Draw → Format → Object → Chain → Not Allowed |
| `chain.svg` | `vcl/res/chain.svg` | Chain link | Draw → Format → Object → Chain |
| `chart.svg` | `vcl/res/chart.svg` | Chart | Insert → Chart |
| `check1.svg` | `vcl/res/check1.svg` | Check mark 1 | Format → Bullets and Numbering → Check Mark 1 |
| `check2.svg` | `vcl/res/check2.svg` | Check mark 2 | Format → Bullets and Numbering → Check Mark 2 |
| `check3.svg` | `vcl/res/check3.svg` | Check mark 3 | Format → Bullets and Numbering → Check Mark 3 |
| `check4.svg` | `vcl/res/check4.svg` | Check mark 4 | Format → Bullets and Numbering → Check Mark 4 |
| `check5.svg` | `vcl/res/check5.svg` | Check mark 5 | Format → Bullets and Numbering → Check Mark 5 |
| `check6.svg` | `vcl/res/check6.svg` | Check mark 6 | Format → Bullets and Numbering → Check Mark 6 |
| `check7.svg` | `vcl/res/check7.svg` | Check mark 7 | Format → Bullets and Numbering → Check Mark 7 |
| `check8.svg` | `vcl/res/check8.svg` | Check mark 8 | Format → Bullets and Numbering → Check Mark 8 |
| `check9.svg` | `vcl/res/check9.svg` | Check mark 9 | Format → Bullets and Numbering → Check Mark 9 |
| `checkmono1.svg` | `vcl/res/checkmono1.svg` | Check mark monochrome 1 | Format → Bullets and Numbering → Check Mark Mono 1 |
| `checkmono2.svg` | `vcl/res/checkmono2.svg` | Check mark monochrome 2 | Format → Bullets and Numbering → Check Mark Mono 2 |
| `checkmono3.svg` | `vcl/res/checkmono3.svg` | Check mark monochrome 3 | Format → Bullets and Numbering → Check Mark Mono 3 |
| `checkmono4.svg` | `vcl/res/checkmono4.svg` | Check mark monochrome 4 | Format → Bullets and Numbering → Check Mark Mono 4 |
| `checkmono5.svg` | `vcl/res/checkmono5.svg` | Check mark monochrome 5 | Format → Bullets and Numbering → Check Mark Mono 5 |
| `checkmono6.svg` | `vcl/res/checkmono6.svg` | Check mark monochrome 6 | Format → Bullets and Numbering → Check Mark Mono 6 |
| `checkmono7.svg` | `vcl/res/checkmono7.svg` | Check mark monochrome 7 | Format → Bullets and Numbering → Check Mark Mono 7 |
| `checkmono8.svg` | `vcl/res/checkmono8.svg` | Check mark monochrome 8 | Format → Bullets and Numbering → Check Mark Mono 8 |
| `checkmono9.svg` | `vcl/res/checkmono9.svg` | Check mark monochrome 9 | Format → Bullets and Numbering → Check Mark Mono 9 |
| `closedoc.svg` | `vcl/res/closedoc.svg` | Close document | File → Close |
| `collate.svg` | `vcl/res/collate.svg` | Collate | File → Print → Collate |
| `copy_data_link.svg` | `vcl/res/copy_data_link.svg` | Copy data link | Edit → Copy → Data Link |
| `copy_data.svg` | `vcl/res/copy_data.svg` | Copy data | Edit → Copy → Data |
| `copy_file_link.svg` | `vcl/res/copy_file_link.svg` | Copy file link | Edit → Copy → File Link |
| `copy_files.svg` | `vcl/res/copy_files.svg` | Copy files | Edit → Copy → Files |
| `copy_file.svg` | `vcl/res/copy_file.svg` | Copy file | Edit → Copy → File |
| `crook.svg` | `vcl/res/crook.svg` | Crook tool | Draw → Tools → Crook |
| `crop.svg` | `vcl/res/crop.svg` | Crop | Draw → Format → Picture → Crop |
| `detective.svg` | `vcl/res/detective.svg` | Detective | Tools → Detective |
| `draw_arc.svg` | `vcl/res/draw_arc.svg` | Draw arc | Draw → Insert → Arc |
| `draw_bezier.svg` | `vcl/res/draw_bezier.svg` | Draw Bézier curve | Draw → Insert → Bézier Curve |
| `draw_caption.svg` | `vcl/res/draw_caption.svg` | Draw caption | Draw → Insert → Caption |
| `draw_circle_cut.svg` | `vcl/res/draw_circle_cut.svg` | Draw circle cut | Draw → Insert → Circle Cut |
| `draw_connect.svg` | `vcl/res/draw_connect.svg` | Draw connector | Draw → Insert → Connector |
| `draw_ellipse.svg` | `vcl/res/draw_ellipse.svg` | Draw ellipse | Draw → Insert → Ellipse |
| `draw_freehand.svg` | `vcl/res/draw_freehand.svg` | Draw freehand | Draw → Insert → Freehand |
| `draw_line.svg` | `vcl/res/draw_line.svg` | Draw line | Draw → Insert → Line |
| `draw_pie.svg` | `vcl/res/draw_pie.svg` | Draw pie | Draw → Insert → Pie |
| `draw_polygon.svg` | `vcl/res/draw_polygon.svg` | Draw polygon | Draw → Insert → Polygon |
| `draw_rect.svg` | `vcl/res/draw_rect.svg` | Draw rectangle | Draw → Insert → Rectangle |
| `draw_text.svg` | `vcl/res/draw_text.svg` | Draw text | Draw → Insert → Text |
| `errorbox.svg` | `vcl/res/errorbox.svg` | Error box | Tools → Error |
| `error.svg` | `vcl/res/error.svg` | Error | Tools → Error |
| `fatcross.svg` | `vcl/res/fatcross.svg` | Fat cross | Draw → Insert → Fat Cross |
| `fill.svg` | `vcl/res/fill.svg` | Fill | Format → Fill |
| `help.svg` | `vcl/res/help.svg` | Help | F1 / Help |
| `hide_whitespace.svg` | `vcl/res/hide_whitespace.svg` | Hide whitespace | View → Whitespace → Hide |
| `h_shear.svg` | `vcl/res/h_shear.svg` | Horizontal shear | Draw → Format → Object → Shear → Horizontal |
| `infobox.svg` | `vcl/res/infobox.svg` | Info box | Tools → Info |
| `information.svg` | `vcl/res/information.svg` | Information | Tools → Information |
| `link_data.svg` | `vcl/res/link_data.svg` | Link data | Edit → Link → Data |
| `link_file.svg` | `vcl/res/link_file.svg` | Link file | Edit → Link → File |
| `magnify.svg` | `vcl/res/magnify.svg` | Magnify | View → Zoom → Magnify |
| `MergeEmptyHidden.svg` | `vcl/res/MergeEmptyHidden.svg` | Merge empty hidden | Table → Merge → Empty Hidden |
| `MergeFirstCell.svg` | `vcl/res/MergeFirstCell.svg` | Merge first cell | Table → Merge → First Cell |
| `MergeKeepHidden.svg` | `vcl/res/MergeKeepHidden.svg` | Merge keep hidden | Table → Merge → Keep Hidden |
| `mirror.svg` | `vcl/res/mirror.svg` | Mirror | Draw → Format → Object → Mirror |
| `move_bezier_weight.svg` | `vcl/res/move_bezier_weight.svg` | Move Bézier weight | Draw → Format → Object → Bézier Weight |
| `move_data_link.svg` | `vcl/res/move_data_link.svg` | Move data link | Edit → Move → Data Link |
| `move_data.svg` | `vcl/res/move_data.svg` | Move data | Edit → Move → Data |
| `move_file_link.svg` | `vcl/res/move_file_link.svg` | Move file link | Edit → Move → File Link |
| `move_files.svg` | `vcl/res/move_files.svg` | Move files | Edit → Move → Files |
| `move_file.svg` | `vcl/res/move_file.svg` | Move file | Edit → Move → File |
| `move_point.svg` | `vcl/res/move_point.svg` | Move point | Draw → Edit → Move Point |
| `ncollate.svg` | `vcl/res/ncollate.svg` | No collate | File → Print → No Collate |
| `nesize.svg` | `vcl/res/nesize.svg` | Resize north-east | View → Resize → North-East |
| `neswsize.svg` | `vcl/res/neswsize.svg` | Resize north-east-south-west | View → Resize → North-East-South-West |
| `not_allowed.svg` | `vcl/res/not_allowed.svg` | Not allowed | Tools → Not Allowed |
| `null.svg` | `vcl/res/null.svg` | Null | Tools → Null |
| `nwsesize.svg` | `vcl/res/nwsesize.svg` | Resize north-west-south-east | View → Resize → North-West-South-East |
| `nwsize.svg` | `vcl/res/nwsize.svg` | Resize north-west | View → Resize → North-West |
| `pen.svg` | `vcl/res/pen.svg` | Pen | Draw → Insert → Pen |
| `pin.svg` | `vcl/res/pin.svg` | Pin | Draw → Format → Object → Pin |
| `pivot_column.svg` | `vcl/res/pivot_column.svg` | Pivot column | Data → Pivot Table → Column |
| `pivot_delete.svg` | `vcl/res/pivot_delete.svg` | Pivot delete | Data → Pivot Table → Delete |
| `pivot_field.svg` | `vcl/res/pivot_field.svg` | Pivot field | Data → Pivot Table → Field |
| `pivot_row.svg` | `vcl/res/pivot_row.svg` | Pivot row | Data → Pivot Table → Row |
| `querybox.svg` | `vcl/res/querybox.svg` | Query box | Tools → Query |
| `radio1.svg` | `vcl/res/radio1.svg` | Radio button 1 | Form → Radio Button → 1 |
| `radio2.svg` | `vcl/res/radio2.svg` | Radio button 2 | Form → Radio Button → 2 |
| `radio3.svg` | `vcl/res/radio3.svg` | Radio button 3 | Form → Radio Button → 3 |
| `radio4.svg` | `vcl/res/radio4.svg` | Radio button 4 | Form → Radio Button → 4 |
| `radio5.svg` | `vcl/res/radio5.svg` | Radio button 5 | Form → Radio Button → 5 |
| `radio6.svg` | `vcl/res/radio6.svg` | Radio button 6 | Form → Radio Button → 6 |
| `radiomono1.svg` | `vcl/res/radiomono1.svg` | Radio button monochrome 1 | Form → Radio Button → Mono 1 |
| `radiomono2.svg` | `vcl/res/radiomono2.svg` | Radio button monochrome 2 | Form → Radio Button → Mono 2 |
| `radiomono3.svg` | `vcl/res/radiomono3.svg` | Radio button monochrome 3 | Form → Radio Button → Mono 3 |
| `radiomono4.svg` | `vcl/res/radiomono4.svg` | Radio button monochrome 4 | Form → Radio Button → Mono 4 |
| `radiomono5.svg` | `vcl/res/radiomono5.svg` | Radio button monochrome 5 | Form → Radio Button → Mono 5 |
| `radiomono6.svg` | `vcl/res/radiomono6.svg` | Radio button monochrome 6 | Form → Radio Button → Mono 6 |
| `rotate.svg` | `vcl/res/rotate.svg` | Rotate | Draw → Format → Object → Rotate |
| `scrbmp.svg` | `vcl/res/scrbmp.svg` | Screen bitmap | Draw → Insert → Screen Bitmap |
| `scrmsk.svg` | `vcl/res/scrmsk.svg` | Screen mask | Draw → Insert → Screen Mask |
| `scrollh.svg` | `vcl/res/scrollh.svg` | Scroll horizontal | View → Scroll → Horizontal |
| `scrollvh.svg` | `vcl/res/scrollvh.svg` | Scroll vertical-horizontal | View → Scroll → Vertical-Horizontal |
| `scrollv.svg` | `vcl/res/scrollv.svg` | Scroll vertical | View → Scroll → Vertical |
| `sesize.svg` | `vcl/res/sesize.svg` | Resize south-east | View → Resize → South-East |
| `show_whitespace.svg` | `vcl/res/show_whitespace.svg` | Show whitespace | View → Whitespace → Show |
| `spinner-16-01.svg` | `vcl/res/spinner-16-01.svg` | Spinner 16px frame 1 | View → Spinner → 16px → Frame 1 |
| `spinner-16-02.svg` | `vcl/res/spinner-16-02.svg` | Spinner 16px frame 2 | View → Spinner → 16px → Frame 2 |
| `spinner-16-03.svg` | `vcl/res/spinner-16-03.svg` | Spinner 16px frame 3 | View → Spinner → 16px → Frame 3 |
| `spinner-16-04.svg` | `vcl/res/spinner-16-04.svg` | Spinner 16px frame 4 | View → Spinner → 16px → Frame 4 |
| `spinner-16-05.svg` | `vcl/res/spinner-16-05.svg` | Spinner 16px frame 5 | View → Spinner → 16px → Frame 5 |
| `spinner-16-06.svg` | `vcl/res/spinner-16-06.svg` | Spinner 16px frame 6 | View → Spinner → 16px → Frame 6 |
| `spinner-32-01.svg` | `vcl/res/spinner-32-01.svg` | Spinner 32px frame 1 | View → Spinner → 32px → Frame 1 |
| `spinner-32-02.svg` | `vcl/res/spinner-32-02.svg` | Spinner 32px frame 2 | View → Spinner → 32px → Frame 2 |
| `spinner-32-03.svg` | `vcl/res/spinner-32-03.svg` | Spinner 32px frame 3 | View → Spinner → 32px → Frame 3 |
| `spinner-32-04.svg` | `vcl/res/spinner-32-04.svg` | Spinner 32px frame 4 | View → Spinner → 32px → Frame 4 |
| `spinner-32-05.svg` | `vcl/res/spinner-32-05.svg` | Spinner 32px frame 5 | View → Spinner → 32px → Frame 5 |
| `spinner-32-06.svg` | `vcl/res/spinner-32-06.svg` | Spinner 32px frame 6 | View → Spinner → 32px → Frame 6 |
| `spinner-32-07.svg` | `vcl/res/spinner-32-07.svg` | Spinner 32px frame 7 | View → Spinner → 32px → Frame 7 |
| `spinner-32-08.svg` | `vcl/res/spinner-32-08.svg` | Spinner 32px frame 8 | View → Spinner → 32px → Frame 8 |
| `spinner-32-09.svg` | `vcl/res/spinner-32-09.svg` | Spinner 32px frame 9 | View → Spinner → 32px → Frame 9 |
| `spinner-32-10.svg` | `vcl/res/spinner-32-10.svg` | Spinner 32px frame 10 | View → Spinner → 32px → Frame 10 |
| `spinner-32-11.svg` | `vcl/res/spinner-32-11.svg` | Spinner 32px frame 11 | View → Spinner → 32px → Frame 11 |
| `spinner-32-12.svg` | `vcl/res/spinner-32-12.svg` | Spinner 32px frame 12 | View → Spinner → 32px → Frame 12 |
| `spinner-64-01.svg` | `vcl/res/spinner-64-01.svg` | Spinner 64px frame 1 | View → Spinner → 64px → Frame 1 |
| `spinner-64-02.svg` | `vcl/res/spinner-64-02.svg` | Spinner 64px frame 2 | View → Spinner → 64px → Frame 2 |
| `spinner-64-03.svg` | `vcl/res/spinner-64-03.svg` | Spinner 64px frame 3 | View → Spinner → 64px → Frame 3 |
| `spinner-64-04.svg` | `vcl/res/spinner-64-04.svg` | Spinner 64px frame 4 | View → Spinner → 64px → Frame 4 |
| `spinner-64-05.svg` | `vcl/res/spinner-64-05.svg` | Spinner 64px frame 5 | View → Spinner → 64px → Frame 5 |
| `spinner-64-06.svg` | `vcl/res/spinner-64-06.svg` | Spinner 64px frame 6 | View → Spinner → 64px → Frame 6 |
| `spinner-64-07.svg` | `vcl/res/spinner-64-07.svg` | Spinner 64px frame 7 | View → Spinner → 64px → Frame 7 |
| `spinner-64-08.svg` | `vcl/res/spinner-64-08.svg` | Spinner 64px frame 8 | View → Spinner → 64px → Frame 8 |
| `spinner-64-09.svg` | `vcl/res/spinner-64-09.svg` | Spinner 64px frame 9 | View → Spinner → 64px → Frame 9 |
| `spinner-64-10.svg` | `vcl/res/spinner-64-10.svg` | Spinner 64px frame 10 | View → Spinner → 64px → Frame 10 |
| `spinner-64-11.svg` | `vcl/res/spinner-64-11.svg` | Spinner 64px frame 11 | View → Spinner → 64px → Frame 11 |
| `spinner-64-12.svg` | `vcl/res/spinner-64-12.svg` | Spinner 64px frame 12 | View → Spinner → 64px → Frame 12 |
| `splharw.svg` | `vcl/res/splharw.svg` | Split horizontal arrow | Draw → Format → Line → Split Horizontal Arrow |
| `splhpin.svg` | `vcl/res/splhpin.svg` | Split horizontal pin | Draw → Format → Line → Split Horizontal Pin |
| `splvarw.svg` | `vcl/res/splvarw.svg` | Split vertical arrow | Draw → Format → Line → Split Vertical Arrow |
| `splvpin.svg` | `vcl/res/splvpin.svg` | Split vertical pin | Draw → Format → Line → Split Vertical Pin |
| `successbox.svg` | `vcl/res/successbox.svg` | Success box | Tools → Success |
| `swsize.svg` | `vcl/res/swsize.svg` | Resize south-west | View → Resize → South-West |
| `tab_select_e.svg` | `vcl/res/tab_select_e.svg` | Tab select east | View → Tabs → Select East |
| `tab_select_se.svg` | `vcl/res/tab_select_se.svg` | Tab select south-east | View → Tabs → Select South-East |
| `tab_select_s.svg` | `vcl/res/tab_select_s.svg` | Tab select south | View → Tabs → Select South |
| `tab_select_sw.svg` | `vcl/res/tab_select_sw.svg` | Tab select south-west | View → Tabs → Select South-West |
| `tab_select_w.svg` | `vcl/res/tab_select_w.svg` | Tab select west | View → Tabs → Select West |
| `text_vertical.svg` | `vcl/res/text_vertical.svg` | Text vertical | Format → Text → Vertical |
| `v_shear.svg` | `vcl/res/v_shear.svg` | Vertical shear | Draw → Format → Object → Shear → Vertical |
| `wait.svg` | `vcl/res/wait.svg` | Wait cursor | Status Bar → Wait |
| `warningbox.svg` | `vcl/res/warningbox.svg` | Warning box | Tools → Warning |
| `warning.svg` | `vcl/res/warning.svg` | Warning | Tools → Warning |
| `wheelh.svg` | `vcl/res/wheelh.svg` | Wheel horizontal | View → Scroll → Wheel Horizontal |
| `wheelvh.svg` | `vcl/res/wheelvh.svg` | Wheel vertical-horizontal | View → Scroll → Wheel Vertical-Horizontal |
| `wheelv.svg` | `vcl/res/wheelv.svg` | Wheel vertical | View → Scroll → Wheel Vertical |
| `window_nesize.svg` | `vcl/res/window_nesize.svg` | Window resize north-east | Window → Resize → North-East |
| `window_nwsize.svg` | `vcl/res/window_nwsize.svg` | Window resize north-west | Window → Resize → North-West |
| `window_sesize.svg` | `vcl/res/window_sesize.svg` | Window resize south-east | Window → Resize → South-East |
| `window_swsize.svg` | `vcl/res/window_swsize.svg` | Window resize south-west | Window → Resize → South-West |

### sfx2/ – Application Framework – 22 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `128x128_calc_doc-p.svg` | `sfx2/res/128x128_calc_doc-p.svg` | Calc document icon 128×128 | File → New → Calc Document |
| `128x128_draw_doc-p.svg` | `sfx2/res/128x128_draw_doc-p.svg` | Draw document icon 128×128 | File → New → Draw Document |
| `128x128_impress_doc-p.svg` | `sfx2/res/128x128_impress_doc-p.svg` | Impress document icon 128×128 | File → New → Impress Document |
| `128x128_math_doc-p.svg` | `sfx2/res/128x128_math_doc-p.svg` | Math document icon 128×128 | File → New → Math Document |
| `128x128_writer_doc-p.svg` | `sfx2/res/128x128_writer_doc-p.svg` | Writer document icon 128×128 | File → New → Writer Document |
| `actiontemplates017.svg` | `sfx2/res/actiontemplates017.svg` | Action template 017 | Tools → Action Templates |
| `actionview029.svg` | `sfx2/res/actionview029.svg` | Action view 029 | Tools → Action View |
| `chevron.svg` | `sfx2/res/chevron.svg` | Chevron | Format → Border → Chevron |
| `grip.svg` | `sfx2/res/grip.svg` | Grip handle | Format → Object → Grip |
| `hlpbookclosed.svg` | `sfx2/res/hlpbookclosed.svg` | Help book closed | Help → Book → Closed |
| `hlpbookopen.svg` | `sfx2/res/hlpbookopen.svg` | Help book open | Help → Book → Open |
| `indexoff_big.svg` | `sfx2/res/indexoff_big.svg` | Index off big | Insert → Index → Off → Big |
| `indexoff_small.svg` | `sfx2/res/indexoff_small.svg` | Index off small | Insert → Index → Off → Small |
| `indexon_big.svg` | `sfx2/res/indexon_big.svg` | Index on big | Insert → Index → On → Big |
| `indexon_small.svg` | `sfx2/res/indexon_small.svg` | Index on small | Insert → Index → On → Small |
| `menu.svg` | `sfx2/res/menu.svg` | Menu | Insert → Menu |
| `placeholder.svg` | `sfx2/res/placeholder.svg` | Placeholder | Insert → Placeholder |
| `signet.svg` | `sfx2/res/signet.svg` | Signet | Format → Signet |
| `vendor01.svg` | `sfx2/res/vendor01.svg` | Vendor 01 | Tools → Vendor |

### svtools/ – Shared Tools – 22 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `closer.svg` | `svtools/res/closer.svg` | Closer | File → Close |
| `ed01.svg` | `svtools/res/ed01.svg` | Editor icon 01 | Format → Editor → 01 |
| `ed02.svg` | `svtools/res/ed02.svg` | Editor icon 02 | Format → Editor → 02 |
| `ed03.svg` | `svtools/res/ed03.svg` | Editor icon 03 | Format → Editor → 03 |
| `ed04.svg` | `svtools/res/ed04.svg` | Editor icon 04 | Format → Editor → 04 |
| `ed05.svg` | `svtools/res/ed05.svg` | Editor icon 05 | Format → Editor → 05 |
| `ed07.svg` | `svtools/res/ed07.svg` | Editor icon 07 | Format → Editor → 07 |
| `ed08.svg` | `svtools/res/ed08.svg` | Editor icon 08 | Format → Editor → 08 |
| `ed09.svg` | `svtools/res/ed09.svg` | Editor icon 09 | Format → Editor → 09 |
| `folder.svg` | `svtools/res/folder.svg` | Folder | File → Open → Folder |
| `info_large.svg` | `svtools/res/info_large.svg` | Info large | Tools → Info → Large |
| `info_small.svg` | `svtools/res/info_small.svg` | Info small | Tools → Info → Small |
| `list_add.svg` | `svtools/res/list_add.svg` | List add | Format → List → Add |
| `preview_large.svg` | `svtools/res/preview_large.svg` | Preview large | File → Print Preview → Large |
| `preview_small.svg` | `svtools/res/preview_small.svg` | Preview small | File → Print Preview → Small |
| `prnfont.svg` | `svtools/res/prnfont.svg` | Print font | Format → Print Font |
| `samples.svg` | `svtools/res/samples.svg` | Samples | Format → Samples |
| `scalfont.svg` | `svtools/res/scalfont.svg` | Scale font | Format → Font → Scale |
| `triangle_down.svg` | `svtools/res/triangle_down.svg` | Triangle down | Insert → Shape → Triangle Down |
| `triangle_right.svg` | `svtools/res/triangle_right.svg` | Triangle right | Insert → Shape → Triangle Right |
| `up_large.svg` | `svtools/res/up_large.svg` | Up large | Format → Align → Up → Large |
| `up_small.svg` | `svtools/res/up_small.svg` | Up small | Format → Align → Up → Small |

### dbaccess/ – Base Database – 8 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `exwarning.svg` | `dbaccess/res/exwarning.svg` | External warning | Tools → External Data → Warning |
| `jo02.svg` | `dbaccess/res/jo02.svg` | Join icon | Insert → Table → Join |
| `lc039.svg` | `dbaccess/res/lc039.svg` | Large command 039 | Insert → Form → Command 039 |
| `lc040.svg` | `dbaccess/res/lc040.svg` | Large command 040 | Insert → Form → Command 040 |
| `linked_text_table.svg` | `dbaccess/res/linked_text_table.svg` | Linked text table | Insert → Table → Linked Text |
| `pkey.svg` | `dbaccess/res/pkey.svg` | Primary key | Table → Primary Key |
| `sc039.svg` | `dbaccess/res/sc039.svg` | Small command 039 | Insert → Form → Command 039 |
| `sc040.svg` | `dbaccess/res/sc040.svg` | Small command 040 | Insert → Form → Command 040 |

### desktop/ – Desktop Environment – 2 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `caution_12.svg` | `desktop/res/caution_12.svg` | Caution icon 12×12 | Tools → Caution → 12×12 |
| `shared_16.svg` | `desktop/res/shared_16.svg` | Shared icon 16×16 | File → Shared → 16×16 |

### formula/ – Formula Editor – 2 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `refinp1.svg` | `formula/res/refinp1.svg` | Reference input 1 | Insert → Object → Formula → Reference Input 1 |
| `refinp2.svg` | `formula/res/refinp2.svg` | Reference input 2 | Insert → Object → Formula → Reference Input 2 |

### fpicker/ – File Picker – 1 SVG file

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `fp015.svg` | `fpicker/res/fp015.svg` | File picker icon 015 | File → Open → File Picker |

### framework/ – Application Framework – 3 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `folder_32.svg` | `framework/res/folder_32.svg` | Folder 32×32 | File → Open → Folder |
| `recent-documents.svg` | `framework/res/recent-documents.svg` | Recent documents | File → Recent Documents |
| `remote-documents.svg` | `framework/res/remote-documents.svg` | Remote documents | File → Remote Documents |

### help/ – Help System – 6 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `note_small.svg` | `help/note_small.svg` | Note small | Help → Note → Small |
| `note.svg` | `help/note.svg` | Note | Help → Note |
| `tip_small.svg` | `help/tip_small.svg` | Tip small | Help → Tip → Small |
| `tip.svg` | `help/tip.svg` | Tip | Help → Tip |
| `warning_small.svg` | `help/warning_small.svg` | Warning small | Help → Warning → Small |
| `warning.svg` | `help/warning.svg` | Warning | Help → Warning |

### reportdesign/ – Report Designer – 8 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `sx10454.svg` | `reportdesign/res/sx10454.svg` | Report design icon sx10454 | Insert → Report → sx10454 |
| `sx10928.svg` | `reportdesign/res/sx10928.svg` | Report design icon sx10928 | Insert → Report → sx10928 |
| `sx10929.svg` | `reportdesign/res/sx10929.svg` | Report design icon sx10929 | Insert → Report → sx10929 |
| `sx12452.svg` | `reportdesign/res/sx12452.svg` | Report design icon sx12452 | Insert → Report → sx12452 |
| `sx12453.svg` | `reportdesign/res/sx12453.svg` | Report design icon sx12453 | Insert → Report → sx12453 |
| `sx12466.svg` | `reportdesign/res/sx12466.svg` | Report design icon sx12466 | Insert → Report → sx12466 |
| `sx12468.svg` | `reportdesign/res/sx12468.svg` | Report design icon sx12468 | Insert → Report → sx12468 |
| `sx12603.svg` | `reportdesign/res/sx12603.svg` | Report design icon sx12603 | Insert → Report → sx12603 |

### wizards/ – Setup Wizards – 6 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `formarrangefree_42.svg` | `wizards/res/formarrangefree_42.svg` | Form arrange free 42×42 | Insert → Form → Arrange → Free |
| `formarrangelistside_42.svg` | `wizards/res/formarrangelistside_42.svg` | Form arrange list side 42×42 | Insert → Form → Arrange → List Side |
| `formarrangelisttop_42.svg` | `wizards/res/formarrangelisttop_42.svg` | Form arrange list top 42×42 | Insert → Form → Arrange → List Top |
| `formarrangetable_42.svg` | `wizards/res/formarrangetable_42.svg` | Form arrange table 42×42 | Insert → Form → Arrange → Table |
| `landscape_32.svg` | `wizards/res/landscape_32.svg` | Landscape orientation 32×32 | Format → Page → Landscape |
| `portrait_32.svg` | `wizards/res/portrait_32.svg` | Portrait orientation 32×32 | Format → Page → Portrait |

### xmlsecurity/ – XML Security – 5 SVG files

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `certificate_16.svg` | `xmlsecurity/res/certificate_16.svg` | Certificate 16×16 | Tools → XML Security → Certificate → 16×16 |
| `certificate_40x56.svg` | `xmlsecurity/res/certificate_40x56.svg` | Certificate 40×56 | Tools → XML Security → Certificate → 40×56 |
| `notcertificate_16.svg` | `xmlsecurity/res/notcertificate_16.svg` | Not certificate 16×16 | Tools → XML Security → Not Certificate → 16×16 |
| `notcertificate_40x56.svg` | `xmlsecurity/res/notcertificate_40x56.svg` | Not certificate 40×56 | Tools → XML Security → Not Certificate → 40×56 |
| `signet_11x16.svg` | `xmlsecurity/res/signet_11x16.svg` | Signet 11×16 | Tools → XML Security → Signet → 11×16 |

### extensions/ – Extensions – 1 SVG file + 2 folders

| File name | Path | Description | Typical Menu Location |
|-----------|------|-------------|-----------------------|
| `addresspilot.svg` | `extensions/res/addresspilot.svg` | Address pilot | Tools → Extensions → Address Pilot |
| `scanner.svg` | `extensions/scanner.svg` | Scanner | Tools → Extensions → Scanner |
| `update.svg` | `extensions/update.svg` | Update | Tools → Extensions → Update |

---

## Complete Icon Reference (All 4,883 Icons)

For the **complete list of all 4,883 SVG icons** with their file names, paths, `.uno:` commands, descriptions, and typical menu locations in LibreOffice, see:

**[ALL_ICONS_REFERENCE.md](./ALL_ICONS_REFERENCE.md)**

This file was generated directly from the LibreOffice source code available at https://github.com/LibreOffice/core/tree/master/icon-themes/colibre_svg/ and the `.xcu` command definition files at https://github.com/LibreOffice/core/tree/master/officecfg/registry/data/. It includes every icon with its associated `.uno:` command and menu location where available.

Icons in `res/` subfolders use cryptic numeric names (e.g., `fu21516.svg`, `mi22016.svg`) and are internal LibreOffice resources. For more details, browse https://github.com/LibreOffice/core/tree/master/icon-themes.
