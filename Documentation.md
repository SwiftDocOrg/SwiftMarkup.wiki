# Documentation

Documentation for a Swift declaration.

``` swift
public struct Documentation: Hashable, Codable 
```

## Inheritance

`Codable`, `Hashable`

## Properties

### `summary`

The summary.

``` swift
public var summary: Paragraph?
```

### `discussionParts`

The text segments and callouts that comprise the discussion, if any.

``` swift
public var discussionParts: [DiscussionPart] = []
```

### `parameters`

The documented parameters.

``` swift
public var parameters: [Parameter] = []
```

### `returns`

The documented return value.

``` swift
public var returns: Document?
```

### `` `throws` ``

The documented error throwing behavior.

``` swift
public var `throws`: Document?
```

### `isEmpty`

Whether the documentation has any content.

``` swift
public var isEmpty: Bool 
```

Documentation is considered empty if all of the following criteria are met:

  - Its `summary` property is `nil`

  - Its `returns` property is `nil`

  - Its `throws` property is `nil`

  - Its `discussionParts` property is empty

  - Its `parameters` property is empty

## Methods

### `parse(_:)`

Create and return documentation from Swift Markup text.

``` swift
public static func parse(_ text: String?) throws -> Documentation 
```

#### Parameters

  - text: The documentation text in Swift Markup (CommonMark) format.

#### Throws

`CommonMark.Document.Error` if the provided text can't be parsed.

#### Returns

A structured representation of the documentation.
