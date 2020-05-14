## Fireball

Launches explosive fireball(s) in a specific direction, which corresponds to where the player looks at. <br>
Fireballs do not slow down, they fly at a constant speed. <br>

**Main attribute:** Fire <br>
**Aiming spell:** No <br>
**Base sequence:**

| Fire | Earth |
|  --- |  ---  |

**Tiers:** <br>
| Tier  | Effect        |
|:-----:| ------------- |
| 1     | One fireball is thrown, its direction matches where the caster looks |
| 2     | Greater radius of explosion |
| 3     | The fireball is more damaging      |
| 4     | The spell is storable |
| 5     | The fireball is more damaging |
| 6     | The spell is storable and contains 2 charges
| 7     | The spell is storable and contains 3 charges

**Status: Done**
***

## Phoenix Arrows

Throws lightened arrow(s) in a specific direction, which corresponds to where the player looks at. <br>
Thrown arrows are not affected by gravity, flame particles mark their path <br>

**Main attribute:** Fire <br>
**Aiming spell:** No <br>
**Base sequence:** <br>
| Fire | Air | Air   |
|  --- | --- | ---   |

**Tiers:** <br>
| Tier  | Effect        |
|:-----:| ------------- |
| 1     | One arrow is thrown |
| 2     | The arrow is more damaging |
| 3     | One more arrow is thrown      |
| 4     | Arrows produce a small explosion whenever they land |
| 5     | One more arrow is thrown |
| 6     | Each arrow is more damaging
| 7     | Arrows lock a target when summoned and follow it until they hit a block, an entity, or are removed

**Status: Done**
***

## Incendia

A specific area gets on fire. <br>
The area has a defined radius of action. Every block in that area is susceptible to catch fire. 

**Main attribute:** Fire <br>
**Aiming spell:** Yes <br>
**Base sequence:** <br>
| Fire | Fire | Air   |
|  --- | ---  | ---   |

**Tiers:** <br>
| Tier  | Effect        |
|:-----:| ------------- |
| 1     | The small area targetted catches fire |
| 2     | Greater radius for the targetted area |
| 3     | Greater radius for the targetted area |
| 4     | The very center of the area explodes  |
| 5     | Greater radius for the targetted area |
| 6     | Greater radius for the explosion      |
| 7     | Before catching fire and exploding, a crater is randomly created where the arrow lands. <br>The closer to the center, the deeper the crater |

**Status: Done**
***

## Counterspeed propulsion

Modifies the velocity of the caster to try to "stop" him. If their velocity is sufficiently low, the spell will be able to completely stop them. If their velocity is too high, the player will only be slowed down <br>
In the case of a fall, the `falling distance` property will be recalculated so that the caster takes fall damages according to their velocity. <br>

**Main attribute:** Air <br>
**Aiming spell:** No <br>
**Base sequence:** <br>
| Air | Air   |
| --- | ---   |

**Tiers:** <br>
| Tier  | Effect        |
|:-----:| ------------- |
| 1     | Slows down the player, even stopping him if their velocity is below a certain value `Vmax` |
| 2     | Greater `Vmax`|
| 3     | Greater `Vmax`|
| 4     | When the spell is used, near enemies are "pushed back" from the caster. <br> The closer the enemies from the player, the more powerful the "push back" |
| 5     | Greater `Vmax`|
| 6     | The Spell is storable and contains 2 charges |
| 7     | The Spell is storable and contains 3 charges |

**Status: Done**
***

## Earth tower

Creates a tower made of dirt and grass. Depending on the level of the spell, the location of the wall can be more or less determinable. If the tower is created under the caster, the latter will be propulsed upwards so that they do not get emprisoned by the tower. <br>

**Main attribute:** Earth <br>
**Aiming spell:** Can be <br>
**Base sequence:** <br>
| Earth | Water | Earth |
| ---   | ---   | ---   |

**Tiers:** <br>
| Tier  | Effect        |
|:-----:| ------------- |
| 1     | Creates a tower made of dirt, in front of the player |
| 2     | Greater radius for the tower |
| 3     | Greater height for the tower |
| 4     | The player can now look down, which will create the tower underneath him, propulsing him upwards |
| 5     | Greater height for the tower |
| 6     | The Spell is storable |
| 7     | The spell is an aiming spell |


**Status: In progress**
***

## Burning tornado

Creates a "tornado" of fire that moves relatively quickly in a specific direction, being where the player looks at. <br>
The tornado should basically be a bunch of gravityless falling blocks of fire grouped together, with a given velocity <br>

**Main attribute:** Fire <br>
**Aiming spell:** Can be <br>
**Base sequence:** To be determined

**Tiers:** To be determined, but should include: radius of the tornado, speed of a tornado, and the 7th tier should make the spell and aiming one, which determines where the tornado **appears**. The latter automatically follows the nearest player. 

**Status: Not done**
***

## Rain of fire

A specific area undergoes a "rain of fire". Fire falling blocks with random velocity direction and magnitude spawn above the area aim and are directed downwards. <br>

**Main attribute:** Fire <br>
**Aiming spell:** Yes <br>
**Base sequence:** To be determined

**Tiers:** To be determined, but should include: duration of the rain, the average speed of falling blocks. One tier should also add a small chance that a falling fire block generates a tiny explosion on the landing. 

**Status: Not done**
***

## Wind of fire

Similarly to the `Rain of fire` spell, fire is "thrown". A bunch of gravityless falling blocks of fire is launched in a specific direction, being where the player looks at. All fire blocks randomly spawn around the caster, in a radius of ~7 blocks. Then they are all launched in the defined direction. All velocities are parallel.

**Main attribute:** Fire <br>
**Aiming spell:** No <br>
**Base sequence:** To be determined

**Tiers:** To be determined, but should include: duration of the wind, the average speed of falling blocks. One tier should also add randomization in fire's trajectory

**Status: Not done**
***

## Steamy explosion

A specific area explodes after a brief countdown. The explosion creates a "steam" simulation, which implies that:
- Entities present in the area get damaged as long as they stay in the area because of the heat
- Entities present in the area can barely see what is happening, because of the steam

**Main attribute:** Fire and Water <br>
**Aiming spell:** Yes <br>
**Base sequence:** To be determined

**Tiers:** To be determined

**Status: Not done**
***

## Water prison

A specific area spherical in shape gets completely filled with water after a certain delay. All entities present in the area are significantly slowed down, to the point where even with the area being about 5 blocks radius, they'll end up losing a significant amount of life points if their only solution to escape is to move upwards to find air to breathe. The water should not flow, meaning that the sphere of water should remain intact. A couple of seconds after the prison is empty (when no entity is present inside), it disappears. <br>

**Main attribute:** Water <br>
**Aiming spell:** Yes <br>
**Base sequence:** <br>
| Water | Water | Wind |
| ---   | ---   | ---- |

**Tiers:** <br>
| Tier  | Effect        |
|:-----:| ------------- |
| 1     | Creates a prison, preventing players from using high motion spells |
| 2     | Greater radius of prison |
| 3     | Greater life span of the prison |
| 4     | Greater radius of prison |
| 5     | Greater life span of the prison |
| 6     | Greater radius of prison |
| 7     | Entities caught in the prison are applied a current |

**Status: Done**
***

## Water wall

Builds a wall of water in a specific location, slowing down projectiles and enemies trying to go through it. Depending on the tier, the spell might also allow the caster to "climb" the water wall. <br>

**Main attribute:** Water <br>
**Aiming spell:** Can be <br>
**Base sequence:** To be determined

**Tiers:** To be determined, but should include: size of the wall (width and height), ability to slow down projectiles, and one tier should allow the caster to "climb" the wall quickly.

**Status: Not done**
***

## Flying rock

Throws a rock made of several falling blocks of stone in a specific direction. The entities caught by the rock mid-air are drifted away, pushed by the rock. 

**Main attribute:** Water <br>
**Aiming spell:** Can be <br>
**Base sequence:** To be determined <br>
**Cancelled spells type:** high motion spells <br>

**Tiers:** To be determined

**Status: In progress**
***

## Freezing

All water blocks near the caster become ice.

**Main attribute:** Water <br>
**Aiming spell:** No <br>
**Base sequence:** To be determined <br>

**Tiers:** <br>
| Tier  | Effect        |
|:-----:| ------------- |
| 1     | Near water blocks temporarily become ice |
| 2     | Greater icing time |
| 3     | Greater range of blocks |
| 4     | Entities near water are surrounded by ice |
| 5     | Greater icing time |
| 6     | Greater range of blocks |
| 7     | Transformed blocks don't come back to liquid state |

**Status: Done**
***

## Air bullet

Throws a shulker bullet towards where the player looks.

**Main attribute:** Air <br>
**Aiming spell:** No <br>
**Base sequence:** 
| Air | Fire |
| --- | ---  |

**Tiers:** <br>
| Tier  | Effect        |
|:-----:| ------------- |
| 1     | Throws a bullet. Its trajectory is flattened |
| 2     | A tiny explosion is produced at the landing |
| 3     | The bullet goes faster |
| 4     | The spell is now storable and contains 2 charges |
| 5     | The spell contains 3 charges |
| 6     | 2 bullets are thrown |
| 7     | 3 bullets are thrown |

**Status: Done**
***