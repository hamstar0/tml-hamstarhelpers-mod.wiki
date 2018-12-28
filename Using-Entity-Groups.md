# How to use Entity Groups to query lists of items, NPCs, and projectiles by common characteristics

**API:**
https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/EntityGroups/EntityGroups_API.cs

Current entity group definitions:
* [Items: Accessories](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/EntityGroups/EntityGroups_Defs_Items_Accessories.cs)
* [Items: Equipment](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/EntityGroups/EntityGroups_Defs_Items_Equipment.cs)
* [Items: Misc](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/EntityGroups/EntityGroups_Defs_Items_Misc.cs)
* [Items: Placeables](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/EntityGroups/EntityGroups_Defs_Items_Placeables.cs)
* [Items: Weapons](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/EntityGroups/EntityGroups_Defs_Items_Weapons.cs)
* [NPCs: General](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/EntityGroups/EntityGroups_Defs_NPCs.cs)

These data sets provide the groups (by name) with their sets of items (by `type`), and items (by `type`) with each group (by name) they belong to:
```cs
public partial class EntityGroups {
	...
	public static IReadOnlyDictionary<string, ReadOnlySet<int>> ItemGroups => ModHelpersMod.Instance.EntityGroups._ItemGroups;
	public static IReadOnlyDictionary<string, ReadOnlySet<int>> NPCGroups => ModHelpersMod.Instance.EntityGroups._NPCGroups;
	public static IReadOnlyDictionary<string, ReadOnlySet<int>> ProjectileGroups => ModHelpersMod.Instance.EntityGroups._ProjGroups;

	public static IReadOnlyDictionary<int, ReadOnlySet<string>> GroupsPerItem => ModHelpersMod.Instance.EntityGroups._GroupsPerItem;
	public static IReadOnlyDictionary<int, ReadOnlySet<string>> GroupsPerNPC => ModHelpersMod.Instance.EntityGroups._GroupsPerNPC;
	public static IReadOnlyDictionary<int, ReadOnlySet<string>> GroupsPerProj => ModHelpersMod.Instance.EntityGroups._GroupsPerProj;
}
```

 
**Example code:**
This displays finds all item groups for a given type of item, and performs an action with each of them (from [Nihilism](https://github.com/hamstar0/tml-nihilism-mod/blob/d5597c0c6919a0ed5a4444074543ca5887cc56e7/Data/FiltersAccess_Getters.cs#L10)):

```cs
partial class NihilismFilterAccess {
	internal bool IsItemBlacklisted( Item item ) {
		...
		if( EntityGroups.GroupsPerItem.ContainsKey( item.type ) ) {
			foreach( string grp_name in EntityGroups.GroupsPerItem[item.type] ) {
				...
			}
		}
		...
	}
}
```