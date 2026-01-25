`Medicine.Find` groups “get me an instance” utilities under one nice API:

- **Wrappers** around Unity’s `FindObjectsByType` / `FindAnyObjectByType` / `Resources.FindObjectsOfTypeAll`
- **Fast paths** for types marked with `[Singleton]` and `[Track]`
- **Allocation-free** scene-wide component enumeration

# API reference

## `Find.Singleton<T>()`

```csharp
T? Find.Singleton<T>() where T : class
```

Returns the active singleton instance of `T` (or `null`), where `T` is a type marked with `[Singleton]`.

This is an alternative to the static `.Instance` property generated in the singleton class. While less convenient, it is sometimes useful, e.g., for finding a singleton by interface or in generic contexts.

```csharp
[Singleton]
interface IGameManager 
{
    void DoSomething();
}

[Singleton]
sealed partial class GameManager : MonoBehaviour, IGameManager
{
    void IGameManager.DoSomething() { }
}

static void Run()
{
    // fast lookup
    var gm = Find.Singleton<IGameManager>();

    if (gm != null) // singleton can be null if not registered
        gm.DoSomething();
    
    // you can also safely use null propagation
    gm?.DoSomething();
}
```

Runtime behavior:
- By default it filters out destroyed Unity objects (returns pure `null` if the stored instance is destroyed).
- In the editor, `[Singleton]` has a slower edit-mode compatibility path that attempts to keep lookups usable for editor tooling (inspector utilities, custom windows, etc.)

## `Find.Singleton(Type type)`

```csharp
UnityEngine.Object? Find.Singleton(System.Type type)
```

Untyped singleton access. Useful for editor tooling.

## `Find.AllActiveSingletons()`

```csharp
SingletonInstancesEnumerable Find.AllActiveSingletons()
```

Enumerates all singleton instances for all `[Singleton]` types that are currently registered. This is useful for debugging, tooling, editor utilities, etc.

## `Find.Instances<T>()`

```csharp
TrackedInstances<T> Find.Instances<T>() where T : class
```

Returns a value-type enumerable over all currently **enabled** instances of `T`, where `T` is marked with `[Track]`.

This is an alternative to the static `.Instances` property generated in the tracked class. While less convenient, it is sometimes useful, e.g., for iterating over tracked interfaces or in generic contexts.

```csharp
[Track]
interface IDamageable
{
    void Hurt(int dmg);
}

[Track]
sealed partial class Structure : MonoBehaviour, IDamageable
{
    void IDamageable.Hurt(int dmg) { }
}

[Track]
sealed partial class Enemy : MonoBehaviour, IDamageable
{
    void IDamageable.Hurt(int dmg) { }
}

static void DamageAll(int dmg)
{
    // fast path: iterates all tracked instances implementing IDamageable
    foreach (var enemy in Find.Instances<IDamageable>())
        enemy.Hurt(dmg);
}
```

Notes:
- Enumeration is designed to be fast and allocation-free.
- In `DEBUG` builds, the enumerator detects modification during enumeration and logs an error. If you enable/disable tracked instances while iterating, use the snapshot helper: `Find.Instances<T>().WithCopy` (copies to a pooled list first; small overhead).
- In the editor, `[Track]` has a slower edit-mode compatibility path that attempts to keep lookups usable for editor tooling (inspector utilities, custom windows, etc.)


## `Find.ComponentsInScene<T>(Scene scene, bool includeInactive = false)`

```csharp
ComponentsInSceneEnumerable<T> Find.ComponentsInScene<T>(Scene scene, bool includeInactive = false)
    where T : class
```

Enumerates all components of type `T` in a single `Scene`.

- Non-allocating.
- Equivalent to the [`scene.EnumerateComponentsInScene<T>(bool includeInactive = false)`](No%E2%80%90alloc-component-enumeration#sceneenumeratecomponentsinscenetbool-includeinactive--false) extension method.
- Essentially consists of a bunch of `GetComponentsInChildren` calls.
- Prefer `[Track]` when possible.

```csharp
static int CountLights(Scene scene)
{
    var count = 0;
    foreach (var light in Find.ComponentsInScene<Light>(scene, includeInactive: true))
        count++;
    return count;
}
```

## `Find.AnyObjectByType<T>(bool includeInactive = false)`

```csharp
T? Find.AnyObjectByType<T>(bool includeInactive = false) where T : UnityEngine.Object
```

Use this when you need a generic “give me one instance” function.

Equivalent intent to `Object.FindAnyObjectByType<T>()`, but with fast paths:

1) If `T` is a `[Singleton]` type and the stored singleton is alive, return it.
2) If `T` is a `[Track]` type and tracking is initialized, return the first tracked instance (`Storage.Instances<T>.List[0]`).
3) Otherwise, fall back to Unity’s inefficient `Object.FindAnyObjectByType(...)`. Caches the result until the object is destroyed.


## `Find.ObjectsByType<T>(bool includeInactive = false, FindObjectsSortMode sortMode = None)`

```csharp
T[] Find.ObjectsByType<T>(bool includeInactive = false, FindObjectsSortMode sortMode = FindObjectsSortMode.None)
    where T : class
```

Wrapper around `Object.FindObjectsByType(...)` that avoids one array copy by casting `Object[]` to `T[]` via `UnsafeUtility.As`.

Behavioral reality:
- This call allocates a new array every time (Unity behavior).
- It is slow and not suitable for frequently executed gameplay code.
- Prefer `[Track]` + `Find.Instances<T>()` when you can.

## `Find.ObjectsByTypeAll<T>()`

```csharp
T[] Find.ObjectsByTypeAll<T>() where T : class
```

Wrapper around `Resources.FindObjectsOfTypeAll(typeof(T))` that avoids an extra array copy by casting `Object[]` to `T[]`.

Notes:
- Allocates a new array every call.
- Can return internal/editor objects; use with care.
- Always includes disabled objects (Unity behavior).

# Configuration and defines

- `MEDICINE_DISABLE_SINGLETON_DESTROYED_FILTER`:
  - When defined, `Find.Singleton<T>()` skips the object liveness check can return a destroyed Unity object reference (Unity “fake null”).
  - Default behavior is safer: destroyed objects are treated as pure `null`.
  - No such check is necessary for tracked instances: the instance list never contains null/destroyed objects.