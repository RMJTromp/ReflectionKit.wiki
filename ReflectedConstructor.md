> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# ReflectedConstructor

`com.rmjtromp.reflection.ReflectedConstructor` wraps constructor invocation with a fluent API. It is created via [`ReflectedClass.constructor()`](ReflectedClass).

Constructors are resolved lazily on first invocation. Private constructors are accessible. Overload resolution works the same way as for methods.

---

## Methods

### `params(Class<?>... paramTypes)`

Explicitly sets the expected parameter types for overload disambiguation. When not called, types are inferred from the arguments passed to `newInstance()`.

**Parameters:**
- `paramTypes` — the expected parameter types (pass no args for the default constructor, `null` is treated as empty)

**Returns:** `this` (for chaining)

```java
// Pick the constructor that takes a Number, not the one that takes Integer
MyClass instance = ReflectionKit.query(MyClass.class)
        .constructor()
        .params(Number.class)
        .newInstance(42);

// Explicitly target the default constructor
MyClass instance = ReflectionKit.query(MyClass.class)
        .constructor()
        .params()
        .newInstance();
```

---

### `newInstance(Object... args)`

Invokes the constructor with the given arguments and returns the new instance.

**Type parameter:** `<T>` — the expected return type (unchecked cast)

**Parameters:**
- `args` — the constructor arguments

**Returns:** the new instance

**Throws:** `ReflectionException` wrapping:
- The constructor's own thrown exception (original cause preserved)
- `InstantiationException` if the class is abstract, an interface, or a primitive
- `IllegalAccessException` / `IllegalArgumentException` for access or argument errors

```java
// Default constructor
MyClass instance = ReflectionKit.query(MyClass.class)
        .constructor()
        .newInstance();

// With arguments — type is inferred
MyClass instance = ReflectionKit.query(MyClass.class)
        .constructor()
        .newInstance("hello", 42);

// Private constructor (e.g., singleton)
Singleton instance = ReflectionKit.query(Singleton.class)
        .constructor()
        .newInstance();

// Constructor that throws — exception is wrapped
try {
    ReflectionKit.query(MyClass.class).constructor().newInstance("bad-input");
} catch (ReflectionException e) {
    Throwable cause = e.getCause(); // the original exception from the constructor
}
```

---

### `getConstructor()`

Returns the underlying `java.lang.reflect.Constructor<?>` object. Triggers constructor resolution if not already resolved.

**Returns:** `Constructor<?>`

**Throws:** `ReflectionException` if no matching constructor is found or resolution is ambiguous

```java
Constructor<?> ctor = ReflectionKit.query(MyClass.class)
        .constructor()
        .params(String.class)
        .getConstructor();

System.out.println(ctor.getParameterCount()); // 1
```

---

### `query(Object... args)`

Convenience method that calls `newInstance()` and wraps the result in a [`ReflectedObject`](ReflectedObject) for further reflection chaining.

**Parameters:**
- `args` — the constructor arguments

**Returns:** `ReflectedObject`

```java
// Chain: create an instance, then read a field on it
String value = ReflectionKit.query(MyClass.class)
        .constructor()
        .query("hello")
        .field("processedValue")
        .get(String.class);
```

---

## Overload Resolution

Constructor overload resolution follows the same algorithm as [`ReflectedMethod`](ReflectedMethod#overload-resolution):

1. Filter by parameter types
2. If a single match, use it
3. If multiple matches, score by specificity (more specific parameter types win)
4. If still ambiguous, throw `ReflectionException` — use `params()` to disambiguate

### Abstract Classes and Interfaces

Attempting to instantiate an abstract class or interface will throw a `ReflectionException` wrapping `InstantiationException`.
