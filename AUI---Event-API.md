# AUI - Event API

Description of AUI Event API.

## [GET] `GetTourList`

### Request

```JSON
{
  "typename": "GetTourList",
  "ClubSys": "BD93DCC30FB8428281A06C80ABBFCE58",
  "status": "0",
  "tourtype": "Club"
}
```

### Response

#### 200 OK

```JSON
[{
  "TourSys": "BDD81B817330464EA5A1021903A2F0DE",
  "TourName": "赛事名称",
  "TourImg": "http://wetennis.cn/Lib/img/tour/500A.png",
  "TourType": "公开赛",
  "TourTypeImg": "http://wetennis.cn:86/Common/TourType_gks.png",
  "TourDate": "2017-01-10",
  "Province": null,
  "City": null,
  "TourAddress": "赛事地点",
  "StatusDesc": "筹备中",
  "Status": "0",
  "host": "",
  "asso_host": "",
  "advertise": [],
  "Tour_Controls": [{
    "ControlName": "开始报名",
    "ControlUrl": "javascript:void",
    "ControlFun": "StartApply"
    }, {
    "ControlName": "修改赛事信息",
    "ControlUrl": "javascript:void",
    "ControlFun": "ModifyTourInfo"
    }]
}, {
  "TourSys": "BD80164049CD49B6BDD7AA314B2DE372",
  "TourName": "ATP成都公开赛",
  "TourImg": "http://wetennis.cn/Lib/img/tour/250A.png",
  "TourType": "公开赛",
  "TourTypeImg": "http://wetennis.cn:86/Common/TourType_gks.png",
  "TourDate": "2016-09-26",
  "Province": null,
  "City": null,
  "TourAddress": "四川国际网球中心",
  "StatusDesc": "筹备中",
  "Status": "0",
  "host": "",
  "asso_host": "",
  "advertise": [],
  "Tour_Controls": [{
    "ControlName": "开始报名",
    "ControlUrl": "javascript:void",
    "ControlFun": "StartApply"
    }, {
    "ControlName": "修改赛事信息",
    "ControlUrl": "javascript:void",
    "ControlFun": "ModifyTourInfo"
    }]
}, {
  "TourSys": "864868AA1B6A4E4CB11F6E3DDE28B44F",
  "TourName": "湖南公开赛",
  "TourImg": "http://wetennis.cn/Lib/img/tour/125A.png",
  "TourType": "俱乐部赛",
  "TourTypeImg": "http://wetennis.cn:86/Common/TourType_jlb.png",
  "TourDate": "2016-10-07",
  "Province": null,
  "City": null,
  "TourAddress": "荷叶塘",
  "StatusDesc": "筹备中",
  "Status": "0",
  "host": "",
  "asso_host": "",
  "advertise": [],
  "Tour_Controls": [{
    "ControlName": "开始报名",
    "ControlUrl": "javascript:void",
    "ControlFun": "StartApply"
    }, {
    "ControlName": "修改赛事信息",
    "ControlUrl": "javascript:void",
    "ControlFun": "ModifyTourInfo"
    }]
}]
```

## [POST] `CreateNewTour`

### Request

```JSON
{
  "toursys": "BDD81B817330464EA5A1021903A2F0DE",
  "tourName": "赛事名称",
  "tourType": "公开赛",
  "unionName": "1",
  "tourLevel": "500",
  "tourDate": "2017-01-1-",
  "tourEndDate": "2017-11-11",
  "tourCity": "四川省/成都市/青羊区",
  "tourAddress": "赛事地点",
  "setType": "五盘",
  "ext2": "4",
  "matchContent_check": "on",
  "matchContent": "group",
  "ext5": "团体赛内容"
  "gameType": "平分决胜制",
  "ext1": "50",
  "ext8": "http//wetennis.cn:8080/Public/Index.html",
  "ClubSys": "BD93DCC30FB8428281A06C80ABBFCE58",
  "memsys": "city02"
}
```

- **ex8**: 赛事详情链接URL
- **ex5**: 团体比赛内容，用英文逗号分隔开，例如：男单,女单,混双
- **matchContent_check**: 表明是否是团体赛

### Response

#### 200 OK

```JSON
{
  "toursys": "BDD81B817330464EA5A1021903A2F0DE"
}
```

* **toursys** is the unique id of created event


## [GET] `UpdateTourStatus`

### Request

```JSON
{
  "typename": "UpdateTourStatus",
  "sysno": "BDD81B817330464EA5A1021903A2F0DE",
  "status": "99"
}
```

### Response

#### 200 OK

```JSON
{
  "code": 0
}
```
