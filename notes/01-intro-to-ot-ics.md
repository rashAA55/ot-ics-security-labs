# Introduction to OT/ICS: My Notes

**Source:** TryHackMe, [Introduction to the World of OT/ICS](https://tryhackme.com/room/introductiontotheworldofotics)
**Date:** December 2026

These are my own learning notes. Room answers are left out on purpose.

## IT vs. OT

- **IT** handles information and communication.
- **OT** controls physical processes, such as pumps, valves and production lines.

## Key components

| Component | Role |
|---|---|
| Sensor | Measures a physical value, such as the water level in a tank |
| PLC | Reads inputs, runs its logic and controls outputs, such as a pump |
| HMI | Shows the process to the operator and lets them control it |

## What I practiced

I used a simulated HMI for a water tank. I started the pump, watched the level rise, and opened the outlet valve to drain the tank.

I saw two different protections:

1. **Alarm:** warns the operator, who decides what to do.
2. **Automatic shutdown (interlock):** stops the pump without waiting for the operator.

## Why OT security is different

Stopping an office computer interrupts work. Stopping or manipulating an industrial system can put lives at risk, damage equipment and halt production. Safety and availability come first.

## Thinking like an attacker and a defender

**Attack idea:** disable the alarm and the automatic shutdown, so the tank overflows without warning.

**Defenses:**

- Use more than one sensor and compare their readings.
- Set several alarm levels.
- Keep a safety shutdown that is independent of the main control system.
- Monitor the network for unexpected commands and changes to PLC logic.

## Main takeaway

In OT, a false reading is a safety problem, not just a data problem.
