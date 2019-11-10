### Apis

* Load current client
```java
loadCurrentClient(IMRestCallback<Client> callback)
```

* Update Profile
```java
updateMe(Client client, final IMRestCallback<Client> callback)
```
| Parameter   |   Type  | Required/Optional | Default Value | Description |
|-------------|:-------:|:-----------------:|:-------------:|-------------|
| client    | Client |      Required     |           |   Client Model          |

```java
client.setNickname(nickname);
client.setAvatarUrl(avatarUrl)
client.setDescription("custom string such like serialized json");
```