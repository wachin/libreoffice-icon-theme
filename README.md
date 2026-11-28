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

## Íconos de cmd/ – Ejemplos detallados (comandos principales)

A continuación, una selección de los íconos de comando más utilizados en `colibre_svg/cmd/`:

| Nombre del archivo | Ruta | Comando .uno: | Descripción | Ubicación típica en el menú |
|--------------------|------|---------------|-------------|------------------------------|
| `lc_newdocument.svg` | `cmd/lc_newdocument.svg` | `.uno:NewDocument` | Nuevo documento | Archivo → Nuevo |
| `lc_opendocument.svg` | `cmd/lc_opendocument.svg` | `.uno:OpenDocument` | Abrir documento | Archivo → Abrir |
| `lc_savedocument.svg` | `cmd/lc_savedocument.svg` | `.uno:SaveDocument` | Guardar documento | Archivo → Guardar |
| `lc_saveasdocument.svg` | `cmd/lc_saveasdocument.svg` | `.uno:SaveAsDocument` | Guardar como | Archivo → Guardar como |
| `lc_closedoc.svg` | `cmd/lc_closedoc.svg` | `.uno:CloseDoc` | Cerrar documento | Archivo → Cerrar |
| `lc_print.svg` | `cmd/lc_print.svg` | `.uno:Print` | Imprimir | Archivo → Imprimir |
| `lc_printpreview.svg` | `cmd/lc_printpreview.svg` | `.uno:PrintPreview` | Vista previa de impresión | Archivo → Vista previa |
| `lc_exportaspdf.svg` | `cmd/lc_exportaspdf.svg` | `.uno:ExportAsPDF` | Exportar como PDF | Archivo → Exportar como PDF |
| `lc_undo.svg` | `cmd/lc_undo.svg` | `.uno:Undo` | Deshacer | Editar → Deshacer |
| `lc_redo.svg` | `cmd/lc_redo.svg` | `.uno:Redo` | Rehacer | Editar → Rehacer |
| `lc_cut.svg` | `cmd/lc_cut.svg` | `.uno:Cut` | Cortar | Editar → Cortar |
| `lc_copy.svg` | `cmd/lc_copy.svg` | `.uno:Copy` | Copiar | Editar → Copiar |
| `lc_paste.svg` | `cmd/lc_paste.svg` | `.uno:Paste` | Pegar | Editar → Pegar |
| `lc_bold.svg` | `cmd/lc_bold.svg` | `.uno:Bold` | Negrita | Formato → Carácter → Negrita |
| `lc_italic.svg` | `cmd/lc_italic.svg` | `.uno:Italic` | Cursiva | Formato → Carácter → Cursiva |
| `lc_underline.svg` | `cmd/lc_underline.svg` | `.uno:Underline` | Subrayado | Formato → Carácter → Subrayado |
| `lc_alignleft.svg` | `cmd/lc_alignleft.svg` | `.uno:AlignLeft` | Alinear izquierda | Formato → Párrafo → Alinear izquierda |
| `lc_aligncenter.svg` | `cmd/lc_aligncenter.svg` | `.uno:AlignCenter` | Alinear centro | Formato → Párrafo → Alinear centro |
| `lc_alignright.svg` | `cmd/lc_alignright.svg` | `.uno:AlignRight` | Alinear derecha | Formato → Párrafo → Alinear derecha |
| `lc_alignblock.svg` | `cmd/lc_alignblock.svg` | `.uno:AlignBlock` | Justificar | Formato → Párrafo → Justificar |
| `lc_backgroundcolor.svg` | `cmd/lc_backgroundcolor.svg` | `.uno:BackgroundColor` | Color de fondo | Formato → Carácter → Fondo |
| `lc_fontcolor.svg` | `cmd/lc_fontcolor.svg` | `.uno:FontColor` | Color de fuente | Formato → Carácter → Color |
| `lc_insertobject.svg` | `cmd/lc_insertobject.svg` | `.uno:InsertObject` | Insertar objeto | Insertar → Objeto |
| `lc_insertimage.svg` | `cmd/lc_insertimage.svg` | `.uno:InsertImage` | Insertar imagen | Insertar → Imagen |
| `lc_inserttable.svg` | `cmd/lc_inserttable.svg` | `.uno:InsertTable` | Insertar tabla | Tabla → Insertar tabla |
| `lc_insertchart.svg` | `cmd/lc_insertchart.svg` | `.uno:InsertChart` | Insertar gráfico | Insertar → Gráfico |
| `lc_findreplace.svg` | `cmd/lc_findreplace.svg` | `.uno:FindReplace` | Buscar y reemplazar | Editar → Buscar y reemplazar |
| `lc_spellingsdialog.svg` | `cmd/lc_spellingsdialog.svg` | `.uno:SpellingsDialog` | Ortografía | Herramientas → Ortografía |
| `lc_autosum.svg` | `cmd/lc_autosum.svg` | `.uno:AutoSum` | Suma automática | Datos → Suma automática |
| `lc_sortascending.svg` | `cmd/lc_sortascending.svg` | `.uno:SortAscending` | Ordenar ascendente | Datos → Ordenar → Ascendente |
| `lc_sortdescending.svg` | `cmd/lc_sortdescending.svg` | `.uno:SortDescending` | Ordenar descendente | Datos → Ordenar → Descendente |
| `lc_zoom.svg` | `cmd/lc_zoom.svg` | `.uno:Zoom` | Zoom | Ver → Zoom |
| `lc_styles.svg` | `cmd/lc_styles.svg` | `.uno:Styles` | Estilos | Formato → Estilos |
| `lc_navigator.svg` | `cmd/lc_navigator.svg` | `.uno:Navigator` | Navegador | Ver → Navegador |
| `lc_gallery.svg` | `cmd/lc_gallery.svg` | `.uno:Gallery` | Galería | Ver → Galería |
| `lc_macro.svg` | `cmd/lc_macro.svg` | `.uno:Macro` | Macro | Herramientas → Macros |
| `lc_trackedchanges.svg` | `cmd/lc_trackedchanges.svg` | `.uno:TrackedChanges` | Cambios registrados | Editar → Cambios registrados |
| `lc_accepttrackedchange.svg` | `cmd/lc_accepttrackedchange.svg` | `.uno:AcceptTrackedChange` | Aceptar cambio | Editar → Cambios registrados → Aceptar |
| `lc_rejecttrackedchange.svg` | `cmd/lc_rejecttrackedchange.svg` | `.uno:RejectTrackedChange` | Rechazar cambio | Editar → Cambios registrados → Rechazar |
| `lc_comment.svg` | `cmd/lc_comment.svg` | `.uno:Comment` | Comentario | Insertar → Comentario |
| `lc_footer.svg` | `cmd/lc_footer.svg` | `.uno:Footer` | Pie de página | Insertar → Pie de página |
| `lc_header.svg` | `cmd/lc_header.svg` | `.uno:Header` | Encabezado | Insertar → Encabezado |
| `lc_pagebreak.svg` | `cmd/lc_pagebreak.svg` | `.uno:PageBreak` | Salto de página | Insertar → Salto de página |
| `lc_columnbreak.svg` | `cmd/lc_columnbreak.svg` | `.uno:ColumnBreak` | Salto de columna | Insertar → Salto de columna |
| `lc_hyperlink.svg` | `cmd/lc_hyperlink.svg` | `.uno:Hyperlink` | Hipervínculo | Insertar → Hipervínculo |
| `lc_bookmark.svg` | `cmd/lc_bookmark.svg` | `.uno:Bookmark` | Marcador | Insertar → Marcador |
| `lc_field.svg` | `cmd/lc_field.svg` | `.uno:Field` | Campo | Insertar → Campo |
| `lc_equation.svg` | `cmd/lc_equation.svg` | `.uno:Equation` | Ecuación | Insertar → Objeto → Ecuación |
| `lc_symbol.svg` | `cmd/lc_symbol.svg` | `.uno:Symbol` | Símbolo | Insertar → Símbolo especial |
| `lc_autocorrectdlg.svg` | `cmd/lc_autocorrectdlg.svg` | `.uno:AutoCorrectDlg` | AutoCorrección | Herramientas → AutoCorrección |
| `lc_options.svg` | `cmd/lc_options.svg` | `.uno:Options` | Opciones | Herramientas → Opciones |
| `lc_customize.svg` | `cmd/lc_customize.svg` | `.uno:Customize` | Personalizar | Herramientas → Personalizar |
| `lc_about.svg` | `cmd/lc_about.svg` | `.uno:About` | Acerca de | Ayuda → Acerca de |
| `lc_help.svg` | `cmd/lc_help.svg` | `.uno:Help` | Ayuda | F1 / Ayuda |
| `lc_basicshapes.svg` | `cmd/lc_basicshapes.svg` | `.uno:BasicShapes` | Formas básicas | Dibujo → Formas básicas |
| `lc_arrowshapes.svg` | `cmd/lc_arrowshapes.svg` | `.uno:ArrowShapes` | Formas de flecha | Dibujo → Formas de flecha |
| `lc_arc.svg` | `cmd/lc_arc.svg` | `.uno:Arc` | Arco | Dibujo → Arco |
| `lc_line.svg` | `cmd/lc_line.svg` | `.uno:Line` | Línea | Dibujo → Línea |
| `lc_rectangle.svg` | `cmd/lc_rectangle.svg` | `.uno:Rectangle` | Rectángulo | Dibujo → Rectángulo |
| `lc_ellipse.svg` | `cmd/lc_ellipse.svg` | `.uno:Ellipse` | Elipse | Dibujo → Elipse |
| `lc_textbox.svg` | `cmd/lc_textbox.svg` | `.uno:TextBox` | Cuadro de texto | Insertar → Cuadro de texto |
| `lc_group.svg` | `cmd/lc_group.svg` | `.uno:Group` | Agrupar | Dibujo → Agrupar |
| `lc_ungroup.svg` | `cmd/lc_ungroup.svg` | `.uno:Ungroup` | Desagrupar | Dibujo → Desagrupar |
| `lc_combine.svg` | `cmd/lc_combine.svg` | `.uno:Combine` | Combinar | Dibujo → Combinar |
| `lc_split.svg` | `cmd/lc_split.svg` | `.uno:Split` | Dividir | Dibujo → Dividir |
| `lc_flip.svg` | `cmd/lc_flip.svg` | `.uno:Flip` | Voltear | Dibujo → Voltear |
| `lc_rotate.svg` | `cmd/lc_rotate.svg` | `.uno:Rotate` | Rotar | Dibujo → Rotar |
| `lc_shadow.svg` | `cmd/lc_shadow.svg` | `.uno:Shadow` | Sombra | Formato → Objeto → Sombra |
| `lc_transparency.svg` | `cmd/lc_transparency.svg` | `.uno:Transparency` | Transparencia | Formato → Objeto → Transparencia |
| `lc_borderdialog.svg` | `cmd/lc_borderdialog.svg` | `.uno:BorderDialog` | Bordes | Formato → Página → Bordes |
| `lc_pageformat.svg` | `cmd/lc_pageformat.svg` | `.uno:PageFormat` | Formato de página | Formato → Página |
| `lc_paragraphformat.svg` | `cmd/lc_paragraphformat.svg` | `.uno:ParagraphFormat` | Formato de párrafo | Formato → Párrafo |
| `lc_characterformat.svg` | `cmd/lc_characterformat.svg` | `.uno:CharacterFormat` | Formato de carácter | Formato → Carácter |
| `lc_defaultcharstyle.svg` | `cmd/lc_defaultcharstyle.svg` | `.uno:DefaultCharStyle` | Estilo de carácter predeterminado | Formato → Estilos → Carácter |
| `lc_defaultparagraphstyle.svg` | `cmd/lc_defaultparagraphstyle.svg` | `.uno:DefaultParagraphStyle` | Estilo de párrafo predeterminado | Formato → Estilos → Párrafo |
| `lc_tableformat.svg` | `cmd/lc_tableformat.svg` | `.uno:TableFormat` | Formato de tabla | Tabla → Formato de tabla |
| `lc_insertrow.svg` | `cmd/lc_insertrow.svg` | `.uno:InsertRow` | Insertar fila | Tabla → Insertar fila |
| `lc_insertcolumn.svg` | `cmd/lc_insertcolumn.svg` | `.uno:InsertColumn` | Insertar columna | Tabla → Insertar columna |
| `lc_deleterow.svg` | `cmd/lc_deleterow.svg` | `.uno:DeleteRow` | Eliminar fila | Tabla → Eliminar fila |
| `lc_deletecolumn.svg` | `cmd/lc_deletecolumn.svg` | `.uno:DeleteColumn` | Eliminar columna | Tabla → Eliminar columna |
| `lc_mergecells.svg` | `cmd/lc_mergecells.svg` | `.uno:MergeCells` | Combinar celdas | Tabla → Combinar celdas |
| `lc_splitcells.svg` | `cmd/lc_splitcells.svg` | `.uno:SplitCells` | Dividir celdas | Tabla → Dividir celdas |
| `lc_chart2.svg` | `cmd/lc_chart2.svg` | `.uno:Chart2` | Gráfico | Insertar → Gráfico |

> **Nota:** Esta tabla muestra una selección de los íconos más comunes. `cmd/` contiene **3,333 archivos SVG** en total. Para cualquier ícono no listado aquí, el nombre del archivo (sin `lc_` o `sc_`) es el nombre del comando `.uno:<name>` que puedes buscar en los archivos `.xcu` de LibreOffice.

## Cómo encontrar la descripción exacta de cualquier ícono en el código fuente

Si necesitas saber para qué sirve un ícono específico y dónde aparece en el menú de LibreOffice:

1. **Identifica el comando**: El nombre del archivo SVG (sin el prefijo `lc_` o `sc_`) es el sufijo del comando `.uno:<name>`. Por ejemplo, `lc_bold.svg` → `.uno:Bold`.

2. **Busca en `officecfg/registry/data/`**: Los archivos `.xcu` definen el Label (nombre visible) y la ubicación de cada comando. Los archivos principales son:
   - `CalcCommands.xcu` – comandos de Calc (hoja de cálculo)
   - `WriterCommands.xcu` / `SwCommands.xcu` – comandos de Writer (procesador de textos)
   - `DrawImpressCommands.xcu` – comandos de Draw e Impress
   - `GenericCommands.xcu` – comandos genéricos de toda la suite
   - `MathCommands.xcu` – comandos de Math (fórmulas)
   - `ChartCommands.xcu` – comandos de gráficos
   - `DbCommands.xcu` – comandos de Base (base de datos)

3. **Busca el patrón**: En cualquier archivo `.xcu`, busca `<node oor:name=".uno:<name>"` para encontrar la definición del comando, incluyendo su `Label` (texto del menú) y `TooltipLabel` (texto de ayuda).

4. **Ejemplo de búsqueda en la terminal**:
   ```bash
   grep -r ".uno:Bold" /home/wachin/Dev4/LibreOffice-Dev/core/officecfg/registry/data/
   ```

5. **Estructura de una definición típica**:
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

## Estructura de ejemplo dentro de una carpeta de aplicación

Cada carpeta de aplicación (como `sc/`, `sw/`, `sd/`) contiene típicamente una subcarpeta `res/` con recursos internos:

```
sc/
└── res/
    ├── fu21516.svg   (recurso de función de Calc)
    ├── mi22016.svg   (elemento de menú de Calc)
    ├── op21416.svg   (operación de Calc)
    ├── co21902.svg   (comando de Calc)
    └── ...
```

Los archivos en `res/` usan nombres numéricos crípticos (como `fu21516`, `mi22016`, `op21416`) que corresponden a recursos internos de LibreOffice. Para estos, la descripción exacta requiere revisar el código fuente C++ del módulo correspondiente, ya que no hay un mapeo directo de nombre de archivo a comando `.uno:`.
