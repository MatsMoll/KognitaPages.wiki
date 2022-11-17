# Topic.Templates.Modify.TopicRow

``` swift
public struct TopicRow: HTMLTemplate 
```

## Inheritance

`HTMLTemplate`

## Nested Type Aliases

### `Context`

``` swift
public typealias Context = Topic
```

## Initializers

### `init(context:)`

``` swift
public init(context: TemplateValue<Context> = .root()) 
```

## Properties

### `context`

``` swift
@TemplateValue(Topic.self)
            public var context
```

### `body`

``` swift
public var body: HTML 
```
