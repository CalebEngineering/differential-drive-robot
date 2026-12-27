# Experiment 001 | PWM Output Verification

**Date:** 2026-12-26

**Goal:** Confirm all 4 TIM3 PWM channels output the commanded duty cycle before connecting the motor driver.

## Setup
- Nucleo-F446RE powered over USB
- TIM3 at 90 MHz, prescaler 0, period 4499 → 20 kHz PWM
- Multimeter in DC volts, black probe on GND (a multimeter averages PWM, so V ≈ 3.3 V × duty)

## Results
| Channel | Pin | Header | Duty | Expected (V) | Measured (V) |
|---|---|---|---|---|---|
| CH1 | PA6 | D12 | 25 % | 0.83 | 0.835 |
| CH2 | PA7 | D11 | 50 % | 1.65 |1.67 |
| CH3 | PB0 | A3 | 75 % | 2.48 | 2.49 |
| CH4 | PB1 | CN10-24 | 100 % | 3.30 | 3.33 |

## Conclusion
All four channels are within at least 1.2 % of expected. The PWM outputs are ready to drive the MDD3A.



\## Conclusion

All four channels are within at least 1.2 % of expected. The PWM outputs are ready to drive the MDD3A.

