# [Multirotor PID tuning](https://pixhawk.org/users/multirotor_pid_tuning)

The code is in the `multirotor_att_control` app.

## Outer Loop
**Outer Loop Control**: determines the P term of the rate (`degrees / second`) at which the airframe rotates to the target.
* this rate is proportional to deviation
 * Outer Loop Control does not have I and D terms.
* e.g. `6.0` means `6.0 x angular speed` where `angular speed` is determined by the PID controller of the inner loop.

Parameters:
* Roll control: `MC_ROLL_P`
* Pitch control: `MC_PITCH_P`
* Yaw control: `MC_YAW_P`

## Inner Loop
**Inner Loop Control**: PID controllers for Roll Pitch and Yaw.
* determines the desired `angular speed`

Parameters:
* `MC_ROLLRATE_P`, `MC_ROLLRATE_I`, `MC_ROLLRATE_D`
* `MC_PITCHRATE_P`, `MC_PITCHRATE_I`, `MC_PITCHRATE_D`
* `MC_YAWRATE_P`, `MC_YAWRATE_I`, `MC_YAWRATE_D`

## Pilot inputs
`MC_XXX_FF` parameter controls how much of user input need to feed forward to the PID controller.
* `0` means very slow response; `1` means very quick response with potential overshooting.



