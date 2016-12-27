# Dashboard API

Description for Dashboard API.

## [Post] `fetchMyFriendList`

### Request

```JSON
{
   "userId": "user id",
   "searchValue": "user name or phone"
}
```
- **userId**: The user id if user had logged in
- **searchValue**: The search value, maybe it's user name or phone value

> If `userId` is passed then it should return the friends who the user had added in `Friend` UI.

### Response

#### 200 OK

```JSON
{
  "code": 0,
  "errorMsg": "",
  "data": [
    {
      "id": "id1",
      "name": "邱锋",
      "userName": "邱锋",
      "phone": "15499091102",
      "age": 10
    },
    {
      "id": "id2",
      "name": "胡文林",
      "userName": "胡文林",
      "phone": "15499091102",
      "age": 10
    },
    {
      "id": "id3",
      "name": "黄林",
      "userName": "黄林",
      "phone": "15499091102",
      "age": 10
    },
    {
      "id": "id4",
      "name": "陈龙",
      "userName": "陈龙",
      "phone": "15499091102",
      "age": 10
    }
  ]
}
```

## [Post] `searchParticipants`

### Request

```JSON
{
   "userId": "user id",
   "searchValue": "user name or phone"
}
```
- **userId**: The user id if user had logged in
- **searchValue**: The search value, maybe it's user name or phone value

### Response

#### 200 OK

```JSON
{
  "code": 0,
  "errorMsg": "",
  "data": [
    {
      "id": "id1",
      "name": "邱锋Participant",
      "userName": "邱锋Participant",
      "phone": "15499091102",
      "iconUrl": "http://www.baidu.com/favico.ico",
      "age": 10
    },
    {
      "id": "id2",
      "name": "胡文林Participant",
      "userName": "胡文林",
      "phone": "15499091102",
      "iconUrl": "http://www.baidu.com/favico.ico",
      "age": 10
    },
    {
      "id": "id3",
      "name": "黄林Participant",
      "userName": "黄林",
      "phone": "15499091102",
      "iconUrl": "http://www.baidu.com/favico.ico",
      "age": 10
    },
    {
      "id": "id4",
      "name": "陈龙",
      "userName": "陈龙",
      "phone": "15499091102",
      "iconUrl": "http://www.baidu.com/favico.ico",
      "age": 10
    }
  ]
}
```

## [Post] saveFriends

### Request

```JSON
{
   "selectedParticipants": ["participant id", ...]
}
```

### Response

#### 200 OK

```JSON
{
  "code": 0,
  "errorMsg": "",
  "data": {
  }
}
```