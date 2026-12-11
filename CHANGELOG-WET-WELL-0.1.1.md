# Wet Well 0.1.1 — Pump Scenario UX and Recovery Fix

Status: proposed change on branch `fix/pump-degradation-recovery-ux`. Not merged or released.

## Changes
- Pump Degradation button is neutral when inactive.
- Button becomes red only while the simulated PUMP scenario is active; its `aria-pressed` state follows the scenario.
- On first injection, WW-04's current level, efficiency, health and outflow are captured as the scenario baseline.
- Recovery progressively restores those four simulated values to the captured baseline.
- When the baseline is reached, a recovery-completed event is recorded and the scenario returns to NORMAL.

## Boundaries
- Synthetic demonstration values only.
- No live plant connection, PLC write, SCADA command or pump control.
- Recovery represents simulator state restoration, not physical pump repair or operational recovery.

## Verification performed
- Confirmed the original static `btn danger` class was removed from the pump control.
- Confirmed the active-state CSS and `aria-pressed` update are present.
- Confirmed the recovery path references the captured WW-04 baseline and records completion.
- Full interactive browser regression testing has not yet been performed.
