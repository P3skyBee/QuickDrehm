# QuickDrehm: FPV quad conversion of the canard VTOL code

Original: QuickDrehm-canard (untouched, keep your original zip). Every edit is marked with `QUAD` in a comment,
so you can search the project for "QUAD" to see them all. `quad_changes.diff` is the full diff against the original.

## What changed
- main.ino
  - Mixer replaced with a standard X quad mixer (FR+BL clockwise, FL+BR counter-clockwise), with idle floor and
    motor desaturation. Yaw now comes from motor torque (was tilt servos).
  - `applyTransition()` always returns the multirotor value. Fixed wing values and tilt servo code removed.
  - PID gains set to fixed starting values about 25% below your VTOL hover gains.
  - Acro rates raised to 700 deg/s roll/pitch and 400 deg/s yaw (was 300).
  - `motorCutStatus()` no longer cuts motors at low throttle. Motors idle while armed.
  - Failsafe now disarms the motors (no plane-style turn). I term resets at low throttle.
  - Servo init/output commented out.
  - Duplicate `rcFiltersApply()` call removed.
- filter.ino
  - Fixed RPM filter being applied 4x per sample (outer motor loop removed).
  - RC stick filter cutoff 20 Hz -> 50 Hz.
- global_defines.h
  - Added `MOTOR_IDLE` (0.05).
  - `POLE_COUNT` still 12: set it to your new motors' magnet count.

## Before flying (props OFF first)
1. Set `POLE_COUNT`. 2. Check `imuRotation` and re-run `calculateGyroBias()` if the board/mount changed.
3. Bench test: tilt the quad by hand and confirm the correct motors speed up (roll right -> left motors up,
   nose down -> rear motors up). 4. Check each motor spins the right direction for the layout in the mixer comment;
   if not, swap two motor wires or flip the yaw signs in `controlMixer()`. 5. Confirm motor order matches
   MOTOR_BL/FR/FL/BR in global_defines.h (pin order). 6. This was not compiled here (no Arduino toolchain in my sandbox):
   build it in the Arduino IDE (Teensyduino) first and fix any errors before flashing.
