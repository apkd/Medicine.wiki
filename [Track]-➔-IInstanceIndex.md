`IInstanceIndex` is the feature that makes `[Track]`'s parallel arrays ergonomic and fast.

When a tracked instance is registered, Medicine assigns it an integer `InstanceIndex`.
That index points at the same slot across every array that `[Track]` maintains for the type:
- `T.Instances` (backing list)
- `T.TransformAccessArray` (if enabled)
- `T.InstanceIDs` (if enabled)
- `T.Unmanaged.*Array` (if enabled via `IUnmanagedData<TData>`)

See also:
- Main tracking doc: [`[Track]`](%5BTrack%5D)
- Unmanaged arrays: [`IUnmanagedData<TData>`](%5BTrack%5D-%E2%9E%94-IUnmanagedData)
- Transform tracking: [`TransformAccessArray`](%5BTrack%5D-%E2%9E%94-TransformAccessArray)

# Quick start

Simply add the `IInstanceIndex` interface to a tracked class.

```csharp
[Track]
public sealed partial class Enemy : MonoBehaviour, IInstanceIndex
{
    void Update()
    {
        // -1 means "not currently tracked" (disabled/destroyed/not registered yet)
        if (InstanceIndex < 0)
            return;

        // example: read aligned arrays at the same slot
        // (requires the corresponding Track features to be enabled)
        // var id = InstanceIDs[InstanceIndex];
        // var t  = TransformAccessArray[InstanceIndex];
    }
}
```

# Generated API

If the type has `IInstanceIndex` (or you enabled `MedicineSettings(alwaysTrackInstanceIndices: true)`), the generator emits:
- `public int InstanceIndex => MedicineInternalInstanceIndex;`
- Additional `Local` data accessors for unmanaged arrays.

# Important: do not store the instance index

`InstanceIndex` is not stable across time.
It can change whenever *any* tracked instance is unregistered.

Unregister uses swap-back removal for speed:
- It removes an instance by swapping the last element into the removed slot.
- That swap changes the moved instance's index.

The correct pattern is to read `InstanceIndex` when you need it, use it immediately, and discard it. Never cache `InstanceIndex` in a field for later use.

# When `InstanceIndex` is `-1`

`-1` means that the instance is not currently registered.

Most probably:
- The component is disabled (for `MonoBehaviour` tracking).
- The object has not reached registration yet (e.g., before `OnEnableINTERNAL` runs).
- You used `[Track(manual: true)]` and have not called `RegisterInstance()`.

# Using `InstanceIndex` with unmanaged data

If you use `IUnmanagedData<TData>`, you can add `IInstanceIndex` so each instance can get `Local` access to its own data:

```csharp
public struct EnemyData
{
    public int Health;
}

[Track]
public sealed partial class Enemy : MonoBehaviour, IInstanceIndex, IUnmanagedData<EnemyData>
{
    void IUnmanagedData<EnemyData>.Initialize(out EnemyData data)
        => data = new EnemyData { Health = 10 };

    public void Hurt(int damage)
    {
        if (InstanceIndex < 0)
            return;

        // generated accessors for this instance's data
        // when the tracked type has IInstanceIndex:
        ref var data = ref LocalEnemyData;
        data.Health -= damage;
    }
}
```

Under the hood, `LocalEnemyData` is a ref-return into a `NativeArray<EnemyData>` aligned with tracking.

# Assembly-level option: always enable instance indices

If you want `InstanceIndex` on every tracked type without adding the interface everywhere:

```csharp
[assembly: MedicineSettings(alwaysTrackInstanceIndices: true)]
```

This makes the generator emit `InstanceIndex` for all `[Track]` classes in that assembly.
Since using `IInstanceIndex` has few drawbacks, `true` may become the default behavior in the future.

# Performance note: unregister without searching

When a type implements `IInstanceIndex`, unregistration can skip the search for the index of the instance in the backing storage.
If you have large tracked sets and frequent unregister/register, this can be a marginal performance improvement.