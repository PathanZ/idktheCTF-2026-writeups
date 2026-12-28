# fortnite world tour

- **Category:** OSINT
- **Points:** 200 (World Tour 2)
- **Author:** Velta
- **Flag format:** `idk{fortnite_location_country}` (lowercase, underscores)
- **Flag (World Tour 2):** `idk{tomato_town_china}`

## The series

Velta's "fortnite world tour" challenges each give a photo and ask "where am I?" The twist: the answers are **Fortnite location names that someone has pinned as joke places on real-world Google Maps**. So the format is `idk{<fortnite_place_name>_<country>}`.

## World Tour 2 — solve

The clue pointed at a food spot ("that was yummy!"). Searching Google Maps places turned up **Tomato Town** — a Fortnite location name dropped as a fast-food pin in **Guangzhou, China**. That matches the `idk{name_country}` pattern:

```
idk{tomato_town_china}
```

## Tool notes

Fortnite joke pins only surface in Maps places search when the query includes the **town name or postcode** (e.g. `"Salty Springs, 82515 Wolfratshausen"`), not when searching a whole country. Street View URLs of the form `https://www.google.com/maps/@?api=1&map_action=pano&viewpoint=LAT,LNG&heading=N` are handy for spot-checking a candidate pin.

## Takeaways

- Read the gimmick before the photo. Once you know the answers are Fortnite names pinned on real maps, the search becomes "find this Fortnite name as a joke pin in the country the photo shows."
- Maps place search is location-scoped — query the specific town/postcode, not the country, to surface user-dropped pins.
