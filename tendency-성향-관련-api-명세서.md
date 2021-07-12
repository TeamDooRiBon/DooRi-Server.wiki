# 안드 아요 url 다르게 갈겨준대요 정디 살려

### 📌 Base URI :

#### /tendency

| method | route | info | 사용뷰 | 
| :----: | :----: | :----: | :----: |
| GET | /tendency/question | 성향테스트 질문 조회 | 성향테스트 질문 뷰 |
| GET | /tendency/question/:groupId | 성향테스트 카운팅 조회 | 성향 차이 조회 뷰 |
| GET | /tendency/:groupId | 그룹 성향테스트 결과 전체 조회 | 성향 조회 뷰 |
| POST | /tendency/:groupId | 성향테스트 결과 저장 | 성향테스트 뷰 |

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
``` json
{
    "content": "이거 보드 내용"
}
```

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

#### [GET] /board/:groupd/:tag

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Request-Header

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `x-auth-token` | `String` | user jwt token |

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
    "message": "그룹별 보드 조회 성공",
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