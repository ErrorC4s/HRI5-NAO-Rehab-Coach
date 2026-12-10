# HRI5 – NAO Rehab Coach

A NAO robot that helps patients do knee rehab exercises.
UFMFUT-15-3 Human Robot Interaction Technologies, Group HRI 5.

## What the robot does
1. Finds the user with the camera and says hello
2. Shows an exercise (e.g. arm raise)
3. Watches the user's pose with MediaPipe and counts reps
4. Decides what to do next: next exercise, repeat, or stop

## System parts
- Speech recognition: (to be decided)
- Person / pose tracking: MediaPipe
- Decision making: finite state machine in Choregraphe
- Robot output: speech, gestures, animations

## Folders
- choregraphe/ – Choregraphe project
- python/ – custom box code and scripts
- vision/ – MediaPipe pose tracking
- docs/ – FSM diagram, UML, notes

## How to run
(to be added)
- Choregraphe 2.8.7
- Python version: (to be added)

## Team(Haven't decided)
| Name | Role |