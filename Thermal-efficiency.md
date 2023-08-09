v0.1 example

<img src="https://github.com/dzid26/StepperServoCAN/assets/841061/44532af2-7abd-4e6a-b07f-a00ff30f0a81" alt="thermal image" width="300" />

## Current protection
A4950 Hardware overcurrent protection kicks in after:
| Rev      | 1 phase 3.3A | 2 phases 3.3Amp combined |
|----------|----------|----------|
| v0.1  no thermal paste |  3-5s | 30s |
| v0.2 not screwed to motor    | 7 (@36C) -13s(@25C) | 24 |
| v0.2 screwed to motor (case on) no thermal paste   | INF (as long ChipTemp less than 55C ) | INF  |

V0.2 doesn't necessarily need thermal paste. Peak current is not limited by the chip dissipation but by PCB to the motor to air dissipation. That means that peak current doesn't have to be limited as long as the PCB temperature is below 55C ChipTemp. This is conservative. 

### Note1:
Combined current relates to 45deg torque vector in FOC (both phases energized). Each phase is commanded sqrt(2)/2*target_mA from sin(45deg) or Pythagoras. Since power is related to the square of that, each phase dissipates exactly half of the power compared to as if the same target was commanded at 0deg (single phase energized). Because of that current consumption is higher at 45deg, but power is not and it is spread across two phases. 

### Note2:
Situation is even better. Having single phases energized continuously is rare - only when motor is locked hard. Any motor movement and phases current will switch form one phase to another following a sinusoidal waveform. When we have sine wave, the DC equivalent of that is sqrt(2)/2*target_mA RMS for the single phase. But the same half-power advantage from first Note1 that was for both phases energization, now start to apply to single phase given that frequency is non zero.  

Btw, the total RMS current consumption for both phases phase shifted by 90deg is (sqrt(2)/2*target_mA) / sqrt(2)*2 = target_mA. Which is nice, because I can say the motor is rated 3.3A combined RMS, which is the same value as an individual phase driver max current. 