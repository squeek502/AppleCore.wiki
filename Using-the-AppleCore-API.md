### Events
A brief overview of the types of things that can be done with the currently implemented events:

* [Modify food values, react to food being eaten, or control food stats changes](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/food/FoodEvent.java)
* Control how the [exhaustion](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/hunger/ExhaustionEvent.java), [health regen](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/hunger/HealthRegenEvent.java), and [starvation](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/hunger/StarvationEvent.java) mechanics work
* [Control or react to plant growth ticks](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/plants/PlantGrowthEvent.java)
* [Control or react to plant fertilization (bonemealing)](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/plants/FertilizationEvent.java)

The events added by AppleCore are used in the same way as Forge events. They are also fired on the Forge event bus, so the event handler should be registered using ```MinecraftForge.EVENT_BUS.register```.
```java
	@SubscribeEvent
	public void onFoodEaten(FoodEvent.FoodEaten event)
	{
		if (event.hungerAdded >= 1)
			event.player.heal(1);
	}
```

All of the available events can be found [in the various subpackages of the AppleCore API package](https://github.com/squeek502/AppleCore/tree/HEAD/java/squeek/applecore/api), and example usage of each event can be found [in the AppleCore example package](https://github.com/squeek502/AppleCore/tree/HEAD/java/squeek/applecore/example).

### Accessor
The [```AppleCoreAPI.accessor```](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/AppleCoreAPI.java#L11) can be used to retrieve various values dealing with food/hunger mechanics/etc. 
```java
	return AppleCoreAPI.accessor.isFood(itemStack);
```

A list of [available methods can be found in the ```IAppleCoreAccessor``` interface](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/IAppleCoreAccessor.java).

### Mutator
The [```AppleCoreAPI.mutator```](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/AppleCoreAPI.java#L12) can be used to modify various values dealing with food/hunger mechanics/etc.
```java
	AppleCoreAPI.mutator.setHunger(player, 10);
```

A list of [available methods can be found in the ```IAppleCoreMutator``` interface](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/IAppleCoreMutator.java).

### Dispatcher
The [```AppleCoreAPI.dispatcher```](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/AppleCoreAPI.java#L13) can be used to fire AppleCore events in a standardized way.
```java
	Event.Result allowGrowthResult = AppleCoreAPI.dispatcher.validatePlantGrowth(this, world, x, y, z, random);
```

A list of [available methods can be found in the ```IAppleCoreDispatcher``` interface](https://github.com/squeek502/AppleCore/blob/HEAD/java/squeek/applecore/api/IAppleCoreDispatcher.java).

#### Further Reading

> * [[Integrating food items with AppleCore]]
> * [[Integrating plants with AppleCore]]