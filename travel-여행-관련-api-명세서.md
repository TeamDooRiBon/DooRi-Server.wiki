### 📌 Base URI :

#### /travel

| method | route | info |
| :----: | :----: | :----: |
| GET | /travel | 유저 기간 별 여행 조회 |
| POST | /travel | 유저 여행 생성 |
| GET | /travel/:inviteCode | 여행 참여, 여행 정보 조회 |
| GET | /travel/:groupId | 여행 정보 조회 |
| POST | /travel/:groupId | 여행에 멤버 추가 |
| PATCH | /travel/:groupId | 여행 편집 |

#### [GET] /travel

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Request-Header

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `x-auth-token` | `String` | user jwt token |

### Respone-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `when` | `String` | nowTravels, comeTravels, endTravels |
| `group`| `Array` | 다가오는 여행, 진행중인 여행, 종료 여행 저장 배열 |
| `_id` | `ObjectId` | 여행 그룹 고유 id |
| `startDate` | `Date` | 여행 시작 날짜 |
| `endDate` | `Date` | 여행 종료 날짜 |
| `travelName` | `String` | 여행 이름 |
| `image` | `String` | 여행 대표 이미지 |
| `destination` | `String` | 목적지 |
| `members` | `Array` | 참여 멤버 이름 |

#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "여행 조회 성공",
    "data": [
        {
            "when": "nowTravels",
            "group": [
                {
                    "_id": "60e44898dec4931ad5864079",
                    "startDate": "2021-07-04T07:40:17.483Z",
                    "endDate": "2021-07-08T07:40:17.483Z",
                    "travelName": "한상진 김태현 신혼 여행",
                    "image": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
                    "destination": "제주도",
                    "members": [
                        "채정아", "김다운", "이민재"
                    ]
                }
            ]
        },
        {
            "when": "comeTravels",
            "group": [
                {
                    "_id": "60e44920dec4931ad5864086",
                    "startDate": "2021-07-20T07:40:17.483Z",
                    "endDate": "2021-07-24T07:40:17.483Z",
                    "travelName": "두리번 앱잼 끝 여행",
                    "image": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
                    "destination": "미국",
                    "members": [
                        "채정아", "변주현", "김민영", "정설희", "박유진"
                    ]
                },
                {
                    "_id": "60e449a7dec4931ad5864094",
                    "startDate": "2021-08-20T07:40:17.483Z",
                    "endDate": "2021-09-24T17:40:17.483Z",
                    "travelName": "제주도 한달 살기 여행",
                    "image": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
                    "destination": "미국",
                    "members": [
                        "채정아"
                    ]
                }
            ]
        },
        {
            "when": "endTravels",
            "group": [
                {
                    "_id": "60e43ae20dec2a15c9b4192f",
                    "startDate": "2021-04-10T07:40:17.483Z",
                    "endDate": "2021-04-14T07:40:17.483Z",
                    "travelName": "두리번 강릉 여행",
                    "image": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
                    "destination": "강릉",
                    "members": [
                        "정설희", "채정아"
                    ]
                }
            ]
        }
    ]
}
```

#### 실패 - 500 서버 내부 에러

``` json
{
    "status": 500,
    "success": false,
    "message": "여행 조회 실패"
}
```

#### 실패 - 404 유저 정보 없음
``` json
{
	"status": 404,
	"success": false,
	"message": "유효하지 않은 사용자"
}
```
</div>
</details>

#### [POST] /travel

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Request-Header

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `x-auth-token` | `String` | user jwt token |

### Request-Body

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `travelName` | `String` | 여행 이름 |
| `destination | `String` | 목적지 |
| `startDate` | `String` | 여행 시작 날짜 |
| `endDate` | `String` | 여행 종료 날짜 |
| `imageIndex` | `Number` | 사용자가 몇번 째 사진 선택 했는지 0-index |

```json
{
	"travelName": "두리번 강릉 여행",
	"destination": "강릉",
	"startDate": "2021-07-17",
	"endDate": "2021-07-18",
	"imageIndex": 1
}
```

### Respone-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `inviteCode` | `String` | 참여 코드 |

#### 성공

``` json
{
	"status": 200,
	"success": true,
	"message": "참여 코드 생성 성공",
	"data": {
		"inviteCode": "1Q2W3E"
	}
}
```

#### 실패 - 500 서버 내부 에러

``` json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 오류"
}
```

#### 실패 - 400 Bad Request
``` json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```
</div>
</details>

#### [GET] /travel/:inviteCode

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Request-Header

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `x-auth-token` | `String` | user jwt token |

### Respone-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `groupId` | `ObjectId` | 그룹 고유 id |
| `travelName` | `String` | 여행 이름 |
| `host` | `String` | 여행 생성 멤버 이름 |
| `destination` | `String` | 목적지 |
| `startDate` | `String` | 여행 시작 날짜 |
| `endDate` | `String` | 여행 종료 날짜 |
| `image` | `String` | 여행 대표 이미지 |

#### 성공

``` json
{
		"status" : 200,
		"success" : true,
		"message" : "참여 코드로 여행 찾기 성공",
		"data": {
			"groupId" : "w3lsdlfj",
			"travelName": "두리번 강릉 여행",
			"host": "김민영",
			"destination": "강릉",
			"startDate": "~~",
			"endDate": "~~",
			"image": "https://www.google.com/search?q=%EB%B0%94%EB%8B%A4&safe=active&sxsrf"	
		}
}
```

#### 실패 - 500 서버 내부 에러

``` json
{
    "status": 500,
    "success": false,
    "message": "서버 내부 오류"
}
```

#### 실패 - 400 Bad Request
``` json
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다"
}
```
</div>
</details>

