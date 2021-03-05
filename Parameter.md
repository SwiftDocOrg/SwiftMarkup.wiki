# Parameter

A named parameter for a function, initializer, method, or subscript.

``` swift
public struct Parameter: Hashable, Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`, `Hashable`

## Properties

### `name`

The name of the parameter.

``` swift
let name: String
```

### `content`

The documentation content for the parameter.

``` swift
let content: Document
```

### `description`

``` swift
var description: String
```
