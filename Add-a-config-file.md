# How to add a config file to your mod

### Relevant elements:
1. [JsonConfig](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/ca4a08f1ac51fd28805b7c5e02e60370e9c5e777/Components/Config/JsonConfig.cs#L9) class.
1. [ConfigurationDataBase](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/d5161baddd0399faeaa461b7333f7de934c585c7/Components/Config/ConfigurationDataBase.cs#L5) class.
1. [PacketProtocolRequestToServer](https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/5c92b415844b602af9d89044dbac0471ea5eabae/Components/Network/Interfaces.cs#L104) class.

### Requisite boilerplate code:
```cs
class MyMod : Mod {
	public static MyMod Instance { get; private set; }

	public JsonConfig<MyModConfigData> ConfigJson { get; private set; }
	public MyModConfigData Config { get { return this.ConfigJson.Data; } }
	
	public MyMod() {
		this.ConfigJson = new JsonConfig<MyModConfigData>(
			MyModConfigData.ConfigFileName,
			ConfigurationDataBase.RelativePath,
			new MyModConfigData()
		);
	}

	public override void Load() {
		MyMod.Instance = this;

		if( !this.ConfigJson.LoadFile() ) {
			this.Config.SetDefaults();
			this.ConfigJson.SaveFile();
			ErrorLogger.Log( "My Mod config " + this.Version.ToString() + " created." );
		}

		if( this.Config.UpdateToLatestVersion() ) {
			ErrorLogger.Log( "My Mod updated to " + this.Version.ToString() );
			this.ConfigJson.SaveFile();
		}
	}

	public override void Unload() {
		MyMod.Instance = null;
	}
}

class MyPlayer : ModPlayer {
	public override void OnEnterWorld( Player player ) {
		if( player.whoAmI != Main.myPlayer ) { return; }
		if( this.player.whoAmI != Main.myPlayer ) { return; }

		if( Main.netMode == 1 ) {
			PacketProtocolRequestToServer.QuickRequest<ModSettingsProtocol>();
		}
	}
}

class ModSettingsProtocol : PacketProtocolRequestToServer {
	public MyModConfigData ModSettings;

	protected ModSettingsProtocol( PacketProtocolDataConstructorLock ctorLock ) : base( ctorLock ) { }

	protected override void InitializeServerSendData( int who ) {
		this.ModSettings = MyMod.Instance.Config;
	}

	protected override void ReceiveReply() {
		MyMod.Instance.ConfigJson.SetData( this.ModSettings );
	}
}

public class MyConfigData : ConfigurationDataBase {
	public readonly static string ConfigFileName = "My Config.json";

	public string VersionSinceUpdate = "";

	// Add additional config settings fields here!

	public void SetDefaults() { }
	
	public bool UpdateToLatestVersion() {
		var mymod = MyMod.Instance;
		var newConfig = new MyConfigData();
		newConfig.SetDefaults();

		var versSince = this.VersionSinceUpdate != "" ?
			new Version( this.VersionSinceUpdate ) :
			new Version();

		if( versSince >= mymod.Version ) {
			return false;
		}

		if( this.VersionSinceUpdate == "" ) {
			this.SetDefaults();
		}

		this.VersionSinceUpdate = mymod.Version.ToString();

		return true;
	}
}
```