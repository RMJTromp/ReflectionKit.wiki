> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# @Alias

`com.rmjtromp.reflection.mapping.Alias` is an annotation that maps a proxy field or method to alternative names on the target object. It is used within [`@Proxy`](Proxy)-annotated classes.

---

## Definition

```java
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.FIELD, ElementType.METHOD})
public @interface Alias {
    String[] value();
}
```

**Retention:** `RUNTIME` — available via reflection at runtime

**Target:** `FIELD` and `METHOD`

**Parameters:**
- `value` — one or more alternative names to try when resolving against the target

---

## On Fields

When placed on a proxy field, `@Alias` provides additional names to search for on the target object. Resolution tries the field's own name first, then each alias in order.

```java
@Proxy
abstract class Player {
    // Tries "health" first, then "hp"
    @Alias("hp")
    public int health;

    // Tries "handler" first, then each alias in order
    @Alias({"_handler", "__handler", "internalHandler"})
    public String handler;
}
```

### Field Resolution Order

1. Try the proxy field's declared name on the target
2. Try each `@Alias` name in order
3. Fall back to getter methods (`get<Name>()`, `is<Name>()`) using the primary name
4. If nothing matches, throw `ReflectionException`

---

## On Methods

When placed on an abstract method, `@Alias` controls which method or field name(s) to look up on the target.

### Regular Method Delegation

For methods that aren't getter/setter patterns, `@Alias` provides alternative method names:

```java
@Proxy
abstract class Player {
    // Tries "teleport" first, then "teleportTo" on the target
    @Alias("teleportTo")
    abstract void teleport(double x, double y, double z);

    // Tries "sayHello" first, then "greet", then "hi"
    @Alias({"greet", "hi"})
    abstract String sayHello(String name);
}
```

### Getter/Setter Methods

For getter/setter methods (`get`/`is`/`has`/`set` prefix), `@Alias` overrides which field name(s) to search for during field fallback. It also provides alternative method names during method lookup.

```java
@Proxy
abstract class Player {
    // As a getter: tries method "getHealth" first, then reads field "hp"
    @Alias("hp")
    abstract int getHealth();

    // As a setter: tries method "setHealth" first, then writes field "hp"
    @Alias("hp")
    abstract void setHealth(int value);

    // Combined with @FieldAccess: skips method lookup, reads field "hp" directly
    @FieldAccess
    @Alias("hp")
    abstract int getHp();
}
```

---

## Multiple Aliases

When multiple aliases are provided, they are tried in order. The first successful match is used.

```java
@Proxy
abstract class Player {
    // Field: tries "handler", "_hiddenHandler", "__handler" in order
    @Alias({"_hiddenHandler", "__handler"})
    public String handler;

    // Method: tries "send", "sendMessage", "dispatchMessage" in order
    @Alias({"sendMessage", "dispatchMessage"})
    abstract void send(String message);
}
```

---

## See Also

- [`MappedProxy`](MappedProxy) — proxy creation and resolution logic
- [`@Proxy`](Proxy) — marks an abstract class as a proxy definition
- [`@FieldAccess`](FieldAccess) — forces field resolution, skipping method lookup
