
## Create : 댓글 작성하기 / Update : 댓글 수정하기

Request Body
```
{
  "content": "댓글 내용"
}
```

Response Body
```
{
  "postId": 35,
  "author": "주현",
  "profile": "temp-url: aws s3",
  "content": "댓글 내용",
  "timestamp": "방금 전"
}
```

## Delete : 댓글 삭제하기

Response Body
```
{
  "commentId": 13
}
```