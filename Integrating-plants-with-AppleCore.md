## Plant Growth Ticks

Note: This is only relevant if your Block class either does not extend `BlockCrops` or overrides `BlockCrops.updateTick` without calling `super.updateTick`. If you use the default `BlockCrops.updateTick` implementation, your plant growth ticks will fire the relevant AppleCore events automatically.

A general checklist for manual integration:
- [ ] For each attempted growth tick of your plant, AppleCore's [`PlantGrowthEvent.AllowGrowthTick`](https://github.com/squeek502/AppleCore/blob/master/java/squeek/applecore/api/plants/PlantGrowthEvent.java#L11-L42) should be fired (this can be done by calling [`AppleCoreAPI.dispatcher.validatePlantGrowth`](https://github.com/squeek502/AppleCore/blob/master/java/squeek/applecore/api/IAppleCoreDispatcher.java#L11-L16)).
- [ ] The result of the `PlantGrowthEvent.AllowGrowthTick` event should be handled in the following way:
 * `Event.Result.ALLOW`: always allow the growth tick without condition
 * `Event.Result.DEFAULT`: continue with the conditionals as normal
 * `Event.Result.DENY`: always disallow the growth tick
- [ ] *After* a successful growth tick (and its effects), AppleCore's [`PlantGrowthEvent.GrowthTick`](https://github.com/squeek502/AppleCore/blob/master/java/squeek/applecore/api/plants/PlantGrowthEvent.java#L44-L69) should be fired (this can be done by calling [`AppleCoreAPI.dispatcher.announcePlantGrowth`](https://github.com/squeek502/AppleCore/blob/master/java/squeek/applecore/api/IAppleCoreDispatcher.java#L18-L21)).

An example implementation can be found here: 
* **[squeek/applecore/example/BlockCropsExample.java](https://github.com/squeek502/AppleCore/blob/master/java/squeek/applecore/example/BlockCropsExample.java)**

## Plant Fertilization

To have your plant fire the AppleCore fertilization (bonemeal) events, all that is necessary is the following:

- [ ] Your plant's `Block` class implements `net.minecraft.block.IGrowable`