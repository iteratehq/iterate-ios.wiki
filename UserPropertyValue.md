# UserPropertyValue

User property values can be a string, int, or bool

``` swift
public struct UserPropertyValue: Codable 
```

## Inheritance

`Codable`

## Initializers

### `init(_:)`

``` swift
public init<T: Encodable>(_ value: T) 
```

### `init(from:)`

``` swift
public init(from decoder: Decoder) throws 
```

## Properties

### `value`

``` swift
public let value: Any
```

## Methods

### `encode(to:)`

``` swift
public func encode(to encoder: Encoder) throws 
```
