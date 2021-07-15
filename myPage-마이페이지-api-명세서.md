### 📌 Base URI : http://13.209.82.176:5000/

#### /user

| method | route | info | 사용뷰 | 
| :----: | :----: | :----: | :----: |
| GET | /user/myPage | 마이페이지 조회 | 마이페이지 뷰 |

#### [GET] /user/myPage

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
| `name` | `String` | 유저 이름 |
| `email`| `String` | 유저 이메일 |
| `image` | `String` | 유저 프로필 이미지 |
| `travelCount` | `Number` | 참여 여행 개수 |
| `tendencyCount` | `Number` | 성향 개수 (참여 여행 수와 동일) |

#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "마이페이지 조회 성공",
    "data": {
        "name": "박유진 Yujin",
        "email": "queenbb_@naver.com",
        "image": "http://k.kakaocdn.net/dn/d8lqF8/btq3yxt0rvM/am8I4gWL1D25OkJgVH0uDk/img_640x640.jpg",
        "tavelCount": 3,
        "tendencyCount": 3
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

#### 실패 - 404 유저 정보 없음
``` json
{
	"status": 404,
	"success": false,
	"message": "잘못된 유저 id입니다."
}
```
</div>
</details>
