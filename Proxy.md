> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# @Proxy

`com.rmjtromp.reflection.mapping.Proxy` is a marker annotation that identifies an abstract class as a proxy definition for use with [`ReflectionKit.map()`](ReflectionKit).

---

## Definition

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.TYPE)
public @interface Proxy {
}
```

**Retention:** `RUNTIME` — available via reflection at runtime

**Target:** `TYPE` — applied to classes only

---

## Usage

Place `@Proxy` on an abstract class that represents your desired API over an opaque target object. The class must be:

- **Abstract** — concrete classes are rejected
- **Not an interface** — only abstract classes are supported
- **Not final** — a subclass is generated at runtime

```java
@Proxy
abstract class Player {
    public String name;
    public int health;

    abstract void attack(Object enemy);
}

// Create a proxy backed by a target object
Player player = ReflectionKit.map(craftPlayer).to(Player.class);
```

---

## What @Proxy Enables

When a class is annotated with `@Proxy`:

1. **It can be passed to [`MappedProxy.to()`](MappedProxy)** — which generates a live proxy instance at runtime
2. **Its fields are used as a proxy field mapping** — each non-static field is resolved from the target object (by name, [`@Alias`](Alias), or getter fallback)
3. **Its abstract methods are intercepted** — delegated to the target, with support for getter/setter field access, aliasing, and [`@FieldAccess`](FieldAccess)
4. **It can be auto-wrapped as a nested proxy** — if a proxy field's type is also annotated with `@Proxy`, the resolved value is automatically mapped

```java
@Proxy
abstract class ConnectionProxy {
    public String address;
}

@Proxy
abstract class Player {
    public String name;
    public ConnectionProxy connection; // auto-wrapped because ConnectionProxy has @Proxy
}
```

---

## Validation Errors

| Condition | Error |
|-----------|-------|
| Missing `@Proxy` | `"Target type must be annotated with @Proxy"` |
| Is an interface | `"Interfaces are not supported, use an abstract class"` |
| Not abstract | `"Target type must be abstract"` |
| Is final | `"Target type must not be final"` |

---

## See Also

- [`MappedProxy`](MappedProxy) — the proxy factory that reads `@Proxy` classes
- [`@Alias`](Alias) — map fields/methods to alternative names
- [`@FieldAccess`](FieldAccess) — force field resolution on getter/setter methods
- [`MappedBase`](MappedBase) — optional base class with helper methods
