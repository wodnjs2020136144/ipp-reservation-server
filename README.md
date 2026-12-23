# CNSE Works 예약 서버

과학관의 흩어진 체험 예약 페이지를 10분마다 모아 앱에 전달합니다. 말로 물으면 예약을 찾아 답하는 AI 비서도 있습니다.

충청남도교육청 과학교육원 장기현장실습 · 혼자 기획, 개발, 운영 · 2025.07 – 2026.01 · [포트폴리오에서 보기](https://hwangjaewon.vercel.app/work/cnse-works/) · [앱 저장소](https://github.com/wodnjs2020136144/ipp-reservation-app)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/architecture-dark.png">
  <img src="docs/architecture.png" alt="예약 페이지를 10분마다 모아 SQLite에 담고, 앱과 AI 비서가 같은 데이터를 읽는 구조">
</picture>

## 설계

- **앱은 서버만 읽습니다.** 예약 페이지의 구조가 바뀌어도 서버의 수집 코드만 고치면 됩니다.
- **수집은 겹치지 않습니다.** 실행 중이면 잠그고, 실패하면 웹훅으로 알립니다.
- **AI 비서도 같은 조회 코드를 씁니다.** 요청은 분당 10회로 제한합니다.

## 실행

Node.js 22가 필요합니다.

```bash
npm ci
cp .env.example .env   # 비워 두면 AI 비서가 데모 답변을 합니다
npm start              # http://localhost:4000
```

Docker로도 실행할 수 있습니다.

```bash
docker build -t ipp-server .
docker run -p 4000:4000 ipp-server
```

환경 변수는 [`.env.example`](.env.example), API는 <http://localhost:4000/api-docs>에서 볼 수 있습니다.

## 한계

- 서버가 다시 켜지면 담아 둔 기록이 비워집니다. 켜질 때 오늘 예약을 다시 모으지만 전날 기록은 남지 않습니다.
- 자동 시험이 없습니다.
