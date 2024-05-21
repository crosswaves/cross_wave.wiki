## 빌드 및 설치
- Flutter version 3.19.6

## 앱 개요
- 프리토킹
- 쉬운사용
- 초보자를 위한 번역 기능
- 다양한 주제

## 시장 분석
- 케이크
- 플랭
- Speak

## 개발 주요 정보 (WBS)
![image](https://github.com/crosswaves/cross_wave/assets/129301549/d52cebba-2e76-4e3f-bed7-b184c5181838)

### 시스템 아키텍처
![image](https://github.com/crosswaves/cross_wave/assets/129301549/020b9e9f-04ea-4633-85cd-69d1bca05a10)

### 사용기술
- 주요 라이브러리
>
Flutter_riverpod
Firebase_core
Firebase_auth
Cloud_firestore
Envied
Speech_to_text
Flutter_tts
Dart_openai
Shared_perferences

### 폴더 구조
![image](https://github.com/crosswaves/cross_wave/assets/129301549/ad13c460-ffb1-4c58-8822-ce0465eeceaa)

### 코드(OpenAI)
```
OpenAiChatCompletionModel ChatCompletion = await OpenAi.instance.chat.create()
오픈 AI의 API 연동을 위한 코드입니다.

```

### STT
```
void iniSpeech() async {
  _speechEnabled = await _speechToText.initialize()
}
사용자의 음성을 텍스트로 전달하기 위한 STT 코드입니다.
프리토킹 화면에서 음성 인식을 위한 버튼을 누르면 지금 보시는 메서드가 호출되며
로케일 코드를 통해 영어만 전달이 되도록 설정하였습니다.
```

### TTS
```
Future<void> initTTS() async {}
사용자의 음성을 텍스트로 전달하기 위한 STT 코드입니다.
프리토킹 화면에서 음성 인식을 위한 버튼을 누르면 지금 보시는 메서드가 호출되며
로케일 코드를 통해 영어만 전달이 되도록 설정하였습니다.

```

### FireStore
```
final FirebaseFirestore _firestore = FirebaseFirestore.instance;
사용자의 정보와 대화 내역 저장을 파이어베이스에 저장하기 위한 코드이며 
이 인스턴스를 사용하여 Firestore 데이터베이스에 접근해 CRUD(읽기, 쓰기, 업데이트, 삭제)의 작업을 수행 할 수 있습니다.

```

### Firebase Auth
```
final FirebaseAuth _auth = FirebaseAuth.instance;
FirebaseAuth는 Firebase의 인증 서비스 입니다. 이 서비스를 통해 사용자는 이메일/비밀번호/전화번호 등의 계정을 사용하여 인증할 수 있습니다, 만 저희는 사용자 안전을 위해 구글 로그인 메서드만 구현하였습니다.
```

### Google Login
```
final GoogleSignInAuthentication googleAuth = awit googleUser.authentication;
GoogleUser는 google에 로그인한 사용자를 나타내는 GoogleSignInAccount의 객체 이고
Authentication은 사용자의 인증 정보를 가져오는 비동기 메서드 입니다.

```

### 트러블 슈팅(Firebase)
- 파이어베이스: 구글 로그인 메서드 실행 불가 에러
   - 공식 문서 / 해외 사이트 조사
   - SHA-1 지문 인증문제 확인
   - SHA-1 지문 인증 학습
   - 테스트 및 반영 성공

### 트러블 슈팅(Git)
- Git emrge 충돌
   - 공식 문서 / 해외 사이트 조사
   - Compare with Local 기능 확인
   - Compare with Local 기능 학습
   - 테스트 및 반영 성공

### 트러블 슈팅(AI 튜닝)
- AI의 기계적 느낌의 응답(부자연스러운 대화)
   - 공식 문서 / 해외 사이트 조사
   - 답변 생성 관련 메서드 수정
   - 테스트 및 반영 결과 : 보다 사람과 비슷한 답변 획득

---
## [파일별 코드 설명](https://github.com/crosswaves/cross_wave/wiki/%ED%8C%8C%EC%9D%BC%EB%B3%84-%EC%BD%94%EB%93%9C-%EC%84%A4%EB%AA%85)

