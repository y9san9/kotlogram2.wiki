Handling updates is very easy with this library:
```kotlin
client.updates {
    command("start") {
        it.reply("Welcome!")
    }
    message { message ->
        filter {
            message.out == true
        }
        message.reply("my message")
    }
    all {
        // All unwrapped updates, should be removed later
    }
}
```