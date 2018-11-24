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
| country_and_city | string | 국가와 도시명 |
| timestamp | string | 타임스템프 |
| emoticon | string | 이모티콘 |

ex) 
```json
[
  {
    "country": "Korea, Seoul",
    "timestamp": "18-11-25 01:00:00",
    "emoticon": "🇰🇷😄👍"
  },
  {
    "country_and_city": "Japan, Osaka",
    "timestamp": "18-11-26 02:00:00",
    "emoticon": "🇯🇵😄👍"
  },
  {
    "country_and_city": "China, Beijing",
    "timestamp": "18-11-27 03:00:00",
    "emoticon": "🇨🇳😄👍"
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