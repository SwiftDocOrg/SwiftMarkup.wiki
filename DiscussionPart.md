# DiscussionPart

A part of the discussion.

``` swift
public enum DiscussionPart
```

## Inheritance

`Codable`, `CustomStringConvertible`, `Equatable`

## Initializers

### `init?(_:)`

``` swift
init?(_ node: Node & Block)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Enumeration Cases

### `blockQuote`

``` swift
case blockQuote(: BlockQuote)
```

### `callout`

``` swift
case callout(: Callout)
```

### `codeBlock`

``` swift
case codeBlock(: CodeBlock)
```

### `heading`

``` swift
case heading(: Heading)
```

### `htmlBlock`

``` swift
case htmlBlock(: HTMLBlock)
```

### `list`

``` swift
case list(: List)
```

### `paragraph`

``` swift
case paragraph(: Paragraph)
```

## Properties

### `description`

``` swift
var description: String
```

## Methods

### `==(lhs:rhs:)`

``` swift
public static func ==(lhs: DiscussionPart, rhs: DiscussionPart) -> Bool
```

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
