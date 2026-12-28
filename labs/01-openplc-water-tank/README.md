# Lab 01: Water Tank with OpenPLC

**Status:** Planned

## Goal

Build a small simulated water tank controlled by a PLC, with a pump, a valve, an alarm and an automatic shutdown.

## Tools

OpenPLC, an HMI, virtual machines on an isolated network

## Plan

- [ ] Install OpenPLC in a virtual machine
- [ ] Write the tank logic (pump, valve, level)
- [ ] Add a high-level alarm and an automatic shutdown
- [ ] Connect an HMI and control the tank
- [ ] Draw the network diagram

## Done when

The tank fills and drains from the HMI, and the pump stops by itself at the critical level.

## Security question

What happens to the process if the shutdown logic is removed?

When the lab is finished, I will replace this plan with a full write-up based on the [template](../TEMPLATE.md).
