# PracticeSession.Templates.ExecuteMultipleChoice.Context

``` swift
public struct Context 
```

## Initializers

### `init(multiple:taskContent:user:lastResult:selectedChoises:progressState:)`

``` swift
public init(
                multiple: MultipleChoiceTask,
                taskContent: TaskPreviewContent,
                user: User,
                lastResult: TaskResult?,
                selectedChoises: [MultipleChoiceTaskChoice.ID] = [],
                progressState: Sessions.ProgressState
            ) 
```
