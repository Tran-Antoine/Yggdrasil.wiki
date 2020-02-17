If you're interested in contributing for the Yggdrasil project, you might want to add new spells or edit existing ones. <br>
In that case, this page is for you! It covers the main aspects of the spell system, as well as a couple of notes on the good and bad practices.
***

### The Spell interface

A spell is defined by 2 elements. <br>
1. A list of `SpellTier`s. Each basic spell must contain 7 tiers.
2. A launcher, representing the object that eventually activates the spell

A default `cast` method is implemented, and should normally not be reimplemented by subclasses. <br>

### The SpellTier interface

Spell tiers define **spell properties**. Whenever a tier `x` spell is cast, the system will ask **every tier from 1 to x included** to "define" properties. A common mistake would be to perform action, such as summoning a fireball directly in the SpellTier implementations. That particular action **must** be performed by the launcher itself. <br>

Concretely, how does one define properties ? Well, the SpellTier interface contains one single method with the following signature:
```java
void definePreLaunchProperties(Player, SpellCreationData<T>)
```
We'll come back to the generic parameter later on. For now, what interests us is the SpellCreationData object itself. Note that the player who casts the spell is also given as a parameter, in case the tier is to define properties according to the player instance at the moment of the creation of the spell. However, **beware**: do not rely on any data from the player object that is likely to change, such as `location`, `velocity`, `health` and so on. The main reason for that is that the spell **might not be launched at the moment the tier defines properties**. Typically, if the spell is storable, casting it will only create a physical representation of the spell (an ItemStack, that is), and the player might use the spell later on, even though the properties are already defined for a while. <br>

### The SpellCreationData class

More to the point, how do we actually set properties ? The answer is within the SpellCreationData object itself. <br>
The latter handles a PropertyMap, that can be used to **set** and **retrieve** various data, linked with a name. For instance, most of the fireball spell tiers define an explosion radius. To do this, we add a "radius" property to the map, as following:
```java
data.setProperty()