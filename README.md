# platform

Root workspace config for the `fghj-fixtures` virtual organization — used to test
[fghj](https://github.com/fghj-fixtures)'s recursive git dependency resolver
against a real multi-repo graph with a deliberate diamond dependency:

```
checkout-flow → cart-service    → auth-service@main
              → payment-service → auth-service@main
                                → notification-service → auth-service@develop
```

`auth-service` is reachable at two different pinned branches depending on the
path taken through the graph — this is intentional, to exercise dependency
conflict resolution.
