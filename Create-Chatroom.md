There are two types of chatroom, direct chat and group chat.
* Direct Chat
1. Two people only.
2. Any two people can only have one direct chatroom.

* Group Chat
1. Number of chatroom members is not limited.
2. Any group of people can have multiple group chatrooms.

### APIs

* Create Direct Chat Room
```
IMKit:createAndJoinRoom(@Nullable Room room, @Nullable final String inviteeId, boolean systemMessage, final IMRestCallback<Room> callback)
```
```java
        Room room = new Room();
        // If roomId is left empty or null, a unique room id will be assigned by Server
        room.setId(roomId);
        room.setName(roomName);
        room.setCover("");
        room.setDescription("Demo room " + roomName);
IMKit.instance().createAndJoinRoom(room, inviteeId, false, new IMRestCallback<Room>() {
            @Override
            public void onResult(Room room) {
                callback.success(room);
            }

            @Override
            public void onFailure(Call<ApiResponse<Room>> call, Throwable t) {
                callback.failed(t.getMessage());
            }
        });
```
| Parameter              |   Type  | Required/Optional | Default Value | Description                                                       |
|------------------------|:-------:|:-----------------:|:-------------:|-------------------------------------------------------------------|
| room               | Room |      Optional     |    null        | Room Model                                    |
| inviteeId                |  String |      Optional     |       null        | user id of invitee                                                |
| systemMessage |   boolean  |      Required     |     false     | determine if a system message should be appended to the chatroom |

* Create Group Chat Room
```java
IMKit:createAndJoinRoom(@Nullable Room room, @Nullable final List<String> invitees, boolean systemMessage, final IMRestCallback<Room> callback)
```

| Parameter              |   Type   | Required/Optional | Default Value | Description                                                       |
|------------------------|:--------:|:-----------------:|:-------------:|-------------------------------------------------------------------|
| room               |  Room |      Optional     |      nil      | Room Model                                    |
| invitees               | List<String> |      Required     |               | user ids of invitees, length >= 2                                              |
| systemMessage |   boolean   |      Required     |      true     | determine if a system message should be appended to the chatroom |