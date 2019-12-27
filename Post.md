
## Create : 글 작성하기

Request Body
```
{
  "content": "친구 태그걸어서 테스트 중~~~",
  "files": [
    {
    "original": "temp-url: aws s3",
    "thumbnail": "temp-url: aws s3"
     }
  ],
  "showLevel": "followers",
  "tags": [
    {
    "thumbnail": "temp-url: aws s3",
    "username": "hereforuserId",
    "nickname": "정다은",
    "comment": "comment content"
  }
  ]
}
```

Response Body
```
{
  "imageNum": 0,
  "postId": 38
}
```

## Delete : 글 삭제하기

Response Body
```
{
  "imageNum": 2,
  "commentNum": 2,
  "postId": 33
}
```

## Update : 글 수정하기

Response Body
```
{
  "postId": 38
}
```

## Read 

Response Body
```
{
  "postId": 17,
  "author": "주현",
  "profile": "temp-url: aws s3",
  "content": "이거는 퍼블릭글 2222222 ",
  "showLevel": "public",
  "timestamp": "2019.12.04",
  "totalTag": 1,
  "totalComment": 2,
  "totalLike": 0,
  "profile": {
    "name": "주현",
    "profile": "https://repotimeline.s3.ap-northeast-2.amazonaws.com/userImage/wngus"
  },
  "files": [
    {
      "original": "temp-url: aws s3",
      "thumbnail": "temp-url: aws s3"
    },
    {
      "original": "temp-url: aws s3",
      "thumbnail": "temp-url: aws s3"
    },
    {
      "original": "temp-url: aws s3",
      "thumbnail": "temp-url: aws s3"
    },
    {
      "original": "temp-url: aws s3",
      "thumbnail": "temp-url: aws s3"
    }
  ]
  "tags": [
    {
      "thumbnail": "temp-url: aws s3",
      "username": "hereforuserId",
      "nickname": "정다은",
      "comment": "comment content"
    }
  ]
}
```

:heavy_check_mark: HTTP Method, api, url 관련 세부 문서는 swagger에서 관리합니다.