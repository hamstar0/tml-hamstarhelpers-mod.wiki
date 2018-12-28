# How to post "inbox" messages from your mod to the player (in game)

Simply call `InboxMessages.SetMessage(...)` at any appropriate initialization point in your mod ([Mod.Load](http://blushiemagic.github.io/tModLoader/html/class_terraria_1_1_mod_loader_1_1_mod.html#afbcbdc176a60f3da809842f683ff2e75), [ModWorld.Initialize](http://blushiemagic.github.io/tModLoader/html/class_terraria_1_1_mod_loader_1_1_mod_world.html#adeaf03c2c6361b70d0c0eabca94641d7), [ModPlayer.OnEnterWorld](http://blushiemagic.github.io/tModLoader/html/class_terraria_1_1_mod_loader_1_1_mod_player.html#a6c573a92f3a8df8f393ca26492d7eb3b), any relevant [Promise](https://github.com/hamstar0/tml-hamstarhelpers-mod/wiki/Using-Timers-and-Promises) point, etc.).

**Definition:**
https://github.com/hamstar0/tml-hamstarhelpers-mod/blob/master/Services/Messages/InboxMessages.cs#L19

```cs
public class InboxMessages {
	...
	public static void SetMessage( string which, string msg, bool forceUnread, Action<bool> onRun=null ) ...
	...
}
```


**Example code:**
This displays 5 one-time-read inbox messages describing the basics of using the mod (from [Better Paint](https://github.com/hamstar0/tml-betterpaint-mod/blob/master/BetterPaintMod.cs#L50)), and 1 additional message to give a contextual warning about mod use:

```cs
partial class BetterPaintMod : Mod {
	...
	public override void Load() {
		...
		Promises.AddPostWorldLoadEachPromise( () => {
			string intro1 = "1 of 5 - Eager to try out better painting? You'll need a Paint Blaster, crafted via " + (this.Config.PaintBlasterRecipeClentaminator ? "Clentaminator" : "Illegal Gun Parts") + " and Paint Sprayer at a Tinkerer's Workshop.";
			string intro2 = "2 of 5 - To make paint, you'll need a Paint Mixer, crafted via Dye Vat" + ( this.Config.PaintMixerRecipeBlendOMatic ? ", Blend-O-Matic, " : " " ) + "and Extractinator at a Tinkerer's Workshop.";
			string intro3 = "3 of 5 - To paint, you'll need Color Cartridges, crafted via colored Paints (any " + this.Config.PaintRecipePaints + ") and Gel (" + this.Config.PaintRecipeGels + ") at a Paint Mixer.";
			string post_intro = "4 of 5 - Use the Control Panel (single player only) to configure settings, including whether the Painter NPC should sell Better Paint items, if crafting isn't your cup of tea.";
			string beg= "5 of 5 - If you enjoy this mod and want to see more, please give your support at: https://www.patreon.com/hamstar0";

			InboxMessages.SetMessage( "BetterPaintIntro1", intro1, false );
			InboxMessages.SetMessage( "BetterPaintIntro2", intro2, false );
			InboxMessages.SetMessage( "BetterPaintIntro3", intro3, false );
			InboxMessages.SetMessage( "BetterPaintPostIntro", post_intro, false );
			InboxMessages.SetMessage( "BetterPaintBeg", beg, false );

			if( Main.netMode != 0 ) {
				InboxMessages.SetMessage( "BetterPaintNoMuliYet", "Better Paint (as of v1.2.0) is not yet compatible with multiplayer.", true );
			}
		} );
	}
	...
}
```