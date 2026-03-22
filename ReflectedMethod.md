> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# ReflectedMethod

`com.rmjtromp.reflection.ReflectedMethod` wraps method invocation with a fluent API. It is created via [`ReflectedClass.method()`](ReflectedClass) or returned from [`ReflectedClass.methods()`](ReflectedClass).

Methods are resolved lazily on first invocation. The search walks the class hierarchy first (class, superclasses), then interfaces. Private, protected, and default-access methods are all accessible. Overload resolution automatically picks the most specific match.

---

## Methods

### `type(Class<?> returnType)`

Narrows the method search to only methods whose return type is assignable to the given type. Primitive and boxed types are matched interchangeably.

**Parameters:**
- `returnType` — the required return type (must not be `null`)

**Returns:** `this` (for chaining)

```java
// Only match methods returning String
String result = ReflectionKit.query(obj)
        .method("compute")
        .type(String.class)
        .call();

// Match a method returning int (primitive)
int count = ReflectionKit.query(obj)
        .method("compute")
        .type(int.class)
        .call(true);
```

---

### `params(Class<?>... paramTypes)`

Explicitly sets the expected parameter types for overload disambiguation. When `params()` is called, the method resolution uses these types instead of inferring them from the arguments at call time.

**Parameters:**
- `paramTypes` — the expected parameter types (pass no args for zero-arg methods, `null` is treated as empty)

**Returns:** `this` (for chaining)

```java
// Disambiguate overloads
ReflectionKit.query(obj)
        .method("process")
        .params(Number.class)   // pick process(Number), not process(Integer)
        .call(42);

// Explicit zero-arg
ReflectionKit.query(obj)
        .method("reset")
        .params()
        .call();
```

---

### `call(Object... args)`

Invokes the method with the given arguments and returns the result. If `params()` was not called, parameter types are inferred from the runtime types of `args`.

**Type parameter:** `<T>` — the expected return type (unchecked cast)

**Parameters:**
- `args` — the method arguments

**Returns:** the return value, or `null` for void methods

**Throws:** `ReflectionException` wrapping:
- The method's own thrown exception (via `InvocationTargetException` — original cause is preserved)
- `IllegalAccessException` / `IllegalArgumentException` for access or argument errors

```java
// Simple call
String greeting = ReflectionKit.query(user).method("greet").call();

// With arguments
String result = ReflectionKit.query(obj).method("process").call("input", 42);

// Null arguments (matches any non-primitive parameter)
String result = ReflectionKit.query(obj).method("handle").call((Object) null);

// Static method via class query
String echo = ReflectionKit.query(Utils.class).method("echo").call("hello");

// Exception from the method itself is preserved
try {
    ReflectionKit.query(obj).method("riskyMethod").call();
} catch (ReflectionException e) {
    Throwable cause = e.getCause(); // the original exception thrown by riskyMethod
}
```

---

### `getMethod()`

Returns the underlying `java.lang.reflect.Method` object. Triggers method resolution if not already resolved.

**Returns:** `Method`

**Throws:** `ReflectionException` if the method cannot be found or is ambiguous

```java
Method method = ReflectionKit.query(obj).method("process").getMethod();
System.out.println(method.getReturnType()); // class java.lang.String
```

---

### `all()`

Returns all methods matching the configured name, return type, and parameter filters. Useful for inspecting all overloads.

**Returns:** unmodifiable `List<ReflectedMethod>`

```java
List<ReflectedMethod> overloads = ReflectionKit.query(obj).method("process").all();
System.out.println("Found " + overloads.size() + " overloads");
```

---

### `query(Object... args)`

Convenience method that calls the method and wraps the result in a `ReflectedObject` for further reflection chaining.

**Parameters:**
- `args` — the method arguments

**Returns:** `ReflectedObject`

**Throws:** `ReflectionException` if the method returns `null`

```java
// Chain: call method, then access a field on the result
int length = ReflectionKit.query(factory)
        .method("createUser")
        .query("Alice")
        .field("name")
        .query()
        .method("length")
        .call();
```

---

### `asFunction()`

Wraps the method as a `Function<Object[], T>`. The function takes an array of arguments and returns the method's result.

**Type parameter:** `<T>` — the expected return type

**Returns:** `Function<Object[], T>`

```java
Function<Object[], String> fn = ReflectionKit.query(obj)
        .method("greet")
        .params(String.class)
        .asFunction();

String result = fn.apply(new Object[]{"Alice"});
```

---

### `asSupplier()`

Wraps a zero-arg method as a `Supplier<T>`.

**Type parameter:** `<T>` — the expected return type

**Returns:** `Supplier<T>`

```java
Supplier<String> supplier = ReflectionKit.query(obj)
        .method("getStatus")
        .asSupplier();

String status = supplier.get();
```

---

### `annotation(Class<A> type)`

Returns the annotation of the given type on this method.

**Type parameter:** `<A extends Annotation>`

**Parameters:**
- `type` — the annotation class

**Returns:** the annotation instance

**Throws:** `ReflectionException` if the annotation is not present

```java
MyAnnotation ann = ReflectionKit.query(obj)
        .method("process")
        .annotation(MyAnnotation.class);
```

---

### `hasAnnotation(Class<? extends Annotation> type)`

Checks whether the method has the given annotation.

**Parameters:**
- `type` — the annotation class

**Returns:** `true` if present, `false` otherwise

```java
if (ReflectionKit.query(obj).method("process").hasAnnotation(Deprecated.class)) {
    System.out.println("Method is deprecated");
}
```

---

## Overload Resolution

When multiple methods match the given name and parameter types, ReflectionKit uses the following algorithm:

1. **Filter** candidates by name, return type (if `type()` was called), and parameter types
2. **Rank** by class hierarchy — methods declared closer to the target class are preferred over those in superclasses, and class methods are preferred over interface default methods
3. If a single match exists at the best rank, use it
4. If multiple matches exist at the same rank, **score by specificity** — a method with more specific parameter types beats one with broader types (e.g., `process(Integer)` beats `process(Number)`)
5. If still tied, throw `ReflectionException` with all candidates listed — use `params()` to disambiguate

### Null Arguments

When you pass `null` as an argument (without using `params()`), the parameter type is inferred as `null`, which matches any non-primitive parameter type. It will **not** match primitive parameters (`int`, `boolean`, etc.).
