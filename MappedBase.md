> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# MappedBase

`com.rmjtromp.reflection.mapping.MappedBase` is an optional abstract base class for [`@Proxy`](Proxy)-annotated classes. It provides convenient helper methods for direct field access, method invocation, and retrieving the underlying target object.

Extending `MappedBase` is not required — proxies work without it. Use it when you need to access the target's members programmatically from within concrete methods on the proxy.

---

## Methods

### `field(String fieldName)`

Reads a field value from the target object by name.

**Type parameter:** `<T>` — the expected return type (unchecked cast)

**Parameters:**
- `fieldName` — the field name on the target

**Returns:** the field value

**Throws:** `ReflectionException` if the field cannot be found or accessed

```java
@Proxy
abstract class Player extends MappedBase {
    public String shout() {
        String name = field("name");
        return name.toUpperCase();
    }
}
```

---

### `field(String fieldName, Class<T> type)`

Type-safe variant of `field()`. Uses `Class.cast()` to verify the type at runtime.

**Parameters:**
- `fieldName` — the field name on the target
- `type` — the expected type

**Returns:** the field value cast to `T`

**Throws:**
- `ReflectionException` if the field cannot be found or accessed
- `ClassCastException` if the value is not assignable to `type`

```java
@Proxy
abstract class Player extends MappedBase {
    public int getHealthSafe() {
        return field("hp", Integer.class);
    }
}
```

---

### `call(String methodName, Object... args)`

Invokes a method on the target object by name with the given arguments.

**Type parameter:** `<T>` — the expected return type (unchecked cast)

**Parameters:**
- `methodName` — the method name on the target
- `args` — the method arguments

**Returns:** the method return value

**Throws:** `ReflectionException` if the method cannot be found or invocation fails

```java
@Proxy
abstract class Player extends MappedBase {
    public String greetLoudly(String message) {
        String result = call("greet", message);
        return result.toUpperCase();
    }
}
```

---

### `getTarget()`

Returns the underlying target object that the proxy wraps. Useful when you need to pass the original object to external APIs.

**Returns:** `Object` — the target instance

```java
@Proxy
abstract class Player extends MappedBase {
    public void passToApi(SomeApi api) {
        api.process(getTarget());
    }
}
```

---

## Example

```java
@Proxy
abstract class Player extends MappedBase {
    public String name;

    abstract void damage(int amount);

    // Concrete method using MappedBase helpers
    public void damageAndReport(int amount) {
        int before = field("hp", Integer.class);
        damage(amount);
        int after = field("hp", Integer.class);
        System.out.println(name + " took " + (before - after) + " damage");
    }

    // Direct method call on target
    public String greetUppercase(String msg) {
        String greeting = call("greet", msg);
        return greeting.toUpperCase();
    }
}

Player player = ReflectionKit.map(craftPlayer).to(Player.class);
player.damageAndReport(5); // "Steve took 5 damage"
```

---

## See Also

- [`MappedProxy`](MappedProxy) — proxy creation and resolution logic
- [`@Proxy`](Proxy) — marks an abstract class as a proxy definition
