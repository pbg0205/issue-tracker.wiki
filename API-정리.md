모든 요청에 Authorization: Bearer {jwt} 헤더 포함해야 합니다. (아직 구현 x)

## User 조회

`GET /api/users`

Response
```json
{
    "users": [
        {
            "id": "853ee3ba-cbed-4f44-a586-2b25f1ebaee8",
            "nickName": "Dami Kim",
            "imageUrl": "https://avatars.githubusercontent.com/u/56783350?v=4"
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