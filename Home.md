UUID Creator
======================================================

A Java library for generating and handling RFC-4122 UUIDs.

### RFC-4122 UUIDs:

* __Version 1__: Time-based;
* __Version 2__: DCE Security;
* __Version 3__: Name-based (MD5);
* __Version 4__: Random-based;
* __Version 5__: Name-based (SHA1);
* __Version 6__: Time-ordered (proposed).

### Non-standard GUIDs:

* __Prefix COMB__: combination of the creation millisecond (prefix) with random bytes;
* __Suffix COMB__: combination of the creation millisecond (suffix) with random bytes;
* __Short Prefix COMB__: combination the creation minute (prefix) with random bytes;
* __Short Suffix COMB__: combination the creation minute (suffix) with random bytes.

How to Use
------------------------------------------------------

### No time to read

This library was designed to be _easy to use_. The only things you have to know are what a UUID is and what type you need.

If you just want a _random_ UUID, which is the most common case, use this single line of code:

```java
UUID uuid = UuidCreator.getRandomBased();
```

Or if you want a UUID that is _based on_ creation time, use this line of code:

```java
UUID uuid = UuidCreator.getTimeBased();
```

Or if you want a UUID that is _ordered by_ creation time, use this line:

```java
UUID uuid = UuidCreator.getTimeOrdered();
```

All UUID types can be generated from the [facade](https://en.wikipedia.org/wiki/Facade_pattern) `UuidCreator`. If you have a special requirement that is not covered by the facade, you can read the rest of this document or check the source code.

The [module name](https://blog.joda.org/2017/04/java-se-9-jpms-module-naming.html) for JDK9+ is the package name: `com.github.f4b6a3.uuid`.

The generators are [thread-safe](https://en.wikipedia.org/wiki/Thread_safety).

### Maven dependency

Add these lines to your `pom.xml`:

```xml
<!-- https://search.maven.org/artifact/com.github.f4b6a3/uuid-creator -->
<dependency>
  <groupId>com.github.f4b6a3</groupId>
  <artifactId>uuid-creator</artifactId>
  <version>3.7.3</version>
</dependency>
```
See more options in [maven.org](https://search.maven.org/artifact/com.github.f4b6a3/uuid-creator).
