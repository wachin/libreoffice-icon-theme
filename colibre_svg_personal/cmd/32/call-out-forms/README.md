# Call-Out Shapes Icon Set - PyQt6 Logic

This folder contains SVG icons for the **Call-Out Shapes** (speech bubbles / callouts) toolbar used in LibreOffice Draw for inserting callout shapes into drawings. The icons have been extracted and adapted for use in a PyQt6 image-shape editor (e.g., for **ksnip**).

## Icon Files

| File | LibreOffice UNO Command | PyQt6 Action | Description |
|------|------------------------|--------------|-------------|
| `calloutshapes.svg` | `.uno:CalloutShapes` | `show_callout_menu()` | Master / default callout button. Shows the last selected callout shape and opens the dropdown menu with all callout types. |
| `calloutshapes.rectangular-callout.svg` | `.uno:CalloutShapes.rectangular-callout` | `insert_callout("rectangular-callout")` | Rectangular callout shape (speech bubble with rectangular tail). |
| `calloutshapes.round-callout.svg` | `.uno:CalloutShapes.round-callout` | `insert_callout("round-callout")` | Round callout shape (speech bubble with rounded tail). |
| `calloutshapes.cloud-callout.svg` | `.uno:CalloutShapes.cloud-callout` | `insert_callout("cloud-callout")` | Cloud-shaped callout (irregular cloud outline). |
| `calloutshapes.line-callout-1.svg` | `.uno:CalloutShapes.line-callout-1` | `insert_callout("line-callout-1")` | Line callout type 1 (straight line pointer). |
| `calloutshapes.line-callout-2.svg` | `.uno:CalloutShapes.line-callout-2` | `insert_callout("line-callout-2")` | Line callout type 2 (angled line pointer). |
| `calloutshapes.line-callout-3.svg` | `.uno:CalloutShapes.line-callout-3` | `insert_callout("line-callout-3")` | Line callout type 3 (curved or multi-segment line pointer). |

## How It Works in LibreOffice Draw

In LibreOffice Draw, these icons live in the **Draw toolbar** at the bottom-left side. The behavior is:

1. The master icon `calloutshapes.svg` is displayed as the main button.
2. By default, `calloutshapes.rectangular-callout.svg` is the active/selected callout shape shown on the button face.
3. The button has a small arrow/drop-down indicator on its right side.
4. Clicking the arrow opens a dropdown menu (or fly-out toolbar) showing all available callout shapes:
   - rectangular-callout
   - round-rectangular-callout (note: icon not included in this folder, but present in LibreOffice core XML)
   - round-callout
   - cloud-callout
   - line-callout-1
   - line-callout-2
   - line-callout-3
5. Selecting an item from the dropdown inserts that callout shape into the current drawing page.

The UNO commands follow the pattern: `.uno:CalloutShapes.<variant>`.

## Where Each File Goes in the PyQt6 Interface

Load each SVG individually from this folder in your PyQt6 application:

```python
ICON_DIR = "/home/wachin/Dev4/LibreOffice-Dev/libreoffice-icon-theme/colibre_svg_personal/cmd/32/call-out-forms"

# Example QIcon usage:
QIcon(f"{ICON_DIR}/calloutshapes.svg")                 # Master dropdown button
QIcon(f"{ICON_DIR}/calloutshapes.rectangular-callout.svg")   # Rectangular callout menu item
QIcon(f"{ICON_DIR}/calloutshapes.round-callout.svg")           # Round callout menu item
QIcon(f"{ICON_DIR}/calloutshapes.cloud-callout.svg")           # Cloud callout menu item
QIcon(f"{ICON_DIR}/calloutshapes.line-callout-1.svg")          # Line callout 1 menu item
QIcon(f"{ICON_DIR}/calloutshapes.line-callout-2.svg")          # Line callout 2 menu item
QIcon(f"{ICON_DIR}/calloutshapes.line-callout-3.svg")          # Line callout 3 menu item
```

- Use `calloutshapes.svg` for the main toolbar button (split button / dropdown).
- Use the individual variant SVGs as icons inside the dropdown `QMenu` items.
- When the user selects a variant from the menu, update the master button face to show the selected variant's icon (just like LibreOffice does).


---

## PyQt6 Implementation

Below is the complete, self-contained PyQt6 logic extracted from LibreOffice core toolbar XML definitions (`core/*/uiconfig/*/toolbar/calloutshapes.xml` and `core/*/uiconfig/*/toolbar/drawbar.xml`) and adapted for ksnip's image shape editor.

### callout_shapes.py

Save this file next to your main window code:

```python
# callout_shapes.py
# Call-out shape insertion logic for PyQt6,
# inspired by LibreOffice Draw's CalloutShapes toolbar.
# Adapted for PyQt6 (ksnip image shape editor).

from __future__ import annotations

from dataclasses import dataclass
from typing import List, Optional, Callable

from PyQt6.QtCore import QObject, pyqtSignal, QSize
from PyQt6.QtGui import QIcon, QAction
from PyQt6.QtWidgets import QToolButton, QMenu


@dataclass
class CalloutShape:
    """Represents a callout shape variant available in the editor."""
    id: str                          # e.g. "rectangular-callout", "line-callout-1"
    label: str                       # Human-readable name
    icon_filename: str               # SVG file name in the call-out-forms folder
    uno_command: str                 # LibreOffice .uno: command for reference


# All callout variants defined in LibreOffice core calloutshapes.xml
CALLOUT_VARIANTS: List[CalloutShape] = [
    CalloutShape(
        id="rectangular-callout",
        label="Rectangular Callout",
        icon_filename="calloutshapes.rectangular-callout.svg",
        uno_command=".uno:CalloutShapes.rectangular-callout",
    ),
    CalloutShape(
        id="round-callout",
        label="Round Callout",
        icon_filename="calloutshapes.round-callout.svg",
        uno_command=".uno:CalloutShapes.round-callout",
    ),
    CalloutShape(
        id="cloud-callout",
        label="Cloud Callout",
        icon_filename="calloutshapes.cloud-callout.svg",
        uno_command=".uno:CalloutShapes.cloud-callout",
    ),
    CalloutShape(
        id="line-callout-1",
        label="Line Callout 1",
        icon_filename="calloutshapes.line-callout-1.svg",
        uno_command=".uno:CalloutShapes.line-callout-1",
    ),
    CalloutShape(
        id="line-callout-2",
        label="Line Callout 2",
        icon_filename="calloutshapes.line-callout-2.svg",
        uno_command=".uno:CalloutShapes.line-callout-2",
    ),
    CalloutShape(
        id="line-callout-3",
        label="Line Callout 3",
        icon_filename="calloutshapes.line-callout-3.svg",
        uno_command=".uno:CalloutShapes.line-callout-3",
    ),
]

# Default active callout (LibreOffice default = rectangular-callout)
DEFAULT_CALLOUT = "rectangular-callout"


class CalloutShapesOrganizer(QObject):
    """
    Manages callout shape selection and insertion,
    modeled after LibreOffice's CalloutShapes split/dropdown button.

    Signals:
        callout_inserted: emitted when a callout shape should be inserted
                          on the canvas. Carries the callout variant id.
    """

    callout_inserted = pyqtSignal(str)

    def __init__(self, icon_dir: str, parent: Optional[QObject] = None) -> None:
        super().__init__(parent)
        self._icon_dir = icon_dir
        self._active_callout_id: str = DEFAULT_CALLOUT
        self._variant_by_id = {v.id: v for v in CALLOUT_VARIANTS}

    # ------------------------------------------------------------------ #
    # Active callout state
    # ------------------------------------------------------------------ #
    def active_callout(self) -> str:
        """Return the currently active callout variant id."""
        return self._active_callout_id

    def set_active_callout(self, callout_id: str) -> None:
        """Set the active callout variant and update the master button face."""
        if callout_id in self._variant_by_id:
            self._active_callout_id = callout_id

    def active_callout_icon(self) -> QIcon:
        """Return the QIcon for the currently active callout variant."""
        variant = self._variant_by_id.get(self._active_callout_id)
        if variant is None:
            variant = self._variant_by_id[DEFAULT_CALLOUT]
        return QIcon(f"{self._icon_dir}/{variant.icon_filename}")

    def master_button_icon(self) -> QIcon:
        """Return the QIcon for the master/dropdown button (calloutshapes.svg)."""
        return QIcon(f"{self._icon_dir}/calloutshapes.svg")

    # ------------------------------------------------------------------ #
    # Build the dropdown menu (equivalent to LibreOffice fly-out toolbar)
    # ------------------------------------------------------------------ #
    def build_dropdown_menu(self, parent) -> QMenu:
        """
        Create a QMenu with all callout variants.
        Each menu item shows its variant icon and inserts the shape when clicked.
        """
        menu = QMenu(parent)
        for variant in CALLOUT_VARIANTS:
            action = QAction(QIcon(f"{self._icon_dir}/{variant.icon_filename}"), variant.label, parent)
            action.setData(variant.id)
            action.setCheckable(True)
            action.setChecked(variant.id == self._active_callout_id)
            action.triggered.connect(lambda _, cid=variant.id: self._on_variant_selected(cid))
            menu.addAction(action)
        return menu

    def _on_variant_selected(self, callout_id: str) -> None:
        """Handle selection of a callout variant from the dropdown menu."""
        self.set_active_callout(callout_id)
        self.callout_inserted.emit(callout_id)

    # ------------------------------------------------------------------ #
    # Build the master split/dropdown toolbar button
    # ------------------------------------------------------------------ #
    def build_master_button(self, parent) -> QToolButton:
        """
        Create a QToolButton that behaves like LibreOffice's CalloutShapes button:
        - Shows the master calloutshapes.svg icon.
        - Has a dropdown arrow on the right.
        - Clicking the arrow opens the callout variants menu.
        - Selecting a variant inserts the shape and updates the button face icon.
        """
        btn = QToolButton(parent)
        btn.setIcon(self.master_button_icon())
        btn.setIconSize(QSize(32, 32))
        btn.setToolButtonStyle(Qt.ToolButtonStyle.ToolButtonIconOnly)
        btn.setPopupMode(QToolButton.ToolButtonPopupMode.InstantPopup)
        btn.setMenu(self.build_dropdown_menu(parent))

        # When a variant is selected from the menu, update the button face icon
        # to reflect the newly selected callout (LibreOffice behavior).
        menu = btn.menu()
        if menu is not None:
            menu.aboutToHide.connect(lambda: self._update_button_face(btn))

        return btn

    def _update_button_face(self, btn: QToolButton) -> None:
        """Update the master button face icon to the active callout variant."""
        btn.setIcon(self.active_callout_icon())
```

### Example usage in your PyQt6 main window

```python
# main_window.py (fragment)
import sys
from PyQt6.QtWidgets import (
    QApplication, QMainWindow, QToolBar, QMessageBox
)
from PyQt6.QtGui import QIcon
from PyQt6.QtCore import Qt, QSize
from callout_shapes import CalloutShapesOrganizer, CalloutShape, CALLOUT_VARIANTS


class KsnipShapeEditor(QMainWindow):
    def __init__(self):
        super().__init__()
        # Absolute path to your call-out-forms icon folder
        self.ICON_DIR = "/home/wachin/Dev4/LibreOffice-Dev/libreoffice-icon-theme/colibre_svg_personal/cmd/32/call-out-forms"

        self.callout_organizer = CalloutShapesOrganizer(self.ICON_DIR)
        self.callout_organizer.callout_inserted.connect(self.on_callout_inserted)

        self._build_toolbar()

    def _build_toolbar(self):
        tb = QToolBar("Draw")
        self.addToolBar(tb)

        # Master callout button (split/dropdown button, like LibreOffice)
        master_btn = self.callout_organizer.build_master_button(self)
        master_btn.setToolTip("Call-Out Shapes (click arrow to choose variant)")
        tb.addWidget(master_btn)

    def on_callout_inserted(self, callout_id: str):
        """
        Called when the user selects a callout variant from the dropdown.
        Insert the corresponding callout shape onto the canvas.
        """
        variant = next((v for v in CALLOUT_VARIANTS if v.id == callout_id), None)
        if variant:
            print(f"Inserting callout: {variant.label} ({callout_id})")
            # TODO: Create the actual callout shape item on your canvas here.
            # Example: self.canvas.add_callout_shape(callout_id)


if __name__ == "__main__":
    app = QApplication(sys.argv)
    win = KsnipShapeEditor()
    win.show()
    sys.exit(app.exec())
```

---

## Logic Summary (from LibreOffice core)

- **Master button**: `calloutshapes.svg` maps to `.uno:CalloutShapes`. It is a split/dropdown button showing the default active callout face.
- **Dropdown menu**: Clicking the arrow opens the fly-out defined in `calloutshapes.xml`:
  - `rectangular-callout` (default active)
  - `round-rectangular-callout` (present in LibreOffice XML; icon not included in this folder)
  - `round-callout`
  - `cloud-callout`
  - `line-callout-1`
  - `line-callout-2`
  - `line-callout-3`
- **Variant selection**: Choosing a variant emits `.uno:CalloutShapes.<variant>` in LibreOffice, which inserts that callout shape on the current page.
- **Button face update**: After a variant is chosen, LibreOffice updates the master button's displayed icon to the selected variant's icon. The PyQt6 code replicates this via `_update_button_face`.

---

## License

Icons are from the LibreOffice colibre icon theme (MPL-2.0 / LGPL as per LibreOffice licensing).  
PyQt6 code is provided as-is for adaptation in ksnip or similar projects.
