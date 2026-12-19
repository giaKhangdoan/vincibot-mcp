# VinciBot tutorials: what the official sample programs teach

Summary of the public Matatalab tutorial catalogue (the data behind the editor's **Tutorials** window), prepared so that an AI agent using vincibot-mcp can write programs in the style of the official lessons. It contains statistics and observations only: no tutorial text, images or project files are copied here.

Source of the catalogue: the editor calls `https://prod-api.matatalab.com/v1/codingTips?size=10000&deviceType=1&lang=en`. Each entry has `name`, `tags`, `steps` (images and captions) and, for most, a `source` link to a `.mc` project (a zip holding `project.json`).

## Size

- 151 tutorials, 1246 guide steps.
- 139 of them ship a sample program; 12 are guides only (for example firmware upgrade).
- The 139 sample programs hold 5245 blocks in total (38 on average) and use 182 distinct opcodes.

## Tutorials per tag

| Tag | Tutorials |
|---|---|
| Basic Activity | 80 |
| Engineering construction | 28 |
| AI Vision kit | 17 |
| Drawing | 15 |
| Base Activity | 9 |
| Line Following | 8 |
| Build Case | 6 |
| TinyML | 4 |
| IOT | 4 |

Lesson series by name: A1-A15 (first steps), B1-B15, C1-C15, D1-D15, E1-E15 (the last three E lessons are line following), Football, Basketball, Track and Field, Case 1-7 (builds with the Module Link Unit), "VinciBot and Draw", Engineering construction builds, and the AI Vision lessons.

## Most used blocks (sample programs)

Total uses, and the number of programs using the block.

| Opcode | Uses | Programs |
|---|---|---|
| `control_wait` | 198 | 74 |
| `matatacarEvents_whenButtonPressed` | 195 | 129 |
| `matatacarMotion_movePosition` | 174 | 51 |
| `matatacarMotion_moveAngle` | 167 | 52 |
| `control_if` | 126 | 50 |
| `control_if_else` | 110 | 37 |
| `control_forever` | 105 | 82 |
| `matatacarMusic_playNoteForBeats` | 101 | 5 |
| `matatacarMotor_motionSetMotorSpeed` | 100 | 16 |
| `data_setvariableto` | 78 | 22 |
| `legoMotor_legoMotorRun` | 76 | 20 |
| `control_repeat` | 75 | 34 |
| `procedures_call` | 72 | 22 |
| `matatacarLight_rgbLedAllSet` | 66 | 25 |
| `operator_lt` | 66 | 25 |
| `matatacarLight_displayShowImage` | 65 | 29 |
| `matatacarLight_displayWriteText` | 64 | 28 |
| `operator_gt` | 63 | 25 |
| `matatacarSound_sayUntilDone` | 56 | 23 |
| `matatacarMotion_movePositionSpeedUntilDone` | 50 | 5 |
| `matatacarSound_doEffectUntilDone` | 49 | 25 |
| `matatacarMotion_startMoving` | 49 | 22 |
| `procedures_definition` | 47 | 22 |
| `matatacarSensors_recognizeColor` | 46 | 18 |
| `operator_and` | 44 | 16 |
| `matatacarSensors_getObstacleDistance` | 43 | 10 |
| `matatacarLight_displayShowImageWithTime` | 38 | 13 |
| `data_changevariableby` | 36 | 15 |
| `matatacarSensors_isSensorOnline` | 36 | 5 |
| `matatacarLight_rgbLedAllOff` | 32 | 18 |
| `matatacarSound_doEffect` | 31 | 15 |
| `matatacarLight_setRgbLedPanel` | 28 | 9 |
| `matatacarPerformance_doDance` | 27 | 7 |
| `control_wait_until` | 27 | 15 |
| `teachableMachine_isTofAIRecognition` | 26 | 7 |
| `argument_reporter_string_number` | 25 | 6 |

## Extensions used (programs)

| Extension | Programs |
|---|---|
| matatacarEvents | 138 |
| matatacarMotion | 73 |
| matatacarLight | 72 |
| matatacarSound | 66 |
| matatacarSensors | 56 |
| legoMotor | 20 |
| matatacarMotor | 18 |
| matatacarPerformance | 15 |
| vision | 12 |
| teachableMachine | 8 |
| matatacarMusic | 5 |
| irc | 5 |
| iot | 4 |
| servo360, servo, ledStrip, temperatureHumiditySensor, joystick, pins, rotaryAngleSensor | 1 each |

## Largest sample programs

| Program | Blocks |
|---|---|
| Basketball 3 - AI automatic shooting | 149 |
| Basketball 1 - Three-point Shooting | 138 |
| Basketball 2 - Continuous Shooting | 136 |
| Track and Field 5 - Obstacle Relay Race | 122 |
| Track and Field 4 - Relay Race | 95 |
| Animal Caretaker VinciBot | 91 |
| A9 Hello, Animal Friends! | 83 |
| Face-Tracking VinciBot II | 83 |

## Habits of the official programs

- 129 programs start from a key press (`matatacarEvents_whenButtonPressed`); `matatacarEvents_whenRobotStart` is the other common hat.
- 82 programs loop with `control_forever`; 74 use `control_wait` to pace commands.
- 50 programs use variables and 22 define My Blocks (line following, shooting and relay lessons split work into procedures).
- Movement is mostly `matatacarMotion_movePosition` / `moveAngle` (distance and angle based). Wheel-level control (`matatacarMotor_motionSetMotorSpeed`) appears in line following, where the left wheel speed is negative to drive forward.
- Sensor logic is written as `control_if` / `control_if_else` with comparisons such as `operator_lt` on distance or brightness.

## VinciBot Python editor (observed)

The text editor at `/python/` is a separate page (CodeMirror). Programs are functions marked with event decorators, for example:

```python
@event.start
def on_event_start():
    leds.show_all(0, 255, 0)
    motion.move_position('forward', 10, 'cm')
    motion.move_angle('left', 45, 'degrees')
```

Modules seen in the editor's code generator: `motion`, `action`, `led_matrix`, `leds`, `audio`, `sensor`, `timer`.
