### 📌 Base URI : http://13.209.82.176:5000/

#### /image

| method | route | info | 사용뷰 | 
| :----: | :----: | :----: | :----: |
| GET | /image | 이미지 전체 조회 | 여행 생성 뷰 |
| GET | /image/:groupId | 여행 별 이미지 조회 | 메인 뷰 |

#### [GET] /image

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
| `data` | `Object` | 16개의 이미지 객체 모음 |

#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "전체 이미지 조회 성공",
    "data": {
         "0": "https://dooribon.s3.ap-northeast-2.amazonaws.com/1.png",
         "1": "https://dooribon.s3.ap-northeast-2.amazonaws.com/2.png",
         "2": "https://dooribon.s3.ap-northeast-2.amazonaws.com/3.png",
         "3": "https://dooribon.s3.ap-northeast-2.amazonaws.com/4.png",
         "4": "https://dooribon.s3.ap-northeast-2.amazonaws.com/5.png",
         "5": "https://dooribon.s3.ap-northeast-2.amazonaws.com/6.png",
         "6": "https://dooribon.s3.ap-northeast-2.amazonaws.com/7.png",
         "7": "https://dooribon.s3.ap-northeast-2.amazonaws.com/8.png",
         "8": "https://dooribon.s3.ap-northeast-2.amazonaws.com/9.png",
         "9": "https://dooribon.s3.ap-northeast-2.amazonaws.com/10.png",
         "10": "https://dooribon.s3.ap-northeast-2.amazonaws.com/11.png",
         "11": "https://dooribon.s3.ap-northeast-2.amazonaws.com/12.png",
         "12": "https://dooribon.s3.ap-northeast-2.amazonaws.com/13.png",
         "13": "https://dooribon.s3.ap-northeast-2.amazonaws.com/14.png",
         "14": "https://dooribon.s3.ap-northeast-2.amazonaws.com/15.png",
         "15": "https://dooribon.s3.ap-northeast-2.amazonaws.com/16.png"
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

</div>
</details>

#### [GET] /image/:groupId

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
| `data` | `String` | 이미지 url |

#### 성공

``` json
{
	"status": 200,
	"success": true,
	"message": "여행 이미지 조회 성공",
	"data": {
		"image": "https://dooribon.s3.ap-northeast-2.amazonaws.com/1.png"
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

#### 실패 - 404 없는 그룹

``` json
{
       "status": 404,
       "success": false,
       "message": "잘못된 그룹 id 입니다"
}
```

</div>
</details>