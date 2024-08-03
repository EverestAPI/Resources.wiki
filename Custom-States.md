Everest has an API to add custom states to `StateMachine`s; this is most useful to add new Player states.
This should be done after the relevant `StateMachine` component is created, and it's important that you add states to _every_ relevant `StateMachine` instance — eg. when adding a Player state, you have to add the state to _every_ player that's created.
In practice that means you should use an event or hook to add the states.

Everest has some [events](https://github.com/EverestAPI/Resources/wiki/Everest-Events) you can use for this purpose:
- `Everest.Events.Player.OnRegisterStates(Player player)`
- `Everest.Events.Seeker.OnRegisterStates(Seeker seeker)`
- `Everest.Events.AngryOshiro.OnRegisterStates(AngryOshiro oshiro)`

For example, to add a Player state:

```cs
// in your EverestModule:

internal static void Load() {
  Everest.Events.Player.OnRegisterStates += RegisterPlayerState;
}

internal static void Unload() {
  Everest.Events.Player.OnRegisterStates -= RegisterPlayerState;
}

// adding the state:
public static int StYourState; // store the state index so you can reference it
internal static void RegisterPlayerState(Player player) {
  StYourState = player.AddState(
    "YourState",
    YourStateUpdate,
    // these are optional:
    YourStateCoroutine,
    YourStateBegin,
    YourStateEnd
  );
}

// state implementation:
internal static int YourStateUpdate(Player player) { /* your implementation; returns the state to transition to */ }
internal static IEnumerator YourStateCoroutine(Player player) {  }
internal static void YourStateBegin(Player player) {  }
internal static void YourStateEnd(Player player) {  }
```

For more information about `AddState`, see its implementation in the [StateMachine](https://github.com/EverestAPI/Everest/blob/dev/Celeste.Mod.mm/Patches/Monocle/StateMachine.cs) patch class.
Note that for convenience, `Player`, `Seeker`, and `AngryOshiro` also have `AddState` methods that simply call their `StateMachine`'s `AddState`.