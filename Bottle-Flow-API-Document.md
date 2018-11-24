# Bottle Flow API Document

## BASE URL

[http://127.0.0.1:3000/](http://127.0.0.1:3000/)

## API

name | method | endpoint
--- | --- | ---
[내가 보낸 bottle 전체 조회하기](#) | `GET` | /v1/bottles
[bottle ](#) | `POST` | /v1/bottles

### 로그인

**URI**

```
POST /auth/login
```

**REQUEST**

```json
{
   "auth_id": "jobata",
   "password": "1234"
}
```

**RESPONSE**

로그인 성공 / 200 : OK
```json
{
   "code": 200,
   "message": "OK"
}
```
ID & PW 오류 / 403 : FORBIDDEN
```json
{
   "code": 403,
   "message": "FORBIDDEN"
}
```
서버 오류 / 500 : INTERNAL SERVER ERROR
```json
{
   "code": 500,
   "message": "INTERNAL SERVER ERROR"
}
```

**DESCRIPTION OF THE FIELD** [To Top](#api)

key|type|description
---|---|---
id|string|사용자 인증 id
pw|string|사용자 pw
---