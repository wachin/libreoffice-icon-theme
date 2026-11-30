# Organize Icon Set - PyQt6 Shape Organizer Logic

This folder contains SVG icons for the **Organize** toolbar/menu used in LibreOffice Draw for arranging images and shapes (z-order / stacking order). The icons have been extracted and adapted for use in a PyQt6 image-shape editor (e.g., for **ksnip**).

## Icon Files

| File | LibreOffice UNO Command | PyQt6 Method | Description |
|------|------------------------|--------------|-------------|
| `backward.svg` | `.uno:ObjectBackOne` / `SID_BEHIND_OBJ` | `send_backward()` | Move selected objects one level backward (down in the stack). |
| `beforeobject.svg` | `SID_BEFORE_OBJ` | `bring_in_front_of(reference_id)` | Place selected objects immediately **in front of** (above) a reference object. |
| `behindobject.svg` | `SID_BEHIND_OBJ` | `send_behind(reference_id)` | Place selected objects immediately **behind** (below) a reference object. |
| `bringtofront.svg` | `.uno:BringToFront` | `bring_to_front()` | Move selected objects to the very front (top of the stack). |
| `forward.svg` | `.uno:ObjectForwardOne` | `bring_forward()` | Move selected objects one level forward (up in the stack). |
| `reverseorder.svg` | `SID_REVERSE_ORDER` | `reverse_order()` | Reverse the stacking order of all selected objects. **Disabled (grayed out) unless two or more objects are selected.** |
| `sendtoback.svg` | `.uno:SendToBack` | `send_to_back()` | Move selected objects to the very back (bottom of the stack). |

### Composite / Menu Icon

| File | Description |
|------|-------------|
| `menu-organize.svg` | A composite icon built from the individual organize icons above. It shows how LibreOffice combines them into a single menu/toolbar glyph. It can be used as a reference for designing a unified "Organize" button in your PyQt6 interface. |

## How It Works in LibreOffice Draw (Visual Behavior)

### Default State (no selection)

In the **Shape > Arrange** menu, all options appear as text-only items:

- Shape > Arrange > Bring to Front        Shift+Ctrl++
- Shape > Arrange > Bring Forward                  Ctrl++
- Shape > Arrange > Send Backward                Ctrl+-
- Shape > Arrange > Send to Back          Shift+Ctrl+-
- Shape > Arrange > In Front of Object
- Shape > Arrange > Behind Object
- Shape > Arrange > Reverse

The `Reverse` option (icon `reverseorder.svg`) appears **grayed out / disabled** because no objects are selected.

### Toolbar Split Button

In the toolbar, the Organize button shows the default icon **Bring to Front** (`bringtofront.svg` with shortcut `Shift+Ctrl++`). Clicking the arrow opens a small dropdown window with all the other organize icons. When the mouse hovers over the icons, keyboard shortcuts appear in parentheses for the four options that have them.

### Two Objects Selected

When the user selects **two objects** (holding Shift and clicking both), the `Reverse` option becomes enabled. The `reverseorder.svg` icon is no longer grayed out and appears clearly in both the menu and the toolbar.

This behavior is documented in the included screenshots:

| Screenshot File | Description |
|-----------------|-------------|
| `menu-Form-Organize.png` | The **Shape > Arrange** menu in LibreOffice Draw 25.2.3.2, showing all options as text-only items (no icons). |
| `menu-organize.png` | The Organize toolbar button with dropdown, showing the Bring to Front icon by default and the other icons in the fly-out. Hovering reveals keyboard shortcuts in parentheses. |
| `menu-organize-by-selecting-two-objects.png` | Two objects selected (Shift+click); the **Reverse** icon (`reverseorder.svg`) is now visible and enabled, no longer grayed out. |

## Where Each File Goes in the PyQt6 Interface

Load each SVG individually from this folder in your PyQt6 application:

```python
ICON_DIR = "/home/wachin/Dev4/LibreOffice-Dev/libreoffice-icon-theme/colibre_svg_personal/cmd/32/Organize"

# Example QIcon usage:
QIcon(f"{ICON_DIR}/bringtofront.svg")   # Bring To Front button
QIcon(f"{ICON_DIR}/sendtoback.svg")     # Send To Back button
QIcon(f"{ICON_DIR}/forward.svg")        # Bring Forward button
QIcon(f"{ICON_DIR}/backward.svg")       # Send Backward button
QIcon(f"{ICON_DIR}/beforeobject.svg")   # In Front Of object button
QIcon(f"{ICON_DIR}/behindobject.svg")   # Behind object button
QIcon(f"{ICON_DIR}/reverseorder.svg")   # Reverse Order button (disabled unless 2+ objects selected)
```

- Use `bringtofront.svg` and `sendtoback.svg` for the main "to front" / "to back" toolbar buttons.
- Use `forward.svg` and `backward.svg` for step-by-step z-order adjustment.
- Use `beforeobject.svg` and `behindobject.svg` for reference-object operations (these require the user to click a target object on the canvas first).
- Use `reverseorder.svg` to invert the stack of the current selection. **Only enable this button when 2 or more objects are selected.**
- Use `menu-organize.svg` as the icon for a dropdown or toggle button that groups all organize actions.


---

## PyQt6 Implementation

Below is the complete, self-contained PyQt6 logic extracted from LibreOffice core (`core/svx/source/svdraw/svdedtv2.cxx`, `core/sd/source/ui/func/fudspord.cxx`, `core/sd/source/ui/view/drviews2.cxx`) and adapted for ksnip's image shape editor.

### Key Behavior: Reverse Order Requires 2+ Selected Objects

Just like in LibreOffice Draw, the **Reverse Order** operation (`reverseorder.svg`) is disabled (grayed out) unless the user has selected **two or more objects**. The `can_reverse_order()` method returns `True` only when `len(selected_shapes()) >= 2`.

### organize_shapes.py

Save this file next to your main window code:

```python
# organize_shapes.py
# Z-order / stacking-order logic for image shapes,
# inspired by LibreOffice Draw's Organize commands.
# Adapted for PyQt6 (ksnip image shape editor).

from __future__ import annotations

from dataclasses import dataclass
from typing import List, Optional, Sequence

from PyQt6.QtCore import QObject, pyqtSignal


@dataclass
class ImageShape:
    """Represents an image shape in the editor canvas."""
    id: str
    z_order: int = 0          # Higher value = drawn on top (front)
    name: str = ""


@dataclass
class UndoAction:
    """Stores previous z_order for undo support."""
    shape_id: str
    old_z: int
    new_z: int


class ShapeOrganizer(QObject):
    """
    Manages stacking order (z-order) of ImageShape objects.

    Signals:
        order_changed: emitted after any z-order modification.
        can_execute_changed: emitted when button enabled/disabled state changes.
    """

    order_changed = pyqtSignal()
    can_execute_changed = pyqtSignal()

    def __init__(self, shapes: List[ImageShape], parent: Optional[QObject] = None) -> None:
        super().__init__(parent)
        self._shapes: List[ImageShape] = shapes
        self._selected_ids: set[str] = set()
        self._undo_enabled = True

    # ------------------------------------------------------------------ #
    # Selection
    # ------------------------------------------------------------------ #
    def set_selection(self, shape_ids: Sequence[str]) -> None:
        self._selected_ids = set(shape_ids)
        self.can_execute_changed.emit()

    def selected_shapes(self) -> List[ImageShape]:
        """Return selected shapes sorted by z_order ascending (LibreOffice ForceSort equivalent)."""
        selected = [s for s in self._shapes if s.id in self._selected_ids]
        selected.sort(key=lambda s: s.z_order)
        return selected

    def all_shapes(self) -> List[ImageShape]:
        return list(self._shapes)

    # ------------------------------------------------------------------ #
    # Internal helpers
    # ------------------------------------------------------------------ #
    def _apply_z_changes(self, changes: list[tuple[str, int, int]]) -> None:
        """Apply z_order changes and re-sort the master list."""
        z_map = {s.id: s.z_order for s in self._shapes}
        for shape_id, old_z, new_z in changes:
            z_map[shape_id] = new_z
        for s in self._shapes:
            s.z_order = z_map[s.id]
        self._shapes.sort(key=lambda s: s.z_order)
        self.order_changed.emit()

    # ------------------------------------------------------------------ #
    # Organize operations (mapped to LibreOffice .uno commands)
    # ------------------------------------------------------------------ #
    def bring_to_front(self) -> None:
        """
        Bring To Front (.uno:BringToFront).
        Icon: bringtofront.svg
        """
        sel = self.selected_shapes()
        if not sel:
            return
        max_z = max((s.z_order for s in self._shapes), default=-1)
        new_z = max_z + 1
        changes = []
        for s in reversed(sel):  # preserve relative order among selection
            changes.append((s.id, s.z_order, new_z))
            new_z -= 1
        self._apply_z_changes(changes)

    def send_to_back(self) -> None:
        """
        Send To Back (.uno:SendToBack).
        Icon: sendtoback.svg
        """
        sel = self.selected_shapes()
        if not sel:
            return
        min_z = min((s.z_order for s in self._shapes), default=0)
        new_z = min_z - 1
        changes = []
        for s in sel:
            changes.append((s.id, s.z_order, new_z))
            new_z -= 1
        self._apply_z_changes(changes)

    def bring_forward(self) -> None:
        """
        Bring Forward / ObjectForwardOne (.uno:ObjectForwardOne).
        Icon: forward.svg
        """
        self._shift_selected(+1)

    def send_backward(self) -> None:
        """
        Send Backward / ObjectBackOne (.uno:ObjectBackOne).
        Icon: backward.svg
        """
        self._shift_selected(-1)

    def _shift_selected(self, direction: int) -> None:
        """
        direction = +1 -> forward (front)
        direction = -1 -> backward (back)
        """
        sel = self.selected_shapes()
        if not sel:
            return
        all_z = {s.z_order for s in self._shapes}
        ordered = sorted(sel, key=lambda s: s.z_order, reverse=(direction > 0))
        changes = []
        for s in ordered:
            target = s.z_order + direction
            if direction > 0:
                while target in all_z and target != s.z_order:
                    target += 1
                if target <= s.z_order:
                    continue
            else:
                while target in all_z and target != s.z_order:
                    target -= 1
                if target >= s.z_order:
                    continue
            changes.append((s.id, s.z_order, target))
            all_z.discard(s.z_order)
            all_z.add(target)
        self._apply_z_changes(changes)

    def bring_in_front_of(self, reference_id: str) -> None:
        """
        Bring In Front Of Object (SID_BEFORE_OBJ).
        Icon: beforeobject.svg
        Requires: user picks a reference object on the canvas.
        """
        sel = self.selected_shapes()
        if not sel or reference_id not in {s.id for s in self._shapes}:
            return
        ref = next(s for s in self._shapes if s.id == reference_id)
        target_z = ref.z_order
        changes = []
        for s in sorted(sel, key=lambda s: s.z_order, reverse=True):
            if s.id == reference_id:
                continue
            changes.append((s.id, s.z_order, target_z))
            target_z -= 1
        self._apply_z_changes(changes)

    def send_behind(self, reference_id: str) -> None:
        """
        Send Behind Object (SID_BEHIND_OBJ).
        Icon: behindobject.svg
        Requires: user picks a reference object on the canvas.
        """
        sel = self.selected_shapes()
        if not sel or reference_id not in {s.id for s in self._shapes}:
            return
        ref = next(s for s in self._shapes if s.id == reference_id)
        target_z = ref.z_order
        changes = []
        for s in sorted(sel, key=lambda s: s.z_order):
            if s.id == reference_id:
                continue
            changes.append((s.id, s.z_order, target_z))
            target_z += 1
        self._apply_z_changes(changes)

    def reverse_order(self) -> None:
        """
        Reverse Order (SID_REVERSE_ORDER).
        Icon: reverseorder.svg
        Requires: 2 or more objects selected (disabled otherwise).
        """
        sel = self.selected_shapes()
        if len(sel) < 2:
            return
        z_values = sorted([s.z_order for s in sel])
        mapping = {}
        for i, s in enumerate(sel):
            mapping[s.id] = z_values[len(z_values) - 1 - i]
        changes = []
        for s in sel:
            new_z = mapping[s.id]
            if new_z != s.z_order:
                changes.append((s.id, s.z_order, new_z))
        self._apply_z_changes(changes)

    # ------------------------------------------------------------------ #
    # Button enabled state (equivalent to LibreOffice ImpCheckToTopBtmPossible)
    # ------------------------------------------------------------------ #
    def can_bring_to_front(self) -> bool:
        sel = self.selected_shapes()
        if not sel:
            return False
        max_z = max(s.z_order for s in self._shapes)
        return any(s.z_order < max_z for s in sel)

    def can_send_to_back(self) -> bool:
        sel = self.selected_shapes()
        if not sel:
            return False
        min_z = min(s.z_order for s in self._shapes)
        return any(s.z_order > min_z for s in sel)

    def can_bring_forward(self) -> bool:
        sel = self.selected_shapes()
        if not sel:
            return False
        max_z = max(s.z_order for s in self._shapes)
        all_z = {s.z_order for s in self._shapes}
        return any((s.z_order + 1) not in all_z or s.z_order < max_z for s in sel)

    def can_send_backward(self) -> bool:
        sel = self.selected_shapes()
        if not sel:
            return False
        min_z = min(s.z_order for s in self._shapes)
        all_z = {s.z_order for s in self._shapes}
        return any((s.z_order - 1) not in all_z or s.z_order > min_z for s in sel)

    def can_reverse_order(self) -> bool:
        """
        Reverse Order is only enabled when 2 or more objects are selected.
        This matches LibreOffice Draw behavior where the Reverse icon
        (reverseorder.svg) appears grayed out unless at least two objects
        are selected (e.g. Shift+click on two shapes).
        """
        return len(self.selected_shapes()) >= 2
```

### Example usage in your PyQt6 main window

```python
# main_window.py (fragment)
import sys
from PyQt6.QtWidgets import (
    QApplication, QMainWindow, QToolBar, QToolButton, QMessageBox
)
from PyQt6.QtGui import QIcon, QAction
from PyQt6.QtCore import QSize, Qt
from organize_shapes import ShapeOrganizer, ImageShape


class KsnipShapeEditor(QMainWindow):
    def __init__(self):
        super().__init__()
        # Absolute path to your icon folder
        self.ICON_DIR = "/home/wachin/Dev4/LibreOffice-Dev/libreoffice-icon-theme/colibre_svg_personal/cmd/32/Organize"

        # Example image shapes on the canvas
        self.shapes = [
            ImageShape(id="img1", z_order=0, name="Image 1"),
            ImageShape(id="img2", z_order=1, name="Image 2"),
            ImageShape(id="img3", z_order=2, name="Image 3"),
        ]

        self.organizer = ShapeOrganizer(self.shapes)
        self.organizer.order_changed.connect(self.on_order_changed)
        self.organizer.can_execute_changed.connect(self.update_button_states)

        self._build_toolbar()

    def _icon(self, filename: str) -> QIcon:
        return QIcon(f"{self.ICON_DIR}/{filename}")

    def _build_toolbar(self):
        tb = QToolBar("Organize")
        self.addToolBar(tb)

        # Each button maps to an SVG icon file and an organizer method
        actions = [
            ("bringtofront.svg",  self.organizer.bring_to_front,  self.organizer.can_bring_to_front),
            ("sendtoback.svg",    self.organizer.send_to_back,    self.organizer.can_send_to_back),
            ("forward.svg",       self.organizer.bring_forward,   self.organizer.can_bring_forward),
            ("backward.svg",      self.organizer.send_backward,   self.organizer.can_send_backward),
            ("reverseorder.svg",  self.organizer.reverse_order,   self.organizer.can_reverse_order),
        ]

        self.buttons = {}
        for filename, slot, can_fn in actions:
            btn = QToolButton()
            btn.setIcon(self._icon(filename))
            btn.setIconSize(QSize(32, 32))
            btn.setToolButtonStyle(Qt.ToolButtonStyle.ToolButtonIconOnly)
            btn.clicked.connect(slot)
            btn.setEnabled(can_fn())
            self.buttons[filename] = btn
            tb.addWidget(btn)

        # Reference-object operations (beforeobject / behindobject)
        btn_before = QToolButton()
        btn_before.setIcon(self._icon("beforeobject.svg"))
        btn_before.clicked.connect(lambda: self._pick_reference("front"))
        tb.addWidget(btn_before)

        btn_behind = QToolButton()
        btn_behind.setIcon(self._icon("behindobject.svg"))
        btn_behind.clicked.connect(lambda: self._pick_reference("back"))
        tb.addWidget(btn_behind)

    def update_button_states(self):
        mapping = {
            "bringtofront.svg":  self.organizer.can_bring_to_front,
            "sendtoback.svg":    self.organizer.can_send_to_back,
            "forward.svg":       self.organizer.can_bring_forward,
            "backward.svg":      self.organizer.can_send_backward,
            "reverseorder.svg":  self.organizer.can_reverse_order,
        }
        for filename, btn in self.buttons.items():
            btn.setEnabled(mapping[filename]())

    def on_order_changed(self):
        self.update_button_states()
        print("New order:", [(s.id, s.z_order) for s in self.organizer.all_shapes()])

    def _pick_reference(self, mode: str):
        """
        Let the user click an object on the canvas to use as reference.
        Equivalent to LibreOffice's FuDisplayOrder interaction.
        """
        QMessageBox.information(
            self,
            "Select Reference Object",
            f"Click on the canvas object to place selection {'in front of' if mode == 'front' else 'behind'} it."
        )


if __name__ == "__main__":
    app = QApplication(sys.argv)
    win = KsnipShapeEditor()
    win.show()
    sys.exit(app.exec())
```

---

## Logic Summary (from LibreOffice core)

- **Z-order model**: Shapes live in a list ordered by `z_order`. Higher values are drawn on top.
- **Bring To Front**: Move selected shapes to the maximum `z_order + 1`.
- **Send To Back**: Move selected shapes to the minimum `z_order - 1`.
- **Bring Forward / Send Backward**: Shift selected shapes by ±1 level, avoiding collisions.
- **In Front Of / Behind**: Place selected shapes immediately above/below a user-picked reference object.
- **Reverse Order**: Invert the relative z-order of all selected shapes within their container. **Requires 2+ selected objects.**
- **Button states**: Use `can_*` methods to enable/disable toolbar buttons depending on whether the operation is possible (e.g., cannot bring to front if already at the top; reverse order is disabled with fewer than 2 selected objects).

---

## License

Icons are from the LibreOffice colibre icon theme (MPL-2.0 / LGPL as per LibreOffice licensing).  
PyQt6 code is provided as-is for adaptation in ksnip or similar projects.
