`[Inject]` removes a lot of Unity boilerplate for declaring and caching dependencies (components from hierarchy, assets, singletons, tracked sets, enumerables, lazy values, etc.).

You write assignments inside an `[Inject]` method, without declaring the target members.
Medicine's source generator turns those assignments into cached properties (plus debug-only validation).

## Quick start

```csharp
public sealed partial class Player : MonoBehaviour
{
    [Inject]
    void Awake()
    {
        // Do not declare these members anywhere.
        // Just assign to new identifiers:
        Transform = GetComponent<Transform>();
        Rigidbody = GetComponent<Rigidbody>();
        Camera = Camera.main;
        OptionalAudio = GetComponent<AudioSource>().Optional(); // adding .Optional() skips the null check
        OptionalAnimator = GetComponent<Animator>();
    }

    void Update()
    {
        if (OptionalAudio != null)
            OptionalAudio.volume = 0.5f;
    }
}
```

What you get (conceptually):
- A generated property for each assignment target (`Transform`, `Rigidbody`, `Camera`, ...)
- A generated backing storage field
- Edit mode tooling compatibility - no need to set `[ExecuteAlways]`!
- In the editor and `DEBUG` builds, a missing-reference check + error log for non-optional reference types

## How members are discovered

The generator only creates members for assignments that look like this:
- Left side is a simple identifier, like `Rigidbody`
- That identifier does not resolve to an existing local/parameter/field/property symbol

So this works (generates a property named `Rigidbody`):

```csharp
[Inject]
void Awake() => Rigidbody = GetComponent<Rigidbody>();
```

But these do not generate anything (they assign to existing things):

```csharp
[Inject]
void Awake()
{
    this.Rigidbody = GetComponent<Rigidbody>(); // explicit member access => no generation
    rb = GetComponent<Rigidbody>();             // assigns to an existing field => no generation
}
```

## Where you can put `[Inject]`

Medicine generates for:
- Unity event functions (`void Awake()` is most practical)
- Any normal method (you need to manually call it, for example from `Awake()`)
- Local functions:

```csharp
void Awake()
{
    [Inject]
    void Init()
        => Transform = GetComponent<Transform>();

    Init();
}
```

## Generated property access modifiers

The generated properties are `public` by default.

You can override per method:

```csharp
[Inject(makePublic: false)]
void Awake() => Transform = GetComponent<Transform>();
```

Behavior:
- If `makePublic: true`: generated members are `public`.
- If `makePublic: false`:
  - On non-sealed types: generated members are `protected`, so you can use them in derived classes.
  - On sealed types: generated members are private.

You can also set the default for an assembly:

```csharp
[assembly: MedicineSettings(makePublic: true)]
```

## Required vs optional

By default, reference-type injected properties are treated as required:
- In `DEBUG` builds, the generated setter logs an error if the value is missing/null.
- The property can still return `null` - but that indicates a prefab is misconfigured.

To mark something optional, you have two choices.

### `.Optional()` extension method

```csharp
[Inject]
void Awake()
    => OptionalAudio = GetComponent<AudioSource>().Optional();
```

`.Optional()` is a marker extension method that exists for the generator.
At runtime it is a no-op (simply returns the same value).

### `// optional` comment

```csharp
[Inject]
void Awake()
    => OptionalAnimator = GetComponent<Animator>(); // optional
```

This syntax is equivalent to using `.Optional()`.

## Debug checks

If an injected property is:
- A reference type
- Not optional
- Not a tracked/singleton special case

Then the generator emits a `DEBUG`-only check in the property's setter:
- For `UnityEngine.Object` (including Components): it uses an "alive" check (`Utility.IsNativeObjectAlive`) rather than `== null`.
- For non-Unity reference types: it checks `value is null`.

When the check fails, it logs an error like:
- "Missing component: Rigidbody 'Rigidbody' in Player 'PlayerName'"

This is intentionally a development-time safety net; it is stripped from release builds.
These debug checks are intended to help you catch and fix misconfigured prefabs early,
so that you can safely assume that non-optional references are never null.

In case of references that *can* logically be null in some scenarios, you should [mark them as optional](#required-vs-optional).

## Special case: `[Singleton]` and `[Track]` accessors

If the generator recognizes the right-hand side as singleton or tracked instances access,
it generates a non-cached property that returns the current instance(s).
If you need to cache the `[Track]` instance set, use an explicit `.ToArray()` call.

## Value type handling

If the injected type is a value type (struct), the generator emits a `ref`-return property so the value lives in backing storage.
Mutable structs (e.g., Lazy init structs) are allowed.

## Multi-pass expression resolution

You can reference one injected member in later assignments within the same `[Inject]` method.
The generator resolves types in multiple passes to support this.

```csharp
public sealed partial class Example : MonoBehaviour
{
    [Inject]
    void Awake()
    {
        Colliders = GetComponentsInChildren<Collider>();
        EnabledColliders = Colliders.Where(x => x.enabled).ToArray();
        FirstCollider = Colliders.FirstOrDefault();
    }
}
```

## Injecting lazy values

The generator recognizes a "lazy value" pattern based on implicit object creation:

```csharp
public sealed partial class Example : MonoBehaviour
{
    [Inject]
    void Awake()
    {
        // generates a LazyRef<GameObject> property (struct) from the delegate return type.
        PlayerPrefab = new(() => Resources.Load<GameObject>("PlayerPrefab"));
    }

    void Update()
        => Debug.Log(PlayerPrefab.Value.name); // the prefab is loaded on first access.
}
```

How this works:
- The generated member type is `LazyRef<T>` or `LazyVal<T>` depending on whether `T` is a reference type or a value type.
- It is intended for "compute on first use" cases.

You can also use `LazyRef<T>`/`LazyVal<T>` directly anywhere in your code - see [Lazy init](Lazy-init).

## Injecting delegates (transient computations)

If you assign a lambda, method group, or similar delegate-like expression, the generator treats it as a `Func<T>`:

```csharp
public sealed partial class Example : MonoBehaviour
{
    [Inject]
    void Awake()
    {
        GetPlayerPosition = () => transform.position;
        GetChildColliders = GetComponentsInChildren<Collider>;
    }

    void Update()
    {
        Debug.Log($"player position: {GetPlayerPosition()}");

        Debug.Log("child colliders:");
        foreach (var component in GetChildColliders())
            Debug.Log(collider.name);
    }
}
```

## Generating a `Cleanup()` method

You can append `.Cleanup(action)` to an injected assignment to ask the generator to emit a `Cleanup()` method.

Key facts:
- The `.Cleanup(...)` marker extension method is a no-op (simply returns the incoming value).
  - It instructs the source generator to emit the cleanup method containing your cleanup action.
- You must call `Cleanup()` yourself (typically from `OnDestroy`).

Example (dispose a `ComputeBuffer` on destroy):

```csharp
public sealed partial class Example : MonoBehaviour
{
    [Inject]
    void Awake()
    {
        Buffer = new ComputeBuffer(1024, sizeof(float)).Cleanup(static x => x.Release());
    }

    void OnDestroy()
        => Cleanup();
}
```

## Multiple `[Inject]` methods

You can have multiple `[Inject]` methods in the same class:

```csharp
public sealed partial class Example : MonoBehaviour
{
    [Inject] void InjectPhysics() => Rigidbody = GetComponent<Rigidbody>();
    [Inject] void InjectVisuals() => Renderer = GetComponent<Renderer>();
}
```

Do not assign to the same identifier in multiple `[Inject]` methods to avoid codegen conflicts.

## Static `[Inject]`

`[Inject]` also works for static methods and can generate static members.

```csharp
[Singleton]
public sealed partial class GameManager : MonoBehaviour { }

public static partial class Globals
{
    [Inject]
    public static void Init()
        => Manager = Find.Singleton<GameManager>();
}
```

## Edit mode vs play mode behavior

In the Unity editor, Medicine tries to keep injected access useful for tooling:
- For non-`IDisposable` injections, in edit mode the generated getter evaluates the original initializer expression.
    - For `IDisposable` objects, the generator avoids re-evaluating the initializer in edit mode to reduce accidental leaks.
- In play mode (and in builds), it returns the cached backing field value.
- The edit mode compatibility code is stripped from builds.

Practical consequence:
- In edit mode, a property can appear working even if your `[Inject]` method was never invoked.
- In play mode, you should still treat `[Inject]` as "run this method to populate caches".

## Extra notes

- Generated properties are tagged with a `DeclaredAt` attribute that points back to the `[Inject]` method and line number.
  - This is useful for IDE navigation (from the generated source back to your `[Inject]` site) and is not meant as a public API.
