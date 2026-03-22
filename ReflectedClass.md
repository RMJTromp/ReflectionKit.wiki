> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# ReflectedClass

`com.rmjtromp.reflection.ReflectedClass` wraps a `Class<?>` and provides access to its fields, methods, constructors, and class hierarchy. It is returned by [`ReflectionKit.query(Class<?>)`](ReflectionKit).

[`ReflectedObject`](ReflectedObject) extends this class, so all methods listed here are also available on instance queries.

---

## Methods

### `field(String... names)`

Creates a [`ReflectedField`](ReflectedField) for the given field name(s). Multiple names act as aliases — the first match found wins (searched across the entire class hierarchy before moving to the next name).

**Parameters:**
- `names` — one or more field names to look for (at least one required)

**Returns:** `ReflectedField`

**Throws:** `ReflectionException` if no names are provided

```java
// Simple field access
ReflectedField field = ReflectionKit.query(obj).field("name");

// Alias — tries "label" first, falls back to "name"
ReflectedField field = ReflectionKit.query(obj).field("label", "name");
```

---

### `fields()`

Returns all declared fields from the target class and its entire superclass chain (excluding `Object`). Each field is pre-wrapped as a [`ReflectedField`](ReflectedField) and made accessible.

**Returns:** unmodifiable `List<ReflectedField>`

```java
List<ReflectedField> fields = ReflectionKit.query(obj).fields();

for (ReflectedField field : fields) {
    System.out.println(field.getField().getName() + " = " + field.get());
}
```

---

### `method(String... names)`

Creates a [`ReflectedMethod`](ReflectedMethod) for the given method name(s). Multiple names act as aliases.

**Parameters:**
- `names` — one or more method names (at least one required)

**Returns:** `ReflectedMethod`

**Throws:** `ReflectionException` if no names are provided

```java
ReflectedMethod method = ReflectionKit.query(obj).method("process");
method.call("input");

// Alias — tries "handle" first, falls back to "process"
ReflectionKit.query(obj).method("handle", "process").call("input");
```

---

### `methods()`

Returns all declared methods from the target class, its superclass chain, and all implemented interfaces. Synthetic and bridge methods are excluded.

**Returns:** unmodifiable `List<ReflectedMethod>`

```java
List<ReflectedMethod> methods = ReflectionKit.query(MyService.class).methods();

for (ReflectedMethod method : methods) {
    System.out.println(method.getMethod().getName());
}
```

---

### `constructor()`

Creates a [`ReflectedConstructor`](ReflectedConstructor) for the target class. Use `params()` and `newInstance()` on the returned object to configure and invoke.

**Returns:** `ReflectedConstructor`

```java
MyClass instance = ReflectionKit.query(MyClass.class)
        .constructor()
        .newInstance();

// With arguments
MyClass instance = ReflectionKit.query(MyClass.class)
        .constructor()
        .newInstance("arg1", 42);

// Disambiguate with params()
MyClass instance = ReflectionKit.query(MyClass.class)
        .constructor()
        .params(String.class)
        .newInstance("arg1");
```

---

### `superclass()`

Returns a `ReflectedClass` wrapping the direct superclass.

**Returns:** `ReflectedClass`

**Throws:** `ReflectionException` if the class has no superclass beyond `Object` (e.g., `Object` itself, interfaces, or classes that directly extend `Object`)

```java
ReflectedClass parent = ReflectionKit.query(ChildClass.class).superclass();
System.out.println(parent.getTargetClass().getSimpleName()); // "ParentClass"
```

---

### `interfaces()`

Returns all directly implemented interfaces of the target class.

**Returns:** unmodifiable `List<ReflectedClass>`

```java
List<ReflectedClass> interfaces = ReflectionKit.query(MyService.class).interfaces();
// Returns [Serializable, Comparable] if MyService implements those directly
```

> Returns an empty list if the class implements no interfaces.

---

### `hierarchy()`

Returns the complete type hierarchy: the class itself, all superclasses (up to but excluding `Object`), and all interfaces (including transitively inherited ones). Uses insertion-order deduplication, so diamond inheritance produces no duplicates.

**Returns:** unmodifiable `List<ReflectedClass>`

```java
// Given: Child extends Parent implements InterfaceA
//        Parent implements InterfaceB
//        InterfaceA extends InterfaceC

List<ReflectedClass> hierarchy = ReflectionKit.query(Child.class).hierarchy();
// [Child, Parent, InterfaceA, InterfaceC, InterfaceB]
```

---

### `getTargetClass()`

Returns the underlying `Class<?>` object.

**Returns:** `Class<?>`

```java
Class<?> clazz = ReflectionKit.query(MyClass.class).getTargetClass();
```
