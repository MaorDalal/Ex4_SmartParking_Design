# Smart campus parking: the design

UML design of a campus parking system: booking a spot, the camera at the gate, charging electric cars, and fines that can be appealed.

Course project at Braude College of Engineering by Maor Dalal and Neta Baron. The booking part later became a working app: [smart-campus-parking-ex6](https://github.com/MaorDalal/smart-campus-parking-ex6).

## Two students, one spot

<picture><source media="(prefers-color-scheme: dark)" srcset="pictures/reservation-dark.webp"><img src="pictures/reservation-light.webp" width="100%" alt="Sequence diagram. A student reserves spot EV-04: the controller reads the spot's version and calls tryReserve with it. If that works, a 15-minute reservation is created. If another student was faster, an error is shown. Later the gate camera reports the car and the gate opens, or the reservation is cancelled."></picture>

When two students go for the last spot at the same moment, both see it as free. So the system also reads the spot's `version`, and `tryReserve` works only if that version is still the current one. The first student gets the spot, and the second is told it was just taken.

The lower half is the gate. If the camera sees the car within 15 minutes, the gate opens. If not, the reservation is cancelled.

## The other diagrams

| Diagram | What it shows |
|---|---|
| [Classes](diagrams/class_diagram_ecb.png) | Everything in the system, split into screens and devices, controllers, and data |
| [Fines and appeals](diagrams/activity_appeal.png) | From a guard spotting a badly parked car to the decision on the appeal |
| [Charger fine](diagrams/sequence_idle_penalty_ecb.png) | A charged car that stays in the bay for more than 30 minutes gets a fine, even if it was unplugged |

[ARCHITECTURE.md](ARCHITECTURE.md) explains the design decisions, and [SYSTEM_STORY.md](SYSTEM_STORY.md) lists all the rules of the system.
