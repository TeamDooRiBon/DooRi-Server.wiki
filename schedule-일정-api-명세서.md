### 📌 Base URI :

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

### Request-Header

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `x-auth-token` | `String` | user jwt token |

### Respone-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `title` | `String` | 일정 제목 |
| `startTime`| `Date` | 일정 시작 시각 |
| `endTime` | `Date` | 일정 끝 시각 |
| `location` | `String` | 일정 위치 |
| `memo` | `String` | 메모 |


#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "스케쥴 생성 성공",
    "data": [
        {
            "_id": "60ea953a29a2043dfc912d1f",
            "startTime": "2021-7-5-3:54",
            "title": "인천공항 이동하기",
            "memo": "강원도 강릉시 어쩌고 저쩌고"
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
