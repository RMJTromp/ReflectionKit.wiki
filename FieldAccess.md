> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# @FieldAccess

`com.rmjtromp.reflection.mapping.FieldAccess` is a marker annotation that forces a proxy method to resolve directly to a field on the target, skipping method lookup entirely. It is used on abstract methods within [`@Proxy`](Proxy)-annotated classes.

---

## Definition

```java
@Retention(RetentionPolicy.RUNTIME)
@Target(ElementType.METHOD)
public @interface FieldAccess {
}
```

**Retention:** `RUNTIME` — available via reflection at runtime

**Target:** `METHOD`

---

## Usage

By default, getter/setter-style methods (`get`/`is`/`has`/`set` prefix) try to find a matching method on the target first, then fall back to field access. Adding `@FieldAccess` skips the method lookup step and goes straight to the field.

This is useful when:
- The target has a method with the same name but different semantics
- You always want to read/write the field directly
- You want to avoid the overhead of method lookup

```java
@Proxy
abstract class Player {
    // Without @FieldAccess: tries target method isAlive() first, then field "alive"
    abstract boolean isAlive();

    // With @FieldAccess: reads target field "alive" directly, ignores any isAlive() method
    @FieldAccess
    abstract boolean isAliveField();
}
```

---

## With Getters

For getter-style methods (0 parameters, non-void return, `get`/`is`/`has` prefix):

```java
@Proxy
abstract class Player {
    // Reads field "health" directly
    @FieldAccess
    abstract int getHealth();

    // Reads field "hp" directly (via @Alias)
    @FieldAccess
    @Alias("hp")
    abstract int getHp();

    // Reads field "alive" directly ("is" prefix stripped)
    @FieldAccess
    abstract boolean isAlive();

    // Reads field "permission" directly ("has" prefix stripped)
    @FieldAccess
    abstract boolean hasPermission();
}
```

---

## With Setters

For setter-style methods (exactly 1 parameter, `set` prefix):

```java
@Proxy
abstract class Player {
    @Alias("hp")
    public int health;

    // Writes field "hp" directly, then syncs proxy field "health"
    @FieldAccess
    @Alias("hp")
    abstract void setHealth(int value);
}
```

After a field-backed setter writes to the target, any proxy fields that map to the same target field are automatically updated to stay in sync.

---

## Resolution Behavior

| Annotation | Getter resolution | Setter resolution |
|------------|-------------------|-------------------|
| *(none)* | method first → field fallback | method first → field fallback |
| `@FieldAccess` | field only | field only |
| `@FieldAccess` + `@Alias("x")` | field "x" only | field "x" only |

---

## See Also

- [`MappedProxy`](MappedProxy) — proxy creation and resolution logic
- [`@Proxy`](Proxy) — marks an abstract class as a proxy definition
- [`@Alias`](Alias) — maps to alternative field/method names on the target
