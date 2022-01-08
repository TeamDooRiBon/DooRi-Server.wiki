### 📌 Base URI : http://13.209.82.176:5000/

#### /board

| method | route | info | 사용뷰 | 
| :----: | :----: | :----: | :----: |
| POST | /board/:groupId/:tag | 여행 보드 추가 | 여행 보드 추가 뷰 |
| GET | /board/:groupId/:tag | 여행 보드 조회 | 태그별 여행 보드 조회 뷰 |
| PATCH | /board/:groupId/:tag/:boardId | 여행 보드 수정 | 여행 보드 수정 뷰, 태그별 여행 보드 조회 뷰 |
| DELETE | /board/:groupId/:tag/:boardId | 여행 보드 삭제 | 여행 보드 삭제, 태그별 여행 보드 조회 뷰 |

#### tag
| tag | 태그 | 
| :----: | :----: |
| goal | 여행 목표 |
| know | 꼭 알아줘 |
| role | 역할 분담 |
| check | 체크리스트 |

#### [POST] /board/:groupId/:tag

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Params 

| Name | Description |
| :---: | :---: |
| `groupId` | 해당 여행 그룹 고유 id |
| `tag` | 보드 태그 |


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
| `_id` | `ObjectId` | 보드 배열 id |
| `name` | `String` | 작성자 이름 |
| `content`| `String` | 보드 내용 |

#### 성공
> 추가 된 해당 태그 전체 보드 반환
``` json
{
    "status": 200,
    "success": true,
    "message": "보드 추가 성공",
    "data": [
        {
            "_id": "60ec596de1f8894f68faa8be",
            "name": "채정아",
            "content": "주현이는 목표를 수ㅎ정해"
        },
        {
            "_id": "60ec5e07f9d0cc35cccba81d",
            "name": "채정아",
            "content": "서버는 최고야"
        },
        {
            "_id": "60ec8ab5778b1622bc331189",
            "name": "박유진 Yujin",
            "content": "회고 제대로 해오기"
        },
        {
            "_id": "60ec8ac0778b1622bc33118f",
            "name": "채정아",
            "content": "바다 사진 찍기"
        },
        {
            "_id": "60ec8c92317c7b2480ee1e7f",
            "name": "박유진 Yujin",
            "content": "삼겹살 먹기"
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

#### [GET] /board/:groupId/:tag

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Params 

| Name | Description |
| :---: | :---: |
| `groupId` | 해당 여행 그룹 고유 id |
| `tag` | 보드 태그 |

### Request-Header

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `x-auth-token` | `String` | user jwt token |

### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Array` | 해당 태그의 모든 보드들 |
| `_id` | `ObjectId` | 보드 배열 id |
| `name` | `String` | 작성자 이름 |
| `content`| `String` | 보드 내용 |

#### 성공
> 보드 내용 없을 시 빈 배열 반환
``` json
{
    "status": 200,
    "success": true,
    "message": "그룹별 보드 조회 성공",
    "data": []
}
```
``` json
{
    "status": 200,
    "success": true,
    "message": "그룹별 보드 조회 성공",
    "data": [
        {
            "_id": "60ec596de1f8894f68faa8be",
            "name": "채정아",
            "content": "주현이는 목표를 수ㅎ정해"
        },
        {
            "_id": "60ec5e07f9d0cc35cccba81d",
            "name": "채정아",
            "content": "서버는 최고야"
        },
        {
            "_id": "60ec8ab5778b1622bc331189",
            "name": "박유진 Yujin",
            "content": "회고 제대로 해오기"
        },
        {
            "_id": "60ec8ac0778b1622bc33118f",
            "name": "박유진 Yujin",
            "content": "바다 사진 찍기"
        },
        {
            "_id": "60ec8c92317c7b2480ee1e7f",
            "name": "채정아",
            "content": "삼겹살 먹기"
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

#### [PATCH] /board/:groupId/:tag/:boardId

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Params 

| Name | Description |
| :---: | :---: |
| `groupId` | 해당 여행 그룹 고유 id |
| `tag` | 보드 태그 |
| `boardId` | 수정할 여행 보드 고유 id |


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
    "content": "유진이 마니또는 누구일까요"
}
```

### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Array` | 해당 태그의 모든 보드들 |
| `_id` | `ObjectId` | 보드 배열 id |
| `name` | `String` | 작성자 이름 |
| `content`| `String` | 보드 내용 |

#### 성공
> 수정 후 해당 태그 전체 보드 반환
``` json
{
    "status": 200,
    "success": true,
    "message": "보드 수정 성공",
    "data": [
        {
            "_id": "60edd11ee4b2b564aba20cb3",
            "name": "박유진 Yujin",
            "content": "유진이 마니또는 누구일까요"
        },
        {
            "_id": "60edd130e4b2b564aba20cb9",
            "name": "채정아",
            "content": "정아 골1"
        },
        {
            "_id": "60edd134e4b2b564aba20cbf",
            "name": "채정아",
            "content": "정아 골2"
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

#### 실패 - 403 Forbidden - 수정,삭제 권한 없음 (자신이 작성자가 아닐 때)
```json
{
    "status": 403,
    "success": false,
    "message": "수정 권한 없음"
}
```

#### 실패 - 404 Not Found - 해당 글 존재하지 않음.
``` json
{
    "status": 404,
    "success": false,
    "message": "해당 글이 존재하지 않습니다.",
    "data": [
        {
            "_id": "60ec1a2e60580715ea12bbb3",
            "name": "채정아",
            "content": "주현이는 목표를 수ㅎ정해"
        },
        {
            "_id": "60ec1a2e60580715ea12bbb3",
            "name": "채정아",
            "content": "지금은 새벽 열두시 반 나는 보드 수정 중"
        },
        {
            "_id": "60ec1a2e60580715ea12bbb3",
            "name": "박유진 Yujin",
            "content": "서버는 최고야"
        },
        {
            "_id": "60ec1a2e60580715ea12bbb3",
            "name": "박유진 Yujin",
            "content": "정아기 설아기 변아기 사랑해"
        }
    ]
}
```
</div>
</details>

#### [DELETE] /board/:groupId/:tag/:boardId

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Params 

| Name | Description |
| :---: | :---: |
| `groupId` | 해당 여행 그룹 고유 id |
| `tag` | 보드 태그 |
| `boardId` | 삭제할 여행 보드 고유 id |


### Request-Header

| Name | Type | Description | 
| :-----: | :-----: | :-----: |
| `x-auth-token` | `String` | user jwt token |


### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Array` | 해당 태그의 모든 보드들 |
| `_id` | `ObjectId` | 보드 배열 id |
| `name` | `String` | 작성자 이름 |
| `content`| `String` | 보드 내용 |

#### 성공
> 삭제 후 해당 태그 전체 보드 반환
``` json
{
    "status": 200,
    "success": true,
    "message": "보드 삭제 완료",
    "data": [
        {
            "_id": "60ec5e07f9d0cc35cccba81d",
            "name": "채정아",
            "content": "서버는 최고야"
        },
        {
            "_id": "60ec8ab5778b1622bc331189",
            "name": "박유진 Yujin",
            "content": "회고 제대로 해오기"
        },
        {
            "_id": "60ec8ac0778b1622bc33118f",
            "name": "채정아",
            "content": "바다 사진 찍기"
        },
        {
            "_id": "60ec8c92317c7b2480ee1e7f",
            "name": "박유진 Yujin",
            "content": "삼겹살 먹기"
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
#### 실패 - 403 Forbidden - 수정,삭제 권한 없음 (자신이 작성자가 아닐 때)
```json
{
    "status": 403,
    "success": false,
    "message": "수정 권한 없음"
}
```
#### 실패 - 404 Not Found - 해당 글 존재하지 않음.
``` json
{
    "status": 404,
    "success": false,
    "message": "해당하는 글이 없습니다.",
    "data": [
        {
            "_id": "60ec1a2e60580715ea12bbb3",
            "name": "채정아",
            "content": "주현이는 목표를 수ㅎ정해"
        },
        {
            "_id": "60ec1a2e60580715ea12bbb3",
            "name": "박유진 Yujin",
            "content": "서버는 최고야"
        },
        {
            "_id": "60ec1a2e60580715ea12bbb3",
            "name": "박유진 Yujin",
            "content": "정아기 설아기 변아기 사랑해"
        }
    ]
}
```
</div>
</details>