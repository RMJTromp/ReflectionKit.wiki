> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# ReflectionKit

`com.rmjtromp.ReflectionKit` is the main entry point of the library. It provides two static `query()` methods that return either a [`ReflectedClass`](ReflectedClass) or a [`ReflectedObject`](ReflectedObject).

---

## Methods

### `query(Class<?> clazz)`

Creates a [`ReflectedClass`](ReflectedClass) wrapper for type-level reflection. Use this when you want to access static members, constructors, or inspect the class hierarchy without an instance.

**Parameters:**
- `clazz` — the target class (must not be `null`)

**Returns:** `ReflectedClass`

**Throws:** `ReflectionException` if `clazz` is `null`

```java
// Access a static field
ReflectedClass reflected = ReflectionKit.query(MyConfig.class);
String value = reflected.field("DEFAULT_TIMEOUT").get(String.class);

// Instantiate via constructor
MyConfig config = ReflectionKit.query(MyConfig.class)
        .constructor()
        .newInstance("production");

// Inspect class hierarchy
List<ReflectedClass> hierarchy = ReflectionKit.query(MyService.class).hierarchy();
```

---

### `query(Object instance)`

Creates a [`ReflectedObject`](ReflectedObject) wrapper for instance-level reflection. Use this when you have a live object and want to read/write its fields or invoke its methods.

**Parameters:**
- `instance` — the target object (must not be `null`)

**Returns:** `ReflectedObject`

**Throws:** `ReflectionException` if `instance` is `null`

```java
User user = new User("Alice", 30);

// Read a private field
String name = ReflectionKit.query(user).field("name").get(String.class);

// Write a private field
ReflectionKit.query(user).field("age").set(31);

// Call a private method
String greeting = ReflectionKit.query(user).method("greet").call();
```

---

## Choosing Between the Two

| Scenario | Method |
|----------|--------|
| Access static fields/methods | `query(MyClass.class)` |
| Create instances via constructor | `query(MyClass.class)` |
| Inspect class hierarchy | `query(MyClass.class)` |
| Read/write instance fields | `query(myObject)` |
| Call instance methods | `query(myObject)` |
| Access static members from an instance | Either works |
