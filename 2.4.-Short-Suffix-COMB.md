
The Short Suffix COMB GUID<sup>[10]</sup> is a modified random-based UUID that replaces 2 bytes near to the end of the UUID with a suffix.

The SUFFIX is the creation minute (Unix epoch). It wraps around every 45 days (2^16/60/24 = \~45).

This type of COMB is only useful for MS SQL Server because of its [peculiar sorting algorithm](https://docs.microsoft.com/pt-br/archive/blogs/sqlprogrammability/how-are-guids-compared-in-sql-server-2005).

```java
// Short Suffix COMB using SecureRandom generator
UUID uuid = UuidCreator.getShortSuffixComb();
```

Sequence of Short Suffix COMBs:

```text
0c06fac1-fe6a-4efa-ad45-2fe861065351
2d505d8f-10e6-42b3-9be3-2fe8064a65e9
d2eed78b-3277-42e4-ae58-2fe8e6f09523
5e471a1c-6cd8-4112-a9cb-2fe81873ba5f
5777ecca-471d-4926-8c71-2fe898083dc9
2c9602c6-d3e7-4cce-b687-2fe8681f205e
7cc02c02-c867-4bbb-a130-2fe87bd427cc
033d4881-f059-4171-bc83-2fe89e5a2bed
727f4de4-0c62-4132-b3ce-2fe824ff3d5b
e2df0d73-cc2b-455f-a9e4-2fe8bf4bf0f0
ad0a704a-0d03-48b5-a7eb-2fe8e01165d7
94d785b2-eb62-4eaa-88e7-2fe8fc5c3478
4f2a5300-938d-44d2-9b2a-2fe83a86787e
384df3b4-36b7-4154-961a-2fe87bbbe5f4
53ab5fd3-31ee-4cb9-8779-2fe8a887b3be
                     ...2fe8...

|-----------------------|--|-------|
       randomness      suffix
```
