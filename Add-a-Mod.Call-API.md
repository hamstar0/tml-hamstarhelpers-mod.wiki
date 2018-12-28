# How to add a Mod.Call API to your mod: Made simple

### Relevant elements:
1. [ReflectionHelpers](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Helpers/DotNetHelpers/ReflectionHelpers.cs#L24)

### Requisite boilerplate code:

```cs
class MyMod : Mod {
	...

	public override object Call( params object[] args ) {
		if( args == null || args.Length == 0 ) { throw new HamstarException( "Undefined call type." ); }

		string callType = args[0] as string;
		if( callType == null ) { throw new HamstarException( "Invalid call type." ); }

		var methodInfo = typeof(MyModAPI).GetMethod( callType );
		if( methodInfo == null ) { throw new HamstarException( "Invalid call type " + callType ); }

		var newArgs = new object[args.Length - 1];
		Array.Copy( args, 1, newArgs, 0, args.Length - 1 );

		try {
			return ReflectionHelpers.SafeCall( methodInfo, null, newArgs );
		} catch( Exception e ) {
			throw new HamstarException( "!MyMod.Call - Bad API call.", e );
		}
	}
}

public static partial class MyModAPI {
	public static MyModConfigData GetModSettings() {
		return MyModMod.Instance.Config;
	}

	public static void SaveModSettingsChanges() {
		MyModMod.Instance.ConfigJson.SaveFile();
	}

	public static void MyCustomApiMethod() {
		...
	}
}
```

With all of this, you should be able to call any static method in the MyModAPI class by it's method name via. Mod.Call(), using that name as your first (string) argument.

**Note:** To accept null with any arguments with your API methods without SafeCall() throwing an exception, you'll need to apply the `[Nullable]` attribute, like so (from [Barriers](https://github.com/hamstar0/tml-barrier-mod/blob/master/API.cs#L24)):
```cs
public static NpcBarrierEntity CreateNpcBarrier( [Nullable]NPC npc, Vector2 position, float hp, float radius, int defense, float shrinkResistScale, float regenScale ) {
	return NpcBarrierEntity.CreateNpcBarrierEntity( npc, position, hp, radius, defense, shrinkResistScale, regenScale );
}
```
