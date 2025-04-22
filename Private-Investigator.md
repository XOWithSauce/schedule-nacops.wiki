# Private Investigator

---
## Navigation
> [| Home Page |](https://github.com/XOWithSauce/schedule-nacops/wiki) -
> [| Docks Raids |](https://github.com/XOWithSauce/schedule-nacops/wiki/Docks-Raids) -
> [| Private Investigator |](https://github.com/XOWithSauce/schedule-nacops/wiki/Private-Investigator) -

---

## Base Logic

- The PI will attempt to be appointed based on the game progression. Roughly 3 times a day on average.
- PI can investigate you for a maximum of 120 seconds
- During Saturday and Sunday the Private Investigator can not be appointed
- Private Investigator gets their own clothing in order to disquise better
- During Curfew the Private Investigator can't see the player but will based on game progression, toggle their vision and see the player.
- Private Investigator will try to maintain ~25 units distance from the player during which they monitor and look at the player.
- If the player is within 90-140 units distance the PI will start warping to nearby player location.
- If the player is in an unreachable location or outside of 140 units distance the Private Investigator will conclude the investigation
- If the player gains any Crime Status, the Private Investigator will conclude the investigation

## Session Heat Logic
- **+6-8** when the Private Investigator concludes an investigation and you are still in Warehouse and you've been seen enough times
- **+1-3** when the Private Investigator concludes an investigation and you've been seen frequently and stayed long inside the Warehouse even if you're not currently in the Warehouse.
- **-1-3** when the investigation ends and none of the above occured


### Example of how Private Investigator eyes start glowing
[https://imgur.com/a/fME0ga3](https://imgur.com/a/fME0ga3)