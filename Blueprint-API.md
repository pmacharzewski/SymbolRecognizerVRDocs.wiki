# Blueprint API

The recognizer only collects points; it draws nothing. Feed it from anything: your own pawn, a widget, mouse, touch, or motion controllers. The plugin's [canvas actors](Canvases-and-Examples) are optional.

## Setup

1. Add a `SrVRRuntimeProfileData` variable and set it to the runtime asset of your variant, for example `MySymbolsFirstTry_2D`.
2. Call `GetSrVRRecognizer` with **Recognizer Idx** `0`. The same index returns the same recognizer within a game instance; use it for Start, Record, Stop, query, and Reset.

What you select in the editor tools does not configure your game. To let players choose a profile, `GetRuntimeProfiles` returns variant names and soft references, filtered by 2D or 3D.

## 2D recording

Use one coordinate space for every point, for example widget-local pixels. Brush size is in the same units: a size meant for pixels is far too big for 0–1 UV coordinates.

```text
Begin a new symbol:          ResetRecording
Draw input pressed:          StartRecording2D
Each frame while held:       RecordData2D(position)
Released or canceled:        StopRecording

Player submits the symbol:
    GetRecognitionResult(profile, match threshold, reject unfamiliar)
    If Query Succeeded and Accepted: use Candidate Symbol
    ResetRecording
```

For multi-stroke symbols, release ends a stroke and a separate action submits. Don't reset between strokes.

![Minimal 2D recording and recognition graph](Docs/Images/08-blueprint-2d.png)

## Result

| Field | Meaning |
| --- | --- |
| Query Succeeded | The model ran. False means a setup problem (no loaded network, wrong dimension), not a bad drawing. |
| Accepted | Passed every match check. Gate gameplay on this. |
| Candidate Symbol / Candidate Score | Top symbol and score, filled in even when not accepted. Useful for "almost" feedback. |
| Rejected As Unfamiliar | The unfamiliar output matched or beat the candidate. |
| Unfamiliar Score | That output's score; 0 when the network has none. |

`GetRecognitionResult` defaults to threshold `0.8` and rejection on; use the threshold you settled on in Test. A tie with the unfamiliar output, `Empty`, or `Full` is rejected. Scores rank symbols; `0.9` is not a 90% probability.

`GetAccuracyList`, `GetAccuracyForSymbol`, and `GetMostAccurateSymbol` return raw scores without the acceptance checks. Don't trigger gameplay from them.

## 3D recording

Use `StartRecording3D` and `RecordData3D` with the **world location** of the drawing tip. Stop, query, and Reset are the same as 2D.

`StartRecording3D` advanced pins: root frame (default **ViewPose**), follow mode (default **Fixed**), player controller, source index. Brush size defaults to `7`. In local multiplayer, pass the drawing player's controller. See [3D Recording Frames](3D-Recording-Frames).

`GetRecordedBoundsCenter3D` (world space) and `GetRecordedBoundsCenter2D` (your 2D units) return the symbol's center, for example to spawn an effect. Call them before Reset.

![3D recording from a motion controller, with an effect spawned at the symbol](Docs/Images/09-blueprint-3d.png)

## Two hands

| Goal | Use |
| --- | --- |
| One symbol drawn with both hands | One **source index** per hand (0, 1, ...), passed to every Start, RecordData, and Stop call of that hand. One recognizer, one result. |
| A separate symbol per hand | One **recognizer index** per hand. Each records, resets, and answers on its own (see the SpellCast example). |

`StopRecording` stops every source by default (`-1`). Pass the hand's source index when one hand lets go while the other still draws.

| Event | Fires when |
| --- | --- |
| OnRecordingStarted | A source starts a stroke (with dimension and source index). |
| OnRecordingStopped | A source stops a stroke. |
| OnAllSourcesStopped | The last drawing source stops, including between strokes. |
| OnRecordingReset | The recording is cleared. |

`ResetRecording` clears the points but does not close a stroke that is still held: the next point starts a new line. To cancel completely, stop the sources, stop feeding points, then reset.

Recognition runs locally and nothing is replicated.

## Smoothing controller input

`SrVRStabilizeStrokePosition` and `SrVRStabilizeDrawingRay` take their previous output, so keep one "previous" value per hand. At stroke start, set the previous position to the current tip; for the ray, a zero previous direction starts fresh. Start with **Smoothing** `10` for a hand-held position and about `50` for a ray, which reacts more to fast turns.

## Reference

| Function | Purpose | Defaults |
| --- | --- | --- |
| `GetSrVRRecognizer` | Recognizer for an index | Recognizer Idx `0` |
| `StartRecording2D` / `StartRecording3D` | Start a stroke | 3D: brush `7`, ViewPose, Fixed, source `0` |
| `RecordData2D` / `RecordData3D` | Add a point | |
| `StopRecording` | End a stroke | Source `-1` (all) |
| `ResetRecording` | Clear the symbol | |
| `GetRecognitionResult` | Query with acceptance checks | Threshold `0.8`, reject unfamiliar on |
| `GetAccuracyList`, `GetAccuracyForSymbol`, `GetMostAccurateSymbol` | Raw scores | |
| `GetRecordedBoundsCenter2D` / `3D` | Center of the drawing | |
| `GetRuntimeProfiles` | List saved variants | |
| `SetRootTransform` | Supply the frame for the **Custom** root frame | |
| `SrVRStabilizeStrokePosition` / `SrVRStabilizeDrawingRay` | Smooth controller input | Position: Smoothing `10` |
