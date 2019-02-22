# Loling API

## (WIP) Pagination
반환되는 값이 여러 개인 경우 페이지 처리되어 값이 반환됩니다. 기본 페이지 크기는 `20` 입니다. 최대 `100` 개의 값을 반환할 수 있도록 설계할 예정입니다.

```
[Request]
GET /some/items?page=2&pageSize=50
``` 

퀴리 파라미터로 `page`는 특정 페이지를 지정할 수 있습니다. `pageSize`는 페이지의 크기를 지정합니다. 두 값 모두 숫자여야 합니다.

### Page 헤더
Pagination을 처리하기 위해 `Page` 헤더값을 이용합니다.

```json
{
    "page": 2,
    "pageSize": 20,
    "totalPageCount": 3,
    "totalDataCount": 72,
    "prev": "https://api.loling.me/some/items?page=1",
    "next": "https://api.loling.me/some/items?page=3"
}
```

헤더값은 위 JSON 포맷의 문자열이 반환됩니다. 사용 시에 JSON을 파싱하셔야 합니다.

`prev`는 이전 페이지의 API Url, `next`는 다음 페이지의 API Url 입니다. 만약 이전 혹은 다음 페이지가 없는 경우 `null` 값이 할당되어 있습니다.


## 예외
Http 상태코드가 `2xx`이 아닌 경우, 모든 반환은 예외입니다. 예외 인터페이스는 다음과 같고, JSON 입니다.

```json
{
    "code": "<고유한 예외 코드값>",
    "message": "<사용자 친화적인 예외 메시지>"
} 
```

대부분의 예외는 `4xx`대 코드입니다. 만약 위 인터페이스대로 결과가 반환되지 않거나 `5xx` 오류가 발생하는 경우 **서버 오류** 입니다. 발견 즉시, 리포트 해주시면 모니터링 로그 참고해서 고치겠습니다(...)

입력값이 잘못된 경우에는 다른 포맷이 반환됩니다. 참고해주세요.

## 인증
토큰 방식의 인증을 사용하며, 토큰의 형식은 [Json Web Tokens](https://jwt.io/) 입니다.

### 인증하기
사용자를 인증하기 위해 `Authorization` 헤더값이 토큰값을 넣어 주시기 바랍니다.

```
Authorization: bearer <토큰값>
(e.g.) Authorization: bearer abcdefe232323...qwiouiqwoueoq
``` 

### 인증 실패
**(1) 잘못된 토큰 또는 누락되었거나**, **(2) 토큰의 유효기간이 만료** 인 경우에 권한없음 예외가 발생합니다. 아래는 예외 코드의 예시입니다.

```
[Response: NotAuthorized.401]
{
    "code": "auth.notAuthorized",
    "message": "사용자 인증이 필요합니다."
}
```

모든 API가 인증을 필요하는 것은 아니나, 인증이 필요한 API의 경우 인증이 없을 시 예외를 반환할 것 입니다. 


## Auth
### GET /auth

```
[Request]
GET /auth
Accept: application/json

[Response: Success.200]
{
    "id": 3,
    "userId": "userId2",
    "name": "테스트2",
    "phoneNumber": "01012341234",
    "birthday": {
        "year": 1995,
        "month": 8,
        "day": 31
    },
    "createdAt": "2019-02-22T14:01:32.967Z",
    "anonymous": false
}
```

### POST /auth/sign-in
`id`와 `password`을 이용해 인증을 합니다.

```
[Request]
POST /auth/sign-in
Accept: application/json
Content-Type: application/json

{
    "userId": "user_id_123",
    "password": "qwe09123"
}

[Response: Success.200]
{
    "id": 3,
    "userId": "userId2",
    "name": "테스트2",
    "phoneNumber": "01012341234",
    "birthday": {
        "year": 1995,
        "month": 8,
        "day": 31
    },
    "createdAt": "2019-02-22T14:01:32.967Z",
    "anonymous": false,
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZCI6MywidXNlcklkIjoidXNlcklkMiIsImlhdCI6MTU1MDg1MTY2MiwiZXhwIjoxNTUxNzE1NjYyfQ.Wzi4Oz3QwynLH_dvnamES82wvVQJBbvqQm5zN3LX4jU"
}

[Response: AuthFail.401]
{
    "code": "auth.fail"
    "message": "인증에 실패하였습니다."
}
```

## Users
### GET /users/check-id?userId=<string>
UserId 값이 유효한지 확인 합니다.

```
[Request]
GET /users/check-id?userId=my_userid_123

[Response: Success.200]
(EMPTY)

[Response: UserIdDuplicated.409]
{
  "code": "user.userIdDuplicated",
  "message": "이미 가입된 UserId 입니다."
}
```

### GET /users/phone-number?phoneNumber=<string>
휴대폰번호 값이 유효한지 확인 합니다.

```
[Request]
GET /users/check-phone-number?phoneNumber=01012341234

[Response: Success.200]
(EMPTY)

[Response: UserPhoneNumberDuplicated.409]
{
  "code": "user.userPhoneNumberDuplicated",
  "message": "이미 가입된 휴대폰 번호입니다."
}
```

### POST /users
인증된 사용자를 회원가입 합니다.

- userId는 5-15 (영문,숫자,0-9)
- 비밀번호 8-50 (영문,숫자,0-9)
- 휴대폰번호는 -없이 10~11자

```
[Request]
POST /users
Content-Type: application/json

{
  "id": "my_unique_id",
  "name": "나석주",
  "birthday": {
    "year": 1997,
    "month": 8, // 8월
    "day": 31
  },
  "phoneNumber": "01012341234", // 010-1234-1234
  "password": "my_password"
}

[Response: Success.200]
{
  "id": 1,
  "token": "some_token",
  "userId"?: "my_unique_id",
  "name"?: "나석주",
  "birthday"?: {
    "year": 1997,
    "month": 8, // 8월
    "day": 31
  },
  "encryptedPhoneNumber"?: "...",
  "phoneNumber"?: "01012341234", // 010-1234-1234
  "profileImage"?: {
    "id": 1,
    "url": "https://파일경로",
    "filename": "my-profile.png",
    "extension": ".png"
  },
  "createdDatetime": "2019-02-09T11:34:11.659Z", // ISO 포맷
  "anonymous": false
}

[Response: UserIdDuplicated.409]
{
  "code": "user.userIdDuplicated",
  "message": "이미 가입된 UserId 입니다."
}

[Response: UserPhoneNumberDuplicated.409]
{
  "code": "user.userPhoneNumberDuplicated",
  "message": ""
}
```

## Rooms
### GET /rooms
모든 방을 불러옵니다.

### GET /rooms/my-unread-rooms
나에게 온 내가 읽지 않은 방을 모두 불러옵니다.

### GET /rooms/:id
`id` 값에 해당하는 방 정보를 불러옵니다. 페이퍼를 받는자가 GET하면 `receiverRead` 값이 'true'로 업데이트 됩니다. 즉, 읽은 상태로 갱신됩니다.

```
[Request]
GET /rooms/3
Accept: application/json

[Response: 200.Success]
{
    "id": 1,
    "createdAt": "2019-02-22T14:00:37.256Z",
    "receiverRead": false,
    "dueDay": {
        "year": 2019,
        "month": 3,
        "day": 22
    },
    "papers": [ // Paper[]
        {
            "id": 1,
            "createdAt": "2019-02-22T14:02:17.903Z",
            "data": "123",
            "creator": {
                "id": 3,
                "userId": "userId2",
                "name": "테스트2",
                "phoneNumber": "01000000003",
                "birthday": {
                    "year": 1995,
                    "month": 8,
                    "day": 31
                },
                "createdAt": "2019-02-22T14:01:32.967Z",
                "anonymous": false
            }
        },
        {
            "id": 2,
            "createdAt": "2019-02-22T14:03:26.012Z",
            "data": "123",
            "creator": {
                "id": 3,
                "userId": "userId2",
                "name": "테스트2",
                "phoneNumber": "01000000003",
                "birthday": {
                    "year": 1995,
                    "month": 8,
                    "day": 31
                },
                "createdAt": "2019-02-22T14:01:32.967Z",
                "anonymous": false
            }
        },
        {
            "id": 3,
            "createdAt": "2019-02-22T14:04:35.082Z",
            "data": "123",
            "creator": {
                "id": 3,
                "userId": "userId2",
                "name": "테스트2",
                "phoneNumber": "01000000003",
                "birthday": {
                    "year": 1995,
                    "month": 8,
                    "day": 31
                },
                "createdAt": "2019-02-22T14:01:32.967Z",
                "anonymous": false
            }
        },
        {
            "id": 5,
            "createdAt": "2019-02-22T14:08:14.399Z",
            "data": "123",
            "creator": {
                "id": 3,
                "userId": "userId2",
                "name": "테스트2",
                "phoneNumber": "01000000003",
                "birthday": {
                    "year": 1995,
                    "month": 8,
                    "day": 31
                },
                "createdAt": "2019-02-22T14:01:32.967Z",
                "anonymous": false
            }
        }
    ],
    "creator": {
        "id": 1,
        "userId": "userId1",
        "name": "테스트1",
        "phoneNumber": "01000000001",
        "birthday": {
            "year": 1995,
            "month": 8,
            "day": 31
        },
        "createdAt": "2019-02-22T13:58:11.894Z",
        "anonymous": false
    },
    "receiver": {
        "id": 2,
        "userId": null,
        "name": null,
        "phoneNumber": null,
        "birthday": {
            "year": 1995,
            "month": 5,
            "day": 22
        },
        "createdAt": "2019-02-22T13:58:58.612Z",
        "anonymous": true
    }
}
```

### POST /rooms
방을 생성합니다.

```
[Request]
Content-Type: application/json

<서비스 가입자에게 생일 페이퍼를 보내는 경우>
{
    "receiverId": 3,
    "dueDay": { // 마감 기한
        "year": 2019,
        "month": 11,
        "day": 2
    }
}

<서비스 미가입자에게 생일 페이퍼를 보내는 경우>
{
    "anonymousReceiver": {
        "phoneNumber": "01012341234"
    },
    "dueDay": {
        "year": 2019,
        "month": 11,
        "day": 2
    }
}

[Response: 200.Success]
{
    "id": 2,
    "createdAt": "2019-02-22T14:00:37.256Z",
    "receiverRead": false,
    "dueDay": {
        "year": 2019,
        "month": 3,
        "day": 22
    },
    "papers": [],
    "creator": {
        "id": 1,
        "userId": "userId1",
        "name": "테스트1",
        "phoneNumber": "01000000001",
        "birthday": {
            "year": 1995,
            "month": 8,
            "day": 31
        },
        "createdAt": "2019-02-22T13:58:11.894Z",
        "anonymous": false
    },
    "receiver": {
        "id": 2,
        "userId": null,
        "name": null,
        "phoneNumber": null,
        "birthday": null,
        "createdAt": "2019-02-22T13:58:58.612Z",
        "anonymous": true
    }
}

[Response: 406 - 자기 자신한테 방을 만들 때]
{
    "code": "room.cannotCreateItself",
    "message": "자기자신을 대상으로 방을 만들 수 없습니다."
}

[Response: 404 - 페이퍼를 줄 대상자가 없을 때]
{
    "code": "room.receiverNotFound",
    "message": "방을 만들 대상자를 찾을 수 없습니다"
}

[Response: 406 - 입력값이 잘못되어 방을 만들 대상자가 유효하지 않을 때]
{
    "code": "room.invalidReceiver",
    "message": "방을 만들 대상자가 유효하지 않습니다."
}
```

### POST /rooms/:id/paper
방에 페이퍼를 작성합니다.

```
[Request]
POST /rooms/3/paper
Content-Type: application/json

{
    "data": "문자열로된 아무런 값이나 주시면 됩니다"
}

[Response: 200.Success]
Room 정보

[Respinse: 404.페이퍼 id 값 못찾겠음]
{
    "code": "room.notFound",
    "message": "방을 찾을 수 없습니다."
}

[Response: 403.페이퍼 받는 사람]
{
    "code": "room.receiverCannotSee",
    "message": "페이퍼를 받는 사람은 방에 들어갈 수 없습니다."
}
```


## Common
### POST /common/files
파일을 S3로 업로드 합니다.

```
[Request]
POST /common/files
Accept: application/json
Content-Type: multipart/form-data

/** 생략 **/

[Response: Success.200]
{
    "id": 1,
    "url": "https://스토리지경로/에서/파일/까지/경로",
    "filename": "image.png",
    "extension": ".png"
}

[Response: Fail.400]
{
    "code": "commonFile.cannotUpload",
    "message": "파일을 업로드할 수 없습니다."
}
```


### GET /common/files/:id
`id` 값에 해당하는 파일을 반환합니다.

```
[Request]
GET /common/files/32
Accept: application/json

[Response: Success.200]
{
    "id": 32,
    "url": "https://스토리지경로/에서/파일/까지/경로",
    "filename": "image.png",
    "extension": ".png"
}

[Response: NotFound.404]
{
    "code": "commonFile.fileNotFound",
    "message": "파일을 찾을 수 없습니다."
}
```
