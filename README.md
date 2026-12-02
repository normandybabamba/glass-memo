# Glass Memo

구글 캘린더 일 단위 일정 + GitHub 동기화 메모 PWA (iOS 리퀴드 글래스 UI)

## 구성
- 오늘: 주간 스트립, 시간대별 일정(드래그 이동·하단 핸들로 길이 조절·빈 칸 탭 추가), 이 날의 메모(Daily 폴더 자동 저장)
- 메모: 폴더별 저장, 검색, 폴더 생성·이름 변경·삭제(선택된 폴더 칩 다시 탭)
- 일기: 비밀번호 잠금, 작성 시각·작성 위치(주소) 자동 기록, 내용은 AES-256 암호화 후 저장(`notes/_diary/`)
  - 비밀번호 분실 시 복구 불가 / 탭 이동·앱 백그라운드 전환 시 자동 잠금
- 동기화: 메모 = GitHub 비공개 저장소의 Markdown 파일 / 일정 = Google Calendar API
- 모바일: 홈 화면 추가 시 앱처럼 실행, 오프라인 작성 후 온라인 시 자동 업로드

## 1. 앱 배포 (GitHub Pages)
1. 공개 저장소 `glass-memo` 생성 후 이 폴더 파일 전체 업로드
2. Settings → Pages → Source: Deploy from a branch → `main` / `(root)` 저장
3. 접속 주소: `https://<계정>.github.io/glass-memo/`

## 2. 메모 저장소
1. **비공개** 저장소 `my-notes` 생성 (Add a README 체크)
2. Settings(개인) → Developer settings → Personal access tokens → Fine-grained tokens → Generate
   - Repository access: Only select repositories → `my-notes`
   - Permissions → Contents: Read and write
3. 앱 설정 탭: 계정 / 저장소 `my-notes` / 브랜치 `main` / 폴더 `notes` / 토큰 입력 → 저장 후 동기화

## 3. 구글 캘린더
1. console.cloud.google.com → 새 프로젝트
2. API 및 서비스 → 라이브러리 → Google Calendar API 사용 설정
3. OAuth 동의 화면 → 외부 → 앱 이름 입력 → 테스트 사용자에 본인 Gmail 추가
4. 사용자 인증 정보 → OAuth 클라이언트 ID → 웹 애플리케이션
   - 승인된 JavaScript 원본: `https://<계정>.github.io`
5. 발급된 Client ID를 앱 설정 탭에 입력 → 구글 로그인
- 액세스 토큰 유효시간 1시간 → 만료 시 '다시 연결' 1회 탭

## 4. 휴대폰 연동
- PC 설정 탭 → 설정 코드 복사 → 휴대폰으로 전달 → 휴대폰 앱 설정 탭 → 설정 코드 붙여넣기
- iPhone: Safari → 공유 → 홈 화면에 추가 / Android: Chrome → 홈 화면에 추가

## 보안
- 토큰은 각 기기 브라우저(localStorage)에만 저장, 앱 저장소에는 포함되지 않음
- 토큰 권한은 메모 저장소 1개 Contents로 한정
