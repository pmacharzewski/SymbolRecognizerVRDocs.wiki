# 3D Recording Frames

A 3D drawing is measured relative to a **root frame**, captured when the symbol starts and kept for every stroke until the recording is reset. Record training samples with the same root frame your game uses.

| Root frame | Forward / up from |
| --- | --- |
| ViewPose (default) | The player's view. Players can face any direction and still draw "in front of themselves". |
| ViewPoseSnap5 / 10 / 15 / 30 | The view, rounded to steps of that many degrees. Steadier with a restless head; Snap10 suits seated VR. |
| BodyPose | The pawn's body; ignores where the player looks. |
| ViewYawBodyUp | Forward from the view, up from the body. Looking up or down doesn't tilt it. |
| Left/RightHandAimBodyUp | Where the hand points; up from the body. |
| Left/RightHandYawBodyUp | The hand's yaw; up from the body. |
| Left/RightHandYawViewUp | The hand's yaw; up from the view. |
| None | World space. Matches only when drawn in the same world orientation. |
| Custom | Your transform, set with `SetRootTransform` before `StartRecording3D`. |

The **follow mode** decides what happens when the player moves while drawing:

| Follow mode | Compensates for |
| --- | --- |
| Fixed (default) | Nothing. The frame stays where the symbol started. |
| FollowLocation | Pawn movement. |
| FollowLocationAndYaw | Movement and turning, including snap turns. |
| FollowLocationAndRotation | Movement and full rotation, such as a vehicle that turns and tilts. |

The FollowMode example map lets you try them while moving.

To see the frame in your project, enter `SrVRDebug.Display 1` in the console. `SrVRDebug.Display.Mount` and `SrVRDebug.Display.Size` set where it appears and how big it is.
