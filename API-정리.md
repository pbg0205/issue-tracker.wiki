- [Postman 요청 API](https://documenter.getpostman.com/view/14876530/TzeWHTg6)
- 모든 요청에 Authorization: Bearer {jwt} 헤더 포함해야 합니다.
- AWS 배포 서버 요청 시, http://13.125.197.4 요청 보내주시면 됩니다!

## 인덱스

### User 기능
- [User 조회](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#user-%EC%A1%B0%ED%9A%8C)
<br>

### Label 기능
- [Label 조회](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#label-%EC%A1%B0%ED%9A%8C)
- [Label 추가](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#label-%EC%B6%94%EA%B0%80)
- [Label 수정](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#label-%EC%88%98%EC%A0%95)
- [Label 삭제](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#label-%EC%82%AD%EC%A0%9C)
<br>

### Milestone 기능
- [Milestone 조회](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#milestone-%EC%A1%B0%ED%9A%8C)
- [Milestone 추가](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#milestone-%EC%B6%94%EA%B0%80)
- [Milestone 수정](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#milestone-%EC%88%98%EC%A0%95)
- [Milestone 삭제](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#milestone-%EC%82%AD%EC%A0%9C)
<br>

### Issue 기능
- [Issue 추가](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#issue-%EC%B6%94%EA%B0%80)
- [Issue 조회](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#issue-%EC%A1%B0%ED%9A%8C)
- [Issue 수정](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#issue-%EC%88%98%EC%A0%95)
- [Issue에 Label 추가](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#issue%EC%97%90-label-%EC%B6%94%EA%B0%80)
- [Issue에 Label 삭제](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#issue%EC%97%90-label-%EC%A0%9C%EA%B1%B0)
- [Issue에 Assignee 추가](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#issue%EC%97%90-milestone-%EC%B6%94%EA%B0%80)
- [Issue에 Assignee 제거](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#issue%EC%97%90-assignee-%EC%A0%9C%EA%B1%B0)
- [Issue에 Milestone 추가](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#issue%EC%97%90-milestone-%EC%B6%94%EA%B0%80)
- [Issue에 Milestone 제거](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#issue%EC%97%90-milestone-%EC%A0%9C%EA%B1%B0)
- [Issue Filter 기능]()
<br>

### Comment 기능
- [Comment 추가](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#comment-%EC%B6%94%EA%B0%80)
- [Comment 수정](https://github.com/pbg0205/issue-tracker/wiki/API-%EC%A0%95%EB%A6%AC#comment-%EC%88%98%EC%A0%95)
<br>

## 로그인
FE에서 깃허브 로그인 시에 클라이언트에서 보여줄 주소

`https://github.com/login/oauth/authorize?client_id=c39689919134be7915cf&redirect_uri=http://localhost:3000/login`

code를 받아서 서버로 보내주실 주소

`GET /api/login/github/web?code=`

iOS에서 깃허브 로그인 시  주소

`https://github.com/login/oauth/authorize?client_id=8592b1a7529d99516dd5&redirect_uri=issue-tracker://login`

code를 받아서 서버로 보내주실 주소 

`GET /api/login/github/ios?code=`

## User 조회

`GET /api/users`

Response
```json
{
    "users": [
        {
            "id": "e33d0533-db20-4e46-b0d0-61cb2217c09e",
            "nickName": "K",
            "imageUrl": "https://avatars.githubusercontent.com/u/75236235?v=4",
            "githubId": "PizzaCola-K",
            "appleId": null
        }
    ]
}
```

## Label 조회

`GET /api/labels`

Response
```json
{
    "labels": [
        {
            "id": "4b1b887f-c16f-4eca-8694-0986802907db",
            "name": "feature",
            "description": "새 기능",
            "colors": {
                "backgroundColor": "#000000",
                "textColor": "#FFFFFF"
            }
        },
        {
            "id": "5dd4f7b3-9ef5-490d-8f27-50bee346f6f8",
            "name": "documentation",
            "description": "문서 작성",
            "colors": {
                "backgroundColor": "#FF0000",
                "textColor": "#FFFFFF"
            }
        }
    ]
}

```

## Label 추가

`POST /api/labels`

Request Body
```json
{
    "name": "feature",
    "description": "새 기능",
    "colors" : {
        "backgroundColor" : "#000000",
        "textColor" : "#FFFFFF"
    }
}
```

Response Body
```json
{
    "label": {
        "id": "6e828faa-cc91-4892-bbb6-879feeb3aa10",
        "name": "feature",
        "description": "새 기능",
        "colors": {
            "backgroundColor": "#000000",
            "textColor": "#FFFFFF"
        }
    }
}
```

## Label 수정

`PUT /api/labels/:labelId`

ex) 

PUT /api/labels/6e828faa-cc91-4892-bbb6-879feeb3aa10

Request Body
```json
{
    "name": "feature",
    "description": "새로운 기능",
    "colors" : {
        "backgroundColor" : "#000000",
        "textColor" : "#FFFFFF"
    }
}
```
Response Body
```json
{
    "label": {
        "id": "6e828faa-cc91-4892-bbb6-879feeb3aa10",
        "name": "feature",
        "description": "새로운 기능",
        "colors": {
            "backgroundColor": "#000000",
            "textColor": "#EEEEEE"
        }
    }
}

```

## Label 삭제

DELETE /api/labels/:labelId

ex) DELETE /api/labels/6e828faa-cc91-4892-bbb6-879feeb3aa10

Response : 204 No Content

## Milestone 조회

`GET /api/milestones`

```json
{
    "milestones": [
        {
            "id": "fc6dea95-36b7-44f7-bec6-75f2978a72d0",
            "title": "[BE] 마일스톤 기능",
            "description": "마일스톤은 추가/조회/수정/삭제할 수 있다.",
            "dueDate": "2021-06-10"
        },
        {
            "id": "80a01ae0-412d-46b0-8a1b-394c6c4f483d",
            "title": "[BE] 라벨 기능",
            "description": "라벨은 추가/조회/수정/삭제할 수 있다.",
            "dueDate": "2021-06-11"
        }
    ]
}
```

## Milestone 추가

`POST /api/milestones`

Request Body
```json
{
    "title" : "[BE] 마일스톤 기능",
    "description" : "마일스톤은 추가/조회/수정/삭제할 수 있다.",
    "dueDate" : "2021-06-10"
}
```

Response Body
```json
{
    "milestone" : {
        "id": "fc6dea95-36b7-44f7-bec6-75f2978a72d0",
        "title": "[BE] 마일스톤 기능",
        "description": "마일스톤은 추가/조회/수정/삭제할 수 있다.",
        "dueDate": "2021-06-10"
    }
}
```

## Milestone 수정

`PUT /api/milestones/:milestoneId`

ex)

`PUT /api/milestones/fc6dea95-36b7-44f7-bec6-75f2978a72d0`

Request Body
```json
{
    "title" : "[BE] 마일스톤 기능",
    "description" : "마일스톤을 추가 수정 삭제 전체조회할 수 있다.",
    "dueDate" : "2021-06-11"
}
```

Response Body
```json
{
    "milestone": {
        "id": "fc6dea95-36b7-44f7-bec6-75f2978a72d0",
        "title": "[BE] 마일스톤 기능",
        "description": "마일스톤을 추가 수정 삭제 전체조회할 수 있다.",
        "dueDate": "2021-06-11"
    }
}
```

## Milestone 삭제

`DELETE /api/milestones/:milestoneId`

ex) `DELETE /api/milestones/fc6dea95-36b7-44f7-bec6-75f2978a72d0`

Response : 204 No Content

## Issue 추가

`POST /api/issues`

Request body
```json
{
    "title" : "[BE] Issue 등록",
    "comment" : "코멘트",
    "assigneeIds" : ["e33d0533-db20-4e46-b0d0-61cb2217c09e"],
    "labelIds" : ["6f5a0331-2d8c-40b8-a869-bd777858d631"],
    "milestoneId" : "dd3a87c5-b290-4794-9914-29df1f58533d"
}

```

Response Body
```json
{
    "issue": {
        "id": 3,
        "author": {
            "id": "e33d0533-db20-4e46-b0d0-61cb2217c09e",
            "nickName": "K",
            "imageUrl": "https://avatars.githubusercontent.com/u/75236235?v=4",
            "githubId": "PizzaCola-K",
            "appleId": null
        },
        "title": "[BE] Issue 등록",
        "createdAt": "2021-06-16T14:21:34.5047137",
        "labels": [
            {
                "id": "6f5a0331-2d8c-40b8-a869-bd777858d631",
                "name": "documentation",
                "description": "문서화",
                "colors": {
                    "backgroundColor": "#000000",
                    "textColor": "#FFFFFF"
                }
            }
        ],
        "assignees": [
            {
                "id": "e33d0533-db20-4e46-b0d0-61cb2217c09e",
                "nickName": "K",
                "imageUrl": "https://avatars.githubusercontent.com/u/75236235?v=4",
                "githubId": "PizzaCola-K",
                "appleId": null
            }
        ],
        "milestone": {
            "id": "dd3a87c5-b290-4794-9914-29df1f58533d",
            "title": "제목",
            "description": "상세 내용",
            "dueDate": "2021-06-10"
        },
        "comments": [
            {
                "id": "7ed0f3bb-b139-472e-afe9-a3c3c5b6914d",
                "issueId": 3,
                "author": {
                    "id": "e33d0533-db20-4e46-b0d0-61cb2217c09e",
                    "nickName": "K",
                    "imageUrl": "https://avatars.githubusercontent.com/u/75236235?v=4",
                    "githubId": "PizzaCola-K",
                    "appleId": null
                },
                "createdAt": "2021-06-16T14:21:34.5207118",
                "content": "코멘트"
            }
        ],
        "open": true
    }
}
```

## Issue 조회

`GET /api/issues`

Request Parameter
```
author : user.id (UUID),
assignee : user.id (UUID),
label : label.name (String) (contain 조건),
milestone : milestone.title(String) (contain 조건),
open : issue.open (boolean),
commentAuthor : user.id (UUID)
```
ex)

`GET /api/issues?open=true&commentAuthor=87c64e16-0edc-4e22-8606-ce8dc848a40a&assignee=87c64e16-0edc-4e22-8606-ce8dc848a40a&label=라벨&milestone=마일스톤`

Response Body
```json
{
  "issues" : [{}, {}]
}
```

`GET /api/issues/:issueId`

Response Body
```json
{
  "issue" : {
  ...
}
}
```

## Issue 수정

타이틀을 수정할 때나, open / close 상태를 수정할 때 사용합니다.

`PUT /api/issues/:issueId`

Request Body
```json
{
  "title": "제목",
  "open" : true | false
}
```

Response Body
```json
{
  "issue": {
  }
}
```

## Issue에 Label 추가

`POST /api/issues/:issueId/labels`

Request Body
```json
{
  "labelId" : "uuid"
}

```

Response Body

204 NO CONTENT

## Issue에 Label 제거

`DELETE /api/issues/:issueId/labels/:labelId`

Response Body

204 NO CONTENT

## Issue에 Assignee 추가

`POST /api/issues/:issueId/assignees`

Request Body
```json
{
  "assigneeId" : "uuid"
}

```

Response Body
204 NO CONTENT

## Issue에 Assignee 제거

`DELETE /api/issues/:issueId/assignees/:assigneeId`

Response Body

204 NO CONTENT

## Issue에 Milestone 추가

`POST /api/issues/:issueId/milestone`

```json
{
  "milestoneId": "uuid"
}
```
Response Body

204 NO CONTENT

## Issue에 Milestone 제거

`DELETE /api/issues/:issueId/milestone`

Response Body
204 NO CONTENT

## Issue Filter 기능
`GET /api/issues/`

Request Body

```json
   {
    "author" : UUID
    "assignee" : UUID
    "label" : String
    "milestone" : String
    "open" : Boolean
    "commentAuthor" : UUID
   }
```



Response Body

```json
{
  "id" : "uuid",
  "issueId" : 1,
  "author" : User,
  "createdAt" : 시간,
  "content" : "내용"
}

```

## Comment 추가

`POST /api/comments`

Request Body
```json
{
  "content" : "내용",
  "issueId" : 1
}

```

Response Body
```json
{
  "id" : "uuid",
  "issueId" : 1,
  "author" : User,
  "createdAt" : 시간,
  "content" : "내용"
}

```

## Comment 수정
`PUT /api/comments/id`

Request Body
```json
{
    "content" : "수정사항1",
    "issueId" : 1
}
```

Response Body
```json
{
  "id" : "uuid",
  "issueId" : 1,
  "author" : User,
  "createdAt" : 시간,
  "content" : "수정사항1"
}

```

## 이미지 업로드

`POST /api/images`

Content-Type : multipart/form-data

name : image

response body
{
  "image": {
    "url" : "url"
  }
}