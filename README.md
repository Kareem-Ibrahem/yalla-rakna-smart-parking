# Yalla Rakna — smart parking

**Graduation team project · Mansoura University**

Yalla Rakna explored a practical problem: drivers need to know whether a parking space is available before they arrive. The project connected sensor-based occupancy detection to a mobile parking workflow.

![Physical smart-parking prototype with marked bays, miniature roads and a barrier](assets/prototype.png)

*Original project photo: the team’s physical parking demonstrator.*

## My contribution

I contributed to the embedded side: detecting whether a parking space was occupied and communicating that state so the application could show availability.

## System flow

```text
Parking-space sensor → occupancy state → status update → mobile interface
```

My embedded work focused on turning a sensor reading into an availability update. The wider team project covered viewing and reserving parking slots; those app features are separate from my embedded contribution.

## What this repository contains

This is a portfolio case study, not the original team code or a reproducible hardware release. The team report, source code and private data are not included. No production deployment or measured performance improvement is claimed.
