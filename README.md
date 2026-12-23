# HRI5 – NAO Rehab Coach

A NAO robot that coaches patients through knee (ACL) rehab exercises.
UFMFUT-15-3 Human Robot Interaction Technologies, Group HRI 5.

## What the robot does
1. Asks the patient if they want to start ("yes" / "no", by voice).
2. Shows each exercise first ("Watch me first").
3. Watches the patient with a webcam and MediaPipe.
4. Gives feedback: says "well done" if the move is right, or explains what to fix.
5. Moves on to the next exercise.

The three exercises, in order:

| # | Exercise | What counts as correct |
|---|---|---|
| 1 | Leg lift | One ankle is clearly higher than the other |
| 2 | Squat | Average knee angle below 140° |
| 3 | Side step (crab walk) | Feet apart, then back together |

## How it works
A laptop runs the camera and MediaPipe. It sends the patient's current pose
("Standing", "Leg Up", "Squat Down", ...) to NAO over a TCP socket.
NAO runs the Choregraphe behaviour, which decides what to say and do next.

- [System architecture](docs/architecture.md)
- [Interaction flow (state machine)](docs/state-machine.md)

## Folders
| Folder / file | Contents |
|---|---|
| `FINAL_HRI_ROBOT_EXERCISES/` | Final Choregraphe project (all three exercises) |
| `HRI_nao_added_crab_walk/` | Earlier version, when the crab walk was added |
| `HRI_V3.zip` | Earlier version, with `mediapipe_exercise_socket_server.py` (pose server) |
| `docs/` | Architecture and state machine diagrams |

## How to run
You need:
- Choregraphe 2.8.7 and a NAO robot (or the virtual robot)
- A laptop with a webcam, on the same network as NAO
- Python 3 with `mediapipe` and `opencv-python`

Steps:
1. Unzip `HRI_V3.zip` and start the pose server on the laptop:
   ```
   pip install mediapipe opencv-python
   python mediapipe_exercise_socket_server.py
   ```
   It listens on port 8888.
2. Find the laptop's IP address. In Choregraphe, open the Python Script boxes
   that connect to the server and set `host` / `CRAB_HOST` to that IP.
   (They are currently set to `169.254.x.x` addresses from our lab test.)
3. Open `FINAL_HRI_ROBOT_EXERCISES/.../HRI_FINAL_VERSION_ACL_EXERCISES.pml`,
   connect to NAO and press Play.
4. Stand in front of the webcam so your whole body is visible.

## Known issues
- The crab walk boxes connect to a second server on port 8889, which sends
  "Apart" / "Together". That server is not in this repository yet.
- The server IP is written into several boxes, so it has to be changed by hand
  on a new network.
- The side step "Target reps" is set to 1 (for the demo).
- Speech recognition only listens for "yes" and "no" (confidence 30%).

## Team
| Name | Role |
|---|---|
| Jamie Garrard | Choregraphe behaviour, pose server |
| Ryan Breich | Crab walk exercise, final version |
| Winston (Yu-Ting) Lin | Repository set-up, documentation and diagrams |
| (add others) | |
