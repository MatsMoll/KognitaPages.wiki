# FormGroup

``` swift
public struct FormGroup: HTMLComponent 
```

## Inheritance

`AttributeNode`, `HTMLComponent`

## Initializers

### `init(input:)`

``` swift
public init(input: () -> FormInput) 
```

### `init(label:input:)`

``` swift
public init(label: HTML, input: () -> FormInput) 
```

## Properties

### `attributes`

``` swift
public var attributes: [HTMLAttribute] = []
```

### `body`

``` swift
public var body: HTML 
```

## Methods

### `copy(with:)`

``` swift
public func copy(with attributes: [HTMLAttribute]) -> FormGroup 
```
