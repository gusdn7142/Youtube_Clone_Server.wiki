```bash
📂 src
 └── 📂 main         
      ├── 📂 java          			
      |    └── 📂 com.example.demo           		
      |         ├── 📂 config
      |         |    ├── 📂 secret  
      |         |    |    └── 📄 Secret.java   #jwt 키, 패스워드 암호화키 저장 
      |         |    ├── 📄 BaseException.java                       
      |         |    ├── 📄 BaseResponse.java  
      |         |    ├── 📄 BaseResponseStatus.java  
      |         |    └── 📄 Constant.java  
      |         ├── 📂 src
      |         |    ├── 📂 channel
      |         |    |    ├── 📂 model   #DTO 클래스
      |         |    |    |    ├── Channel.java
      |         |    |    |    ├── GetChannelRes.java
      |         |    |    |    ├── GetMyVideo.java
      |         |    |    |    ├── PatchChannelReq.java
      |         |    |    |    ├── PostChannelReq.java
      |         |    |    |    └── PostChannelRes.java
      |         |    |    ├── 📄 ChannelController.java   #채널 도메인 컨트롤러 계층
      |         |    |    ├── 📄 ChannelDao.java          #채널 키워드 데이터 관리 계층
      |         |    |    ├── 📄 ChannelProvider.java     #채널 키워드 프로바이더 계층
      |         |    |    └── 📄 ChannelService.java      #채널 키워드 서비스 계층
      |         |    ├── 📂 user (생략)
      |         |    |    ├── 📂 model   #DTO 클래스
      |         |    |    |    ├── GetUserChannelRes.java
      |         |    |    |    ├── GetUserRes.java
      |         |    |    |    ├── KakaoUserProfile.java
      |         |    |    |    ├── PatchUserReq.java
      |         |    |    |    ├── PostKakaoLoginReq.java
      |         |    |    |    ├── PostKakaoUserReq.java
      |         |    |    |    ├── PostLoginReq.java
      |         |    |    |    ├── PostUserReq.java
      |         |    |    |    ├── User.java
      |         |    |    |    └── UserJwt.java
      |         |    |    ├── 📄 UserController.java   #사용자 도메인 컨트롤러 계층
      |         |    |    ├── 📄 UserDao.java          #사용자 도메인 데이터 관리 계층
      |         |    |    ├── 📄 UserProvider.java     #사용자 도메인 프로바이더 계층
      |         |    |    └── 📄 UserService.java      #사용자 도메인 서비스 계층
      |         |    ├── 📂 video           #(생략) 동영상 도메인
      |         |    └── 📂 youtube_premium #(생략) 유튜브 프리미엄
      |         ├── 📂 utils   
      |         |    ├── 📄 AES128.java            #AES 암호화/복호화 관련 클래스
      |         |    ├── 📄 JwtService.java        #jwt 토큰 발급 & 토큰 만료 확인
      |         |    └── 📄 ValidationRegex.java   #정규표현식 메서드 관리
      └── 📂 resources
           └── 📄 applicaiton.yml
📄 .gitignore    
📄 build.gradle                                                                  
📄 README.md
```



