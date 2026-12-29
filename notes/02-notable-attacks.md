# Notable OT/ICS Cyberattacks: My Notes

**Source:** TryHackMe, [Notable OT/ICS Cyberattacks](https://tryhackme.com/room/notableoticscyberattacks)
**Date:** December 2026

My own notes. Room answers and flags are left out on purpose.

## Five real attacks

| Attack | Year | Target | What stood out |
|---|---|---|---|
| Stuxnet | 2010 | Centrifuges at Natanz, Iran | Crossed an air-gapped network and showed the operators fake normal readings while the machines were being destroyed |
| TRISIS / Triton | 2017 | Safety Instrumented System (SIS) at a petrochemical plant | Aimed at the last safety layer, to enable a later explosion; found only because of a bug in the attackers' code |
| Colonial Pipeline | 2021 | Fuel pipeline (US) | Ransomware on the IT side led to an OT shutdown |
| Ukraine blackout | 2022 | Power grid | Industrial malware used against the grid |
| FrostyGoop | 2024 | ENCO heating controllers, Ukraine | Turned off heating for 600 buildings in winter using Modbus, with no exploit and no password |

## The attack I recreated: FrostyGoop (in a lab)

Against a simulated ENCO controller I:

1. Scanned all ports with `nmap -p-` (a default scan hid the industrial ports).
2. Connected over Telnet and read live sensors with no login.
3. Used AtomICS in active mode to read coils and registers over Modbus.
4. Decoded the raw values using the HMI (for example 1952 = 19.52 C).
5. Turned the boiler off by holding `Coil[0] = 0` about ten times a second to beat the controller's own logic.

**Why it worked:** there was no authentication request. Modbus does not ask who is sending a command, so any device on the network can issue one. No exploit and no malware were needed, only an unauthenticated protocol.

## Key lessons

- **Stuxnet** is the attack that fooled operators with spoofed readings, so a value on a screen is not proof of the real state.
- Mandatory authentication would stop many of these, but on its own it is not enough: many old devices cannot do it.
- Defense in depth is what actually helps: **authentication where possible, network segmentation, and monitoring** of write commands.
- Fewer than 10% of OT networks are monitored. If you do not watch the network, you cannot tell an attack from an equipment failure.

## Main takeaway

Most of these attacks did not break in with clever exploits. They used weak or missing authentication on protocols that were never designed to be exposed.
