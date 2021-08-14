The DCE Security<sup>[6]</sup> is a time-based UUID that also has a local domain and a local identifier.

```java
// DCE Security
UuidLocalDomain localDomain = UuidLocalDomain.LOCAL_DOMAIN_PERSON;
int localIdentifier = 1701;
UUID uuid = UuidCreator.getDceSecurity(localDomain, localIdentifier);
```

List of predefined local domains:

* `UuidLocalDomain.LOCAL_DOMAIN_PERSON`: Local identifier is member of a [user domain](https://en.wikipedia.org/wiki/User_identifier);
* `UuidLocalDomain.LOCAL_DOMAIN_GROUP`: Local identifier is member of a [group domain](https://en.wikipedia.org/wiki/Group_identifier);
* `UuidLocalDomain.LOCAL_DOMAIN_ORG`: Local identifier is member of an organization domain.

