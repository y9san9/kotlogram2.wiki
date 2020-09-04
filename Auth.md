# Authorization
To use telegram methods you need authorize first

If you want to sign in as bot, use simple `bot.auth("token")` method

Else if you want to sign in as user, use that pretty simple dsl

```kotlin
client.auth(code) {
    password {
        check(...)  // Boolean
    }
    code {
        check(...)  // Boolean
    }
    signed {
        // Code entered and password (if required) verified
    }
}
```
`password` lambda will be called if password required for auth. `code` lambda always calls when code to `phone` sent

### Entering code later
For example in android, you can't enter code synchronous, and there are cases for it
```kotlin
// Declaring handlers
lateinit var codeHandler: CodeHandler
// Somewhere requesting auth
client.auth(phone) {
    codeHandler = code { sentCode ->
        // Show some screen with code input
        // Also you can use sentCode.timeout, sentCode.codeType
    }
}
// When code in the screen entered
codeHandler.check("code")
```

### Default implementation
There is already default implementation to work from command line (if you call `client.auth(...)` without lambda parameter)
```kotlin
client.auth(phone) {
    code {
        do {
            print("Enter code: ")
            val code = scanner.nextLine()
        } while (!check(code))
    }
    password {
        do {
            print("Enter password: ")
            val password = scanner.nextLine()
        } while (!check(password))
    }
    signed {
         println("Successfully signed in as ${it.firstName}")
    }
}
```

# Auth saving

Authorization required only if user is not authorized yet. To check it, just call `client.isAuthorized`

```kotlin
if(!client.isAuthorized)
    // authorization
// code
```