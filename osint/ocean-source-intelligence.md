# Ocean Source Intelligence

- **Category:** OSINT
- **Points:** 300
- **Author:** (idktheCTF 2026)
- **Flag:** `idk{deans_blue_hole}`

## Challenge

A single photo of a dive site — a dark circular drop-off beside pale shallows, a limestone cliff, and a floating freediving platform.

## Solve

The combination of features is distinctive: a near-perfect circular deep hole ringed by shallow light-blue water, a limestone headland, and a competition freediving platform. That's **Dean's Blue Hole** on Long Island, Bahamas — one of the deepest blue holes in the world and a well-known freediving spot.

The flag is just the location name in the event's `idk{name}` style:

## Flag

```
idk{deans_blue_hole}
```

## Takeaways

- For geolocation, lead with the most distinctive combined feature, not any single one. A circular drop-off + freediving platform + limestone cliff narrows to one famous site fast.
- When the answer is a place, try the plain location name in the flag format before anything fancier.
