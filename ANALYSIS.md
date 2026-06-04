# multi-score-jq2 프로젝트 분석 보고서

이 문서는 `악보만들기/multi-score-jq2` 프로젝트의 구조, 스타일링, 스크립트 패턴 및 주요 구현 방식을 분석한 결과입니다.

## 1. HTML 구조 패턴
- **고정 비율 컨테이너**: `#app-scaler`가 `1280x720`의 고정 해상도를 유지하며, 내부 컨텐츠는 이 비율에 맞춰 스케일링됩니다.
- **영역 분할**:
  - `header.toolbar`: 음표/쉼표 도구 및 편집 액션 버튼 그룹.
  - `main#score-container`: 제목 입력부와 실제 악보(`staff-wrapper`)가 배치되는 스크롤 영역.
  - `#floating-controls`: 하단에 플로팅된 재생 컨트롤 및 템포 조절 바.
- **계층 구조**: `staff-wrapper` (줄) > `staff-content` (오선지 배경) > `measure` (마디) > `placed-note` (배치된 음표) 순으로 구성됩니다.
- **모달/오버레이**: `#loading-overlay`(초기 로딩) 및 `#popup-overlay`(경고 팝업)가 별도 레이어로 존재합니다.

## 2. CSS 작성 규칙
- **CSS 변수 활용**: `:root`에 테마 색상(`--primary`, `--accent` 등), 배경색, 레이아웃 크기를 정의하여 일관성을 유지합니다.
- **초기화(Reset)**: 표준 리셋 스타일과 `box-sizing: border-box`를 전역 적용합니다.
- **아이콘 제어**: SVG 이미지를 직접 사용하되, CSS `filter`(`brightness`, `invert`, `sepia` 등)를 이용해 활성 상태나 색상 변화를 처리합니다.
- **절대 좌표 배치**: 음표(`.placed-note`)는 마디 내에서 `left`, `top`의 백분율 또는 픽셀 값을 이용해 절대 좌표로 배치되며, `transform: translate(-50%, -50%)`를 통해 중심점을 맞춥니다.

## 3. 클래스 네이밍 규칙
- **Kebab-case 사용**: 모든 클래스명은 소문자와 하이픈을 사용하는 kebab-case 형식을 따릅니다 (예: `.tool-btn`, `.staff-wrapper`).
- **상태 클래스**: 활성화된 요소에는 `.active`, 재생 중인 요소에는 `.playing-note`, 삭제 모드일 때는 `.delete-cursor` 등 상태를 나타내는 직관적인 이름을 사용합니다.
- **컴포넌트 중심**: 기능적 그룹에 따라 `.tool-group`, `.action-row` 등 구조적인 이름을 부여합니다.

## 4. jQuery 사용 패턴
- **DOM 조작 및 데이터 바인딩**: jQuery의 `.data()` 메서드를 사용하여 각 마디(`.measure`)에 음표 데이터(JSON 배열)를 직접 저장하고 관리합니다.
- **이벤트 위임**: 동적으로 생성되는 음표나 마디에 대응하기 위해 `$(document).on()` 또는 `$container.on()`을 이용한 이벤트 위임 방식을 선호합니다.
- **크로스 디바이스 대응**: 터치 이벤트(`touchstart`, `touchmove`, `touchend`)와 마우스 이벤트(`mousedown`, `mousemove`, `mouseup`)를 분기하여 처리하여 모바일과 PC 모두를 지원합니다.
- **애니메이션**: 단순한 UI 효과는 CSS transition을 사용하고, 스크롤 이동 등은 jQuery `.animate()`를 활용합니다.

## 5. 공통 컴포넌트 구조
- **AudioManager**: Web Audio API를 래핑한 클래스로, 사운드 프리로딩, 즉시 재생, 스케줄링 재생(AudioContext 기반)을 담당합니다.
- **Staff/Measure 시스템**: `createStaff()` 함수를 통해 표준화된 마디 구조를 생성하며, `renderMeasure()` 함수가 데이터에 기반해 마디 내부를 다시 그립니다.
- **Drag & Drop 시스템**: 별도의 라이브러리 없이 직접 구현되었으며, 드래그 시 가상 프리뷰(`.drag-preview`)와 스냅 가이드(`.snap-guide`, `.insertion-guide`)를 제공합니다.

## 6. 레이아웃 방식
- **Flexbox 중심**: 툴바, 마디 배치, 컨트롤러 내부 요소 등에 Flexbox를 적극적으로 활용하여 요소를 정렬합니다.
- **스크롤 영역**: 악보가 늘어날 경우 `#score-container` 내에서 세로 스크롤이 발생하도록 설계되었습니다.
- **오버레이 배치**: 로딩, 팝업, 드래그 프리뷰 등은 `position: fixed` 또는 `absolute`를 사용하여 최상단 레이어에 배치됩니다.

## 7. 반응형 처리 방식
- **JS 기반 스케일링**: 미디어 쿼리를 통한 유동적 레이아웃 대신, 창 크기 변화(`resize` 이벤트) 시 `1280x720` 기준 비율을 계산하여 `#app-scaler`에 CSS `transform: scale()`을 적용하는 방식을 사용합니다.
- **터치 지원**: 터치 이벤트 대응 로직을 포함하여 태블릿 및 모바일 기기에서의 조작성을 확보했습니다.

## 8. 이미지 사용 규칙
- **SVG 포맷**: 음표, 쉼표, 도구 아이콘은 모두 SVG 포맷을 사용하여 확대 시에도 깨지지 않도록 합니다.
- **배경 이미지**: 오선지(`.staff-content`)는 `sheet.svg`를 배경 이미지로 설정하여 구현합니다.
- **필터 활용**: 동일한 검은색 SVG 아이콘을 CSS 필터를 통해 흰색(활성), 빨간색(재생 중) 등으로 재사용하여 이미지 리소스 개수를 최소화합니다.
