> [!NOTE]
> This wiki was generated with the assistance of AI and may not be perfectly accurate in all details. If you spot any issues, feel free to open a pull request or file an issue.

# ReflectionKit

**ReflectionKit** is a lightweight Java utility library that simplifies Java reflection with a clean, fluent API. It removes the verbosity and boilerplate of standard `java.lang.reflect` operations, making it easy to access fields, invoke methods, call constructors, and navigate class hierarchies — including private and inherited members.

## Features

- Fluent, chainable API
- Automatic access to private, protected, and inherited members
- Smart overload resolution for methods and constructors
- Primitive/boxed type matching
- Field aliasing (try multiple names)
- Type-safe getters with `Optional` support
- Annotation introspection
- Full class hierarchy traversal (superclasses + interfaces)

## Quick Start

```java
import com.rmjtromp.ReflectionKit;

// Query an instance — access fields, methods, constructors
ReflectedObject reflected = ReflectionKit.query(myObject);
String name = reflected.field("name").get(String.class);
reflected.method("doSomething").call("arg1", 42);

// Query a class — access static members, constructors, hierarchy info
ReflectedClass reflected = ReflectionKit.query(MyClass.class);
reflected.field("STATIC_FIELD").set("newValue");
MyClass instance = reflected.constructor().newInstance("arg");
```

## Wiki Pages

| Page | Description |
|------|-------------|
| [ReflectionKit](ReflectionKit) | Entry point — `query()` and `map()` factory methods |
| [ReflectedClass](ReflectedClass) | Class-level reflection, hierarchy navigation |
| [ReflectedObject](ReflectedObject) | Instance-level reflection |
| [ReflectedField](ReflectedField) | Field access — get, set, type filter, annotations |
| [ReflectedMethod](ReflectedMethod) | Method invocation — overload resolution, return type filter, functional adapters |
| [ReflectedConstructor](ReflectedConstructor) | Constructor invocation — instantiation, overload resolution |
| [MappedProxy](MappedProxy) | Proxy mapping — map opaque objects to typed abstract classes |
| [@Proxy](Proxy) | Annotation — marks an abstract class as a proxy definition |
| [@Alias](Alias) | Annotation — maps fields/methods to alternative names on the target |
| [@FieldAccess](FieldAccess) | Annotation — forces direct field resolution, skips method lookup |
| [MappedBase](MappedBase) | Optional base class — `field()`, `call()`, `getTarget()` helpers |

## Requirements

- Java 8+
