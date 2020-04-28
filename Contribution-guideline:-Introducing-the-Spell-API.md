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
`T` is defined at the class level, that is: `SpellCreationData<T extends SpellLauncher>`, but we'll come back to that generic parameter later on. For now, what interests us is the SpellCreationData object itself. Note that the player who casts the spell is also given as a parameter, in case the tier is to define properties according to the player instance at the moment of the creation of the spell. <br>
However, **beware**: you should never rely on any data coming from the player object that is **likely to change** through time, such as `location`, `velocity`, `health` or any other value of the kind. The main reason for that is that the spell **might not be launched at the moment the tier defines properties**. Typically, if the spell is storable, casting it will only create a physical representation of the spell (an ItemStack, that is), and the player might use the spell later on, even though the properties are already defined for a while. <br>

### The SpellCreationData class

More to the point, how do we actually set properties ? The answer is within the SpellCreationData object itself. <br>
The latter handles a PropertyMap, that can be used to **set** and **retrieve** various data, linked with a name. For instance, most of the fireball spell tiers define an explosion radius. To do this, we add a "radius" property to the map, as following:
```java
data.setProperty("radius", 2);
```
Since the tiers define properties orderly, if the tier `x` sets radius to `2`, and then the following resets it to `3`, the resulting value for the `radius` property will be `3`. <br>

On the other hand, actions can also be added to the data object. The latter contains two lists of `BiConsumer<Player, T>`, one for the actions to perform **before** launching the spell, the other for the actions to perform **after** launching the spell. <br>
Here is where the generic `T` is important. Most of the time, SpellCreationData objects **can be let untyped**, which means that `T` represents whatever `SpellLauncher`. In other case, often when adding **post actions**, the developer might need a specific type of launcher, in order to access its specific methods for instance. In that case:
- The Spell must specify the type of launcher through its generic parameter
- The SpellTiers involved must specify the type of launcher through its generic parameter
- The SpellLauncher in question must also specify the type of launcher, being itself. The outcome for that particular implementation should look like:
```java
public class MyLauncher implements SpellLauncher<MyLauncher>
```

### The SpellLauncher class

Eventually, the SpellLauncher class is where all comes together. This is exclusively where the spell logic is to be written, involving summoning the entities, placing the blocks, creating particles, and so on. Obviously, it's also where properties previously set should be retrieved and used in the logic. <br>
To get a property, use the following code:
```java
MyProperty property = data.getPropertyMap().getProperty("propertyName", MyProperty.class);
```
Null is returned if the property was not set. If you're unsure whether the property has been defined or not, you can use the following:
```java
MyProperty property = data.getPropertyMap().getOrDefault("propertyName", new MyProperty());
```
Make sure you use the fitting wrapper when retrieving a primitive value:
```java
int radius = data.getPropertyMap().getProperty("radius", Integer.class /*and not int.class*/)
```

One important aspect that has not been mentioned yet is the `location` property. You've certainly noticed that the Spellcaster item is a bow, and that some spells actually require the caster to throw an arrow to determine the location where the spell is to be summoned. That location is **automatically** defined through an existing property named `location`, and corresponds to a Vector3d object. If the spell does not require any aiming, its value is null. <br>
Since it is usually unlikely that retrieving a property returns a `null` element, it was deliberately chosen not to use `Optional`s. In case you need them, you can always manually wrap the property:
```java
Vector3d center = Optional.ofNullable(data.getPropertyMap.getProperty("location", Vector3d.class)).orElse(Vector3d.ZERO);
```

Along with `location`, there is another default property that can exploit: a `MagicUser` representing who cast the spell. Basically, `map.getProperty("caster", MagicUser.class).getUUID().equals(caster.getUniqueId())` will always be true.
 
Here is a quick example:

```java
public class MyLauncher implements SpellLauncher<MyLauncher> {
    
    @Override
    public LaunchResult commonLaunch(SpellCreationData<MyLauncher> data, Player caster) {
        PropertyMap map = data.getPropertyMap();
        MagicUser user = map.getProperty("caster", MagicUser.class);
        /* The following 'message' property MUST be set by one of your tiers. It isn't a default 
           one, it's there just for the example */
        String message = map.getProperty("message", String.class); 
        Vector3d position = Optional.ofNullable(map.getProperty("location", Vector3d.class))
                                    .orElse(caster.getPosition());
        caster.sendMessage(Text.of(message));
        caster.sendMessage(Text.of("Spell cast from location : " + position));
        caster.sendMessage(Text.of("User has access to the following spells : " + user.getSpells()));
        return LaunchResult.SUCCESS;
    }
}
```

### The SpellCaster and AbstractSpellCaster classes

Once you're done with the logic of your spell, it is finally time to wrap it into a `SpellCaster` that can, later on, be provided to a `MagicUser`. We recommend you create a new class that extends `AbstractSpellCaster`, which will allow you to define what spell is linked to it, what sequence is required, and what cost manawise the spell represents, depending on several factors, such as `tier` and `time`. Here is an example:

```java
public class MySpellCaster extends AbstractSpellCaster {

    @Override
    protected Supplier<Spell> loadGenerator() {
        return MySpell::new;
    }

    @Override
    protected List<ElementType> loadSequence() {
        return Arrays.asList(
                ElementType.EARTH,
                ElementType.WATER,
                ElementType.FIRE
        );
    }

    @Override
    protected List<Integer> loadLocationRequiredTiers() {
        return Arrays.asList(6, 7);
    }

    @Override
    protected BiFunction<Float, Integer, Float> loadManaUsage() {
        return YggdrasilMath.instantStandardPolynomialFunction(50);
    }
}
```
Let us break this down. <br>
* `loadGenerator()` asks **how** to generate a spell, through a supplier
* `loadSequence()` defines what sequence of elements must be performed to cast the spell
* `loadLocationRequiredTiers()` is an optional function that defines which tiers require aiming, thus the `location` property. Every tier flagged with this property will cause the `SpellTriggerItem` to wait when the bow is clicked, until the arrow is thrown and reaches something, or is manually stopped mid-air by the player through another right click.
* `loadManaUsage()` defines what the cost of the spell is, depending on how many ticks went by since the casting of the spell, and what tier the spell is cast with. `YggdrasilMath.instantStandardPolynomialFunction(float)` provides a standard cost that is only effective at `t=0` (that is, at the exact moment the spell is cast), and increases exponentially the higher the tier gets

