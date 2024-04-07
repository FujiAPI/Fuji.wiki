In fuji, the GameMod class is the entry point for a lot of actions within code mods. GameMod is an abstract class with a number of virtual functions that you can override to subscribe to various events in the game. This page will document the various events the game provides and how to use them.
These functions will not get called if the mod is disabled (Other than OnModUnloaded), so you don't need to worry about managing that

## How To Use

To subscribe to gamemod events, simply override the function in your custom gamemod class:
```c#
public override void OnActorCreated(Actor actor)
{
    // Your Code Here
}
```
Make sure you use the override keyword to properly override the virtual function.

You only need to override functions that you actually need to use. Anything else can just be ignored.

# Event Types
- [Mod](#mod)
- [Player](#player)
- [Actor](#actor)
- [Map](#map)
- [Game](#game)

# Events
## Mod

Event | Description
--- | ---
`OnModLoaded()` | Called when the Mod is loaded if it is enabled. Also called during reload after it gets enabled.
`OnModUnloaded()` | Called after the mod gets disabled. Note: this does not get called immediately, but will get called when the game next reloads.
`Update(float deltaTime)` | Called once every frame after the scene is updated. Note: This also gets called on the title screen and level select. 

## Player

Event | Description
--- | ---
`OnPlayerKilled(Player player)` | Called when a player is killed.
`OnPlayerLanded(Player player)` | Called whenever a player lands on the ground after a jump or fall.
`OnPlayerJumped(Player player, Player.JumpType jumpType)` | Called when a player jumps. `jumpType` gives you what type of jump (i.e. Normal Jump, Wall Jump, Skid Jump, Dash Jump)
`OnPlayerStateChanged(Player player, Player.States? state)` | Called whenever a player's state changes. `state` gives you the new state it changes to.
`OnPlayerSkinChange(Player player, SkinInfo skin)` | Called when a player's skin changes.
`OnItemPickup(Player player, IPickup item)` | Called when a player picks up something that implements IPickup.

## Actor

Event | Description
--- | ---
`OnActorCreated(Actor actor)` | Called when an actor is first created. Note: This is before it gets added to the World.
`OnActorAdded(Actor actor)` | Called when an Actor gets first added to the world
`OnActorDestroyed(Actor actor)` | Called when an Actor is destroyed.

## Map

Event | Description
--- | ---
`OnPreMapLoaded(World world, Map map)` | Called right before the Map load starts. This is the ideal place to register custom mod actors
`OnMapLoaded(Map map)` | Called after a map is finished loading.

## Game

Event | Description
--- | ---
`OnGameLoaded(Game game)` | Called when the game is first loaded.
`OnSceneEntered(Scene scene)` | Called after a scene transition either when a scene is first loaded, or reloaded.
`OnWorldLoaded(World world)` | Called after the world finishes loading.
`OnAssetsLoaded()` | Called after all assets have been loaded or reloaded.