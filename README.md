# 자린굴비 GitHub Pages 배포 파일

## 배포 방법
1. GitHub에서 사용할 저장소(repository)를 엽니다.
2. `Add file` → `Upload files`를 선택합니다.
3. 압축을 푼 폴더 안의 `index.html`과 이 `README.md`를 저장소 최상위(root)에 업로드합니다.
4. `Commit changes`를 누릅니다.
5. 저장소의 `Settings` → `Pages`로 이동합니다.
6. `Deploy from a branch`를 선택하고 Branch는 `main`, Folder는 `/ (root)`로 설정한 뒤 Save를 누릅니다.
7. 잠시 후 표시되는 GitHub Pages 주소로 접속합니다.

## 포함된 기능
- 예산·사용 금액·남은 기간·예정 지출 입력
- 오늘의 소비 한도 계산
- 상품별 구매 전 판단(예산 영향 및 필요성 기준)
- 보관함에 보류 상품 저장
- 장보기 리스트 추가·체크·삭제
- 소비 기록 및 구매 리포트
- 브라우저 localStorage 저장

## 중요 사항
- 이 버전은 GitHub Pages에서 바로 열리는 단일 HTML 프로토타입입니다.
- 데이터는 현재 브라우저에만 저장됩니다. 로그인, 서버 DB, 여러 기기 동기화는 없습니다.
- 실시간 지역 매장 가격·할인 API는 연결되어 있지 않습니다.
- 구매 판단은 입력한 예산과 필요성에 따른 참고용 규칙이며 금융 조언이나 자동 결제 기능이 아닙니다.
