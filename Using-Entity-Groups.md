# How to use Entity Groups to query lists of items, NPCs, and projectiles by common characteristics

**API:**
https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/EntityGroups/EntityGroups.cs

**Definitions:**
https://github.com/hamstar0/tml-hamstarhelpers-mod/tree/master/Services/EntityGroups/Definitions


 
**Example code:**
This displays finds all item groups for a given type of item, and performs an action with each of them (from [Nihilism](https://github.com/hamstar0/tml-nihilism-mod/blob/master/Data/FiltersAccess_Getters.cs#L10)):

```cs
partial class NihilismFilterAccess {
	internal bool IsItemBlacklisted( Item item ) {
		...
		IReadOnlySet<string> grpsPerItem;

		if( EntityGroups.TryGetGroupsPerItem( item.type, out grpsPerItem ) ) {
			foreach( string grpName in grpsPerItem ) {
				...
			}
		}
		...
	}
}
```