### Events
The events added by AppleCore are used in the same way as Forge events. They are fired on the Forge event bus, so the event handler should be registered using ```MinecraftForge.EVENT_BUS.register```.
```java
	@SubscribeEvent
	public void onFoodEaten(FoodEvent.FoodEaten event)
	{
		if (event.hungerAdded >= 1)
			event.player.heal(1);
	}
```

All of the available events can be found [in the various subpackages of the AppleCore API package](https://github.com/squeek502/AppleCore/tree/master/java/squeek/applecore/api), and example usage of each event can be found [in the AppleCore example package](https://github.com/squeek502/AppleCore/tree/master/java/squeek/applecore/example).

### Accessor
The [```AppleCoreAPI.accessor```](https://github.com/squeek502/AppleCore/blob/master/java/squeek/applecore/api/AppleCoreAPI.java#L11) can be used to retrieve various values dealing with food/hunger mechanics/etc. 
```java
	return AppleCoreAPI.accessor.isFood(itemStack);
```

A list of [available methods can be found in the ```IAppleCoreAccessor``` interface](https://github.com/squeek502/AppleCore/blob/master/java/squeek/applecore/api/IAppleCoreAccessor.java).

### Mutator
The [```AppleCoreAPI.mutator```](https://github.com/squeek502/AppleCore/blob/master/java/squeek/applecore/api/AppleCoreAPI.java#L12) can be used to modify various values dealing with food/hunger mechanics/etc.
```java
	AppleCoreAPI.mutator.setHunger(player, 10);
```

A list of [available methods can be found in the ```IAppleCoreMutator``` interface](https://github.com/squeek502/AppleCore/blob/master/java/squeek/applecore/api/IAppleCoreMutator.java).