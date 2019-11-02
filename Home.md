Welcome to the SOPKATHON wiki!

API 명세서

BASE URL : https://12e1b44c.ngrok.io

* 메인
  * 회원 랭킹
* 게시판
  * 현재 위치 전송 및 데이터 받기
* 프로필
  * 프로필

-------------------------------------
## 지도/현재위치 전송 및 모든 코스튬 데이터 받기

| 메소드 | 경로                                                      | 짧은 설명      |
| ------ | --------------------------------------------------------- | -------------- |
| PUT    | /costumes | 현재위치 전송 및 모든 코스튬 데이터 받기 |


### 요청 헤더

```json
Content-Type: application/x-www-form-urlencoded
```

### 요청바디

```json
{
    "userIdx": INT,
    "lng": STRING,
    "lat": STRING
}
```

```json
{
    "userIdx": 1,
    "lng": "123.5222",
    "lat": "123.5222"
}
```

### 응답 바디

#### 모든 글 조회 성공

```json
{
    "success": true,
    "message": "업데이트가 완료되었습니다.",
    "data": {
        "result": [
            {
                "nickname": "cyh",
                "category": 1,
                "profileImg": "http://enviesecret.com/web/product/big/201810/5a46fa6da2dbca8c7256d7222dfc933d.jpg",
                "info": " my name is ",
                "costumeIdx": 1,
                "lng": "123.5222",
                "lat": "103.29"
            },
            {
                "nickname": "James",
                "category": 4,
                "profileImg": "http://img4.tmon.kr/cdn3/deals/2019/10/22/2598060794/original_2598060794_front_0bfe0_1571734020production.jpg",
                "info": "i love 할로윈 에버랜드",
                "costumeIdx": 5,
                "lng": "31.5",
                "lat": "64.9"
            }
        ]
    }
}
```
#### INTERNAL SERVER ERROR

```json
{
    "success": false,
    "message": "서버 내부 오류"
}
```
------

## 메인/랭킹
