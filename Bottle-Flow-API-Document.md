# Bottle Flow API Document

## BASE URL

[http://127.0.0.1:3000/](http://127.0.0.1:3000/)

## API

name | method | endpoint
--- | --- | ---
[모든 Bottle 리스트 조회하기](#모든-Bottle-리스트-조회하기) | `GET` | /api/v1/bottles
[새로운 Bottle 생성](#새로운-Bottle-생성) | `POST` | /api/v1/bottles
[임의의 Bottle 불러오기](#임의의-Bottle-불러오기) | `GET` | /api/v1/randoms/bottle

### 모든 Bottle 리스트 조회하기

#### URI

GET /api/v1/bottles

#### Request

##### Header

| Key | Value |
|-----|-----|
| Accept | application/json |
| Content-Type | application/json |
| Authorization | Z291cm1ldC1jbGllbnQ6c2VjcmV0 |

#### Response

##### Success

| Key | Type | Info |
|-----|-----|-----|
| id | int | bottle 아이디값 |
| userId | string | user 고유 아이디값 |
| messageId | int | message 아이디값 |
| latitude | double | 위도 |
| longitude | double | 경도 |
| country | string | 국가 |
| city | string | 도시 |
| weather | string | 날씨코드 |
| content | string | 이모티콘 콘텐츠 |
| timestamp | int | 타임스템프 |

ex) 
```json
[
  {
    "id": 1,
    "userId": "고유한_아이디값",
    "messages": [
      {
        "messageId": 1,
        "position": {
          "latitude": 35.123,
          "longitude": 139.23,
        },
        "country": "KR",
        "city": "Seoul",
        "weather": "200",
        "content": "🇰🇷😄👍",
        "timestamp": 1234567890
      }
    ]
  },
  {
    "id": 2,
    "userId": "고유한_아이디값",
    "messages": [
      {
        "messageId": 1,
        "position": {
          "latitude": 35.123,
          "longitude": 139.23,
        },
        "country": "KR",
        "city": "Seoul",
        "weather": "200",
        "content": "🇰🇷😄👍",
        "timestamp": 1234567890
      }
    ]
  }
]
```

##### Fail

| Key | Type | Info |
|-----|-----|-----|
| code | int | 상태 코드 |
| message | string | 에러 메시지 |

ex)
```json
{
  "code": 401,
  "message": "Unauthorized Error"
}
```

##### Fail 이 될 수 있는 경우
- 401 : UNAUTHORIZED
- 500 : INTERNAL SERVER ERROR

### 새로운 Bottle 생성

#### URI

POST /api/v1/bottles

#### Request

##### Header

| Key | Value |
|-----|-----|
| Accept | application/json |
| Content-Type | application/json |
| Authorization | Z291cm1ldC1jbGllbnQ6c2VjcmV0 |

##### Body

| Key | Type | Info |
|-----|-----|-----|
| latitude | double | 위도 |
| longitude | double | 경도 |
| country | string | 국가 |
| city | string | 도시 |
| weather | int | 날씨코드 |
| messageContent | string | 이모티콘 콘텐츠 |

ex) 
```json
{
  "position": {
    "latitude": 35.123,
    "longitude": 139.23,
  },
  "country": "KR",
  "city": "Seoul",
  "weather": 1,
  "messageContent": "🇰🇷😄👍"
}
```

#### Response

##### Success

| Key | Type | Info |
|-----|-----|-----|
| id | int | bottle 아이디값 |
| userId | string | user 고유 아이디값 |
| messageId | int | message 아이디값 |
| latitude | double | 위도 |
| longitude | double | 경도 |
| country | string | 국가 |
| city | string | 도시 |
| weather | string | 날씨코드 |
| content | string | 이모티콘 콘텐츠 |
| timestamp | int | 타임스템프 |

ex) 
```json
{
  "id": 1,
  "userId": "고유한_아이디값",
  "messages": [
    {
      "messageId": 1,
      "position": {
        "latitude": 35.123,
        "longitude": 139.23,
      },
      "country": "KR",
      "city": "Seoul",
      "weather": "200",
      "content": "🇰🇷😄👍",
      "timestamp": 1234567890
    }
  ]
}
```

##### Fail

| Key | Type | Info |
|-----|-----|-----|
| code | int | 상태 코드 |
| message | string | 에러 메시지 |

ex)
```json
{
  "code": 401,
  "message": "Unauthorized Error"
}
```

##### Fail 이 될 수 있는 경우
- 401 : UNAUTHORIZED
- 500 : INTERNAL SERVER ERROR

### 임의의 Bottle 불러오기

#### URI

GET /api/v1/randoms/bottle

#### Request

##### Header

| Key | Value |
|-----|-----|
| Accept | application/json |
| Content-Type | application/json |
| Authorization | Z291cm1ldC1jbGllbnQ6c2VjcmV0 |

#### Response

##### Success

| Key | Type | Info |
|-----|-----|-----|
| id | int | bottle 아이디값 |
| userId | string | user 고유 아이디값 |
| messageId | int | message 아이디값 |
| latitude | double | 위도 |
| longitude | double | 경도 |
| country | string | 국가 |
| city | string | 도시 |
| weather | string | 날씨코드 |
| content | string | 이모티콘 콘텐츠 |
| timestamp | int | 타임스템프 |

ex) 
```json
{
  "id": 1,
  "userId": "고유한_아이디값",
  "messages": [
    {
      "messageId": 1,
      "position": {
        "latitude": 35.123,
        "longitude": 139.23,
      },
      "country": "KR",
      "city": "Seoul",
      "weather": "200",
      "content": "🇰🇷😄👍",
      "timestamp": 1234567890
    }
  ]
}
```

##### Fail

| Key | Type | Info |
|-----|-----|-----|
| code | int | 상태 코드 |
| message | string | 에러 메시지 |

ex)
```json
{
  "code": 401,
  "message": "Unauthorized Error"
}
```

##### Fail 이 될 수 있는 경우
- 401 : UNAUTHORIZED
- 500 : INTERNAL SERVER ERROR