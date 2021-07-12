### 📌 Base URI :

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
| `data` | `String` | 15개의 이미지 배열 |

#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "전체 이미지 조회 성공",
    "data": {
        "0": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
	"1": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
	"2": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
        "3": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
        "4": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
	"5": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
	"6": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
        "7": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
        "8": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
	"9": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
	"10": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
        "11": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
        "12": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
	"13": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png",
	"14": "https://carrotmarket.s3.ap-northeast-2.amazonaws.com/cake.png"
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
