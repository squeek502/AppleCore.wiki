Note: This is only relevant if your Block class either does not extend `BlockCrops` or overrides `BlockCrops.updateTick` without calling `super.updateTick`.

### Crop integration
A general checklist:
- [ ] For each attempted growth tick of your crop, AppleCore's [`PlantGrowthEvent.AllowGrowthTick`](https://github.com/squeek502/AppleCore/blob/f5270a6ab3a36c6abfb67b245f6e3b1aa76949b0/java/squeek/applecore/api/plants/PlantGrowthEvent.java#L11-L42) should be fired (this can be done by calling [`AppleCoreAPI.dispatcher.validatePlantGrowth`](https://github.com/squeek502/AppleCore/blob/f5270a6ab3a36c6abfb67b245f6e3b1aa76949b0/java/squeek/applecore/api/IAppleCoreDispatcher.java#L11-L16)).
- [ ] The result of the `PlantGrowthEvent.AllowGrowthTick` event should be handled in the following way:
 * `Event.Result.ALLOW`: always allow the growth tick without condition
 * `Event.Result.DEFAULT`: continue with the conditionals as normal
 * `Event.Result.DENY`: always disallow the growth tick
- [ ] *After* a successful growth tick (and its effects), AppleCore's [`PlantGrowthEvent.GrowthTick`](https://github.com/squeek502/AppleCore/blob/f5270a6ab3a36c6abfb67b245f6e3b1aa76949b0/java/squeek/applecore/api/plants/PlantGrowthEvent.java#L44-L69) should be fired (this can be done by calling [`AppleCoreAPI.dispatcher.announcePlantGrowth`](https://github.com/squeek502/AppleCore/blob/f5270a6ab3a36c6abfb67b245f6e3b1aa76949b0/java/squeek/applecore/api/IAppleCoreDispatcher.java#L18-L21)).

Here is an example implementation ([source file for this example can be found here](https://github.com/squeek502/AppleCore/blob/master/java/squeek/applecore/example/BlockCropsExample.java)):
```java
public class BlockCropsExample extends BlockCrops
{
	// abstract the AppleCoreAPI reference into an Optional.Method so that AppleCore is not a hard dependency
	@Optional.Method(modid = "AppleCore")
	public Event.Result validateAppleCoreGrowthTick(World world, int x, int y, int z, Random random)
	{
		return AppleCoreAPI.dispatcher.validatePlantGrowth(this, world, x, y, z, random);
	}

	// abstract the AppleCoreAPI reference into an Optional.Method so that AppleCore is not a hard dependency
	@Optional.Method(modid = "AppleCore")
	public void announceAppleCoreGrowthTick(World world, int x, int y, int z)
	{
		AppleCoreAPI.dispatcher.announcePlantGrowth(this, world, x, y, z);
	}

	/**
	 * A custom updateTick implementation (that doesn't call super.updateTick)
	 * will not fire the AppleCore events that get inserted into BlockCrops.updateTick,
	 * which means that the custom implementation will need to fire and handle them
	 */
	@Override
	public void updateTick(World world, int x, int y, int z, Random random)
	{
		// get the result of the event
		Event.Result allowGrowthResult = Event.Result.DEFAULT;
		if (Loader.isModLoaded("AppleCore"))
		{
			allowGrowthResult = validateAppleCoreGrowthTick(world, x, y, z, random);
		}

		// note: you could return early here if plant growth is the only thing
		// that this method does. This would allow for skipping the allowGrowthResult == Event.Result.DEFAULT
		// check in the template below, changing it to: allowGrowthResult == Result.ALLOW || (DEFAULT CONDITIONS)
		if (allowGrowthResult == Event.Result.DENY)
			return;

		// for each growth requirement/conditional in updateTick, the following  template should be applied:
		// allowGrowthResult == Result.ALLOW || (allowGrowthResult == Result.DEFAULT && (DEFAULT CONDITIONS))
		// this follows the PlantGrowthEvent.AllowGrowthTick specifications:
		//  - Event.Result.ALLOW means to always allow the growth tick without condition
		//  - Event.Result.DEFAULT means to continue with the conditionals as normal
		//  - Event.Result.DENY means to always disallow the growth tick
		if (allowGrowthResult == Event.Result.ALLOW || (allowGrowthResult == Event.Result.DEFAULT && world.getBlockLightValue(x, y + 1, z) >= 9))
		{
			int meta = world.getBlockMetadata(x, y, z);

			if (meta < 7)
			{
				// same template as above is applied here, but the default conditional is
				// moved into a variable for clarity
				boolean defaultGrowthCondition = random.nextInt(50) == 0;
				if (allowGrowthResult == Result.ALLOW || (allowGrowthResult == Result.DEFAULT && defaultGrowthCondition))
				{
					++meta;
					world.setBlockMetadataWithNotify(x, y, z, meta, 2);

					// *After* the actual growth occurs, we simply let everyone know that it happened
					if (Loader.isModLoaded("AppleCore"))
					{
						announceAppleCoreGrowthTick(world, x, y, z);
					}
				}
			}
		}
	}
}
```