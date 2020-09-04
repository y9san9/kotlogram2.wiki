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

# Auth saving

Authorization required only if user is not authorized yet. To check it, just call `client.isAuthorized`

```kotlin
if(!client.isAuthorized)
    // authorization
// code
```