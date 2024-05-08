### 프로세스 흐름도
![스크린샷 2021-09-12 오후 4 39 05](https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/d18836fc-e596-4e87-a341-323351f194e3)


### AWS EC2 서버목록 ( 젠킨스 서버 , Spring 애플리케이션 서버)
<img width="479" alt="스크린샷 2024-05-07 오후 3 19 43" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/92bd6304-f513-4c94-9778-957409d21263">

### 젠킨스 EC2 서버 내 도커 사용(43.200.5.207:8080)

<img width="291" alt="스크린샷 2024-05-07 오후 3 17 54" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/8c0594f8-ae11-41e6-93fb-c4ef8e229f70">

### 젠킨스 대시보드
<img width="393" alt="스크린샷 2024-05-07 오후 3 21 35" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/aa18ac8b-c959-4042-b200-298c85925fea">


### Intellj에서 코드 수정 후 github Push

<img width="525" alt="스크린샷 2024-05-07 오후 3 10 59" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/b777c1d0-bbff-41a9-b68b-4b04042f31fa">

### Git Push Slack 알림(Jenkins의 Slack PlugIn 기능 사용)

<img width="405" alt="스크린샷 2024-05-07 오후 3 08 14" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/a05b9626-a6a4-4446-8cc8-2adeef8cbda3">

<img width="1105" alt="스크린샷 2024-05-07 오후 3 08 33" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/fb91559c-7dac-4e4c-a9b0-254315e1efcf">

### 젠킨스 파이프라인 실행 

<img width="339" alt="스크린샷 2024-05-07 오후 3 09 00" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/cae23554-75f2-4015-a5c8-72163af44385">

### Spring Application의 Gradle PlugIn을 이용하여 클린 -> 빌드 -> 테스트 진행
### Spring Application 내에 JUnit 단위 테스트가 작성되어 있음 테스트  실패 시 슬랙 알림 발송 
<img width="1089" alt="스크린샷 2024-05-07 오후 3 09 29" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/ded9599a-7707-4fb2-9e8f-a8716c932452">

### Dockerfile을 이용한 Docker Image build
#### Dockerfile code
![image](https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/336f6838-e3ff-48cb-a05f-353d23d113de)

#### Dockerfile code을 젠킨스에서 실행하여 작성된 Docker Image build Script
<img width="1062" alt="스크린샷 2024-05-07 오후 3 09 49" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/cdb764c9-570b-476f-ba59-a9e25ab2fd5f">

### Jenkins에서 Docker Image를 Docker Hub로 푸쉬

<img width="696" alt="스크린샷 2024-05-07 오후 3 15 55" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/eceeb238-a366-4136-9261-2ce6248f3cb9">

### Docker Hub Repository에 업로드 된 Docker Image
<img width="375" alt="스크린샷 2024-05-07 오후 3 57 55" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/ab3aa348-51c7-42bb-b9d4-ff2e98917cd8">

### Spring 애플리케이션 서버에서 Docker Hub로 부터 Docker Image를 Pull 받음
<img width="1072" alt="스크린샷 2024-05-07 오후 3 10 02" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/eb72e959-3f69-46b6-9ecb-153a5ac02268">

### SSH 프로토콜을 사용하여 젠킨스 서버에서 Spring 애플리케이션 서버로 docker-compose.yml 파일이 전달됨
<img width="960" alt="스크린샷 2024-05-07 오후 3 32 53" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/99c1818a-4ac4-4a21-952d-ff69c421d28d">

#### Spring 애플리케이션 서버에서 검색된 docker-compose.yml 파일
<img width="330" alt="스크린샷 2024-05-07 오후 3 23 15" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/08b3066e-8378-46fd-9e52-80f5c0021c97">

### 젠킨스에 의하여 docker-compose up 명령 실행됨
<img width="469" alt="스크린샷 2024-05-07 오후 3 24 49" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/319b9114-72b8-4975-9bda-8fed3adee158">

### 젠킨스 서버에서 빌드된 Spring 이미지와 docker hub에서 가져온 maria db 이미지를 docker-compose를 통해서 실행
![image](https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/5bda2e75-4caf-493f-b07b-32cbfbb0198a)

### docker-compose up한 결과 Spring 애플리케이션 서버에서 Spring,db 이미지가 조회됨
<img width="306" alt="스크린샷 2024-05-07 오후 3 25 35" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/69200841-519d-4f40-8fe7-44689b241a3b">

### 성공/실패 Slack 알림
<img width="1071" alt="스크린샷 2024-05-07 오후 3 10 44" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/205629a0-b1d4-4f13-a4f7-d5e49a79ce81">

### 성공

<img width="395" alt="스크린샷 2024-05-07 오후 3 10 17" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/a7b2fe33-d996-4bfd-880f-fafcc8a9f287">
<img width="1114" alt="스크린샷 2024-05-07 오후 3 10 24" src="https://github.com/beyond-sw-camp/be05-4th-3team-Our-POS/assets/155698895/f22f2f86-3180-4fed-aef6-8be1fdad15b9">
