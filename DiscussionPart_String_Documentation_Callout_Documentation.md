# DiscussionPart.String.Documentation.Callout.Documentation

Documentation for a Swift declaration.

``` swift
public struct Documentation
```

## Inheritance

[`DiscussionPart`](DiscussionPart)

## Nested Types

[`DiscussionPart.String.Documentation.Callout.Documentation.Documentation.Documentation.Documentation.CodingKeys`](DiscussionPart_String_Documentation_Callout_Documentation_Documentation_Documentation_Documentation_CodingKeys)

## Properties

## summary

The summary.

``` swift
var summary: String?
```

## \`throws\`

The documented error throwing behavior.

``` swift
var `throws`: String?
```

## parameters

The documented parameters.

``` swift
var parameters: [(name: String, description: String)] = []
```

## discussionParts

The text segments and callouts that comprise the discussion, if any.

``` swift
var discussionParts: [DiscussionPart] = []
```

## isEmpty

Whether the documentation has any content.

``` swift
var isEmpty: Bool
```

## returns

The documented return value.

``` swift
var returns: String?
```

## Methods

## parse(\_:)

Create and return documentation from Swift Markup text.

``` swift
public static func parse(_ text: String?) throws -> Documentation
```

  - Parameters
      - text: The documentation text in Swift Markup (CommonMark) format.

### Throws

  - `CommonMark.Document.Error`
    if the provided text can't be parsed.

### Returns

A structured representation of the documentation.

## \==(lhs:rhs:)

``` swift
public static func ==(lhs: Documentation, rhs: Documentation) -> Bool
```

## hash(into:)

``` swift
public func hash(into hasher: inout Hasher)
```
