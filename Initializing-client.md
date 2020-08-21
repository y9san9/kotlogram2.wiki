Before start using client, you need to create it
```kotlin
val client = KotlogramClient(
    TelegramApp(
         0, // Api id
         "",  // Api hash
         "Device model",
         "System version",
         "App version",
         "Language code"
    ), sessionName
)
```
Where `sessionName` is optional parameter and you need to specify it only if you are using some sesssions