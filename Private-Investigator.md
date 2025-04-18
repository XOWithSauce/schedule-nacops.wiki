# Private Investigator

---
## Navigation
> [| Home Page |](https://github.com/XOWithSauce/schedule-nacops/wiki) -
> [| Docks Raids |](https://github.com/XOWithSauce/schedule-nacops/wiki/Docks-Raids) -
> [| Private Investigator |](https://github.com/XOWithSauce/schedule-nacops/wiki/Private-Investigator) -

---

## Base Logic

- The PI will attempt to be appointed based on the game progression. Roughly 3 times a day on average.
- PI can investigate you for a maximum of 180 seconds
- During Saturday and Sunday the Private Investigator can not be appointed
- Private Investigator gets their own clothing in order to disquise better
- During Curfew the Private Investigator can't see the player but will based on game progression, toggle their vision and see the player.
- Private Investigator will try to maintain a 20 units distance from the player during which they monitor and look at the player.
- If the player is within 100 units distance the PI will start navigating to players nearby position.
- If the player is in an unreachable location or outside of 100 units distance the Private Investigator will undisquise and resume their previous behaviour
- When the Private Investigator stops their investigation with player entering the Docks Warehouse, this increases Session Heat by 8.
- When the Private Investigator stops their investigation with the player running away (outside 100 units) or entering any unreachable location, this decreases the session heat by 1.