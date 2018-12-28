# How to use timers and 'promises' to run code when and where you want it (without a spaghetti mess)


## Timers

To use timers, you'll largely just be calling `Timers.SetTimer(...)` (return `false` from the `action` parameter to prevent looping). Ticks are in units of 1/60 second.

**Definition:**
https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Timers/Timers.cs#L40

```cs
public class Timers {
	...
	public static void SetTimer( string name, int tickDuration, Func<bool> action ) ...
	...
}
```

**Example code:**
This adds a failsafe against excessive inputs while attempting to scroll through an interface in this mod (from [Extensible Inventory](https://github.com/hamstar0/tml-extensibleinventory-mod/blob/13b74b3631adf10dbb95f74da5a2537c051d45dc/Inventory/InventoryBook_UI.cs#L9)):

```cs
partial class InventoryBook {
	...
	public bool ScrollPageUp( Player player ) {
		...
		if( Timers.GetTimerTickDuration("ExtensibleInventoryPageScroll") > 0 ) {
			return false;
		}
		
		...

		Timers.SetTimer( "ExtensibleInventoryPageScroll", 10, () => {
			return false;
		} );

		return true;
	}
	...
}
```


 
## Promises

Promises allow you to run code within a context, awaiting the onset of said context if needed (otherwise, the code will run immediately). Pre-defined contexts include:
* [Post mod load](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L7) - Equivalent to running code inside a [Mod.PostAddRecipes](http://blushiemagic.github.io/tModLoader/html/class_terraria_1_1_mod_loader_1_1_mod.html#aa4117ae9725d19222ce13de255ca3034) override (currently).
* [Post mod unload](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L19) - Equivalent to running code inside a [Mod.Unload](http://blushiemagic.github.io/tModLoader/html/class_terraria_1_1_mod_loader_1_1_mod.html#af95f63f91b0a1d257d56ac059bbd7854) override.
* [World load once](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L30), [world load each](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L105), [post-world load once](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L42) and [each](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L116) - Runs code when a world has 'loaded' (meaning it's able to have players running around in it). Use the 'Once' methods to run code only for the current world, and 'Each' for each world a player loads.
* [World unload once](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L54), [world unload each](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L127) - Equivalent to running code inside a [Mod.PreSaveAndQuit](http://blushiemagic.github.io/tModLoader/html/class_terraria_1_1_mod_loader_1_1_mod.html#a3dc3da5f2b4d76789764639cf5e91c6d) override, or else when the server shuts down (server-side).
* [Post-world unload once](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L66), [post-world unload each](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L138) - Equivalent to running code when the main menu becomes active, but *after* a world has been active/loaded.
* [World-in-play once](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L78), [each](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L149) - Called when a player is actually in the game and is synchronized.
* [Safe world load once](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L90), [each](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Promises/Promises_ContextAPI.cs#L160) - Called 2 seconds after a world is 'in play' (see above), to ensure certain loading processes properly complete (e.g. time of day).

 
### Custom Promises:

If you want to use promises with your own code, you'll be using [Promises.AddValidatedPromise](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/62cd17e29a1762cb4a8c6ac196cbb1c1637775e9/Services/Promises/Promises_CustomAPI.cs#L47) and [Promises.TriggerValidatedPromise](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/62cd17e29a1762cb4a8c6ac196cbb1c1637775e9/Services/Promises/Promises_CustomAPI.cs#L81), as seen below.

 
**Example code:**
```cs
class PlayerPromiseArguments : PromiseArguments {
	public int Who;
}

class ModHelpersPlayer : ModPlayer {
	internal readonly static object MyValidatorKey;
	internal readonly static PromiseValidator LoadValidator;
	internal readonly static PromiseValidator SaveValidator;
	
	static ModHelpersPlayer() {
		ModHelpersPlayer.MyValidatorKey = new object();
		ModHelpersPlayer.LoadValidator = new PromiseValidator( ModHelpersPlayer.MyValidatorKey );
		ModHelpersPlayer.SaveValidator = new PromiseValidator( ModHelpersPlayer.MyValidatorKey );
	}
	
	...
	
	public override void Load( TagCompound tags ) {
		var args = new PlayerPromiseArguments { Who = this.player.whoAmI };
		...
		Promises.TriggerValidatedPromise( ModHelpersPlayer.LoadValidator, ModHelpersPlayer.MyValidatorKey, args );
		...
	}

	
	public override void OnEnterWorld( Player player ) {
		Promises.AddValidatedPromise<PlayerPromiseArguments>( ModHelpersPlayer.LoadValidator, ( args ) => {
			...
			return false;
		} );
		...
	}
}

```
