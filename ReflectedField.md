> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# ReflectedField

`com.rmjtromp.reflection.ReflectedField` wraps field access with a fluent API. It is created via [`ReflectedClass.field()`](ReflectedClass) or returned from [`ReflectedClass.fields()`](ReflectedClass).

Fields are resolved lazily on first access. The search walks the class hierarchy (class, then superclasses) until a matching field is found. Private, protected, and package-private fields are all accessible.

---

## Methods

### `type(Class<?> fieldType)`

Narrows the field search to only fields whose type is assignable to the given type. Primitive and boxed types are matched interchangeably (e.g., `int.class` matches `Integer.class` and vice versa).

**Parameters:**
- `fieldType` — the required field type (must not be `null`)

**Returns:** `this` (for chaining)

```java
// Only match if the field is a CharSequence (or subtype)
String value = ReflectionKit.query(obj)
        .field("data")
        .type(CharSequence.class)
        .get(String.class);

// Primitive/boxed interchangeability
int count = ReflectionKit.query(obj)
        .field("count")
        .type(Integer.class)  // matches an int field
        .get();
```

---

### `get()`

Returns the current value of the field. For instance fields, reads from the bound instance. For static fields, reads from the class.

**Type parameter:** `<T>` — the expected return type (unchecked cast)

**Returns:** the field value, or `null` if the field contains `null`

**Throws:** `ReflectionException` if the field cannot be found or accessed

```java
String name = ReflectionKit.query(user).field("name").get();

// Static field via class query
String version = ReflectionKit.query(Config.class).field("VERSION").get();
```

---

### `get(Class<T> type)`

Type-safe variant of `get()`. Uses `Class.cast()` to verify the type at runtime.

**Parameters:**
- `type` — the expected type

**Returns:** the field value cast to `T`

**Throws:**
- `ReflectionException` if the field cannot be found or accessed
- `ClassCastException` if the value is not assignable to `type`

```java
String name = ReflectionKit.query(user).field("name").get(String.class);

// Throws ClassCastException:
Integer wrong = ReflectionKit.query(user).field("name").get(Integer.class);
```

---

### `getOptional()`

Returns the field value wrapped in an `Optional`. Returns `Optional.empty()` if the field value is `null`, the field doesn't exist, or any `RuntimeException` occurs during resolution.

**Type parameter:** `<T>` — the expected return type

**Returns:** `Optional<T>`

```java
Optional<String> name = ReflectionKit.query(user).field("nickname").getOptional();
name.ifPresent(System.out::println);

// Gracefully handles missing fields
Optional<String> missing = ReflectionKit.query(user).field("nonexistent").getOptional();
// empty, no exception thrown
```

---

### `set(Object value)`

Sets the field to the given value. Works on private and final fields (via `setAccessible`). For primitive fields, you can pass the boxed equivalent.

**Parameters:**
- `value` — the value to set (can be `null` for reference types)

**Returns:** `this` (for chaining)

**Throws:** `ReflectionException` if the field cannot be found, accessed, or the value type is incompatible

```java
ReflectionKit.query(user).field("name").set("Bob");

// Chaining
ReflectionKit.query(user)
        .field("age").set(25)
        .type(int.class);  // type() resets resolution, but set already resolved

// Setting a primitive field with a boxed value
ReflectionKit.query(obj).field("count").set(Integer.valueOf(42));

// Wrong type throws ReflectionException
ReflectionKit.query(user).field("name").set(12345); // throws!
```

---

### `getField()`

Returns the underlying `java.lang.reflect.Field` object. Triggers field resolution if not already resolved.

**Returns:** `Field`

**Throws:** `ReflectionException` if the field cannot be found

```java
Field field = ReflectionKit.query(user).field("name").getField();
System.out.println(field.getType()); // class java.lang.String
```

---

### `query()`

Convenience method that gets the field value and wraps it in a new `ReflectedObject` for further reflection. Useful for chaining.

**Returns:** `ReflectedObject`

**Throws:** `ReflectionException` if the field value is `null`

```java
// Chain: get field value, then call a method on it
int length = ReflectionKit.query(user)
        .field("name")
        .query()                    // wraps the String in ReflectedObject
        .method("length")
        .call();
```

---

### `annotation(Class<A> type)`

Returns the annotation of the given type on this field.

**Type parameter:** `<A extends Annotation>`

**Parameters:**
- `type` — the annotation class

**Returns:** the annotation instance

**Throws:** `ReflectionException` if the annotation is not present

```java
MyAnnotation ann = ReflectionKit.query(obj)
        .field("data")
        .annotation(MyAnnotation.class);

String value = ann.value();
```

---

### `hasAnnotation(Class<? extends Annotation> type)`

Checks whether the field has the given annotation.

**Parameters:**
- `type` — the annotation class

**Returns:** `true` if the annotation is present, `false` otherwise

```java
if (ReflectionKit.query(obj).field("data").hasAnnotation(Deprecated.class)) {
    System.out.println("Field is deprecated");
}
```

---

## Field Resolution Order

When `field("name1", "name2")` is called, resolution works as follows:

1. For each name (in order):
   1. Search the target class
   2. Search its superclass
   3. Search the superclass's superclass, etc. (up to but excluding `Object`)
   4. If a `type()` filter is set, skip fields that don't match
   5. Return the first match
2. If no match is found for any name, throw `ReflectionException`
