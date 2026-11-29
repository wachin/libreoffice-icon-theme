# Mirroring Icon Set - PyQt6 Logic

This folder contains SVG icons for the **Mirroring / Flip** toolbar used in LibreOffice Draw for flipping images and shapes horizontally and vertically. The icons have been extracted and adapted for use in a PyQt6 image-shape editor (e.g., for **ksnip**).

## Icon Files

| File | LibreOffice UNO Command | PyQt6 Method | Description |
|------|------------------------|--------------|-------------|
| `mirror.svg` | `.uno:ObjectMirrorHorizontal` / `SID_MIRROR_HORIZONTAL` | `mirror_horizontal()` | Flip selected objects horizontally (mirror left-right). |
| `mirrorvert.svg` | `.uno:ObjectMirrorVertical` / `SID_MIRROR_VERTICAL` | `mirror_vertical()` | Flip selected objects vertically (mirror top-bottom). |

## Logic from LibreOffice Core

The mirroring/flip functionality in LibreOffice Draw works as follows:

- **Mirror Horizontal** (`.uno:ObjectMirrorHorizontal`, `SID_MIRROR_HORIZONTAL`): Flips the selected object(s) along the vertical axis (left becomes right). The object's width is preserved but its contents are mirrored horizontally.
- **Mirror Vertical** (`.uno:ObjectMirrorVertical`, `SID_MIRROR_VERTICAL`): Flips the selected object(s) along the horizontal axis (top becomes bottom). The object's height is preserved but its contents are mirrored vertically.

In LibreOffice core, these are defined in:
- `sc/inc/sc.hrc`: `SID_MIRROR_HORIZONTAL` and `SID_MIRROR_VERTICAL`
- Toolbar/menu XML files: `.uno:ObjectMirrorHorizontal` and `.uno:ObjectMirrorVertical`
- Strings: `STR_EditMirrorVert` ("Flip %1 vertical") and `STR_DragMethMirrorVert` ("Flip %1 vertical")

Both operations are applied to selected shapes/objects and support undo/redo through the drawing layer's undo framework.

## Where Each File Goes in the PyQt6 Interface

Load each SVG individually from this folder in your PyQt6 application:

```python
ICON_DIR = "/home/wachin/Dev4/LibreOffice-Dev/libreoffice-icon-theme/colibre_svg_personal/cmd/32/Mirroring"

# Example QIcon usage:
QIcon(f"{ICON_DIR}/mirror.svg")      # Mirror Horizontal button
QIcon(f"{ICON_DIR}/mirrorvert.svg")  # Mirror Vertical button
```

- Use `mirror.svg` for the "Flip Horizontal" toolbar button.
- Use `mirrorvert.svg` for the "Flip Vertical" toolbar button.

## PyQt6 Implementation

Below is the complete, self-contained PyQt6 logic adapted for ksnip's image shape editor.

### mirroring.py

Save this file next to your main window code:

```python
# mirroring.py
# Mirror / flip logic for image shapes,
# inspired by LibreOffice Draw's Mirror commands.
# Adapted for PyQt6 (ksnip image shape editor).

from __future__ import annotations

from dataclasses import dataclass
from typing import List, Optional

from PyQt6.QtCore import QObject, pyqtSignal, QPointF
from PyQt6.QtGui import QTransform


@dataclass
class ImageShape:
    """Represents an image shape in the editor canvas."""
    id: str
    # Bounding rectangle in scene coordinates: (x, y, width, height)
    x: float = 0.0
    y: float = 0.0
    width: float = 100.0
    height: float = 100.0
    # Horizontal and vertical mirror flags
    mirror_horizontal: bool = False
    mirror_vertical: bool = False
    name: str = ""


class MirroringOrganizer(QObject):
    """
    Manages horizontal and vertical mirroring of ImageShape objects.

    Signals:
        shape_mirrored: emitted after any mirror operation. Carries the shape id.
    """

    shape_mirrored = pyqtSignal(str)

    def __init__(self, shapes: List[ImageShape], parent: Optional[QObject] = None) -> None:
        super().__init__(parent)
        self._shapes: List[ImageShape] = shapes
        self._selected_ids: set[str] = set()

    # ------------------------------------------------------------------ #
    # Selection
    # ------------------------------------------------------------------ #
    def set_selection(self, shape_ids: List[str]) -> None:
        self._selected_ids = set(shape_ids)

    def selected_shapes(self) -> List[ImageShape]:
        return [s for s in self._shapes if s.id in self._selected_ids]

    def all_shapes(self) -> List[ImageShape]:
        return list(self._shapes)

    # ------------------------------------------------------------------ #
    # Mirror operations
    # ------------------------------------------------------------------ #
    def mirror_horizontal(self) -> None:
        """
        Mirror / Flip Horizontal (.uno:ObjectMirrorHorizontal).
        Icon: mirror.svg
        Flips selected shapes left-to-right.
        """
        for s in self.selected_shapes():
            s.mirror_horizontal = not s.mirror_horizontal
            # Adjust position so the shape flips around its center
            cx = s.x + s.width / 2.0
            s.x = 2.0 * cx - s.x - s.width
            self.shape_mirrored.emit(s.id)

    def mirror_vertical(self) -> None:
        """
        Mirror / Flip Vertical (.uno:ObjectMirrorVertical).
        Icon: mirrorvert.svg
        Flips selected shapes top-to-bottom.
        """
        for s in self.selected_shapes():
            s.mirror_vertical = not s.mirror_vertical
            # Adjust position so the shape flips around its center
            cy = s.y + s.height / 2.0
            s.y = 2.0 * cy - s.y - s.height
            self.shape_mirrored.emit(s.id)

    def apply_transform(self, shape: ImageShape) -> QTransform:
        """
        Return a QTransform that applies the shape's current mirror state.
        Use this when painting/rendering the shape on the canvas.
        """
        transform = QTransform()
        transform.translate(shape.x + shape.width / 2.0, shape.y + shape.height / 2.0)
        if shape.mirror_horizontal:
            transform.scale(-1.0, 1.0)
        if shape.mirror_vertical:
            transform.scale(1.0, -1.0)
        transform.translate(-(shape.x + shape.width / 2.0), -(shape.y + shape.height / 2.0))
        return transform

    # ------------------------------------------------------------------ #
    # Button enabled state
    # ------------------------------------------------------------------ #
    def can_mirror(self) -> bool:
        return len(self.selected_shapes()) > 0
```

### Example usage in your PyQt6 main window

```python
# main_window.py (fragment)
import sys
from PyQt6.QtWidgets import (
    QApplication, QMainWindow, QToolBar, QToolButton
)
from PyQt6.QtGui import QIcon
from PyQt6.QtCore import QSize, Qt
from mirroring import MirroringOrganizer, ImageShape


class KsnipShapeEditor(QMainWindow):
    def __init__(self):
        super().__init__()
        # Absolute path to your Mirroring icon folder
        self.ICON_DIR = "/home/wachin/Dev4/LibreOffice-Dev/libreoffice-icon-theme/colibre_svg_personal/cmd/32/Mirroring"

        # Example image shapes on the canvas
        self.shapes = [
            ImageShape(id="img1", x=50, y=50, width=120, height=80, name="Image 1"),
            ImageShape(id="img2", x=200, y=100, width=100, height=100, name="Image 2"),
        ]

        self.mirroring = MirroringOrganizer(self.shapes)
        self.mirroring.shape_mirrored.connect(self.on_shape_mirrored)

        self._build_toolbar()

    def _icon(self, filename: str) -> QIcon:
        return QIcon(f"{self.ICON_DIR}/{filename}")

    def _build_toolbar(self):
        tb = QToolBar("Mirroring")
        self.addToolBar(tb)

        btn_mirror = QToolButton()
        btn_mirror.setIcon(self._icon("mirror.svg"))
        btn_mirror.setIconSize(QSize(32, 32))
        btn_mirror.setToolButtonStyle(Qt.ToolButtonStyle.ToolButtonIconOnly)
        btn_mirror.setToolTip("Mirror Horizontal (Flip Left-Right)")
        btn_mirror.clicked.connect(self.mirroring.mirror_horizontal)
        btn_mirror.setEnabled(self.mirroring.can_mirror())
        tb.addWidget(btn_mirror)

        btn_mirrorvert = QToolButton()
        btn_mirrorvert.setIcon(self._icon("mirrorvert.svg"))
        btn_mirrorvert.setIconSize(QSize(32, 32))
        btn_mirrorvert.setToolButtonStyle(Qt.ToolButtonStyle.ToolButtonIconOnly)
        btn_mirrorvert.setToolTip("Mirror Vertical (Flip Top-Bottom)")
        btn_mirrorvert.clicked.connect(self.mirroring.mirror_vertical)
        btn_mirrorvert.setEnabled(self.mirroring.can_mirror())
        tb.addWidget(btn_mirrorvert)

    def on_shape_mirrored(self, shape_id: str):
        print(f"Shape mirrored: {shape_id}")
        # Refresh canvas rendering here


if __name__ == "__main__":
    app = QApplication(sys.argv)
    win = KsnipShapeEditor()
    win.show()
    sys.exit(app.exec())
```

---

## Logic Summary (from LibreOffice core)

- **Mirror Horizontal**: Flips selected objects along the vertical axis. Toggles `mirror_horizontal` flag and repositions around center.
- **Mirror Vertical**: Flips selected objects along the horizontal axis. Toggles `mirror_vertical` flag and repositions around center.
- **Render**: Apply a `QTransform` with scale(-1, 1) for horizontal mirror and/or scale(1, -1) for vertical mirror, centered on the shape's center point.
- **Button state**: Enable mirror buttons only when at least one shape is selected.

---

## License

Icons are from the LibreOffice colibre icon theme (MPL-2.0 / LGPL as per LibreOffice licensing).  
PyQt6 code is provided as-is for adaptation in ksnip or similar projects.
