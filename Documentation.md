# Documentation

Documentation for a Swift declaration.

```swift
public struct Documentation
```


---

## Inheritance

`Codable`, `Equatable`, `Hashable`

---

## Nested Types

- `Documentation.Callout`
- `Documentation.Callout.Delimiter`

---

## Initializers

### init(from:)

```swift
public init(from decoder: Decoder) throws
```


## Properties

### summary

The summary.

```swift
var summary: String?
```


### discussionParts

The text segments and callouts that comprise the discussion, if any.

```swift
var discussionParts: [DiscussionPart] = []
```


### parameters

The documented parameters.

```swift
var parameters: [(name: String, description: String)] = []
```


### returns

The documented return value.

```swift
var returns: String?
```


### `throws`

The documented error throwing behavior.

```swift
var `throws`: String?
```


### isEmpty

Whether the documentation has any content.

```swift
var isEmpty: Bool
```


### delimiter

```swift
var delimiter: Delimiter
```


### content

```swift
var content: String
```


## Methods

### parse(_:)

Create and return documentation from Swift Markup text.

```swift
public static func parse(_ text: String?) throws  -> Documentation
```

  - Parameters
      - text: The documentation text in Swift Markup (CommonMark) format.

### Parameters
  - `CommonMark.Document.Error`
    if the provided text can't be parsed.


### Returns
A structured representation of the documentation.


### encode(to:)

```swift
public func encode(to encoder: Encoder) throws
```


### ==(lhs:rhs:)

```swift
public static func ==(lhs: Documentation, rhs: Documentation) -> Bool
```


### hash(into:)

```swift
public func hash(into hasher: inout Hasher)
```

