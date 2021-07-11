### 📌 Base URI :

#### /board

| method | route | info | 사용뷰 | 
| :----: | :----: | :----: | :----: |
| POST | /board/:groupId/:tag | 여행 보드 추가 | 여행 보드 추가 뷰 |
| GET | /board/:groupId/:tag | 여행 보드 조회 | 태그별 여행 보드 조회 뷰 |

#### tag
| tag | 태그 | 
| :----: | :----: |
| goal | 여행 목표 |
| know | 꼭 알아줘 |
| role | 역할 분담 |
| check | 체크리스트 |

#### [POST] /board/:groupd/:tag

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
| `content` | `String` | 보드 내용 |

### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Array` | 해당 태그의 모든 보드들 |
| `_id` | `ObjectId` | 일정 id |
| `name` | `String` | 작성자 이름 |
| `content`| `String` | 보드 내용 |

#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "보드 추가 성공",
    "data": [
        {
            "_id": "60e6b5c5e7278461c846ab58",
            "name": "채정아",
            "content": "알아줘 제발"
        },
        {
            "_id": "60e6b5c5e7278461c846ab58",
            "name": "채정아",
            "content": "알아줄거지?"
        },
        {
            "_id": "60e6b5c5e7278461c846ab58",
            "name": "채정아",
            "content": "알아줄거 다 알아"
        }
    ]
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
	"status": 404,
	"success": false,
	"message": "필요한 값이 없습니다"
}
```
</div>
</details>

#### [GET] /schedule/:groupId/:scheduleId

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
| `_id` | `ObjectId` | 일정 id |
| `writer`| `Array` | 작성자 이름, 작성자 프로필 이미지 저장 배열 |
| `name` | `String` | 작성자 이름 |
| `profileImage` | `String` | 작성자 프로필 이미지 |
| `createdAt` | `String` | 작성 일자 |
| `title` | `String` | 일정 제목 |
| `createdAt` | `String` | 작성 일자 |
| `startTime`| `String` | 일정 시작 시각 |
| `endTime` | `String` | 일정 끝 시각 |
| `location` | `String` | 일정 위치 |
| `memo` | `String` | 메모 |

#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "일정 조회 성공",
    "data": {
        "_id": "60ea953a29a2043dfc912d1f",
        "writer": {
            "name": "채정아",
            "profileImage": "http://k.kakaocdn.net/dn/oNADc/btq8mY7WWS2/kfNGuuvyiiOrXzjpK6ff90/img_640x640.jpg"
        },
        "createdAt": "2021-7-11-6:52",
        "tilte": "김포공항 앞에서 모이기",
        "startTime": "2021-7-5-10:00",
        "endTime": "2021-7-5-12:00",
        "location": "서울특별시 강서구",
        "memo": "2304 버스 정류장 찾아보기"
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
	"status": 404,
	"success": false,
	"message": "필요한 값이 없습니다"
}
```
</div>
</details>