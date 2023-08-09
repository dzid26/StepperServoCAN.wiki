A4950 Hardware overcurrent protection kicks in after:
| Rev      | 1 phase 3.3A | 2 phases 3.3Amp combined |
|----------|----------|----------|
| v0.1  no thermal paste |  3-5s | 30s |
| v0.2 not screwed to motor    | 7 (@36C) -13s(@25C) | 24 |
| v0.2 screwed to motor (case on) no thermal paste   | INF (as long ChipTemp less than 55C ) | INF  |

V0.2 doesn't necessarily need thermal paste. Peak current is not limited by the chip dissipation but by PCB to the motor to air dissipation. That means that peak current doesn't have to be limited as long as the PCB temperature is below 55C ChipTemp. This is conservative. 

