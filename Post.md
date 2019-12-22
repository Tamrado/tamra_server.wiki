
## Create : 글 작성하기

Request Body
```
{
  "content": "글 작성하기",
  "files": [], // 이미지 있을 경우 삽입
  "showLevel": "public"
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
  "profile": "https://repotimeline.s3.ap-northeast-2.amazonaws.com/userImage/wngus",
  "content": "이거는 퍼블릭글 2222222 ",
  "showLevel": "public",
  "timestamp": "2019.12.04",
  "totalComment": 2,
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
}
```

:heavy_check_mark: HTTP Method, api, url 관련 세부 문서는 swagger에서 관리합니다.