# Application.NMeta

``` swift
struct NMeta
```

## Initializers

### `init(headerName:platforms:environments:exceptPaths:requiredEnvironments:)`

Create a new `NMeta` configuration value.

``` swift
public init(headerName: String = "N-Meta", platforms: [String] = ["web", "android", "ios"], environments: [String] = ["local", "development", "staging", "production"], exceptPaths: [String] = ["/js/*", "/css/*", "/images/*", "/favicons/*", "/admin/*"], requiredEnvironments: [String] = ["local", "development", "staging", "production"])
```

#### Parameters

  - headerName: - headerName: the request header where NMeta data will be extracted from
  - platforms: - platforms: supported platforms
  - environments: - environments: supported environments
  - exceptPaths: - exceptPaths: paths to ignore NMeta requirement on. Must start with `/` and may end with `/*` to match all sub-paths.
  - requiredEnvironments: - requiredEnvironments: environments to check NMeta header for

## Properties

### `headerName`

Request header where NMeta data will be extracted from

``` swift
var headerName: String
```

### `platforms`

Supported platforms

``` swift
var platforms: [String]
```

### `environments`

Supported environments

``` swift
var environments: [String]
```

### `exceptPaths`

Ignore requirement on following paths

``` swift
var exceptPaths: [String]
```

### `requiredEnvironments`

Only check header on following environments

``` swift
var requiredEnvironments: [String]
```

## Methods

### `assertValid(request:)`

``` swift
func assertValid(request: Request) throws
```

### `isMetaRequired(request:)`

``` swift
private func isMetaRequired(request: Request) throws -> Bool
```

### `metaOrFail(request:)`

``` swift
private func metaOrFail(request: Request) throws -> Request.NMeta
```
