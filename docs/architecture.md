# System architecture

```mermaid
flowchart LR
    subgraph Laptop
        CAM[Webcam] --> MP[MediaPipe Pose<br/>33 body landmarks]
        MP --> DET[Exercise detector<br/>knee angle, ankle height]
        DET --> SRV[TCP server<br/>port 8888]
    end
    subgraph NAO["NAO robot (Choregraphe)"]
        CLI[Python Script box<br/>socket client] --> SW[Switch Case<br/>which state?]
        SW --> SAY[Say Text<br/>feedback]
        SW --> POS[Goto Posture /<br/>animations]
        ASR[Speech Reco.<br/>yes / no] --> SW
    end
    SRV -- "Standing / Leg Up / Squat Down" --> CLI
    SAY --> USER((Patient))
    POS --> USER
    USER --> CAM
    USER -- voice --> ASR
```

## Parts

| Part | Where it runs | What it does |
|---|---|---|
| Webcam + MediaPipe Pose | Laptop | Finds the patient's hips, knees and ankles in every frame |
| Exercise detector | Laptop | Turns the landmarks into a state (see below) |
| TCP server (port 8888) | Laptop | Sends the latest state to NAO when NAO connects |
| Socket client box | NAO | Connects, reads the state, times out after 10 s |
| Switch Case boxes | NAO | Choose what to do for each state |
| Say Text / postures | NAO | Speak feedback and demonstrate each exercise |
| Speech recognition | NAO | Listens for "yes" or "no" before starting |

## How the detector decides the state

| State | Rule |
|---|---|
| Leg Up | One ankle is higher than the other by more than 25% of the leg length (checked first) |
| Squat Down | Average knee angle below 140° |
| Standing | Average knee angle above 155° |
| (no change) | Knee angle between 140° and 155° keeps the last state, so the message doesn't flicker |

A new state is only sent after it stays the same for 5 frames.
Landmarks with visibility below 0.5 are ignored.
