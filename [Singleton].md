The `[Singleton]` attribute generates fast access to the active instance of your MonoBehaviour/ScriptableObject.

Usage API:
- `T.Instance` (static property generated on the singleton type)
- `Find.Singleton<T>()` (generic access, useful for interfaces and generics)
- `Find.Singleton(Type type)` (untyped access for editor tooling)
- `Find.AllActiveSingletons()` (enumerate all currently registered singletons)

Related:
- Tracking multiple instances: [`[Track]`](https://github.com/apkd/Medicine/wiki/%5BTrack%5D)

# Quick start

1) Mark the type with `[Singleton]`
2) Make it `partial`
3) Use `T.Instance` or `Find.Singleton<T>()`

```csharp
[Singleton]
public sealed partial class GameManager : MonoBehaviour
{
    public int Score { get; private set; }
    public void AddScore(int delta) => Score += delta;
}

public sealed class Example : MonoBehaviour
{
    void Update()
    {
        // Both are equivalent.
        var gm1 = GameManager.Instance;
        var gm2 = Find.Singleton<GameManager>();

        if (gm1 != null)
            gm1.AddScore(1);
    }
}
```

Notes:
- `T.Instance` and `Find.Singleton<T>()` are basically equivalent – the generated property is for convenience.
- The singleton can be `null` until it is registered, or after it is unregistered/destroyed.

# What gets generated

For a singleton type `T`, the source generator emits (simplified):
- `public static T? Instance` that returns `Storage.Singleton<T>.Instance`
- Registration hooks:
    - `OnEnableINTERNAL()` registers the instance
    - `OnDisableINTERNAL()` unregisters the instance
- In `manual: true` mode, `RegisterInstance()` / `UnregisterInstance()` are generated instead.

# Attribute parameters

```csharp
[Singleton(
    strategy: SingletonAttribute.Strategy.Default,
    manual: false
)]
```

## `strategy`

`strategy` is a flag enum that controls conflict handling and optional behavior.
If you omit it, the assembly default from `[MedicineSettings]` is used (default: `Replace`).

Available conflict resolution flags:
- `Replace` (default): last registration wins. Simple, but can lead to unexpected behavior.
- `KeepExisting`: first registration wins.
- `ThrowException`: throw `InvalidOperationException` on conflicts.
- `LogWarning`: log a warning on conflicts.
- `LogError`: log an error on conflicts.

Other option flags:
- `Destroy`: destroy the losing instance (existing or incoming).
    - It only affects `UnityEngine.Object` instances and will not destroy assets.
- `AutoInstantiate`: when a singleton has no live instance, accessing it attempts to create one.
    - `MonoBehaviour`: creates a `GameObject` named after the type, marks it `DontDestroyOnLoad`, and adds the component.
    - `ScriptableObject`: calls `ScriptableObject.CreateInstance`.
    - Note: the strategy flag is recorded by the generated registration path, so AutoInstantiate is primarily
      a runtime fallback after a singleton has been registered at least once. If you need a startup instance,
      create or register it explicitly.

You can combine certain flag values to customize singleton behavior. Example:

```csharp
using static SingletonAttribute.Strategy;

[Singleton(strategy: KeepExisting | LogWarning)]
public sealed partial class GameManager : MonoBehaviour { }
```

## `manual`

When `manual: true`, the generator does not auto-register in enable/disable callbacks.
Instead it generates:
- `RegisterInstance()`
- `UnregisterInstance()`

You call them from your own lifecycle methods:

```csharp
[Singleton(manual: true)]
public sealed partial class GameManager : MonoBehaviour
{
    void Awake() => RegisterInstance();
    void OnDestroy() => UnregisterInstance();
}
```

Rules for manual mode:
- Always register/unregister symmetrically.
- Make sure exceptions do not skip `UnregisterInstance()`.
'
## Assembly-wide defaults

You can set the default strategy once per assembly:

```csharp
[assembly: MedicineSettings(
    singletonStrategy: SingletonAttribute.Strategy.Recommended
)]
```

Per-type `strategy` values override the assembly default.
# Singletons by interface

You can put `[Singleton]` on an interface and query the active singleton instance implementing it via `Find.Singleton<IMyInterface>()`.

```csharp
[Singleton]
public interface IGameManager
{
    void AddScore(int delta);
}

[Singleton]
public sealed partial class GameManager : MonoBehaviour, IGameManager
{
    public void AddScore(int delta) { }
}

public static class Example
{
    public static void Score()
        => Find.Singleton<IGameManager>()?.AddScore(1);
}
```

Implementation details:
- `[Singleton]` on an interface is a marker only; the interface does not get generated members.
- Implementing classes that are `[Singleton]` also register into the interface singleton storage.

# ScriptableObject singletons

`[Singleton]` also works on `ScriptableObject`:

```csharp
[Singleton]
public partial class GameConfig : ScriptableObject
{
    public int Difficulty = 2;
}
```

ScriptableObjects have a slightly different `OnEnable`/`OnDisable` lifecycle than scene objects. Without domain reload, instances are registered in edit mode, and this is persisted when entering play mode.

# Inheritance behavior

If both a base type and a derived type are marked `[Singleton]`, a derived instance registers as both:

```csharp
[Singleton]
public partial class BaseManager : MonoBehaviour { }

[Singleton]
public sealed partial class DerivedManager : BaseManager { }

public static class Example
{
    public static void Use()
    {
        var a = Find.Singleton<BaseManager>();
        var b = Find.Singleton<DerivedManager>();
    }
}
```

# Enumerate all active singletons

Use this for debugging and tooling:

```csharp
public static void LogAllSingletons()
{
    foreach (var kvp in Find.AllActiveSingletons())
        Debug.Log($"Active singleton: Type={kvp.Key.Name}, Instance='{kvp.Value.name}'");
}
```

Notes:
- Enumeration yields `(Type, UnityEngine.Object)` tuples and only returns valid, active instances.

# Destroyed-object filtering

By default, Medicine treats a destroyed `UnityEngine.Object` as real `null` for singleton access.
This avoids the "fake null" pitfalls in code that expects actual nulls (e.g., null-coalescing operators, pattern matching).

If you want the raw destroyed reference behavior, define:
- `MEDICINE_DISABLE_SINGLETON_DESTROYED_FILTER`

# Edit mode behavior

In edit mode, the singleton storage has a compatibility path that:
- Re-scans to find any active instance (cached for one editor update for perf reasons).
- Refreshes more often if the stored instance was destroyed or deactivated.

If you want it to refresh on every access in edit mode, define:
- `MEDICINE_EDITMODE_ALWAYS_REFRESH`