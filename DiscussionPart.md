# DiscussionPart

A part of the discussion.

``` swift
public enum DiscussionPart
```

The `DiscussionPart` enumeration has cases for each type of block-level CommonMark node
as well as Swift Markup callouts.

## Inheritance

`Codable`, `CustomStringConvertible`, `Equatable`

## Initializers

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Enumeration Cases

### `blockQuote`

A block quote.

``` swift
case blockQuote(: BlockQuote)
```

### `callout`

A callout, such as a note, remark, or warning.

``` swift
case callout(: Callout)
```

### `codeBlock`

A block of code.

``` swift
case codeBlock(: CodeBlock)
```

### `heading`

A heading.

``` swift
case heading(: Heading)
```

### `htmlBlock`

An HTML block.

``` swift
case htmlBlock(: HTMLBlock)
```

### `list`

A list.

``` swift
case list(: List)
```

### `paragraph`

A paragraph.

``` swift
case paragraph(: Paragraph)
```

### `thematicBreak`

A thematic break.

``` swift
case thematicBreak(: ThematicBreak)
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
