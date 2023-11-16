# Jua is a built-in library for accessing Java from Lua

## Getting started
To import Jua add
```lua
require "jua"
```
at the top of your plugin. This will create a global variable called `jua` that contains all the essential functions and values of Jua.
## Jua values
Jua values can store `null`, instances (objects and arrays), primitive values, methods, and classes.
### Jua classes
Any class can be indexed with:
- `f_<fieldName>` to get the Jua value of a static field,
- `c_<className>` to get a Jua nested class,
- `m_<methodName>` to get a Jua method,
- `l_<methodName>` to get a Jua local method which is then called staticly (on `null`),
- `class` to get the class Jua object of that class (`Class<C>`),
- `array` to get the array class of that class (`C[]`),
- `component` if it's an array class to get the component type,
- `cast` to get a function that tries to cast the value passed in to that class,
- `subclass` to create a [subclass](#Subclasses) if it's not an array class.

Primitive types can only be indexed with `class`, `array`, and `cast`. `void` can only be indexed with `class`.
### Jua instances and primitive values
Any instance can be indexed with:
- `f_<fieldName>` to get the Jua value of a field,
- `c_<className>` to get a Jua nested class,
- `m_<methodName>` to get a Jua method,
- `l_<methodName>` to get a Jua local method which is then called on this object,
- `class` to get the Jua class of this value,
- `lua` to try converting this value to a Lua value.

Any array can be indexed with a number to get the element at that position **(0 indexed!)**.

Primitive values can only be indexed with `class` and `lua`.
### Jua methods
**Methods can be untyped** (those that you get from `m_<methodName>` or `l_<methodName>`) **and typed** whose can be obtained by indexing an untyped method with a table of all the argument types of the Java method:
```java
public static void doSomethingWithAString(String aString) {
    System.out.println(aString);
}
```
```lua
local untypedMethod = SomeClass.l_doSomethingWithAString;
local typedMethod = untypedMethod[{String}];
typedMethod("some string");
```

**Methods can also be local and non-local.** Local methods (`l_<methodName>`) are called on the object you got them from (or on `null` if you got them from a class):
```lua
SomeClass.l_doSomethingWithAString("some string");
someClassInstance.l_doSomethingWithAString("some string");
```

Non-local methods (`m_<methodName>`) are called on the first argument, and the rest is passed to the method:
```lua
SomeClass.m_doSomethingWithAString(jua.null, "some other string");
someClassInstance:m_doSomethingWithAString("some other string");
```
## The `jua` table
The global `jua` table created by importing the library contains:
- `void` - the primitive type `void` (only used for getting `void.class`)
- `boolean` - the primitive type `boolean`
- `byte` - the primitive type `byte`
- `short` - the primitive type `short`
- `int` - the primitive type `int`
- `long` - the primitive type `long`
- `float` - the primitive type `float`
- `double` - the primitive type `double`
- `char` - the primitive type `char`
- `string` function to convert a Lua value into a Jua instance of `String`
- `value` function to perform an implicit conversion from Lua value to Jua instance or primitive value
- `luavalue` function to get the value as Jua instance of `LuaValue`
- `luavarargs` function to get the values (varargs) as Jua instance of `Varargs`
- `class` function to get a Jua class by its fully-qualified name