# Team API

Description for Dashboard API.

## [Post] `fetchRegisteredTeamSequence`

### Request

```JSON
{
  "eventId": "event id",
  "teamId": "registered team id"
}
```

### Response

#### 200 OK

```JSON
{
  "code": 0,
  "errMsg": "",
  "data": [{
    "id": "sequence1",
    "name": "第一双打",
    "teamMembers": ["1", "2"],
    "restrictions": {

    }
  }, {
    "id": "sequence2",
    "name": "第二双打",
    "teamMembers": ["3"],
    "restrictions": {

    }
  }, {
    "id": "sequence3",
    "name": "混合双打",
    "teamMembers": [],
    "restrictions": {

    }
  }]
}
```


## [Post] `fetchRegisteredTeamMembers`

### Request

```JSON
{
  "eventId": "event id",
  "teamId": "registered team id",
  "matchId": "match id"
}
```

### Response

#### 200 OK

```JSON
{
  "code": 0,
  "data": [{
      "id": "1",
      "name": "fucking yourself",
      "gender": "male",
      "identifyCard": "500230199010110010",
      "isBench": false
    },
    {
      "id": "2",
      "name": "testing2",
      "gender": "female",
      "identifyCard": "500230199010110010",
      "isBench": false
    },
    {
      "id": "3",
      "name": "testing3",
      "gender": "male",
      "passport": "passport",
      "isBench": true
    },
    {
      "id": "4",
      "name": "testing4",
      "gender": "male",
      "passport": "passport",
      "isBench": true
    },
    {
      "id": "5",
      "name": "testing5",
      "gender": "famle",
      "passport": "identifyCard",
      "isBench": true
    }
  ]
}
```

- The response data is an object whose key represents the id of team member


## [Post] `updateRegisteredTeamSequence`

### Request

```JSON
{
  "schedule": [{
    "id": "sequence1",
    "name": "第一双打",
    "teamMembers": ["1", "2"],
    "restrictions": {}
  }, {
    "id": "sequence2",
    "name": "第二双打",
    "teamMembers": ["3"],
    "restrictions": {}
  }, {
    "id": "sequence3",
    "name": "混合双打",
    "teamMembers": [],
    "restrictions": {}
  }],
  "matchId": "match id"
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