
The Short Prefix COMB<sup>[10]</sup> is a modified random-based UUID that replaces the FIRST 2 bytes of the UUID with a prefix.

The PREFIX is the creation minute (Unix epoch). It wraps around every 45 days (2^16/60/24 = \~45).

```java
// Short Prefix COMB using SecureRandom generator
UUID uuid = UuidCreator.getShortPrefixComb();
```

Sequence of Short Prefix COMBs:

```text
2fe8ef26-5684-4192-aab6-fc6a0aaa191c
2fe808c2-bd77-4338-8954-e2152ae8a8df
2fe8c7c2-2c1e-4f7d-88fa-e3d115d7e4c9
2fe84e2f-b8ed-4a1f-99be-742e781067f7
2fe85dad-4e7f-4447-b035-23882d69027d
2fe810cb-fa4d-4d2c-9e4f-b122d0d19391
2fe8a8c1-b039-477b-8b63-483eb986434e
2fe839c9-b1b7-43c7-88c5-09fda1ef30e6
2fe8a971-e3ac-4f3b-858a-1aad577e8c36
2fe87c36-9e81-40c8-bff2-1bf9956c0d32
2fe86aca-f113-4ef4-8b69-1b5de35d0832
2fe8ec69-7acc-4cff-91c9-f658b331ee67
2fe88b94-993f-4176-9991-1f9e778a79a0
2fe8b041-d0de-4552-b6b5-449a8ee32134
2fe8da35-ce9d-4d4a-90e5-c2a4c89f18c7
2fe8...

|--|-------------------------------|
prefix         randomness
```
