# Troubleshooting

| Symptom | Check |
| --- | --- |
| The level disappears when the mode opens | **Isolate Scene** hides the level while you draw. Turn it off in the mode's Viewport settings. |
| PointNet says it needs two outputs | Add a second symbol or enable Add Unfamiliar Symbol. `Empty` and `Full` don't count. |
| A saved variant is missing in Test | Check the profile and the 2D/3D selection. A paused result isn't saved. |
| Good 3D drawings return NO MATCH in game but match in Test | Compare the root frame and follow mode in your game with how the samples were recorded. |
| VR input is missing or rotated in the editor | Check the device status in the viewport, then Calibrate (Viewport View) or Recenter (Headset View). |
| Query Succeeded is false | The runtime asset isn't loaded, has no saved network, or its dimension doesn't match the recording. Look for `LogSrVR` in the Output Log. |
| Scribbles trigger an action | Gate on Accepted, not on Candidate Symbol. Then [teach the model what to reject](Training-and-Accuracy#teach-it-what-to-reject). |
| Clearing starts a new line immediately | `ResetRecording` doesn't close a held stroke. Stop the sources and stop feeding points, then reset. |
| Works in PIE, not in a packaged build | Check **Add Runtime Dir To Always Cook** on the profile and that the catalog asset is in the project. |

## Get help

- [Discord](https://discord.gg/UJHvzkwtu): questions and talk with other users
- [YouTube](https://www.youtube.com/@pmacharzewski): videos and tutorials
- [SymbolRecognizerVR on Fab](https://www.fab.com/listings/024a1b8e-d762-481c-86fe-736b9b654df6)
- [pmacharzewski@gmail.com](mailto:pmacharzewski@gmail.com)

For bug reports, include the Unreal Engine and plugin versions, 2D or 3D, Grid or PointNet, steps to reproduce, and any `LogSrVR` messages. For recognition problems, add a screenshot of the drawing and the result you got.
