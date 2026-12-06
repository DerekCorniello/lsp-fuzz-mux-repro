# classes_and_interfaces

This example uses classes with a generic interface bound.

An interface is a **bound**, not a value type. You cannot declare a
`list<Shape>` and fill it with mixed classes:

```
error: 'Shape' is an interface and cannot be used as a value type
= help: Take it as a bound instead, e.g. 'func f<T is Shape>(T value)'.
```

Mux resolves interface calls statically - there is no vtable and no runtime
lookup - so instead of a heterogeneous collection you write a generic function
bounded by the interface, and the compiler generates one version per concrete
type. The call ends up direct, with no dispatch cost.

The constructor uses `common func` because it belongs to the class.

```bash
mux run main.mux
```
