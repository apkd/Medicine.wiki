`IUnmanagedData<TData>` attaches an unmanaged data slot to each tracked instance.

Medicine maintains a `NativeArray<TData>` where:
- Each element corresponds to one tracked instance.
- Removal uses swap-back, so order/indices can change over time.
- Indices match `InstanceIndex` (if you implement `IInstanceIndex`).

This is intended for Burst + Jobs friendly data that lives separately from `MonoBehaviour` fields. Storing the data in a contiguous array allows for fast parallel processing.

See also:
- Main tracking doc: [`[Track]`](%5BTrack%5D)
- Instance indices: [`IInstanceIndex`](%5BTrack%5D-%E2%9E%94-IInstanceIndex)
- Transform tracking: [`TransformAccessArray`](%5BTrack%5D-%E2%9E%94-TransformAccessArray)

# Requirements

- The type must be marked with `[Track]`
- The type must be `partial`
- The type must implement `IUnmanagedData<TData>` where `TData : unmanaged`
- Optionally implement `IInstanceIndex` for instance access helpers

# Generated API

For a tracked type `Enemy` implementing `IUnmanagedData<EnemyData>`, the generator emits:

- `Enemy.Unmanaged.EnemyDataArray` (a `NativeArray<EnemyData>` aligned with instances)
- If the type has `IInstanceIndex`:
  - `ref EnemyData Enemy.LocalEnemyData` (fast per-instance ref access)

The property names are based on the name of the `TData` struct.

# Quick start

```csharp
public struct EnemyData
{
    public int Health;
}

[Track]
public sealed partial class Enemy : MonoBehaviour, IInstanceIndex, IUnmanagedData<EnemyData>
{
    [SerializeField] int initialHealth = 10;

    // initialize the data (will run on instance registration)
    void IUnmanagedData<EnemyData>.Initialize(out EnemyData data)
        => data = new EnemyData { Health = initialHealth };

    void IUnmanagedData<EnemyData>.Cleanup(ref EnemyData data)
    {
        // if EnemyData contained unmanaged resources that need disposal, do it here.
        // for plain structs, this method can be omitted.
    }

    public void Hurt(int damage)
    {
        if (InstanceIndex < 0)
            return;

        ref var data = ref LocalEnemyData; // generated ref-return property
                                           // (needs IInstanceIndex)
        data.Health -= damage;
    }
}
```

# Job example (`IJobParallelFor` over the unmanaged array)

This example applies damage to every tracked enemy's unmanaged data in a job.

```csharp
public struct EnemyData
{
    public int Health;
}

[Track]
public sealed partial class Enemy : MonoBehaviour, IUnmanagedData<EnemyData>
{
    void IUnmanagedData<EnemyData>.Initialize(out EnemyData data)
        => data = new EnemyData { Health = 10 };
}

[BurstCompile]
public struct DamageJob : IJobParallelFor
{
    public NativeArray<EnemyData> Data;
    public int Damage;

    public void Execute(int index)
    {
        var d = Data[index];
        d.Health -= Damage;
        Data[index] = d;
    }
}

public sealed class DamageAllEnemiesSystem : MonoBehaviour
{
    void Update()
    {
        var job = new DamageJob
        {
            Data = Enemy.Unmanaged.EnemyDataArray,
            Damage = 1,
        };

        // (the unmanaged data array length matches the tracked instance count)
        job.Schedule(Enemy.Instances.Count, innerloopBatchCount: 64).Complete();
    }
}
```

# Multiple unmanaged data types

You can implement `IUnmanagedData<TData>` multiple times (different `TData`).
The generator emits one array per `TData` under `T.Unmanaged`.

Example:

```csharp
using Medicine;
using UnityEngine;

public struct HealthData { public int Value; }
public struct MovementData { public float Speed; }

[Track]
public sealed partial class Enemy : MonoBehaviour,
    IUnmanagedData<HealthData>,
    IUnmanagedData<MovementData>
{
    void IUnmanagedData<HealthData>.Initialize(out HealthData data) => data = new() { Value = 10 };
    void IUnmanagedData<MovementData>.Initialize(out MovementData data) => data = new() { Speed = 5f };
}
```

Now you can access:
- `Enemy.Unmanaged.HealthDataArray`
- `Enemy.Unmanaged.MovementDataArray`

If you implement `IInstanceIndex`, you also get:
- `enemy.LocalHealthData`
- `enemy.LocalMovementData`

# Safety and lifecycle notes

The unmanaged array is resized and swap-back-removed when instances register/unregister.
That means:
- If an instance is disabled/destroyed while a job is reading/writing `Enemy.Unmanaged.*Array`, you can get race conditions or safety exceptions.

Best practices:
- Complete jobs that use the arrays before enabling/disabling/destroying tracked instances.
- If you have `ENABLE_UNITY_COLLECTIONS_CHECKS` enabled, unregister may enforce job completion and warn you (editor-only safeguard).

# Why `IInstanceIndex` matters here

Without `IInstanceIndex`, you still get the static arrays, but you lose easy this-instance -> its-data mapping.

With `IInstanceIndex`, each instance can:
- Read its current index (`InstanceIndex`)
- Get a `ref` to its own data via `Local*` properties (generated)

While you don't need it if you fully lean into jobs, this is the intended ergonomic path for hybrid OOP + data-oriented code.
Note that [you can configure Medicine to always use `IInstanceIndex`](%5BTrack%5D-%E2%9E%94-IInstanceIndex#assembly-level-option-always-enable-instance-indices). 