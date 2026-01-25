Medicine provides a small set of extension methods that let you iterate Unity components without the temporary array allocations you get from APIs like `GetComponents<T>()` (array-returning overloads).

This page covers:
- `EnumerateComponents<T>()` (self only)
- `EnumerateComponentsInChildren<T>(bool includeInactive = false)`
- `EnumerateComponentsInParents<T>(bool includeInactive = false)`
- `Scene.EnumerateComponentsInScene<T>(bool includeInactive = false)`

All of these are implemented as value-type enumerables and are designed to be used directly in a `foreach`, or in ZLinq queries.

## Quick Start

```csharp
using Medicine;
using UnityEngine;

public sealed class Example : MonoBehaviour
{
    void Awake()
    {
        // self only (equivalent search scope to GetComponents<T>(List<T>)).
        foreach (var collider in gameObject.EnumerateComponents<Collider>())
            Debug.Log(collider.name);

        // children (includes self; in hierarchy order).
        foreach (var rb in gameObject.EnumerateComponentsInChildren<Rigidbody>(includeInactive: false))
            rb.mass *= 2f;

        // Parents (includes self; then immediate parent -> root).
        foreach (var canvas in gameObject.EnumerateComponentsInParents<Canvas>(includeInactive: true))
            Debug.Log($"Found parent canvas: {canvas.name}");
    }
}
```

## Why This Exists

Unity has two common patterns:

1) Allocate an array:

```csharp
// Allocates an array every call.
var colliders = GetComponentsInChildren<Collider>();
```

2) Fill a `List<T>` you provide:

```csharp
// No array allocation, but you still need to manage the list's lifetime.
var tmp = new System.Collections.Generic.List<Collider>();
GetComponentsInChildren(includeInactive: false, result: tmp);
```

Medicine wraps pattern (2) using an internal pooled list, and exposes it as a simple `foreach`-friendly enumerable.

Under the hood, the main APIs are implemented in:
- `Packages/Medicine/Medicine.Runtime/Utility/MedicineExtensions.cs`
- `Packages/Medicine/Medicine.Runtime/Enumerators/ComponentsEnumerable.cs`
- `Packages/Medicine/Medicine.Runtime/Enumerators/ComponentsInSceneEnumerable.cs`

## API Reference

### `gameObject.EnumerateComponents<T>()`

Enumerates components of type `T` attached directly to the GameObject (no parents, no children).

```csharp
foreach (var audio in gameObject.EnumerateComponents<AudioSource>())
    audio.volume = 0.2f;
```

- Internally uses `GameObject.GetComponents<T>(List<T>)` / `Component.GetComponents<T>(List<T>)` to fill a pooled list.

### `gameObject.EnumerateComponentsInChildren<T>(bool includeInactive = false)`

Enumerates every component of type `T` on the GameObject and its descendants.

```csharp
foreach (var renderer in gameObject.EnumerateComponentsInChildren<Renderer>())
    renderer.enabled = true;
```

Behavior guarantees (from `MedicineExtensions` docs + Unity API behavior):
- Includes the provided GameObject (not “children only”).
- Yields children in the same order as they exist in the Unity hierarchy.
- When `includeInactive` is `false`, components on inactive-in-hierarchy objects are skipped.
- Internally uses `GetComponentsInChildren(includeInactive, List<T>)` and a pooled list.

### `gameObject.EnumerateComponentsInParents<T>(bool includeInactive = false)`

Enumerates every component of type `T` on the GameObject and its parent chain.

```csharp
foreach (var group in gameObject.EnumerateComponentsInParents<CanvasGroup>(includeInactive: true))
{
    if (group.alpha < 1f)
        Debug.Log($"Dimmed by: {group.name}");
}
```

Behavior:
- Includes the provided GameObject.
- Then walks upward (immediate parent → root).
- When `includeInactive` is `false`, Unity may skip objects that are inactive in the hierarchy (including the starting object if it’s under an inactive parent).
- Internally uses `GetComponentsInParent(includeInactive, List<T>)` and a pooled list.

### `scene.EnumerateComponentsInScene<T>(bool includeInactive = false)`

Enumerates every component of type `T` in a single `Scene`.

```csharp
using Medicine;
using UnityEngine;
using UnityEngine.SceneManagement;

public static class SceneExample
{
    public static int CountLights(Scene scene)
    {
        var count = 0;
        foreach (var _ in scene.EnumerateComponentsInScene<Light>(includeInactive: true))
            count++;
        return count;
    }
}
```

- Gets root GameObjects via `scene.GetRootGameObjects(...)` into a pooled list.
- Iterates roots and, per root, fills a pooled component list using `root.GetComponentsInChildren(includeInactive, componentList)`.
- If `includeInactive` is `false`, it skips roots where `root.activeInHierarchy` is `false` before searching that root’s subtree.
- Don't mutate the object hierarchy during iteration.

## Type Support (Components, Interfaces, Base Types)

All enumeration APIs are declared as `where T : class` (not `where T : Component`), which is intentional:

- Component types work: `EnumerateComponents<Collider>()`
- Base types work: `EnumerateComponentsInScene<Collider>()` yields `BoxCollider`, `SphereCollider`, etc.
- Interface types work (Unity supports interface queries here): `EnumerateComponentsInChildren<IMyInterface>()`

If Unity can satisfy the generic `GetComponentsX<T>(..., List<T>)` call for your `T`, Medicine can enumerate it.

## Lifetime & Disposal

These enumerables are allocation-free by using pooled lists internally.

That means there is a lifetime rule:

- Always consume them with `foreach` (recommended).

`foreach` will automatically dispose the enumerator at the end of the loop, and that disposal returns the internal list(s) to the pool.

What to avoid:
- Don’t stash the enumerator and iterate later without disposing it.
- Don’t break the `foreach` pattern by calling `GetEnumerator()` yourself unless you `Dispose()` it.

If you truly need manual enumeration:

```csharp
var e = gameObject.EnumerateComponentsInChildren<Collider>().GetEnumerator();
try
{
    while (e.MoveNext())
        Debug.Log(e.Current.name);
}
finally
{
    e.Dispose(); // returns the pooled list
}
```

## Practical Guidance

- Prefer these APIs when you’re going to *iterate* results. They are a drop-in replacement for patterns like:
  - `foreach (var x in GetComponentsInChildren<T>())` (allocates an array)
  - `var list = new List<T>(); GetComponentsInChildren(..., list); foreach (...) ...` (manual list management)
- If you simply want an array, just use the good old `GetComponentsX<T>(...)` variants.
- See [PooledList.md](PooledList.md) for more details about the pooled list implementation.

## ZLinq Integration (Optional)

If your project has ZLinq installed, the returned enumerables also expose `AsValueEnumerable()` so you can chain ZLinq operators without allocations:

```csharp
var totalMass = gameObject
    .EnumerateComponentsInChildren<Rigidbody>()
    .AsValueEnumerable()
    .Sum(static x => x.mass);
```

If ZLinq isn’t present, you can still use plain Linq, with all of the attached performance penalties. Note that Linq is not available when ZLinq is installed to avoid accidental usage.

## Troubleshooting

### “I’m not getting results from inactive objects”
Pass `includeInactive: true` to the `InChildren`/`InParents`/`InScene` variants.

Also remember:
- An object can be `activeSelf == true` but still be inactive in the hierarchy (`activeInHierarchy == false`) if any parent is inactive.
- For `EnumerateComponentsInScene<T>(includeInactive: false)`, roots that are inactive in the hierarchy are skipped entirely.

### “I need an array / list”
If you truly need a materialized collection, you’re choosing an allocation on purpose.

Options:
- To get the results as a pooled list without allocation, use the `.ToPooledList()` helper.
- If you need an array, simply use Unity’s APIs (`GetComponents...`) and accept the allocation.

## Quick fixes and analyzers

Medicine also ships an analyzer + quick-fix that nudges you away from `GetComponents*` when the result is only enumerated, and offers an automated replacement with `EnumerateComponents*`.