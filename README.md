# F-PRESS boundary editor

A single-page tool for applying traction loads (`F-PRESS`) to a CUF cross-section mesh (Q4 / Q9 / Q16).
It runs entirely in the browser: no install, no server, and your files never leave your machine.

## Publish on GitHub Pages

1. Create a repository and add `index.html` (and this README) to the root.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pick `main` / `(root)`, then save.
3. After about a minute the tool is live at `https://<user>.github.io/<repo>/`.

You can also just open `index.html` locally by double-clicking it.

## Input files

| File | Line format |
|---|---|
| Connectivity | `Q16  id  prop  n1 … n16` (also `Q4` / `Q9`; the type keyword is optional) |
| Nodes | `id  x  y  z` (Fortran `D` exponents are fine) |

Header/count lines are ignored. The coordinate that stays constant is taken as the beam axis, and the other two set the drawing plane. You can change this in **View**.

Local sides follow the node order: side *s* runs from corner node *s* to corner node *s+1*.
That is nodes 1-2 / 2-3 / 3-4 / 4-1 for Q4, 1-3 / 3-5 / 5-7 / 7-1 for Q9, and 1-4 / 4-7 / 7-10 / 10-1 for Q16.

## Workflow

1. Drop both files on the page.
2. Create one **load group** per load (name, colour, pressure value, mode, optional WHICH_FEM override).
   * **Signed value as typed**: every side in the group gets exactly the value you typed.
   * **Force direction** (e.g. `↓ −z`): works like the arrows in a sketch. Each side gets `+value` or `−value`
     depending on whether that direction pushes into the face or pulls away from it (using the outward normal of the element side).
3. Click sides, or drag a box, to assign them to the active group. `Alt`/`Ctrl`-drag or **Erase** removes them.
   Arrows drawn on the mesh show the resulting action (into the face = compression).
4. Set the keyword, default WHICH_FEM (`ALL`), first ID, sign convention and ordering, then **Copy** or **Download** the list.

Extras: show element IDs, side numbers and local node 1 to check numbering; make interior sides selectable;
import an existing F-PRESS list to view or edit it; save/load the session as JSON.
