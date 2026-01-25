`PooledList<T>` is Medicine’s “borrowed list” handle: a small `struct` that wraps a pooled `List<T>` and guarantees it’s returned to the pool when you’re done. It is based on Unity's [`ListPool<T>`](https://docs.unity3d.com/ScriptReference/Pool.ListPool_1.html), which means it shares the list pool with any other systems based on that API.

Use it when you need a `List<T>` temporarily (often to call Unity APIs that fill a list) and you want to avoid repeated allocations under gameplay pressure.

> The one rule: **dispose the handle exactly once**.

## Quick Start

### Get a pooled list and return it automatically

```csharp
using Medicine;
using System.Collections.Generic;
using UnityEngine;

public static class Example
{
    public static int CountColliders(GameObject root)
    {
        using var pooled = PooledList.Get<Collider>(out List<Collider> list);
        root.GetComponentsInChildren(includeInactive: false, list);
        return list.Count;
    }
}
```

### Use the handle’s `List` directly

```csharp
using var pooled = PooledList.Get<GameObject>(out var list);
list.Add(Camera.main.gameObject);
list.AddRange(GameObject.FindGameObjectsWithTag("Enemy")); // allocates elsewhere; list pooling still helps
```

### Use `PooledList<T>.Span` for fast loops (no enumerator overhead)

```csharp
using var pooled = PooledList.Get<Rigidbody>(out var list);
gameObject.GetComponentsInChildren(includeInactive: true, result: list);

foreach (ref readonly var rb in pooled.Span)
    rb.WakeUp();
```

## Correct usage pattern (dispose exactly once)

Prefer `using var` (or `using (...) { ... }`) so disposal is guaranteed:

```csharp
using var pooled = PooledList.Get<Transform>(out var list);
gameObject.GetComponentsInChildren(includeInactive: false, result: list);
// use list...
```

If you prefer manual control, there's `try/finally`:

```csharp
var pooled = PooledList.Get<MeshRenderer>(out var list);
try
{
    gameObject.GetComponentsInChildren(includeInactive: true, result: list);
    // use list...
}
finally
{
    pooled.Dispose();
}
```

### What happens on `Dispose()`

Medicine returns the underlying `List<T>` to Unity’s `ListPool` (`UnityEngine.Pool`), and the pool clears the list.

Important implications:
- After disposal, **treat `list` as invalid**. Don’t keep it in a field, don’t use it next frame.
- The pool may give the same list instance to a completely different system later.

## The list type optimization

`PooledList.Get<T>` by default uses a special optimization for **reference types** that reduces pool fragmentation:

- For reference types, it borrows from `ListPool<object>` and then (unsafely) “re-types” the list so it can be used as a `List<T>`.
- For value types, it simply uses `ListPool<T>`.

Why this exists:
- Unity APIs frequently require *typed* lists (`List<Rigidbody>`, `List<Collider>`, …).
- That can lead to many separate pools, more cache misses and more memory overhead.
- Sharing a single reference-type pool means you are borrowing the same few list instances most of the time.

This optimization uses `UnsafeUtility` to modify managed object headers so Mono treats the pooled object as the requested generic type. This is reversed when the pooled list handle is disposed.

You can opt out of this optimization with the `MEDICINE_NO_FUNSAFE` build define.
  - When defined, the optimization is disabled and Medicine always uses the normal `ListPool<T>` path.
  - This exists as a fallback for any unexpected issues with this optimization.

## Common Pitfalls (And Fixes)

### “I stored the list and used it later”
Technically you can do this, but you must make sure that the lists are disposed consistently with your object's lifetime. Remember that `PooledList<T>` is a struct; consider copy semantics.

### “I disposed twice”
`PooledList.Dispose(...)` internally checks `IsDisposed` and returns early, but your code should still follow the contract: dispose exactly once.

This guard will not work if the struct is copied.

## Where this is used in Medicine

You’ll see `PooledList` used to power other “allocation-free” APIs, for example:

- Component enumeration (`EnumerateComponents*`) fills a pooled list internally and disposes it when the enumerator is disposed.
- Scene scanning (`Scene.EnumerateComponentsInScene<T>`) uses pooled lists for roots and per-root component buffers.
- Tracked instances can be copied into a pooled list snapshot: `Find.Instances<T>().ToPooledList(out var list)`
- With ZLinq installed, there is a `.ToPooledList(out var list)` helper that you can use with any query (as an alternative to ZLinq's `.ToArrayPool()`).

## FAQ

### Is `PooledList<T>` thread-safe?
No. It relies on Unity pools and Unity objects and is intended for main-thread Unity usage.

### Can I use it with `foreach`?
Yes—`PooledList<T>` implements `IEnumerable<T>`. But enumerating the handle does **not** dispose it. You must still dispose the handle yourself (e.g., with `using var`).

### When should I use `PooledList.Get<T>()` (no `out`)?
When you only need the handle and will access `handle.List` directly:

```csharp
using var handle = PooledList.Get<int>();
handle.List.Add(123);
```