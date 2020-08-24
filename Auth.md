# Authorization
To use telegram methods you need authorize first
```kotlin
client.auth(phone, {
    // Optional
    // Request password input (in case 2FA)
}) {
    // Request code input
}
```
First lambda will be called if password required for auth. Second lambda always calls when code to `phone` sent

# Auth saving

Authorization required only if user is not authorized yet. To check it, just call `client.isAuthorized`

```kotlin
if(!client.isAuthorized)
    // authorization
// code
```