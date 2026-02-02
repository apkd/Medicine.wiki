`IFindByID<TId>` adds a fast ID -> instance lookup on top of `[Track]`.

When a tracked instance registers, Medicine stores it into a dictionary keyed by `ID`.
The generator then emits static properties:
```cs
T? FindByID(TId id)
    
bool TryFindByID(TId id, out T result)
```

Use case: getting the specific tracked instance with a given ID, in O(1).

See also:
- Main tracking doc: [`[Track]`](%5BTrack%5D)

# Requirements

- The type must be marked with `[Track]`
- The type must be `partial`
- The type must implement `IFindByID<TId>` where:
  - `TId` is an `unmanaged` struct
  - `TId` implements `IEquatable<TId>`

Common good `TId` choices:
- `int`, `uint`, `ulong`
- `System.Guid`
- enums
- custom equatable structs

# Quick start

```csharp
[Track]
public sealed partial class Enemy : MonoBehaviour, IFindByID<int>
{
    [SerializeField] int id;

    // This is the ID used as the dictionary key.
    public int ID => id;
}

public static class Example
{
    public static void Test(int id1, int id2)
    {
        // gets the enemy instance or returns null:
        var enemy1 = Enemy.FindByID(id1);
        
        // returns true if found:
        bool found = Enemy.TryFindByID(id2, out var enemy2);
    }
}
```

# Important: ID must be stable while the instance is registered

The dictionary is updated only on register/unregister:
- Register: `Map[target.ID] = target`
- Unregister: `Map.Remove(target.ID)`

That means:
- If `ID` changes while the object is enabled/tracked, the map becomes invalid.

Best practice:
- Make `ID` effectively immutable while enabled.
- If the ID must change, force a re-register:
  - simplest: disable + re-enable the component (auto mode)
  - or (manual mode): call `UnregisterInstance()` then `RegisterInstance()` after changing the ID

# Multiple ID types on the same class

You can implement `IFindByID<TId>` more than once (different key types).
The generator emits `FindByID/TryFindByID` overloads for each `TId`.

Example:

```csharp
[Track]
public sealed partial class Enemy : MonoBehaviour, IFindByID<int>, IFindByID<ulong>
{
    [SerializeField] int intId;
    [SerializeField] ulong ulongId;

    int IFindByID<int>.ID => intId;
    ulong IFindByID<ulong>.ID => ulongId;
}
```

# Manual tracking + ID assignment pattern

Manual mode is useful when the ID is not known until after construction/initialization.

Pattern:
1) `[Track(manual: true)]`
2) Set the ID
3) Call `RegisterInstance()`
4) Call `UnregisterInstance()` in a reliable teardown path

```csharp
[Track(manual: true)]
public sealed partial class Enemy : MonoBehaviour, IFindByID<ulong>
{
    public ulong ID { get; set; }

    public void RegisterNow() => RegisterInstance();

    void OnDestroy() => UnregisterInstance();
}
```

If you prefer auto mode, you can still do set-ID-before-register by ensuring the ID is assigned before the component is enabled (e.g., in `Awake()`).

# Conflict behavior

In `DEBUG` builds, safety checks are performed to ensure that the ID map is correct. These checks are omitted in release builds.