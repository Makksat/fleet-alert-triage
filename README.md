# Fleet Alert Triage

Idea-stage submission for the **Many robots, one human** track at the KVA Robotics & Physical AI Hackathon.

A night operator supervising a cleaning fleet needs to know when to call a technician, when to wait, and what maintenance should inspect in the morning. Fleet Alert Triage groups repeated events, ranks incidents by whether they are likely to need intervention, and explains each call. The operator sets a budget for routine calls. Safety alerts bypass that budget.

## What the logs show

The public Pudu dataset contains 147,488 log entries from 46 robots. Between 20:00 and 07:00 in the dataset timestamps, one robot generated **158 of 247 messages marked Fatal (64%)**. All 158 involved a full wastewater tank or a failed drain. The count includes repeated messages. Intervention records would be needed to measure how often a technician was required.

## Proposed operator workflow

1. **During the shift** — receive a call with the robot, fault, retry history, and suggested check.
2. **At 07:00** — review a handover with recurring faults, unresolved incidents, and robots that need inspection.

The first pilot would target a cleaning contractor paying for overnight support. It would measure operator time and unnecessary calls per shift alongside missed interventions.

This repository contains the pitch abstract and prototype plan. The model and pilot are proposed.

- [Pitch abstract](ABSTRACT.md)
- [Prototype and evaluation plan](PLAN.md)
- [Pudu operation logs, DOI 10.57967/hf/8635 (CC BY 4.0)](https://doi.org/10.57967/hf/8635)
