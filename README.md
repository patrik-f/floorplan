# Floorplan

A browser app for drawing 2D floor plans with real measurements. Draw your home, cabin or any other building once, then use the plan as an overview of rooms, areas and measurements, on screen or as downloaded images.

It runs in any modern browser on computers, tablets and phones, with mouse and keyboard or touch. The whole app is one HTML file with no build step, no server code and no dependencies, so it can be hosted anywhere (for example GitHub Pages) or opened straight from a folder. It's available in English and Norwegian (bokmål).

## Features

- **Properties and floors:** keep several properties (home, cabin, office, …), each with any number of floors, in the order you choose.
- **Walls:** room outlines with exact inside lengths, plus walls between rooms and rooms built onto other rooms. Walls snap to 90° and 45°, to corners and to T-junctions.
- **Windows, doors, passages and stairs** placed in walls, with live distances to corners while placing. Positions, and walls started on other walls, snap to whole centimetres (or millimetres) from the inside corner.
- **Measurements:** inside and outside, overall and detailed (corner to item, item widths, gaps), room areas and heights, each with its own on/off switch.
- **Room names** and areas in m².
- **Editing:** move walls and items by dragging or with the arrow keys, change wall lengths with handles, multi-select with editing of many items at once, undo and redo.
- **Units:** mm, cm or m, with a switch to hide the unit labels. The text size scales with zoom, and an **Auto** size adjusts to the screen and to how crowded the measurements are.
- **Download image:** PNG plans with a title block, for the whole property, one floor or one room.
- **Explicit Save / Discard changes:** nothing is saved behind your back, and unsaved work can be restored after a crash.
- **Plan files:** each property is a `.floorplan.json` file. Files in the `floorplans` folder next to the app are loaded automatically and open read-only.

## Getting started

### On GitHub Pages

1. Put `index.html` (and this README) in a repository.
2. Optionally add your plans as `.floorplan.json` files in a folder called `floorplans`.
3. In the repository, open **Settings → Pages**, choose **Deploy from a branch**, pick your branch and the `/ (root)` folder, and save.
4. Open `https://<your-user>.github.io/<repository>/`.

In public repositories, the app finds the `.floorplan.json` files by itself through the GitHub API. You can also list them in a `floorplans/locations.json` file:

```json
["My Home.floorplan.json", "Cabin.floorplan.json"]
```

A website can't be written to, so changes to these properties are saved in your browser. The app tells you when the file in the folder is older than your saved copy. To update the file, use **Download property file** and commit it to the `floorplans` folder.

> Note: a GitHub Pages site is public, even when the repository is private (unless you have GitHub Enterprise Cloud). Don't publish plans you want to keep private.

### On your computer

Open the HTML file directly in a browser. Properties you create are stored in that browser.

To work with plan files in a folder:

- **Chrome or Edge:** click **Connect a folder** (under Save) and choose the app's folder or the `floorplans` folder itself, once. **Save** then writes straight to the `.floorplan.json` files in `floorplans`.
- **Safari or Firefox:** run a small web server in the app's folder and open the app through it. The plan files in `floorplans` are found automatically.

  ```sh
  python3 -m http.server
  # then open http://localhost:8000/
  ```

### Repository layout

```
index.html                     the app
README.md
floorplans/
  My Home.floorplan.json       your plans (optional)
  Cabin.floorplan.json
  locations.json               optional list of the plan files
```

## Quick guide

The full help, in English and Norwegian, is built into the app under **Help**, where it can also be downloaded as Markdown.

### Saving

Changes are not saved automatically. An orange dot and an orange **Save** button show unsaved changes. **Save** (Ctrl/Cmd + S) stores the property, and **Discard changes** goes back to the last saved version. Display settings (which measurements are shown, units, language, text size) are remembered by themselves.

Properties loaded from a folder open **read only**, so they can't be changed by mistake. Click **Unlock** and confirm to edit one.

### Drawing walls

1. Choose **Wall** and click to start.
2. Click at each corner, or type a length and press **Enter**.
3. Click the first point to close the room, or press **Esc** to stop.

- **A room started in empty space** is drawn along the inside of the walls. The lengths you type are the room's inside lengths, and the wall thickness is added on the outside.
- **A wall started on an existing wall or corner** (a partition, or a room built onto another) is centred on its line. Typed lengths are still clear lengths between wall faces, and the distances to the corners of the wall are shown while you point at it.
- Hold **Shift** to draw at any angle.

### Windows, doors, passages and stairs

Click on a wall where the item should start, or point at the wall and type the distance from the nearest corner, then press **Enter**. Keep the button down and drag to adjust the start point; the distances to the corners are shown. Then click the end, type a width and press **Enter**, or press **Use default**. Stairs can also be placed free-standing.

### Moving and changing

- **Select:** click an item. Shift+click adds to the selection, and dragging a box selects everything inside it.
- **Edit many at once:** with several items selected, changing a field changes all of them. Shift+click a tool button (or press Shift + its letter) to keep only that kind, for example Shift+click **Wall** to change the thickness of all selected walls. Changing wall thickness keeps the rooms' inside measurements: walls grow or shrink on the outside.
- **Move the view:** with Select, press and hold on empty space (also inside a room) until the pointer becomes a hand, then drag.
- **Move a wall:** drag it, or use the arrow keys. Only the selected wall moves. Where it rests on a shared wall, it slides along that wall, so the neighbouring room stays as it is.
- **Change a wall's length:** drag the round handles at its ends.
- **Arrow keys** move the selection 1 unit at a time (1 mm in mm, otherwise 1 cm). Shift+arrow moves 10 units.

### Measurements

Under **Measurements**, choose **Inside** and/or **Outside**, then **Overall**, **Detailed**, **Area** and **Heights**. Opposite sides with the same overall length are measured once, on the left or bottom. Detailed measurements are shown inside rather than outside. Along a wall between two rooms they're shown in the larger room, and in the smaller room too when its numbers differ.

### Keyboard and touch

| Action | Mouse / keyboard | Touch |
|---|---|---|
| Move the view | Press and hold + drag (Select), Space + drag, right-drag, two-finger scroll | One or two fingers |
| Zoom | Ctrl + scroll, pinch, + and − | Pinch |
| Exact length or width | Type the number + Enter | Box at the bottom of the plan |
| Stop drawing / cancel | Esc | Finish / Cancel |
| Undo / redo | Ctrl/Cmd + Z, Ctrl/Cmd + Shift + Z | Buttons in the top-right |
| Save | Ctrl/Cmd + S | Save in the menu |
| Tools | S W V D P T (Select, Wall, Window, Door, Passage, Stairs) | Bottom bar |
| Keep one kind in the selection | Shift+click a tool button, or Shift + its letter | – |
| Delete selected | Delete / Backspace | Delete in the settings |
| Nudge selected | Arrow keys (Shift = 10 units) | Drag |

## Default measurements (Norway)

New properties start with these values, which can be changed per property under **Default measurements**.

| Item | House | Cabin | Basis |
|---|---|---|---|
| Wall (ceiling) height | 240 cm | 220 cm | TEK17 § 12-7 |
| Door / passage | 90 × 210 cm | 90 × 210 cm | Norwegian module 9×21 |
| Window | 100 × 120 cm | 100 × 120 cm | Common size |
| Stairs width | 90 cm | 90 cm | TEK17 main stairs, min. 0.9 m |
| Exterior wall | 30 cm | 30 cm | Timber frame, 198 mm studs |
| Interior wall | 10 cm | 10 cm | 70 mm studs + plasterboard |

## Data format

Each property is a plain JSON file (`*.floorplan.json`) containing its floors, walls, items, stairs, room names and default measurements. All lengths are stored in millimetres. Use **Download property file** and **Open property file** in the app to move plans between devices.
