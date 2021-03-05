# Callout.Delimiter

A label that marks the beginning of a callout.

``` swift
public enum Delimiter
```

## Inheritance

`Codable`, `Hashable`, `RawRepresentable`

## Initializers

### `init?(rawValue:)`

``` swift
public init?(rawValue: String)
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws
```

## Enumeration Cases

### `attention`

Highlighted information for the user of the symbol.

``` swift
case attention
```

An example of using the `Attention` callout:

> 

### `author`

The author of the code for a symbol.

``` swift
case author
```

An example of using the `Author` callout:

> 

### `authors`

The authors of the code for a symbol.

``` swift
case authors
```

> 

An example of using the `Authors` callout:

  - Authors:
    Plato

Aristotle

Other amazing
classical folk

### `bug`

A bug for a symbol.

``` swift
case bug
```

An example of using the `Bug` callout:

> 

> 

### `complexity`

The algorithmic complexity of a method or function.

``` swift
case complexity
```

An example of using the `Complexity` callout:

> 

### `copyright`

Copyright information for a symbol.

``` swift
case copyright
```

An example of using the `Copyright` callout:

> 

### `date`

A date associated with a symbol.

``` swift
case date
```

An example of using the `Date` callout:

Last date this example was changed

> 

Days the method produces special results

> 

> 

### `experiment`

A suggestion to the user for usage of a method or function.

``` swift
case experiment
```

An example of using the `Experiment` callout:

> 

> 

> 

### `important`

Information that can have adverse effects on the tasks a user is trying to accomplish

``` swift
case important
```

An example of using the `Important` callout:

> 

### `invariant`

A condition that is guaranteed to be true during the execution of the documented symbol.

``` swift
case invariant
```

An example of using the `Invariant` callout:

> 

### `note`

A note to the user of the symbol.

``` swift
case note
```

An example of using the `Note` callout:

> 

### `precondition`

A condition that must hold for the symbol to work.

``` swift
case precondition
```

An example of using the `Precondition` callout:

> 

> 

### `postcondition`

A condition of guaranteed values upon completion of the execution of the symbol.

``` swift
case postcondition
```

An example of using the `Postcondition` callout:

> 

### `remark`

A remark to the user of the symbol.

``` swift
case remark
```

An example of using the `Remark` callout:

> 

### `requires`

A requirement for the symbol to work.

``` swift
case requires
```

> 

An example of using the `Requires` callout:

> 

> 

### `seealso`

A references to other information.

``` swift
case seealso
```

An example of using the `SeeAlso` callout:

> 

### `since`

Information about when the symbol became available, which may include dates, framework versions, and operating system versions.

``` swift
case since
```

An example of using the `Since` callout:

> 

### `todo`

A task required to complete or update the functionality of the symbol.

``` swift
case todo
```

An example of using the `ToDo` callout:

> 

### `version`

Version information for the symbol.

``` swift
case version
```

An example of using the `Version` callout:

> 

### `warning`

A warning for the user of the symbol.

``` swift
case warning
```

An example of using the `Warning` callout:

> 

### `custom`

A callout with a custom title.

``` swift
case custom(: String)
```

An example of using a custom callout:

  - Callout(Llama Spotting Tips):
    Pack warm clothes with your binoculars.

## Properties

### `rawValue`

``` swift
var rawValue: String
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws
```
