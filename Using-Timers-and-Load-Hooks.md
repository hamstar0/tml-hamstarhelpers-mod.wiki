# How to use timers and 'load hooks' to run code when and where you want it (without a spaghetti mess)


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


 
## Load Hooks

To be continued.