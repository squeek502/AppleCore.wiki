### Stuff that AppleCore does on its own

* Syncs the value of saturation, exhaustion, and difficulty setting to the client
* Adds a [visualization of saturation to the HUD](http://zippy.gfycat.com/PowerfulDeafeningHarvestmen.gif) (gold outline around hunger bars; can be disabled by the client)
* Adds a [visualization of exhaustion to the HUD](http://zippy.gfycat.com/ShimmeringYearlyCicada.gif) (progress bar behind the hunger bar; can be disabled by the client)
* Adds [food value information to tooltips while holding SHIFT](http://i.imgur.com/X9d4BHV.png) (can be disabled by the client)
* Adds a [visualization of potential hunger/saturation restored while holding food](http://zippy.gfycat.com/PowerfulDeafeningHarvestmen.gif) (can be disabled by the client)
* Adds hunger/saturation/exhaustion info to the debug overlay (F3)
* Adds a `/hunger [player] <value>` server command that sets the hunger of either the command sender or the specified player to the specified value
* Fixes eating/drinking animation speed when the duration is changed in the Forge event `PlayerUseItemEvent.Start`

### Stuff that can be done with AppleCore

* See [[Using the AppleCore API]]