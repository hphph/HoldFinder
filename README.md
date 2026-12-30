# HoldFinder

Procedural climbing animation in Unity. Holds are detected automatically from the mesh and its normal map, so none have to be placed by hand.

[![Climbing demo](docs/preview.gif)](https://www.youtube.com/watch?v=U2lCXhmHG2U)

**[▶️ Full video (3:35)](https://www.youtube.com/watch?v=U2lCXhmHG2U)**

*Yellow holds are in reach, green holds are in use.*

## How it works

- **Hold detection:** finds sharp mesh edges, then samples the normal map for smaller surface details. Results can be saved to an asset and reused.
- **Animation:** hands and feet are placed on holds with inverse kinematics (Unity Animation Rigging). A limb sequencer decides which limb moves next.
- **Character controller:** a state machine with walking, climbing, swinging, falling and topping out.
- **Autonomous climbers:** follow an A* path over a graph built from reachable groups of four holds.

## Getting started

1. Clone the repository.
2. Add the folder in Unity Hub and open it with Unity **6000.4.5f1**.
3. Open `Assets/Scenes/SampleScene.unity` and press Play.

`Assets/Scenes/Evaluation.unity` contains the setup used for the measurements in the thesis.

## Controls

| Key | Action |
| --- | --- |
| WASD / arrows | Move, climb, swing (left/right) |
| Space | Grab the wall / let go |
| Left Shift | Start swinging / release |
