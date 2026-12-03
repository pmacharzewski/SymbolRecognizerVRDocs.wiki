# Canvases and Examples

## Built-in canvases and panels

For a working drawing interface quickly, start from the **Helpers** example.

| Function | Shows |
| --- | --- |
| `ShowCanvas2D` / `ShowCanvas3D` | The plugin's drawing canvas |
| `ShowInputPreviewPanel` | What the recognizer recorded |
| `ShowAccuracyPanel` | Recognition results |
| `ShowProfilePanel` | A picker for saved variants |
| `ShowInfoPanel` | A text panel in the world, such as drawing controls. Supports rich text. |

The profile panel only selects a variant. If the choice should drive gameplay, read the selected profile and pass it to your own query.

`EnableInputDriver` attaches the canvas's built-in mouse, touch, or controller input. If you feed input yourself through `BeginStroke`, `Draw`, `EndStroke`, and `ClearStrokes`, don't attach the driver.

![The Helpers example map in Play mode](Docs/Images/10-helpers.png)

## Example maps

Maps are in `/SymbolRecognizerVR/Examples/Maps`, pawns in `/SymbolRecognizerVR/Examples/Blueprints`. The **SrVR Guide** tab opens each one.

| Map | Shows |
| --- | --- |
| `SrVR_Ex01_Screen2D` | Mouse positions recorded as a 2D symbol. Start here. |
| `SrVR_Ex02_World3D` | Controller positions in the world, two sources feeding one symbol. Works with a mouse too. |
| `SrVR_Ex03_SpellCast` | One recognizer per hand, symbol names mapped to spells. |
| `SrVR_Ex04_Painter` | A ray hit turned into 2D surface coordinates, several strokes per symbol. Needs **Project Settings > Physics > Support UV From Hit Results**. |
| `SrVR_Ex05_FollowMode` | Drawing from a vehicle that moves, turns, and tilts. |
| `SrVR_Ex06_Helpers` | The built-in canvases and panels. **M** switches between 2D and 3D. |

The examples focus on input. Add the Query Succeeded and Accepted checks from [Blueprint API](Blueprint-API#result) before using one in gameplay.
