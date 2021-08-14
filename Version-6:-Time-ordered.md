The Time-ordered<sup>[4]</sup> <sup>[5]</sup> UUID has a timestamp and a node identifier. These two information represent WHEN and WHERE the UUID was created.

The timestamp is the count of 100 nanosecond intervals since 1582-10-15, the beginning of Gregorian calendar.

The timestamp bytes are __kept__ in the original order, unlike the time-based UUID (version 1). This is the only difference between version 1 and version 6.

The node identifier can be a MAC address, a hash of system information, a specific number or a random number (default). 

See the section [Choosing the node identifier](#choosing-the-node-identifier).

```java
// Time-ordered with a random node identifier (default)
UUID uuid = UuidCreator.getTimeOrdered();
```

```java
// Time-ordered with hardware address as node identifier
UUID uuid = UuidCreator.getTimeOrderedWithMac();
```

```java
// Time-ordered with system data hash as node identifier
UUID uuid = UuidCreator.getTimeOrderedWithHash();
```

```java
// Time-ordered with random node identifier that always changes
UUID uuid = UuidCreator.getTimeOrderedWithRandom();
```
