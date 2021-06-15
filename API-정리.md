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