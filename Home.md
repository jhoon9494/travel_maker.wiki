## <a href="https://github.com/jhoon9494/travel_maker/wiki/%EA%B5%AC%ED%98%84-%EA%B8%B0%EB%8A%A5">💻 구현기능</a>
- 페이지 무한스크롤링
- 이미지 lazyLoad
- 이미지 업로드 전 최적화 작업
- 반응형 웹페이지

<br />

## <a href="https://github.com/jhoon9494/travel_maker/wiki/Refactoring">🛠️ Refactoring</a>
### 리팩토링 목적
- 기존에 작성된 코드는 여러 관심사가 한 컴포넌트에 집중되어 있고, 추상화가 적절히 이루어지지 않아 코드 가독성이 좋지 않았습니다.
- 리팩토링을 통해 관심사 및 재사용 여부에 따라 코드를 분리하고자 하였습니다.

### 리팩토링 항목
- [ ] data fetching과 data 전처리 로직, UI 컴포넌트 로직 분리
- [ ] UI 컴포넌트 depth 줄이기
- [x] type 및 상수 별도 분리
- [ ] 자주 사용되는 유틸 함수는 별도로 관리하여 재사용성 증대시키기