### 📌 Base URI : http://13.209.82.176:5000/

#### /shcedule

| method | route | info | 사용뷰 | 
| :----: | :----: | :----: | :----: |
| POST | /schedule/:groupId | 여행 일정 추가 | 여행 일정 추가 뷰 |
| GET | /schedule/:groupId/:scheduleId | 여행 일정 뷰 | 일정 정보 |
| PATCH | /schedule/:groupId/:scheduleId | 여행 일정 편집 | 여행 일정 편집 뷰 |
| DELETE | /schedule/:groupId/:scheduleId | 여행 일정 삭제 | 여행 일정 삭제 뷰 |
| GET | /schedule/daily/:groupId/:date | 특정 날짜 일정 전체 조회 | 여행 일정 뷰 |

#### [POST] /schedule/:groupId

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Params 

| Name | Description |
| :---: | :---: |
| `groupId` | 해당 여행 그룹 고유 id |

### Request-Header

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `x-auth-token` | `String` | user jwt token |

### Request-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `title` | `String` | 일정 제목 |
| `startTime`| `String` | 일정 시작 시각 |
| `endTime` | `String` | 일정 끝 시각 |
| `location` | `String` | 일정 위치 |
| `memo` | `String` | 메모 |

```json
{
        "title" : "쉬기",
        "startTime" : "2021-07-05 16:30",
	"endTime" : "2021-07-05 17:00",
	"location" : "숙소",
	"memo" : "사진 찍자"
}
```
### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Array` | 생성된 일정 일자의 모든 일정 정보들 |
| `_id` | `ObjectId` | 일정 id |
| `startTime`| `String` | 일정 시작 시각 |
| `formatTime` | `String` | 날짜-시간 형식 포맷 변환 |
| `title` | `String` | 일정 제목 |
| `memo` | `String` | 메모 |

#### 성공
> 추가 후 해당 날짜 일정 시간 순으로 반환
``` json
{
    "status": 200,
    "success": true,
    "message": "스케쥴 생성 성공",
    "data": [
        {
            "_id": "60ec81691c4f661e8147bce7",
            "startTime": "2021-07-05T12:30:00.000Z",
            "formatTime": "2021-7-5-12:30",
            "title": "점심 먹기",
            "memo": ""
        },
        {
            "_id": "60ec81871c4f661e8147bcee",
            "startTime": "2021-07-05T14:30:00.000Z",
            "formatTime": "2021-7-5-14:30",
            "title": "강릉 바다 가기",
            "memo": "카메라 챙기기"
        },
        {
            "_id": "60ec81c61c4f661e8147bcfa",
            "startTime": "2021-07-05T16:30:00.000Z",
            "formatTime": "2021-7-6-16:30",
            "title": "쉬기",
            "memo": "사진 찍자"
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
	"status": 400,
	"success": false,
	"message": "필요한 값이 없습니다"
}
```


#### 실패 - 404 Not Found
``` json
{
    "status": 404,
    "success": false,
    "message": "잘못된 그룹 id입니다."
}
```
</div>
</details>

#### [GET] /schedule/:groupId/:scheduleId

<details>
<summary>명세서 보기</summary>
<div markdown="1">  
     
### Params 

| Name | Description |
| :---: | :---: |
| `groupId` | 해당 여행 그룹 고유 id |
| `scheduleId` | 개별 일정 고유 id |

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
        "_id": "60ec81871c4f661e8147bcee",
        "writer": {
            "name": "채정아",
            "profileImage": "http://k.kakaocdn.net/dn/oNADc/btq8mY7WWS2/kfNGuuvyiiOrXzjpK6ff90/img_640x640.jpg"
        },
        "createdAt": "2021-7-13-2:53",
        "tilte": "강릉 바다 가기",
        "startTime": "2021-7-5-14:30",
        "endTime": "2021-7-6-15:20",
        "location": "안목 해변",
        "memo": "카메라 챙기기"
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


#### 실패 - 404 Not Found
``` json
{
    "status": 404,
    "success": false,
    "message": "잘못된 그룹 id입니다."
}
```
</div>
</details>


#### [PATCH] /schedule/:groupId/:scheduleId

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Params 

| Name | Description |
| :---: | :---: |
| `groupId` | 해당 여행 그룹 고유 id |
| `scheduleId` | 개별 일정 고유 id |

### Request-Header

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `x-auth-token` | `String` | user jwt token |

### Request-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `title` | `String` | 일정 제목 |
| `startTime`| `String` | 일정 시작 시각 |
| `endTime` | `String` | 일정 끝 시각 |
| `location` | `String` | 일정 위치 |
| `memo` | `String` | 메모 |

```json
{
	"title" : "만화 카페 가기",
        "startTime" : "2021-07-05 17:30",
	"endTime" : "2021-07-06 18:55",
	"location" : "만화 카페",
	"memo" : ""
}

```

### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Array` | 수정된 일정 일자의 모든 일정 정보들 |
| `_id` | `ObjectId` | 일정 id |
| `startTime`| `String` | 일정 시작 시각 |
| `formatTime` | `String` | 날짜-시간 형식 포맷 변환 |
| `title` | `String` | 일정 제목 |
| `memo` | `String` | 메모 |

#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "일정 수정 성공",
    "data": [
        {
            "_id": "60ec81691c4f661e8147bce7",
            "startTime": "2021-07-05T12:30:00.000Z",
            "formatTime": "2021-7-5-12:30",
            "title": "점심 먹기",
            "memo": ""
        },
        {
            "_id": "60ec81871c4f661e8147bcee",
            "startTime": "2021-07-05T14:30:00.000Z",
            "formatTime": "2021-7-5-14:30",
            "title": "강릉 바다 가기",
            "memo": "카메라 챙기기"
        },
        {
            "_id": "60ec81c61c4f661e8147bcfa",
            "startTime": "2021-07-05T17:30:00.000Z",
            "formatTime": "2021-7-6-17:30",
            "title": "만화 카페 가기",
            "memo": ""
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
	"status": 400,
	"success": false,
	"message": "필요한 값이 없습니다"
}
```


#### 실패 - 404 Not Found
``` json
{
    "status": 404,
    "success": false,
    "message": "잘못된 그룹 id입니다."
}
```
</div>
</details>

#### [DELETE] /schedule/:groupId/:scheduleId

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Params 

| Name | Description |
| :---: | :---: |
| `groupId` | 해당 여행 그룹 고유 id |
| `scheduleId` | 개별 일정 고유 id |

### Request-Header

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `x-auth-token` | `String` | user jwt token |


### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Array` | 삭제된 일정 일자의 모든 일정 정보들 |
| `_id` | `ObjectId` | 일정 id |
| `startTime`| `String` | 일정 시작 시각 |
| `formatTime` | `String` | 날짜-시간 형식 포맷 변환 |
| `title` | `String` | 일정 제목 |
| `memo` | `String` | 메모 |

#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "일정 삭제 완료",
    "data": [
        {
            "_id": "60ec81691c4f661e8147bce7",
            "startTime": "2021-07-05T12:30:00.000Z",
            "formatTime": "2021-7-5-12:30",
            "title": "점심 먹기",
            "memo": ""
        },
        {
            "_id": "60ec81871c4f661e8147bcee",
            "startTime": "2021-07-05T14:30:00.000Z",
            "formatTime": "2021-7-5-14:30",
            "title": "강릉 바다 가기",
            "memo": "카메라 챙기기"
        },
        {
            "_id": "60ec8565e8f5c6c4d0ae1595",
            "startTime": "2021-07-05T16:30:00.000Z",
            "formatTime": "2021-7-6-16:30",
            "title": "쉬기",
            "memo": "사진 찍자"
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

#### 실패 - 404 not found

``` json
{
    "status": 404,
    "success": false,
    "message": "잘못된 그룹 id입니다."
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

#### [GET] /schedule/daily/:groupId/:date

<details>
<summary>명세서 보기</summary>
<div markdown="1">  
     
### Params 

| Name | Description |
| :---: | :---: |
| `groupId` | 해당 여행 그룹 고유 id |
| `date` | 찾으려는 날짜 (2021-07-06) |

### Request-Header

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `x-auth-token` | `String` | user jwt token |

### Respone-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Array` |  해당 date 스케줄 전체 객체 |
| `_id` | `ObjectId` | 일정 id |
| `startTime`| `String` | 일정 시작 시각 |
| `formatTime` | `String` | 날짜-시간 형식 포맷 변환 |
| `title` | `String` | 일정 제목 |
| `memo` | `String` | 메모 |


#### 성공
> 해당 날짜 스케줄 없을 시 빈 배열 반환
``` json
{
    "status": 200,
    "success": true,
    "message": "일정 조회 성공",
    "data": {
        "day": 1,
        "date": "2021-07-05",
        "schedules": [
            {
                "_id": "60ec81691c4f661e8147bce7",
                "startTime": "2021-07-05T12:30:00.000Z",
                "formatTime": "2021-7-5-12:30",
                "title": "점심 먹기",
                "memo": ""
            },
            {
                "_id": "60ec81871c4f661e8147bcee",
                "startTime": "2021-07-05T14:30:00.000Z",
                "formatTime": "2021-7-5-14:30",
                "title": "강릉 바다 가기",
                "memo": "카메라 챙기기"
            },
            {
                "_id": "60ec81c61c4f661e8147bcfa",
                "startTime": "2021-07-05T16:30:00.000Z",
                "formatTime": "2021-7-6-16:30",
                "title": "쉬기",
                "memo": "사진 찍자"
            }
        ]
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


#### 실패 - 404 Not Found
``` json
{
    "status": 404,
    "success": false,
    "message": "잘못된 그룹 id입니다."
}
```
</div>
</details>