Handling updates is very easy with this library:
```kotlin
client.updates {
    // First lambda is optional
    message({ it.out assert true }){ message ->
        // message - wrapped TLMessage
    }
    all {
        // All unwrapped updates, should be removed later
    }
}
```