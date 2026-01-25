# Lazy init

Medicine provides two lightweight, allocation-friendly lazy wrappers:

- `LazyRef<T>` for reference types (`where T : class`)
- `LazyVal<T>` for value types (`where T : struct`)

Both are `struct`s that cache the result of a `Func<T>` the first time you access `.Value`, then return the cached value on subsequent accesses.

The easiest way to construct them is `Lazy.From(...)`, which picks the correct wrapper based on whether `T` is a class or a struct.

## Quick Start

### Lazy reference (for classes)

```csharp
public sealed class Example : MonoBehaviour
{
    LazyRef<GameObject> prefab
        = Lazy.From(() => Resources.Load<GameObject>("Enemy"));

    public void Spawn()
    {
        // first access evaluates; later accesses reuse the cached value.
        var p = prefab.Value;
        Instantiate(p);
    }
}
```

### Lazy value (for structs)

```csharp
public sealed class Example : MonoBehaviour
{
    LazyVal<int> cachedCount
        = Lazy.From(() => FindObjectsByType<GameObject>(FindObjectsSortMode.None).Length);

    public void LogCount()
    {
        // first access evaluates; later accesses reuse the cached value.
        int count = cachedCount.Value;
        Debug.Log(count);
    }
}
```

## API Overview

### `Lazy.From(...)`

```csharp
LazyRef<T> Lazy.From<T>(Func<T> init) where T : class
LazyVal<T> Lazy.From<T>(in Func<T> init) where T : struct
```

Notes:
- The `in Func<T>` overload is intentionally "weird": it exists to let both overloads coexist without ambiguity. The compiler selects the correct overload using the `class` vs `struct` constraint.
- You can also construct `new LazyRef<T>(...)` / `new LazyVal<T>(...)` directly.

### `LazyRef<T>`

- Stores either a `Func<T>` (unevaluated) or the cached value (which can be `null`) in a single field.
- `Value`:
  - If unevaluated, invokes the stored `Func<T>`, caches the result into the struct, and returns it.
  - Otherwise returns the cached reference.
- Supports a cached `null` result.
- Implicit conversion to `T` calls `.Value`.
- `ToString()`:
  - Does not force evaluation.
  - When unevaluated, returns a state string; when evaluated, delegates to the value's `ToString()`.

### `LazyVal<T>`

- Stores the cached value in a field and stores the initializer `Func<T>?` separately.
- `Value`:
  - If `init` is non-null, calls it, stores the result, then sets `init = null` to mark as evaluated.
  - If `init` is null, returns the cached value.
- Implicit conversion to `T` (by `in`) calls `.Value`.
- `ToString()`:
  - Does not force evaluation.
  - When unevaluated, returns a state string; when evaluated, delegates to the value's `ToString()`.

## Important semantics

### These are structs: copying matters

`LazyRef<T>` / `LazyVal<T>` are value types. Copying them copies their state.

That can be surprising. For example:

```csharp
LazyRef<object> a = Lazy.From(() => new object());
LazyRef<object> b = a;        // copy
_ = a.Value;                  // evaluates and caches in 'a'
_ = b.Value;                  // evaluates again (separate cache in 'b')
```

### Not thread-safe

There is no locking. If multiple threads call `.Value` at the same time, the initializer can run more than once and the cached value is last-writer-wins.

This is intended for typical Unity main-thread usage.

### Exceptions are not cached

If the initializer throws, it has not successfully cached a value. A later `.Value` access will attempt to run the initializer again.