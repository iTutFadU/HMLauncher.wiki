# Jua is a built-in library for accessing Java from Lua
## Getting started
To import Jua add
```lua
require "jua"
```
at the top of your plugin. This will create a global variable called `jua` that contains [all the essential functions and values of Jua](#The_`jua`_table).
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

Any array can be indexed with a number to get the element at that position **(0-indexed!)**.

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
## Subclasses
To create a subclass use `<class>.subclass(<implementation>, <interfaces...>)` where `<class>` is the super class of the newly created class, `<implementation>` is a table that contains functions to override, and `<interfaces...>` is varargs of interfaces this class implements.

To create an implementation of a single interface (i.e. `Runnable`) use `Object.subclass(<implementation>, <interface>)`:
```lua
printsHelloWorld = jua.class("java.lang.Object").subclass({
    run = function(self)
        print "Hello, World!";
    end
}, jua.class "java.lang.Runnable");

printsHelloWorld.l_run();
```
Every method override takes in `self` (`this`) as the first argument and all of method's arguments after it. If the method is static, **`self` would be `jua.null`**.

Constructors of the subclass are the same as its super class.
## Conversion
### Lua values to Jua values
Jua can implicitly convert Lua values to Jua values:
- `nil` is converted to `jua.null`,
- `boolean` is converted to `jua.boolean`,
- any integer is converted to `jua.int`,
- any other `number` is converted to `jua.double`,
- `string` is converted to `jua.class "java.lang.String"`,
- `userdata` if it is a Jua value stays the same.

All the other values cannot be converted, and an error is thrown.

Primitive types do not convert Lua values to Jua values implicitly but convert them to the primitive type.
### Jua values to Lua values
When you index any Jua instance or primitive value, Jua tries to convert it to a Lua value:
- `null` is converted to `nil`,
- all the numbers and their wrappers are converted to `number`s,
- `boolean` is converted to `boolean`,
- `char` is converted to a `string` with this character (you can use `jua.int(<jua_char>).lua` to convert `<jua_char>` to a `number`,
- `String` is converted to `string`,
- `LuaValue` is converted to the stored value,
- arrays are converted to `table`s with converted values.

Jua cannot convert instances of other classes to Lua values and will throw an error.
### Untyped methods
When you call an untyped method, Jua tries to find a method with the same name, same number of arguments and the exact same types (`null` has type `Object`). If you use subclasses, wrappers (or do not use them), you can cast all of arguments to correct types or make the method typed so Jua can find it.
## Operators
### On classes
You can call any Jua class to call its constructor. You can also index any Jua class with a table to get a typed constructor.
### On methods
You can call any Jua method and you can index untyped Jua methods with a table to get a typed method.
### On instances and primitive values
> You cannot use arithmetic operators on numbers yet, they will be added later.

You can you the length (`#`) operator on an array to get its length and you can use the concatenation (`..`) operator to convert any Jua value into a Lua string and concatenate with any other Jua value or Lua string. You can also index any array with a Lua integer to get the value at that index **(0-indexed!)**.

The equal (`==`) and not equal (`~=`) operators return `true` if the objects are **the same**, and `false` otherwise.
## Access
By using regular Jua you can only access **public** classes, methods, and fields. By using reflection you can access classes, methods, and fields with **default (package)** access *but only inside `org.hyphenmagnet.jua` package*.