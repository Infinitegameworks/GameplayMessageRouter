# GameplayMessageRouter

A small fork of Epic Games' `GameplayMessageRouter` plugin from the [Lyra Starter Game](https://www.unrealengine.com/marketplace/en-US/product/lyra-starter-game), with a handful of defensive-programming patches applied.

All original source files retain their `Copyright Epic Games, Inc. All Rights Reserved.` headers. The underlying code is Epic's; this repository is a derivative work distributed under the terms of the [Unreal Engine EULA](https://www.unrealengine.com/eula). See `LICENSE.md`.

## What the plugin does

A `UGameInstanceSubsystem` that lets unrelated gameplay objects broadcast and listen for messages on `FGameplayTag` channels, with USTRUCT payloads. Listeners register on a channel and receive a typed payload when any broadcaster fires on that channel or a more specific descendant (when `PartialMatch` is used). Available from C++ and Blueprint via an async `ListenForGameplayMessages` node.

```cpp
// Broadcast
FMyMessagePayload Msg;
Msg.Source = GetOwner();
UGameplayMessageSubsystem::Get(this).BroadcastMessage(FGameplayTag::RequestGameplayTag("Game.Player.Died"), Msg);

// Listen (register handle, unregister in EndPlay)
Handle = UGameplayMessageSubsystem::Get(this).RegisterListener<FMyMessagePayload>(
    FGameplayTag::RequestGameplayTag("Game.Player.Died"),
    this, &AMyActor::OnPlayerDied);
```

## Modifications from upstream Lyra

| # | File | Change |
|---|------|--------|
| 1 | `GameplayMessageSubsystem.cpp` | Added `check(IsInGameThread())` to `BroadcastMessageInternal`, `RegisterListenerInternal`, `UnregisterListenerInternal`. The subsystem was already game-thread-only by design; these assertions make accidental off-thread access fail loudly in dev builds instead of silently corrupting the listener map. |
| 2 | `AsyncAction_ListenForGameplayMessage.cpp` | Added `UE_LOG(Warning)` lines to the `Activate()` path that explain *why* the action self-destructs when no world or no subsystem is available. Previously this was silent. |
| 3 | `GameplayMessageRouter.uplugin` | Removed the `"Plugins": [{ "Name": "GameplayTagsEditor" }]` block. `GameplayTagsEditor` is not a plugin in UE 5.7 (it's a module inside the built-in `GameplayTags` plugin) and the Build.cs already declares the correct module dependency. The entry was a no-op at best. |

No behavioral or API changes. Existing code that uses the upstream plugin works unchanged.

## Installation

1. Clone into your project's `Plugins/` folder:
   ```
   cd YourProject/Plugins
   git clone https://github.com/Infinitegameworks/GameplayMessageRouter.git
   ```
2. Right-click your `.uproject` → *Generate Visual Studio project files*.
3. Build the project. UE will compile the plugin against your engine install.

Do **not** install this into `Engine/Plugins`. Per-project installation keeps the plugin versioned with your project and avoids polluting other projects on the same machine.

## Using it well

- **One USTRUCT per channel, no inheritance.** The C++ dispatch accepts a derived struct on a parent-typed listener, but the Blueprint `GetPayload` node requires an exact pointer match. Keep message structs flat to avoid the inconsistency.
- **Register in `BeginPlay`, unregister in `EndPlay`.** `FGameplayMessageListenerHandle` has a `.Unregister()` method that's safe to call even if the subsystem is already gone. Storing a handle in a UObject member and forgetting to unregister leaks a listener entry until the next broadcast on that channel.
- **Namespace your channels hierarchically.** Something like `YourProject.Message.Combat.PlayerDied` beats flat tags — the `PartialMatch` feature only earns its keep when channels are nested.
- **Game thread only.** If you need to broadcast from an async task, marshal back via `AsyncTask(ENamedThreads::GameThread, ...)` first. The new assertions will crash loudly if you forget.

## Compatibility

Built and tested against **UE 5.7**. Should work on any 5.x with minor adjustment (the Lyra source the fork derives from uses UE 5.4+ conventions — `UE_INLINE_GENERATED_CPP_BY_NAME`, `#define UE_API MODULE_API`, `UCLASS(MinimalAPI)`).

## Attribution

Original plugin by Epic Games as part of the [Lyra Starter Game](https://www.unrealengine.com/marketplace/en-US/product/lyra-starter-game). This fork contains only the three changes listed above.
