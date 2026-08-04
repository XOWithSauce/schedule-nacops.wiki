# Private Investigator

---
## Navigation
> [| Home Page |](https://github.com/XOWithSauce/schedule-nacops/wiki) -
> [| Config Templates |](https://github.com/XOWithSauce/schedule-nacops/wiki/Default-Config-Templates) -
> [| Private Investigator |](https://github.com/XOWithSauce/schedule-nacops/wiki/Private-Investigator) -
---

## Base Logic

- The PI will attempt to be appointed based on the game progression. Roughly 1-3 times a day on average but with increasing frequency through progression.
- PI can investigate you for a maximum of 4 in-game hours
- During Saturday and Sunday the Private Investigator can not be appointed
- Private Investigator gets a random appearance and clothing.
- Private Investigator can rarely use the Phone Call animation and take a call during investigation
- If player is inside a property, Private Investigator can rarely use a custom 'take photos' animation (uses phone to take photos of players property)
- Private Investigator does not notify police of the player even if they violate curfew, sell to customers or commit other petty crimes.
- Private Investigator will try to maintain roughly 8-26 units distance from the player
- If the player is within 80-120 units distance the PI will start warping to nearby player location.
- If the player is in an unreachable location or outside of 120 units distance the Private Investigator will conclude the investigation
- If the player gains any Crime Status, the Private Investigator will conclude the investigation

## Property Heat Logic

Private investigator collects following values during investigation: **proximityDelta**, **sightedAmount**, **investigationDelta**

Each cycle is either 2 or 5 seconds based on PI evaluation logic and randomness.

- proximityDelta: Increases by 1 each cycle when player is within 26 units of PI.
- sightedAmount: Increases by 1 each cycle when player is within 26 units and within the Vision of PI.
- investigationDelta: Increases by 1 each cycle when player is within 26 units and the player is inside a property.
    - (increases for each property separately)

#### Base Heat Change

Base heat change has a random range by default, but increases with evidence gathered.

- **Increase+ 6-9** 
    - PI has been nearby at least 35 times
    - PI has seen the player at least 10 times
    - PI has gained atleast 30 investigation delta on the property
    - Player is inside the property when investigation ends
- **Increase+ 4-6**
    - PI has been nearby at least 20 times
    - PI has seen the player at least 10 times
    - PI has gained atleast 16 investigation delta on the property
    - Player is inside the property when investigation ends
- **Increase + 2-4**
    - PI has been nearby at least 20 times
    - PI has seen the player at least 10 times
    - PI has gained atleast 10 investigation delta on the property
- **Decrease - 1-5**
    - Investigation was active for atleast 1 in-game hour
    - The property heat is greater than 5
    - PI has been nearby at least 20 times
    - PI has seen the player at least 8 times

#### Multiplier

If the PI concludes investigation when player has a Crime Status (e.g. Wanted), the investigation multiplier affects how the property heat rises.

- Under Arrest: 1.2
- Wanted: 1.45
- Wanted Dead or Alive: 1.7


### Example Investigation results

Investigation ends with the player being wanted dead or alive so multiplier is 1.7

PI ends investigation and then evaluates all properties in order:

PI didn't gather evidence and triggers Decrease - 1-5 for the **Sweatshop** -> Random range returns 4.5

> Sweatshop Property heat was 10 before, and its now: 10 - 4.5 * 1.7 = ~2 (2.35)

PI gathered evidence enough to trigger the Increase + 6-9 for **Bungalow** -> Random range returns 7.5

> Bungalow Property Heat was 0 before, and its now: 7.5 * 1.7 = ~13 (12.75)

(etc.)

