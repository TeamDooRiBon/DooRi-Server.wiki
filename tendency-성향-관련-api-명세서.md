### 📌 Base URI : http://13.209.82.176:5000/

#### /tendency

| method | route | info | 사용뷰 | 
| :----: | :----: | :----: | :----: |
| GET | /tendency/question | 성향테스트 질문 조회 | 성향테스트 질문 뷰 |
| GET | /tendency/question/:groupId | 성향테스트 카운팅 조회 | 성향 차이 조회 뷰 |
| GET | /tendency/:groupId | 그룹 성향테스트 결과 전체 조회 | 성향 조회 뷰 |
| POST | /tendency/:groupId | 성향테스트 결과 저장 | 성향테스트 뷰 |
| POST | /tendency/result/main| 성향테스트 결과 조회 | 메인 성향테스트 뷰 |

#### [GET] /tendency/question

<details>
<summary>명세서 보기</summary>
<div markdown="1">       

### Request-Header
> jwt 토큰 없이 조회 가능


### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Array` | 모든 질문 & 답변 & 가중치 |
| `title` | `String` | 질문 |
| `content` | `Array` | 하나의 답변 & 가중치 |
| `answer` | `String` | 답변 |
| `weight`| `Array` | 8개의 성향 별 가중치 |

#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "성향테스트 질문 조회 성공",
    "data": [
        {
            "title": "계획을 세울 때 나는?",
            "content": [
                {
                    "answer": "시간 단위로 세세하게 장소와 동선까지 정하고싶어",
                    "weight": [
                        3,
                        5,
                        0,
                        0,
                        2,
                        0,
                        0,
                        0
                    ]
                },
                {
                    "answer": "지역이랑 숙소만 정해놓고 나머지는 여행 중에 정할래",
                    "weight": [
                        3,
                        0,
                        0,
                        3,
                        3,
                        3,
                        3,
                        0
                    ]
                },
                {
                    "answer": "계획 없이 기분에 따라 발길 닿는대로 다니고 싶어",
                    "weight": [
                        0,
                        0,
                        5,
                        4,
                        0,
                        0,
                        0,
                        5
                    ]
                },
                {
                    "answer": "함께 하는 사람들이 하자는 대로 할게",
                    "weight": [
                        0,
                        0,
                        0,
                        0,
                        0,
                        5,
                        4,
                        3
                    ]
                }
            ]
        },
        {
            "title": "한 장소에서 다른 장소로 이동할 때 나는?",
            "content": [
                {
                    "answer": "이동 시간은 최대한 줄이고 관광을 더 하고 싶어",
                    "weight": [
                        4,
                        4,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0
                    ]
                },
                {
                    "answer": "천천히 이곳저곳 둘러보며 이동할래",
                    "weight": [
                        0,
                        0,
                        4,
                        5,
                        5,
                        0,
                        0,
                        0
                    ]
                },
                {
                    "answer": "이동을 많이 하고 싶지 않아. 움직이는게 싫어",
                    "weight": [
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        5
                    ]
                },
                {
                    "answer": "이동도 함께하면 즐거울 거야. 무엇이든 상관없어",
                    "weight": [
                        0,
                        0,
                        0,
                        0,
                        0,
                        5,
                        5,
                        0
                    ]
                }
            ]
        },
        {
            "title": "내가 원하는 여행 스타일은?",
            "content": [
                {
                    "answer": "최대한 많은 관광지를 둘러보고 싶어",
                    "weight": [
                        5,
                        5,
                        0,
                        0,
                        0,
                        0,
                        3,
                        0
                    ]
                },
                {
                    "answer": "쉬엄쉬엄 여유롭게 구경 다니고 싶어",
                    "weight": [
                        0,
                        0,
                        5,
                        5,
                        5,
                        0,
                        3,
                        0
                    ]
                },
                {
                    "answer": "구경보다는 편안한 곳에서 느긋하게 힐링하고 싶어",
                    "weight": [
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        0,
                        5
                    ]
                },
                {
                    "answer": "같이 가는 사람들이 하자는 대로 다닐래",
                    "weight": [
                        0,
                        0,
                        0,
                        0,
                        0,
                        5,
                        4,
                        3
                    ]
                }
            ]
        },
        {
            "title": "멋진 풍경이 내 눈 앞에 펼쳐졌을 때 나는?",
            "content": [
                {
                    "answer": "당연히 풍경사진도, 내 인생샷도 열심히 찍어야지",
                    "weight": [
                        5,
                        4,
                        4,
                        0,
                        0,
                        0,
                        5,
                        0
                    ]
                },
                {
                    "answer": "주변 사람한테 부탁해서 단체사진부터 찍고싶어",
                    "weight": [
                        0,
                        0,
                        0,
                        0,
                        0,
                        3,
                        5,
                        0
                    ]
                },
                {
                    "answer": "함께 간 사람들의 사진을 찍어줄래",
                    "weight": [
                        0,
                        0,
                        0,
                        4,
                        5,
                        4,
                        0,
                        0
                    ]
                },
                {
                    "answer": "사진을 찍기보다는 그 순간을 내 눈에 담고 싶어",
                    "weight": [
                        0,
                        0,
                        0,
                        4,
                        5,
                        0,
                        0,
                        4
                    ]
                }
            ]
        },
        {
            "title": "가려고 했던 식당이 문을 닫았을 때 나는?",
            "content": [
                {
                    "answer": "미리 다른 식당도 조사해 놓을 거라 걱정없어",
                    "weight": [
                        3,
                        5,
                        0,
                        0,
                        3,
                        0,
                        0,
                        0
                    ]
                },
                {
                    "answer": "다시 검색해서 검증된 식당을 갈래",
                    "weight": [
                        0,
                        5,
                        0,
                        0,
                        4,
                        0,
                        0,
                        0
                    ]
                },
                {
                    "answer": "주변 사람들한테 맛있는 식당을 아는지 물어볼래",
                    "weight": [
                        4,
                        0,
                        3,
                        3,
                        0,
                        0,
                        5,
                        0
                    ]
                },
                {
                    "answer": "그 근처에 괜찮아 보이는 식당으로 갈래",
                    "weight": [
                        5,
                        0,
                        4,
                        3,
                        0,
                        0,
                        3,
                        3
                    ]
                }
            ]
        },
        {
            "title": "내가 더 많은 시간을 보내고 싶은 곳은?",
            "content": [
                {
                    "answer": "사람이 붐비는 시끌벅적한 곳이야",
                    "weight": [
                        4,
                        3,
                        0,
                        0,
                        0,
                        0,
                        5,
                        0
                    ]
                },
                {
                    "answer": "우리밖에 없는 한적하고 조용한 곳이야",
                    "weight": [
                        0,
                        3,
                        0,
                        4,
                        5,
                        0,
                        0,
                        3
                    ]
                },
                {
                    "answer": "그날의 기분에 따라 달라질 것 같아",
                    "weight": [
                        0,
                        0,
                        5,
                        5,
                        0,
                        0,
                        0,
                        5
                    ]
                },
                {
                    "answer": "다같이 있다면 장소의 분위기 상관없이 어디든 좋아",
                    "weight": [
                        0,
                        0,
                        0,
                        0,
                        0,
                        5,
                        5,
                        0
                    ]
                }
            ]
        },
        {
            "title": "일행과 서로 가고 싶은 곳이 다를 때는?",
            "content": [
                {
                    "answer": "나 혼자라도 다녀오고 싶어",
                    "weight": [
                        5,
                        0,
                        4,
                        3,
                        3,
                        0,
                        0,
                        0
                    ]
                },
                {
                    "answer": "그룹 일정이 끝나고 혼자 다녀 올래",
                    "weight": [
                        4,
                        4,
                        3,
                        5,
                        5,
                        0,
                        0,
                        0
                    ]
                },
                {
                    "answer": "다음을 기약하며 그곳을 포기하고 그룹이랑 다닐래",
                    "weight": [
                        0,
                        0,
                        0,
                        0,
                        0,
                        5,
                        4,
                        3
                    ]
                },
                {
                    "answer": "그곳이 얼마나 좋은지 어필해서 그룹을 설득시켜볼래",
                    "weight": [
                        4,
                        5,
                        3,
                        0,
                        0,
                        0,
                        5,
                        0
                    ]
                }
            ]
        },
        {
            "title": "다른 사람들이 말을 걸어왔을 때 나는?",
            "content": [
                {
                    "answer": "새로운 사람들과 즐겁게 대화를 이어 갈래",
                    "weight": [
                        5,
                        0,
                        5,
                        0,
                        0,
                        0,
                        5,
                        0
                    ]
                },
                {
                    "answer": "다른 친구들이 대답하는 걸 지켜보고 있을거야",
                    "weight": [
                        0,
                        0,
                        0,
                        5,
                        5,
                        5,
                        0,
                        3
                    ]
                },
                {
                    "answer": "내가 바로 먼저 말을 거는 그 사람이야",
                    "weight": [
                        4,
                        0,
                        3,
                        0,
                        0,
                        0,
                        5,
                        0
                    ]
                },
                {
                    "answer": "모르는 사람을 만나기보다는 우리끼리만 놀고 싶어",
                    "weight": [
                        0,
                        3,
                        0,
                        3,
                        3,
                        3,
                        0,
                        3
                    ]
                }
            ]
        },
        {
            "title": "방문한 장소가 마음에 들 때 나는?",
            "content": [
                {
                    "answer": "그래도 계획한 만큼만 머물고 다음 장소로 이동할래",
                    "weight": [
                        4,
                        5,
                        0,
                        0,
                        3,
                        0,
                        0,
                        0
                    ]
                },
                {
                    "answer": "다음 계획을 위해 떠나지만 다른 날에 다시 방문할래",
                    "weight": [
                        5,
                        3,
                        0,
                        3,
                        4,
                        0,
                        0,
                        0
                    ]
                },
                {
                    "answer": "기존 계획을 변경하더라도 그곳에 오래 있을래",
                    "weight": [
                        0,
                        0,
                        5,
                        4,
                        0,
                        0,
                        0,
                        5
                    ]
                },
                {
                    "answer": "함께 하는 사람들의 의견을 따를래",
                    "weight": [
                        0,
                        0,
                        0,
                        0,
                        0,
                        5,
                        4,
                        4
                    ]
                }
            ]
        },
        {
            "title": "이번 여행에서 방문할 장소를 선택할 때 나는 (장소 선호)",
            "content": [
                {
                    "answer": "사람들이 많이 가는 유명한 장소 위주로 다닐래",
                    "weight": [
                        0,
                        4,
                        3,
                        0,
                        3,
                        0,
                        4,
                        0
                    ]
                },
                {
                    "answer": "랜드마크 몇 군데만 가고 나머지는 마음대로 다닐래",
                    "weight": [
                        4,
                        0,
                        4,
                        4,
                        4,
                        0,
                        0,
                        0
                    ]
                },
                {
                    "answer": "아무도 안 가본 새로운 장소를 찾아보고 싶어",
                    "weight": [
                        5,
                        0,
                        3,
                        4,
                        0,
                        0,
                        0,
                        0
                    ]
                },
                {
                    "answer": "함께 하는 사람들이 가자는 대로 갈래",
                    "weight": [
                        0,
                        0,
                        0,
                        0,
                        0,
                        5,
                        4,
                        3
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
    "message": "서버 내부 에러"
}
```

</div>
</details>

#### [GET] /tendency/question/:groupId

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

### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Array` | 질문 & 답변 & 답변 별 카운팅 |
| `title` | `String` | 질문 |
| `content` | `Array` | 하나의 답변 & 명수 |
| `answer` | `String` | 답변 |
| `conut`| `Number` | 해당 답변 선택자 명수 |

#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "성향 카운팅 조회 성공",
    "data": [
        {
            "title": "계획을 세울 때 나는?",
            "content": [
                {
                    "answer": "시간 단위로 세세하게 장소와 동선까지 정하고싶어",
                    "count": 2
                },
                {
                    "answer": "지역이랑 숙소만 정해놓고 나머지는 여행 중에 정할래",
                    "count": 0
                },
                {
                    "answer": "계획 없이 기분에 따라 발길 닿는대로 다니고 싶어",
                    "count": 1
                },
                {
                    "answer": "함께 하는 사람들이 하자는 대로 할게",
                    "count": 0
                }
            ]
        },
        {
            "title": "한 장소에서 다른 장소로 이동할 때 나는?",
            "content": [
                {
                    "answer": "이동 시간은 최대한 줄이고 관광을 더 하고 싶어",
                    "count": 0
                },
                {
                    "answer": "천천히 이곳저곳 둘러보며 이동할래",
                    "count": 2
                },
                {
                    "answer": "이동을 많이 하고 싶지 않아. 움직이는게 싫어",
                    "count": 0
                },
                {
                    "answer": "이동도 함께하면 즐거울 거야. 무엇이든 상관없어",
                    "count": 1
                }
            ]
        },
        {
            "title": "내가 원하는 여행 스타일은?",
            "content": [
                {
                    "answer": "최대한 많은 관광지를 둘러보고 싶어",
                    "count": 3
                },
                {
                    "answer": "쉬엄쉬엄 여유롭게 구경 다니고 싶어",
                    "count": 0
                },
                {
                    "answer": "구경보다는 편안한 곳에서 느긋하게 힐링하고 싶어",
                    "count": 0
                },
                {
                    "answer": "같이 가는 사람들이 하자는 대로 다닐래",
                    "count": 0
                }
            ]
        },
        {
            "title": "멋진 풍경이 내 눈 앞에 펼쳐졌을 때 나는?",
            "content": [
                {
                    "answer": "당연히 풍경사진도, 내 인생샷도 열심히 찍어야지",
                    "count": 0
                },
                {
                    "answer": "주변 사람한테 부탁해서 단체사진부터 찍고싶어",
                    "count": 1
                },
                {
                    "answer": "함께 간 사람들의 사진을 찍어줄래",
                    "count": 0
                },
                {
                    "answer": "사진을 찍기보다는 그 순간을 내 눈에 담고 싶어",
                    "count": 2
                }
            ]
        },
        {
            "title": "가려고 했던 식당이 문을 닫았을 때 나는?",
            "content": [
                {
                    "answer": "미리 다른 식당도 조사해 놓을 거라 걱정없어",
                    "count": 1
                },
                {
                    "answer": "다시 검색해서 검증된 식당을 갈래",
                    "count": 2
                },
                {
                    "answer": "주변 사람들한테 맛있는 식당을 아는지 물어볼래",
                    "count": 0
                },
                {
                    "answer": "그 근처에 괜찮아 보이는 식당으로 갈래",
                    "count": 0
                }
            ]
        },
        {
            "title": "내가 더 많은 시간을 보내고 싶은 곳은?",
            "content": [
                {
                    "answer": "사람이 붐비는 시끌벅적한 곳이야",
                    "count": 0
                },
                {
                    "answer": "우리밖에 없는 한적하고 조용한 곳이야",
                    "count": 0
                },
                {
                    "answer": "그날의 기분에 따라 달라질 것 같아",
                    "count": 3
                },
                {
                    "answer": "다같이 있다면 장소의 분위기 상관없이 어디든 좋아",
                    "count": 0
                }
            ]
        },
        {
            "title": "일행과 서로 가고 싶은 곳이 다를 때는?",
            "content": [
                {
                    "answer": "나 혼자라도 다녀오고 싶어",
                    "count": 2
                },
                {
                    "answer": "그룹 일정이 끝나고 혼자 다녀 올래",
                    "count": 1
                },
                {
                    "answer": "다음을 기약하며 그곳을 포기하고 그룹이랑 다닐래",
                    "count": 0
                },
                {
                    "answer": "그곳이 얼마나 좋은지 어필해서 그룹을 설득시켜볼래",
                    "count": 0
                }
            ]
        },
        {
            "title": "다른 사람들이 말을 걸어왔을 때 나는?",
            "content": [
                {
                    "answer": "새로운 사람들과 즐겁게 대화를 이어 갈래",
                    "count": 0
                },
                {
                    "answer": "다른 친구들이 대답하는 걸 지켜보고 있을거야",
                    "count": 2
                },
                {
                    "answer": "내가 바로 먼저 말을 거는 그 사람이야",
                    "count": 0
                },
                {
                    "answer": "모르는 사람을 만나기보다는 우리끼리만 놀고 싶어",
                    "count": 1
                }
            ]
        },
        {
            "title": "방문한 장소가 마음에 들 때 나는?",
            "content": [
                {
                    "answer": "그래도 계획한 만큼만 머물고 다음 장소로 이동할래",
                    "count": 1
                },
                {
                    "answer": "다음 계획을 위해 떠나지만 다른 날에 다시 방문할래",
                    "count": 0
                },
                {
                    "answer": "기존 계획을 변경하더라도 그곳에 오래 있을래",
                    "count": 2
                },
                {
                    "answer": "함께 하는 사람들의 의견을 따를래",
                    "count": 0
                }
            ]
        },
        {
            "title": "이번 여행에서 방문할 장소를 선택할 때 나는 (장소 선호)",
            "content": [
                {
                    "answer": "사람들이 많이 가는 유명한 장소 위주로 다닐래",
                    "count": 1
                },
                {
                    "answer": "랜드마크 몇 군데만 가고 나머지는 마음대로 다닐래",
                    "count": 1
                },
                {
                    "answer": "아무도 안 가본 새로운 장소를 찾아보고 싶어",
                    "count": 0
                },
                {
                    "answer": "함께 하는 사람들이 가자는 대로 갈래",
                    "count": 1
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
    "message": "서버 내부 오류"
}
```

</div>
</details>

#### [GET] /tendency/:groupId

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

### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `myResult` | `Object` | 나의 성향 |
| `otherResult` | `Array` | 멤버들 성향 |
| `tag` | `Array` | 성향 태그 3개 |
| `_id` | `ObjectId` | 성향 _id |
| `member` | `Object` | 나의 _id |
| `_id` | `ObjectId` | 해당 유저의 _id |
| `name` | `String` | 해당 유저의 이름 |
| `profileImage` | `String` | 해당 유저의 프로필 이미지 |
| `title` | `String` | 성향 결과 타이틀 |
| `iOSResultImage`| `String` | iOS 성향 결과 이미지 |
| `aOSResultImage`| `String` | android 성향 결과 이미지 |
| `thumbnail`| `String` | 썸네일 |

#### 성공
> 성향 결과가 없다면 빈 배열을 반환합니다.
``` json
{
    "status": 200,
    "success": true,
    "message": "성향테스트 전체 결과 조회 성공",
    "data": {
        "myResult": {
            "tag": [
                "#카르페디엠",
                "#힐링이좋아",
                "#현지인바이브"
            ],
            "_id": "60ec1de060580715ea12bbd7",
            "member": {
                "_id": "60e350f58409e94d5ac2bf7c",
                "name": "채정아",
                "profileImage": "http://k.kakaocdn.net/dn/oNADc/btq8mY7WWS2/kfNGuuvyiiOrXzjpK6ff90/img_640x640.jpg"
            },
            "title": "여유만땅 베짱이",
            "iOSResultImage": "~~~",
            "aOSResultImage": "~~~",
            "thumbnail": "~~~"
        },
        "othersResult": []
    }
}
```
``` json
{
    "status": 200,
    "success": true,
    "message": "성향테스트 전체 결과 조회 성공",
    "data": {
        "myResult": {
            "tag": [
                "#카르페디엠",
                "#힐링이좋아",
                "#현지인바이브"
            ],
            "_id": "60ec0723887619abd4261fe7",
            "member": {
                "_id": "60e350f58409e94d5ac2bf7c",
                "name": "채정아",
                "profileImage": "http://k.kakaocdn.net/dn/oNADc/btq8mY7WWS2/kfNGuuvyiiOrXzjpK6ff90/img_640x640.jpg"
            },
            "title": "여유만땅 베짱이",
            "iOSResultImage": "~~~",
            "aOSResultImage": "~~~",
            "thumbnail": "~~~"
        },
        "othersResult": [{
            "tag": [
                "#카르페디엠",
                "#힐링이좋아",
                "#현지인바이브"
            ],
            "_id": "60ec0723887619abd4261fe7",
            "member": {
                "_id": "60e438e4829a87157dcf1204",
                "name": "정설희",
                "profileImage": "http://k.kakaocdn.net/dn/oNADc/btq8mY7WWS2/kfNGuuvyiiOrXzjpK6ff90/img_640x640.jpg"
            },
            "title": "여유만땅 베짱이",
            "iOSResultImage": "~~~",
            "aOSResultImage": "~~~",
            "thumbnail": "~~~"
        }]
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

#### [POST] /tendency/:groupId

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
| `score` | `Array` | 8개의 성향 점수 |
| `choice` | `Array` | 유저가 선택한 답변 번호 |
``` json
{
	"score": [10, 20, 30, 40, 50, 60, 70, 80],
	"choice": [1, 2, 1, 4, 2, 3, 1, 2, 3, 4]
}
```

### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Object` | 나의 성향 |
| `member` | `String` | 유저 이름 |
| `title` | `String` | 성향 결과 타이틀 |
| `tag` | `Array` | 성향 태그 3개 |
| `iOSResultImage`| `String` | iOS 성향 결과 이미지 |
| `aOSResultImage`| `String` | android 성향 결과 이미지 |
| `thumbnail`| `String` | 썸네일 |

#### 성공

``` json
{

    "status": 200,
    "success": true,
    "message": "성향테스트 결과 저장 성공",
    "data": {
        "member": "채정아",
        "title": "여유만땅 베짱이",
        "tag": [
            "#카르페디엠",
            "#힐링이좋아",
            "#현지인바이브"
        ],
        "iOSResultImage": "~~~",
        "aOSResultImage": "~~~",
        "thumbnail": "~~~"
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

#### [POST] /tendency/result/main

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
| `score` | `Array` | 8개의 성향 점수 |

``` json
{
	"score": [10, 20, 30, 40, 50, 60, 70, 80]
}
```

### Response-Body

| Name | Type | Description |
| :-----: | :-----: | :-----: |
| `data` | `Object` | 나의 성향 |
| `member` | `String` | 유저 이름 |
| `title` | `String` | 성향 결과 타이틀 |
| `tag` | `Array` | 성향 태그 3개 |
| `iOSResultImage`| `String` | iOS 성향 결과 이미지 |
| `aOSResultImage`| `String` | android 성향 결과 이미지 |
| `thumbnail`| `String` | 썸네일 |

#### 성공

``` json
{
    "status": 200,
    "success": true,
    "message": "메인 뷰 성향테스트 결과 조회 성공",
    "data": {
        "member": "채정아",
        "title": "여유만땅 베짱이",
        "tag": [
            "#카르페디엠",
            "#힐링이좋아",
            "#현지인바이브"
        ],
        "iOSResultImage": "https://dooribon.s3.ap-northeast-2.amazonaws.com/result/iOS/%EC%97%AC%EC%9C%A0%EB%A7%8C%EB%95%85%EB%B2%A0%EC%A7%B1%EC%9D%B4-%ED%86%B5%EC%9D%B4%EB%AF%B8%EC%A7%80.png",
        "aOSResultImage": "https://dooribon.s3.ap-northeast-2.amazonaws.com/result/android/%E1%84%8B%E1%85%A7%E1%84%8B%E1%85%B2%E1%84%86%E1%85%A1%E1%86%AB%E1%84%84%E1%85%A1%E1%86%BC+%E1%84%87%E1%85%A6%E1%84%8D%E1%85%A1%E1%86%BC%E1%84%8B%E1%85%B5.png",
        "thumbnail": "https://dooribon.s3.ap-northeast-2.amazonaws.com/resultCard/img_card_yeoyoomanddang.png"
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