# 🍁 메이플 사냥 수익표

메이플스토리 사냥 수익을 캘린더 형식으로 기록하고 주간/월간 결산을 확인하는 웹 앱.

## 기능

- 월간 캘린더에서 날짜 클릭 → 메소/조각 개수 입력
- 조각 개당 가격 설정 → `최종 금액 = 메소 + (조각 × 단가)` 자동 계산
- 주간 결산 / 월간 결산 자동 집계
- `localStorage` 기반 저장 (브라우저 닫아도 유지)
- 모바일 반응형

## 사용

`index.html`을 브라우저로 열면 끝.

## 배포 (Vercel)

```bash
npm i -g vercel
vercel
```

또는 [vercel.com/new](https://vercel.com/new)에서 GitHub 저장소 Import.

## 기술

- Vanilla HTML / CSS / JavaScript (의존성 없음)
- 단일 파일 SPA
