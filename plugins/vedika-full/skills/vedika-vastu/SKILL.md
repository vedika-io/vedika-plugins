---
name: vedika-vastu
description: Use for Vastu Shastra questions about a house, flat, office or plot, such as checking where rooms sit, auditing a floor plan, projecting the mandala on a plot, generating a plan from a brief, or running many assessments as a job.
---

# Vastu with Vedika

Vastu reads a **building**, never a birth chart. Ask for directions, not birth details.

## What to get first

- For each room, the compass zone it is really in (N, NE, E, SE, S, SW, W, NW or centre), measured from true north
  if the person has it.
- For a plot, its outline as points, and the bearing of north.
- For a new plan, plot size, facing, floors and the room list (bedrooms, toilets, pooja, parking and so on).

Do not guess a zone from a description such as "the back room". Ask.

## Which tool

| Need | Tool |
|---|---|
| One room in one zone | `vastu_room_placement` |
| A whole home at once | `vastu_audit_floor_plan` |
| Mandala grid on a plot | `vastu_mandala_project` |
| A plan from a brief | `vastu_generate_plan` |
| Reference tables (billed) | `vastu_reference` |
| Many homes or reports | `vastu_job_submit`, then `vastu_job_status` and `vastu_job_results` |

`vastu_declination` is a coarse, unverified estimate for India. Never present it as a calibrated compass correction.

## Money and jobs

These calls charge the person's Vedika wallet, except reading a job's status, results and files. Before submitting a
job, say how many items it has and the maximum charge it quotes, and wait for a yes. Keep the same
`idempotencyKey` when retrying the same job, so it is not billed twice.

Report what the tool returned: the verdict, how serious it is and the suggested remedy. Do not add structural,
electrical or legal advice as if Vastu had checked it.
