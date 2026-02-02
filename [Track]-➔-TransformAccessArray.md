If you set `transformAccessArray: true`, Medicine maintains a
`UnityEngine.Jobs.TransformAccessArray` aligned with the tracked instances.

Note that this feature only applies to `MonoBehaviour` types (it tracks `transform`).

See also:
- Main tracking doc: [`[Track]`](%5BTrack%5D)
- Instance indices: [`IInstanceIndex`](%5BTrack%5D-%E2%9E%94-IInstanceIndex)
- Transform tracking: [`TransformAccessArray`](%5BTrack%5D-%E2%9E%94-TransformAccessArray)

# Quick start

```csharp
[Track(transformAccessArray: true)]
public sealed partial class Enemy : MonoBehaviour { }
```

Optional tuning:

```csharp
[Track(
    transformAccessArray: true,
    transformInitialCapacity: 256,
    transformDesiredJobCount: -1 // let Unity decide
)]
public sealed partial class Enemy : MonoBehaviour { }
```

# Generated API

When you enable `transformAccessArray`, the source generator emits:
- `T.TransformAccessArray` (the tracked transforms)
- Extra code that automatically manages the transform array when instances are registered/unregistered

# Simple example: schedule `IJobParallelForTransform`

```csharp
[Track(transformAccessArray: true)]
public sealed partial class Enemy : MonoBehaviour { }

[BurstCompile]
public struct MoveUpJob : IJobParallelForTransform
{
    public float DeltaTime;

    public void Execute(int index, TransformAccess transform)
        => transform.position += Vector3.up * DeltaTime;
}

public sealed class MoveEnemiesSystem : MonoBehaviour
{
    void Update()
    {
        var job = new MoveUpJob { DeltaTime = Time.deltaTime };
        job.Schedule(Enemy.TransformAccessArray).Complete();
    }
}
```

# Pair transforms with per-instance unmanaged data (common pattern)

Instances are aligned in each array, unlocking powerful job system patterns (`index` is the key into every array).

```csharp
public struct EnemyData
{
    public float Speed;
}

[Track(transformAccessArray: true)]
public sealed partial class Enemy : MonoBehaviour, IUnmanagedData<EnemyData>
{
    void IUnmanagedData<EnemyData>.Initialize(out EnemyData data)
        => data = new EnemyData { Speed = 1f };
}

[BurstCompile]
public struct MoveWithSpeedJob : IJobParallelForTransform
{
    [ReadOnly] public NativeArray<EnemyData> Data;
    public float DeltaTime;

    public void Execute(int index, TransformAccess transform)
    {
        var speed = Data[index].Speed;
        transform.position += Vector3.forward * (speed * DeltaTime);
    }
}

public sealed class MoveEnemiesSystem : MonoBehaviour
{
    void Update()
    {
        var job = new MoveWithSpeedJob
        {
            Data = Enemy.Unmanaged.EnemyDataArray,
            DeltaTime = Time.deltaTime,
        };

        job.Schedule(Enemy.TransformAccessArray).Complete();
    }
}
```

# Important safety rule: do not mutate while jobs are running

`TransformAccessArray` is a job-friendly container, but it still has real safety rules:
- If instances register/unregister while a job using `T.TransformAccessArray` is running, you can get safety exceptions or race conditions.
- Best practice is to complete jobs that use `T.TransformAccessArray` before enabling/disabling/destroying tracked instances.

This is the same rule as for other aligned arrays (`IUnmanagedData<TData>`, etc.).