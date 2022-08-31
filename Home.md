UUID Creator
======================================================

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

All UUID types can be generated from the [facade](https://en.wikipedia.org/wiki/Facade_pattern) `UuidCreator`.

Recommended readings
------------------------------------------------------
* [What is a UUID? (watch the video)](https://www.techtarget.com/searchapparchitecture/definition/UUID-Universal-Unique-Identifier)
* [How to Do UUID as Primary Keys the Right Way](https://dzone.com/articles/uuid-as-primary-keys-how-to-do-it-right)
* [Random UUID as a Primary Key in the Relational Database](https://github.com/croz-ltd/klokwrk-project/blob/master/support/documentation/article/random-uuid-as-database-primary-key/random-uuid-as-database-primary-key.md)
* [Analyzing New Unique Identifier Formats (UUIDv6, UUIDv7, and UUIDv8)](https://blog.devgenius.io/analyzing-new-unique-identifier-formats-uuidv6-uuidv7-and-uuidv8-d6cc5cd7391a)
* [The Wild World of Unique Identifiers (UUID, ULID, etc)](https://medium.com/geekculture/the-wild-world-of-unique-identifiers-uuid-ulid-etc-17cfb2a38fce)
