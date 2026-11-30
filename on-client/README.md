# 내 보안 Agent 시작 틀 0.2.21

이 보안 Agent는 회사 직원이 자기 로그인 상태, 업무 앱 접속 결과, 최근 접속 기록과 보안 경보를 보는 보안 앱입니다. 13단계부터 22단계까지 이 프로젝트 하나로 화면을 채워 가며 완성합니다. 처음이라면 docs/GETTING_STARTED_STUDENT.md부터 읽습니다. 무엇을 왜 만드는지와 단계별 순서가 그 문서에 있습니다.

이 시작 틀을 받은 것만으로 단계를 통과하지 않습니다. 단계마다 docs/STUDENT_PROMPTS.md의 안내를 수업용 AI에 붙여 넣어 student/extension.mjs를 고치고, 화면에서 확인하고, 커밋한 뒤 ALEPH에 제출합니다. 제출하면 서버가 그 커밋의 코드를 받아 AI가 단계 과제 기준으로 읽고 판정합니다. 코드를 실행해서 판정하지 않습니다.

## 켜기

검수 환경은 Node.js 24.19.0이며 외부 npm 의존성이 없습니다. 이 폴더의 PowerShell에서 아래를 실행하고 PC 브라우저로 http://127.0.0.1:5189 를 엽니다. 자세한 켜기·끄기·다시 켜기는 docs/STUDENT_LAUNCH_GUIDE.md에 있습니다.

    powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\start-alekov.ps1

npm start도 같은 서버를 켭니다. 기본 실행은 실제 회사 시스템(기존 엔진)에 연결되지 않은 상태입니다. npm run demo는 예제 자료로 화면을 보여 줄 뿐이며 실제 연결이나 성취가 아닙니다. npm run check는 student/extension.mjs의 문법만 확인합니다.

## 지킬 것

- 기존 1~3차 프로젝트와 학생 파일은 지우거나 덮어쓰지 않습니다. 새 폴더에서 시작하거나, 이미 하던 프로젝트를 이어 씁니다.
- AI 열쇠·비밀번호·토큰을 코드, 커밋, 캡처, 도움정보에 넣지 않습니다. 주소나 열쇠를 직접 입력하는 칸도 만들지 않습니다.
- .env.example에는 비밀 없는 설정만 있습니다.

## 더 읽을 곳

- 단계별 안내와 AI에 붙여 넣을 문장: docs/STUDENT_PROMPTS.md
- 단계별 확인 항목: docs/CURRICULUM.json, docs/IMPLEMENTATION_CONTRACT.md
- 오류 코드별 해결: docs/CONNECTION_TROUBLESHOOT.md
- 시작 틀 업데이트(내 파일 보존): docs/STARTER_UPDATE.md
- 실제 회사 시스템(SDP)·앱 안 AI 연결은 담당자가 따로 안내할 때만 씁니다: docs/SDP_HOST_CONNECTION.md, docs/AI_SETUP_GUIDE.md. 이 연결은 앱을 처음 켜고 13~16단계 화면을 만들거나 공식 AI 코드 판정을 받기 위한 전제 조건은 아닙니다. 다만 17단계 이후의 실제 연결과 새 환경 재현은 해당 단계의 기준에 따라 따로 확인합니다.


## 7일차 완성본 실행

Windows의 일반 PowerShell에서 저장소의 `on-client` 폴더를 엽니다. Node.js 24.x(재현 확인 24.20.0)가 필요하며 npm 패키지 설치는 필요 없습니다.

1. 아래 명령으로 실행합니다. 이 PowerShell 창은 브라우저를 사용하는 동안 열어 둡니다.

   ```powershell
   node --version
   node .\src\server.mjs
   ```

2. Edge에서 터미널에 표시된 주소(기본 `http://127.0.0.1:5189/`)를 엽니다.
3. **보호 현황 → 학생 상태·알림 표시 → 내 PC 실측 관제**에서 **내 PC 실측 조회**를 누릅니다. CPU·메모리·디스크, 네트워크·방화벽·Windows 기록과 측정 시각을 확인합니다.
4. **다시 조회**를 눌러 측정 이력 두 줄을 비교합니다. **SDP 미연결**은 회사 서버의 연결 상태이고, PC 값은 현재 PC에서 조회합니다.
5. 종료할 때 실행 창에서 Ctrl+C를 누릅니다. 이후 브라우저에서 다시 조회하려면 먼저 서버를 다시 켭니다.

포트가 사용 중이면 새 PowerShell에서 `$env:ON_PORT = '5196'`을 실행한 뒤 같은 서버 명령을 실행하고, 터미널에 나온 새 주소를 엽니다. 선택한 포트가 사용 중이면 다른 빈 포트를 고릅니다. 화면과 실행으로 확인한 범위는 [7일차 시연 기록](docs/KESHEV_DAY7.md)에 있습니다.
