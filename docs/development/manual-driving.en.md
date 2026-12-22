# Manual Driving

!!! warning "The A/M button of AWSIM is a different switch from the driving mode"
    The A/M button at the top left of the AWSIM screen does not switch the driving mode on this page. It is the organizer-side switch placed after the driving mode (see [Relation to the organizer-side switch](#two-stage-switching)). In AWSIM, keep it at A.

This page explains how to drive the vehicle manually with a game controller or a keyboard. The same mechanism and the same controls are used in AWSIM and on the real vehicle.

## Mechanism

Manual driving is handled by two nodes in `aichallenge_system`. Both always run together with Autoware, so you can switch to manual driving at any time while driving.

| Node | Role |
| ---- | ---- |
| Manual controller (`manual_controller`) | Creates manual driving commands and driving mode switch requests from the input of the game controller or the keyboard |
| Control mode selector (`control_mode_selector`) | Holds the driving mode and switches whether the autonomous commands or the manual driving commands are sent to the vehicle |

The commands of the participant control nodes (mpc etc.) also go to the vehicle through the control mode selector. See [Interface](../specifications/interface.en.md#control-mode-selector) for the topics.

![Control mode selector and manual controller](./images/architecture/control-mode-selector.png)

## Driving modes { #driving-mode }

| Driving mode | Steering | Accelerator and brake | Gear |
| ------------ | -------- | --------------------- | ---- |
| Manual (`MANUAL`) | Manual | Manual | Manual |
| Steer-only autonomous (`AUTONOMOUS_STEER_ONLY`) | Autonomous | Manual | Manual |
| Autonomous (`AUTONOMOUS`) | Autonomous | Autonomous | Autonomous |

- Initial driving mode
    - AWSIM: autonomous (`AUTONOMOUS`)
    - Real vehicle: manual (`MANUAL`)
        - **Autonomous commands are not sent to the vehicle until you switch to autonomous with the Y button.**
- The driving mode returns to the initial mode when Autoware is restarted.
- The current driving mode is shown in RViz.

## Controls { #controls }

The game controller is assumed to have the layout of the [Logicool (Logitech) F310](https://gaming.logicool.co.jp/ja-jp/products/gamepads/f310-gamepad.940-000137.html). The keyboard keys are assigned so that they work the same way as the game controller.

![Logicool F310](../vehicle/images/f310-controller.png)

| Operation | Game controller | Keyboard |
| --------- | --------------- | -------- |
| Switch to manual | A | z |
| Switch to steer-only autonomous | X | x |
| Switch to autonomous | Y | c |
| Steering | Left stick (horizontal) | a / d, ← / → |
| Accelerator | Right trigger | w, ↑ |
| Brake | Left trigger | s, ↓ |
| Gear (Drive) | D-pad up | f |
| Gear (Reverse) | D-pad down | b |
| Gear (Neutral) | D-pad left | n |

- The B, L, R, Start and Back buttons, the vertical axis of the left stick, and the right stick of the game controller are not used. Pressing them does nothing.
- Keep the Mode button of the game controller turned off (LED off).
- When several mode switch buttons are pressed at the same time, manual has the highest priority, then steer-only autonomous, then autonomous.

### Switching the gear

- The gear changes only while the vehicle is stopped. Gear buttons pressed while the speed is about 0.5 m/s (about 1.8 km/h) or more are ignored, and they are not applied after the vehicle stops either. Press the button again after the vehicle stops.
- The gear buttons work only in manual and steer-only autonomous. In autonomous, the gear commands from the autonomous driving program are used.

### Example of manual driving { #manual-driving-example }

1. Press the A button (z on the keyboard) to switch to manual, and check that RViz shows `MANUAL`.
2. While the vehicle is stopped, press D-pad up (f) to set the gear to Drive.
3. Press the right trigger (w) slowly to start moving. Press the left trigger (s) to stop.
4. To return to autonomous driving, press the Y button (c).

## Choosing the input device { #input-device }

In the semifinal and the finals, a game controller is provided.

### AWSIM

By default, the game controller connected to the Autoware container is read. To use the keyboard, change the `value` of the following line in `aichallenge/workspace/src/aichallenge_system/manual_controller/launch/manual_controller.launch.xml`.

```xml
<let name="manual_controller_default_input_source" value="joy" if="$(var simulation)"/>
```

| Value | Input device |
| ----- | ------------ |
| `joy` | Game controller (default) |
| `keyboard` | Keyboard, read from the input devices (`/dev/input/event*`) |
| `keyboard_x11` | Keyboard, read from the X server. Try this when you use a remote desktop or when `keyboard` does not work |

!!! note "Change this line only in your local development environment"
    `aichallenge_system` is provided by the organizers, and participants cannot change it. However, you may change this line in your local development environment to choose the input device. This change is not included in your submission, so it does not take effect in the evaluation environment.

!!! warning "Notes on the keyboard"
    - The keyboard is read whichever window is focused. Typing the same keys in a terminal also changes the driving mode or the gear
    - The keyboard operation of AWSIM itself ([Simulator](../specifications/simulator.en.md)) does not work while the vehicle is driven by commands from Autoware

### Real vehicle

The game controller is connected to the remote PC. The input from `joy.bash` started on the remote PC reaches Autoware on the vehicle through zenoh. The organizers set this up, so participants do not need to do anything. The setup procedure is described in [Remote operation](../vehicle/remote.ja.md) (Japanese).

## When the input is lost { #input-lost }

When the input from the game controller or the keyboard is lost in manual or steer-only autonomous (for example, when the connection to the remote PC is lost), the behavior is as follows. Autonomous is not affected.

| Time since the last input | Behavior |
| ------------------------- | -------- |
| Up to 2 seconds | The vehicle keeps the last input |
| More than 2 seconds | The accelerator is released (coasting). The steering and the brake keep their last state |
| More than 600 seconds | A stop command (full brake, steering centered) is sent |

- When the game controller is unplugged, the accelerator and the steering are released immediately.
- In both cases, no emergency stop is triggered, so it takes time for the vehicle to stop.
- 600 seconds is a provisional value and may change.
- When the input comes back, the normal behavior resumes immediately.

## Emergency stop

The game controller and the keyboard of participants have no emergency stop function. The organizers trigger and release the emergency stop of the real vehicle. To stop the vehicle, participants switch to manual and press the brake.

## Relation to the organizer-side switch { #two-stage-switching }

Switching between autonomous and manual happens in two stages. After the driving mode that participants switch (the control mode selector), there is a switch on the organizer side. On the real vehicle, the remote SD (the remote safety driver of the organizers) handles it. In AWSIM, the A/M button at the top left of the screen handles it.

```mermaid
flowchart LR
    CTRL["Participant control nodes"] --> SEL
    MAN["Participant game controller<br/>keyboard"] --> SEL
    SEL["Control mode selector<br/>(switched by participants)"] -->|"/control/command/control_cmd<br/>/control/command/gear_cmd"| GATE
    OPS["Real vehicle: remote SD operation<br/>AWSIM: operation of AWSIM itself"] --> GATE
    GATE["Organizer-side switch<br/>(real vehicle: remote SD, AWSIM: A/M button)"] --> VEH["Vehicle"]
```

The autonomous and manual of the organizer-side switch do not switch between autonomous driving and manual driving. They switch whether control authority is given to or taken from the participants. Participants choose autonomous or manual with the driving mode.

| Organizer-side switch | Meaning | Operation applied to the vehicle |
| --------------------- | ------- | -------------------------------- |
| Autonomous<br>・Real vehicle: Y button of the remote SD<br>・AWSIM: A with the A/M button | Gives control authority to the participants | ・The output of the control mode selector<br>・Participants can choose autonomous, steer-only autonomous or manual with the driving mode |
| Manual<br>・Real vehicle: A button of the remote SD<br>・AWSIM: M with the A/M button | Takes control authority from the participants | ・Real vehicle: the remote SD operation<br>・AWSIM: the operation of AWSIM itself (keyboard, left stick of the game controller)<br>・Participant commands are not applied |
| Steer-only autonomous<br>・Real vehicle: X button of the remote SD<br>・AWSIM: none | Takes only the control authority over the accelerator, brake and gear | ・Steering: the output of the control mode selector (the participant steering if the participant driving mode is manual)<br>・Accelerator, brake and gear: the remote SD operation |

- While the organizer-side switch is manual, switching the driving mode does not change how the vehicle moves.
- The driving mode (shown in RViz) does not reflect the organizer-side switch. Even when RViz shows `AUTONOMOUS`, autonomous commands are not sent to the vehicle while the organizer-side switch is manual. While it is steer-only autonomous, only the steering is sent.
- The state of the organizer-side switch is published on `/vehicle/status/control_mode`. The driving mode is published on a different topic, `/control/control_mode_selector/control_mode`.
- In AWSIM, keep the A/M button at A and switch with the driving mode. You usually do not need to combine the two stages.

## Notes

- **On the real vehicle, while the organizers put the vehicle in manual mode or emergency stop, participant operations and autonomous commands are not applied to the vehicle. While it is in steer-only autonomous, only the steering is applied.** This is the case even when RViz shows `AUTONOMOUS` (see [Relation to the organizer-side switch](#two-stage-switching)).
- **Follow the rules for manual driving in the competition.**

See [docs/spec/control-mode-selector.md](https://github.com/AutomotiveAIChallenge/aichallenge-racingkart/blob/main/docs/spec/control-mode-selector.md) in the repository for details.
