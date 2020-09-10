# NMetaMiddleware

``` swift
public final class NMetaMiddleware:​ Middleware
```

## Inheritance

`Middleware`

## Initializers

### `init()`

``` swift
public init()
```

## Methods

### `respond(to:​chainingTo:​)`

See `Middleware.respond(to:​)`

``` swift
public func respond(to request:​ Request, chainingTo next:​ Responder) -> EventLoopFuture<Response>
```
