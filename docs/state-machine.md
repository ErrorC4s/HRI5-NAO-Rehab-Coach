# Interaction flow (state machine)

This is the flow of the final Choregraphe behaviour
(`FINAL_HRI_ROBOT_EXERCISES`).

```mermaid
stateDiagram-v2
    [*] --> AskStart
    AskStart: Ask "Would you like to start your exercise?"
    AskStart --> Begin: "yes"
    AskStart --> WaitAgain: "no"
    AskStart --> AskYesNo: not understood
    AskYesNo: "Sorry, I didn't catch that. Please say yes or no."
    AskYesNo --> AskStart
    WaitAgain: "Okay, I will ask you again in a moment"
    WaitAgain --> AskStart: after a wait
    Begin: "Great, let's begin your exercise."
    Begin --> LegLift

    state LegLift {
        [*] --> DemoLeg
        DemoLeg: NAO shows the leg lift
        DemoLeg --> WatchLeg: "Now it's your turn"
        WatchLeg --> FixLeg: wrong pose
        FixLeg: "Not quite, keep one foot on the ground..."
        FixLeg --> WatchLeg
        WatchLeg --> DoneLeg: Leg Up
        DoneLeg: "Well done, now slowly lower your leg"
        DoneLeg --> [*]: Standing
    }

    LegLift --> Squat
    state Squat {
        [*] --> DemoSquat
        DemoSquat: NAO shows the squat
        DemoSquat --> WatchSquat: "Now it's your turn"
        WatchSquat --> FixSquat: wrong pose
        FixSquat: "Not quite, keep both feet on the ground..."
        FixSquat --> WatchSquat
        WatchSquat --> DoneSquat: Squat Down
        DoneSquat: "Well done, now slowly stand back up"
        DoneSquat --> [*]: Standing
    }

    Squat --> SideStep
    state SideStep {
        [*] --> DemoSide
        DemoSide: NAO shows the crab stance and side step
        DemoSide --> WatchApart: "Now it's your turn"
        WatchApart --> WatchTogether: Apart
        WatchTogether --> CountRep: Together
        CountRep: Rep Counter
        CountRep --> WatchApart: reps left (switch side)
        CountRep --> [*]: target reached
    }

    SideStep --> Finished
    Finished: "That's all of today's exercises. Well done!"
    Finished --> [*]
```

Notes
- Each "Watch" step reads the state from the laptop. If no state arrives
  in 10 s, the socket box times out.
- The side step alternates left and right, so the patient stays in view of
  the camera.
