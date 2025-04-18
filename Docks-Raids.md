# Docks Raids
---
## Navigation
> [| Home Page |](https://github.com/XOWithSauce/schedule-nacops/wiki) -
> [| Docks Raids |](https://github.com/XOWithSauce/schedule-nacops/wiki/Docks-Raids) -
> [| Private Investigator |](https://github.com/XOWithSauce/schedule-nacops/wiki/Private-Investigator) -

---

Session Heat: 

Value which the Private Investigator increases or decreases. (Starts at 0 when save is loaded)

When the Private Investigator is monitoring you actively and you enter the Docks Warehouse, this will increase the Session Heat by 8.

When the Private Investigator is monitoring you actively and the investigation ends by expire, death, flee, etc. This will decrease Session Heat by 1

When the Session Heat is over 20, the player being in the Warehouse and also 30% chance is met a Docks Raid will be started.

The Docks Raid Event must wait for Police Officers to gather at the Police Station before sending the Police Patrol.

---

Docks Raid Event:
1. First the screen will show a red warning
2. You gain an Investigated status
3. Police car is dispatched to the Warehouse
4. Cinematic view of the police arriving will play and the event begins
5. You will be teleported after the Cinematic event to the Default Spawn point in Warehouse

During the Event:
1. 2 Cops will spawn in the warehouse next to Pots and they will begin destroying them.
2. You must kill the cops to stop them from doing this.
3. Each Cop can destroy at maximum 6 pots.
4. Cops will despawn automatically if dead or knocked out or reached maximum pots.



---

Known Bugs:

If the Police Station tries to spawn a car at the same timeframe as the Police Car is supposed to be dispatched to warehouse, this will prevent the cinematic from running and the function will bug out - preventing the raid police from spawning and cinematic from playing.
- Fix quit to main menu - load last save of that file... -> Resets also session heat