# UserPropertyValue

User property values can be a string, int, or bool

``` swift
public struct UserPropertyValue:​ Codable
```

## Inheritance

`Codable`

## Initializers

### `init(from:​)`

``` swift
public init(from decoder:​ Decoder) throws
```

### `init(_:​)`

``` swift
public init<T:​ Encodable>(_ wrapped:​ T)
```

## Methods

### `encode(to:​)`

``` swift
public func encode(to encoder:​ Encoder) throws
```
