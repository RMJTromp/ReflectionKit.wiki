> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# ReflectedObject

`com.rmjtromp.reflection.ReflectedObject` extends [`ReflectedClass`](ReflectedClass) and wraps a live object instance. It is returned by [`ReflectionKit.query(Object)`](ReflectionKit).

Since it extends `ReflectedClass`, all methods from that class are available here — `field()`, `fields()`, `method()`, `methods()`, `constructor()`, `superclass()`, `interfaces()`, `hierarchy()`, and `getTargetClass()`.

The key difference is that field reads/writes and method invocations operate on the bound instance rather than requiring `null` (which would only work for static members).

---

## Methods

### `getInstance()`

Returns the original object instance that was passed to `ReflectionKit.query(Object)`.

**Returns:** `Object`

```java
User user = new User("Alice");

ReflectedObject reflected = ReflectionKit.query(user);
Object instance = reflected.getInstance();
// instance == user (same reference)
```

---

## Inherited Methods

All methods from [`ReflectedClass`](ReflectedClass) are available. When called on a `ReflectedObject`, field and method operations are automatically bound to the wrapped instance:

```java
User user = new User("Alice", 30);
ReflectedObject reflected = ReflectionKit.query(user);

// Field operations target the instance
String name = reflected.field("name").get(String.class);  // "Alice"
reflected.field("name").set("Bob");

// Method operations target the instance
String result = reflected.method("greet").call();

// Static members also work — the instance is simply ignored
String staticVal = reflected.field("STATIC_FIELD").get(String.class);

// Class hierarchy info is derived from the instance's class
List<ReflectedClass> hierarchy = reflected.hierarchy();
```
