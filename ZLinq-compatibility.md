Medicine integrates with [ZLinq](https://github.com/Cysharp/ZLinq) to enable LINQ-like queries without GC allocations.
When ZLinq is installed, Medicine adds extra helpers.

ZLinq is excellent for prototyping, significantly faster than Linq, and lets you avoid most allocations.
However, keep in mind that it is not compatible with Burst and that code written by hand can be slightly faster.

# Quick start

Example:

```csharp
using Medicine;
using ZLinq;

[Track]
public sealed partial class Enemy : MonoBehaviour
{
    public int Health;
}

public sealed class Example : MonoBehaviour
{
    void Update()
    {
        // allocation-free query over tracked instances
        int aliveCount = Enemy.Instances.Count(x => x.Health > 0);
        if (aliveCount == 0)
            Debug.Log("All enemies defeated.");

        var mostHealth = Enemy.Instances.OrderByDescending(x => x.Health).FirstOrDefault();
        if (mostHealth != null)
            Debug.Log($"Enemy with most health: {mostHealth.name}");
    }
}
```

# What changes with ZLinq installed

- Medicine enumerables can be queried with ZLinq operators (`Where`, `Select`, `Any`, `Count`, etc.).
- A lightweight marker attribute (`WrapValueEnumerableAttribute`) is available for generator usage.
- A convenience materializer exists: `ToPooledList(out var list)` for ZLinq queries.

None of this changes the runtime behavior of Medicine - it's just a couple of extra helpers for you to use.

# Common query patterns

## Tracked instances

```csharp
[Track]
public sealed partial class Enemy : MonoBehaviour
{
    public int Health;
}

public sealed class Example : MonoBehaviour
{
    void Update()
    {
        bool anyLowHealth = Enemy.Instances.Any(e => e.Health < 20);
        int countAlive = Enemy.Instances.Count(e => e.Health > 0);
    }
}
```

## Scene enumeration helpers

Medicine exposes a set of [allocation-friendly enumerators for components](No‐alloc-component-enumeration).
These can be queried directly:

```csharp
public sealed class Example : MonoBehaviour
{
    void Update()
    {
        // Enumerate in children without allocations
        int enabledChildColliders = gameObject
            .EnumerateComponentsInChildren<Collider>(includeInactive: false)
            .Count(x => x.enabled);
    }
}
```

# Materializing results

ZLinq gives you two main options:

## 1) Use Medicine's `ToPooledList(out var list)`

This is an extension based on [Medicine's PooledList implementation](Pooled-lists).
Best for high-frequency queries where you want to avoid GC:

```csharp
public sealed class Example : MonoBehaviour
{
    void Update()
    {
        using var handle = Enemy.Instances
            .Where(e => e.Health > 0)
            .ToPooledList(out List<Enemy> list);
    }
}
```

Notes:
- The returned handle must be disposed exactly once.
- The list is returned to the pool on dispose.

## 2) Use ZLinq's `ToArrayPool()`

This is [ZLinq's built-in pooling feature](https://github.com/Cysharp/ZLinq#pooledarraytsource-toarraypool) based on `System.Buffers.ArrayPool<T>`.

## 3) Use `ToArray()` (when you really need to allocate a snapshot)

`ToArray()` allocates and should be rare in gameplay code, but it can be useful for
when you need a stable copy that survives beyond the current frame.
