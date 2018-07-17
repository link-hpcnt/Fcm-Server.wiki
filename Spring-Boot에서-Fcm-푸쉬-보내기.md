## Spring Boot에서 Fcm 푸쉬 보내기

### Firebase Console에서 프로젝트 등록

https://console.firebase.google.com/?hl=ko 프로젝트 추가를 통해 등록


### Push를 위한 준비

Fcm 서버를 통해 푸쉬를 보내기 위해선 다음과 같은 프로퍼티들을 필요로 한다.

* Server key(Api key)
* Sender id
* Token

그중 server key와 sender id는 `프로젝트 설정`으로 들어가 `클라우드 메시징` 탭을 확인하면 볼 수 있다.

![](https://files.readme.io/ba85d55-fcm2.jpeg)

Token이 필요한 이유
> On initial startup of your app, the FCM SDK generates a registration token for the client app instance. If you want to target single devices or create device groups, you'll need to access this token.

즉 토큰은 각각의 기기에 접근하기 위한 유통기한이 있는 허락표시다.


### HTTP v1 API로 이전하면서 새로워진것

Fcm이 기존 http api에서 http vi api로 넘어오면서 바뀐 부분이 있다.


* 엔드 포인트 URL 업데이트 (경로에 v1 추가)

`POST https://fcm.googleapis.com/v1/projects/myproject-b5ae1/messages:send`


* 전송 Authorization 형식 변화

`Authorization: Bearer <valid Oauth 2.0 token>`

원래는 key로 매칭되던게 Bearer로 바뀌고 유효한 토큰을 넣어주면 된다.


* Payload 형식 개선

중복 코드를 제거하여 플랫폼별 타켓팅이 더 쉽게 가능하게 개선되었다.

`{
  "message": {
    "topic": "news",
    "notification": {
      "title": "Breaking News",
      "body": "New news story available."
    },
    "data": {
      "story_id": "story_12345"
    }
    "android": {
      "notification": {
        "click_action": "TOP_STORY_ACTIVITY"
      }
    },
    "aps": {
      "category": "NEW_MESSAGE_CATEGORY"
    }
  }
}`