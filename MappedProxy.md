> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# MappedProxy

`com.rmjtromp.reflection.mapping.MappedProxy` is the bridge between a target object and a [`@Proxy`](Proxy)-annotated abstract class. It is created via [`ReflectionKit.map()`](ReflectionKit) and exposes a single `to()` method that generates a live proxy instance.

---

## Methods

### `to(Class<T> type)`

Creates a proxy instance of the given abstract class, backed by the wrapped target object. Fields on the proxy are eagerly populated from the target, and abstract methods are intercepted and delegated to the target at call time.

**Type parameter:** `<T>` — the proxy class type

**Parameters:**
- `type` — an abstract class annotated with [`@Proxy`](Proxy) (must not be `null`, an interface, or final)

**Returns:** an instance of `T` with fields populated and abstract methods wired to the target

**Throws:** `ReflectionException` if:
- `type` is `null`
- `type` is not annotated with `@Proxy`
- `type` is an interface (only abstract classes are supported)
- `type` is not abstract
- `type` is final
- a declared proxy field cannot be resolved on the target

```java
// Basic usage
Player player = ReflectionKit.map(craftPlayer).to(Player.class);

// Access populated fields directly
System.out.println(player.name);

// Call abstract methods — delegated to the target
player.attack(enemy);
```

---

## Proxy Requirements

The class passed to `to()` must satisfy all of the following:

| Requirement | Why |
|-------------|-----|
| Annotated with [`@Proxy`](Proxy) | Marks the class as a proxy definition |
| Abstract | Concrete classes have nothing to intercept |
| Not an interface | ByteBuddy subclassing requires a class |
| Not final | ByteBuddy must be able to extend it |
| No-arg constructor accessible | The generated subclass needs to be instantiated |

---

## How It Works

### Field Population

When `to()` is called, all non-static instance fields declared on the proxy class (and its superclasses, up to but excluding [`MappedBase`](MappedBase) and `Object`) are eagerly populated from the target:

1. For each proxy field, try to find a field on the target with the same name
2. If [`@Alias`](Alias) is present, also try each alias name
3. If no field is found, fall back to getter methods (`get<Name>()`, then `is<Name>()`)
4. If the proxy field's type is itself annotated with `@Proxy`, the resolved value is automatically wrapped as a nested proxy

```java
@Proxy
abstract class Player {
    public String name;          // resolved from target field "name"

    @Alias("hp")
    public int health;           // resolved from target field "hp"

    public ConnectionProxy conn; // auto-wrapped if ConnectionProxy is @Proxy
}
```

### Method Interception

Abstract methods are intercepted at call time (lazily) and resolved against the target. The resolution strategy depends on the method signature and annotations:

**Getter methods** — 0 parameters, non-void return, name starts with `get`, `is`, or `has`:
1. Strip the prefix and derive the field name (e.g., `getHealth` → `health`)
2. If [`@Alias`](Alias) is present, use the alias name(s) instead
3. Unless [`@FieldAccess`](FieldAccess) is present, try to find a matching method on the target first
4. Fall back to reading the target field

**Setter methods** — exactly 1 parameter, name starts with `set`:
1. Strip the prefix and derive the field name (e.g., `setHealth` → `health`)
2. If [`@Alias`](Alias) is present, use the alias name(s) instead
3. Unless [`@FieldAccess`](FieldAccess) is present, try to find a matching method on the target first
4. Fall back to setting the target field (with type compatibility check)
5. After a field set, any proxy fields that map to the same target field are automatically synced

**Other methods** — delegated directly to a method with the same name (or [`@Alias`](Alias) names) on the target.

```java
@Proxy
abstract class Player {
    @Alias("hp")
    public int health;

    // Getter: tries target method getHp() first, falls back to field "hp"
    abstract int getHp();

    // Setter: tries target method setHp(int) first, falls back to field "hp"
    // Also syncs the "health" proxy field after setting
    @Alias("hp")
    @FieldAccess
    abstract void setHealth(int value);

    // Field access only — skips method lookup
    @FieldAccess
    abstract boolean isAlive();

    // Regular method delegation
    abstract void attack(Object enemy);

    // Aliased method — calls "teleportTo" on the target
    @Alias("teleportTo")
    abstract void teleport(double x, double y, double z);
}
```

### Lazy Resolution & Version-Specific Dispatch

Abstract methods are only resolved when actually called. This means you can define concrete methods on the proxy that branch between abstract methods — only the called branch needs to resolve successfully.

```java
@Proxy
abstract class Player {
    @Alias("teleportTo")
    protected abstract void legacyTeleport(Object location);

    @Alias("teleportPlayer")
    protected abstract void newerTeleport(Object player);

    // Only the branch that is called needs to exist on the target
    public void teleport(Object obj, boolean legacy) {
        if (legacy) {
            legacyTeleport(obj);
        } else {
            newerTeleport(obj);
        }
    }
}
```

---

## Full Example

```java
// The opaque target class (e.g., from a third-party library)
// class CraftPlayer {
//     private int hp = 20;
//     private boolean alive = true;
//     private CraftConnection connection = new CraftConnection();
//     public String getName() { return "Steve"; }
//     public void damage(int amount) { hp -= amount; }
// }

@Proxy
abstract class ConnectionProxy {
    public String address;
    public abstract void sendPacket(String packet);
}

@Proxy
abstract class Player extends MappedBase {
    public String name;

    @Alias("hp")
    public int health;

    public ConnectionProxy connection;  // auto-wrapped nested proxy

    abstract void damage(int amount);

    @FieldAccess
    abstract boolean isAlive();

    @Alias("hp")
    @FieldAccess
    abstract void setHealth(int value);
}

// Create the proxy
CraftPlayer internal = new CraftPlayer();
Player player = ReflectionKit.map(internal).to(Player.class);

// Read fields
player.name;                  // "Steve"
player.health;                // 20
player.connection.address;    // "127.0.0.1"

// Call methods
player.damage(5);             // delegates to CraftPlayer.damage()
player.isAlive();             // reads target field "alive"

// Set via field access — also syncs player.health
player.setHealth(100);
player.health;                // 100

// MappedBase helpers
player.field("hp");           // 100
player.call("damage", 10);   // calls target method directly
```

---

## See Also

- [`ReflectionKit.map()`](ReflectionKit) — creates a `MappedProxy`
- [`@Proxy`](Proxy) — marks an abstract class as a proxy definition
- [`@Alias`](Alias) — maps to alternative field/method names on the target
- [`@FieldAccess`](FieldAccess) — forces field resolution, skipping method lookup
- [`MappedBase`](MappedBase) — optional base class with `field()`, `call()`, and `getTarget()` helpers
