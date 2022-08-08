# Use Cases

```kotlin
interface UseCase<Input, Output, Error> {
  suspend fun execute(input: I): UseCaseResult<O, E>
}
```

A `UseCase` is basically just a function that takes an input of type `Input` and produces a `UseCaseResult` that could be either an `Output` (when the use case execution is successful) or an `Error`.

A UseCaseResult is defined in the above way:

```kotlin
sealed interface UseCaseResult<O, E> {
  data class Output<O>(val value: O): UseCaseResult<O, Nothing>
  data class Error<E> (val value: E): UseCaseResult<Nothing, E>
} 
```

# Queries