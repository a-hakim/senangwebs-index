# SenangWebs Index (SWI)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 이 번역은 기계 번역의 도움을 받았습니다. [영문 README](README.md)를 기준으로 참고하세요. 코드 예제와 API 식별자는 원문 그대로 유지됩니다.

JSON 데이터에서 검색 가능한 페이지화된 HTML 조회수를 위한 제로 런타임 의존 JavaScript 라이브러리

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<a id="installation"></a>
## 설치

```bash
npm install senangwebs-index
```

npm 입력 지점은 공중JS를 통해 건설기를 수출합니다.

```javascript
const SenangWebsIndex = require('senangwebs-index');
// Or use the shorter constructor name:
const SWI = require('senangwebs-index');
```

직접 브라우저 포함을 위해 두 자산을 모두 로드하십시오. 생산에서 `@latest`를 사용하는 대신 검증된 버전을 꽂습니다. 1.1.0 버전은 이 저장소에서 공개되지 않은 버전입니다. CDN URL는 출판 후 사용할 수 있습니다.

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.css">
<script src="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.js" defer></script>
```

UMD 팩트는 노출 `window.SenangWebsIndex`, `window.SWI`, 그리고 `window.SWIDeclarativeHandler`. CommonJS 컨스트럭터를 수입하는 데는 DOM가 필요하지 않습니다. 인스턴스를 만드는 데는 브라우저 DOM가 필요합니다. 네이티브 ESM 수출 및 타입스크립트 선언은 포함되지 않습니다.

브라우저에서 `new SenangWebsIndex(options)` 또는 `new SWI(options)`를 사용하십시오. 두 이름 모두 같은 건설자를 가리키고 동일한 옵션을 받아들인다. 자바스크립트 소스는 또한 `SWI`를 소스를 묶는 프로젝트에 대한 이름의 별명으로 수출합니다.

<a id="declarative-quick-start"></a>
## 선언적 빠른 시작

아이템 포장지에 숨겨진 템플릿을 넣으십시오. 검색 및 페이지를 제어하는 것은 그 포장지의 외부에 있습니다. Bindings는 HTML로 해석하지 않고 `<` 및 `&`와 같은 문자를 포함한 텍스트를 삽입합니다.

```html
<div data-swi-id="products" data-swi-source="./data.json"
     data-swi-page-size="10" data-swi-search-key="name,category">
  <label for="product-search">Search products</label>
  <input id="product-search" type="search" data-swi-search-input placeholder="Search...">
  <button type="button" data-swi-search-action>Search</button>
  <div class="swi-item-container swi-grid">
    <div data-swi-template="item" style="display: none;">
      <h3 data-swi-value="item.name"></h3>
      <p data-swi-value="item.description"></p>
    </div>
  </div>
  <div data-swi-pagination></div>
</div>
<script src="./dist/swi.js" defer></script>
```

DOM 준비 상태에서 인스턴스 초기화 `SWIDeclarativeHandler.init()`에 반복된 호출은 기존 인스턴스를 재사용하고, 선언적 표시를 동적으로 추가한 후 호출한다. 식별자는 독특해야 합니다. 둥지를 틀어 놓은 경우들은 부모의 품목 봉투 바깥에 있어야 합니다.

```javascript
SWIDeclarativeHandler.init();
const products = SWIDeclarativeHandler.getInstance('products');
products.ready.then(() => products.search('electronics')).catch(console.error);
// products.destroy() unregisters the instance and preserves its template for reinitialization.
// SWIDeclarativeHandler.destroyAll() destroys all registered instances.
```

<a id="programmatic-quick-start"></a>
## 프로그램 빠른 시작

인스턴스를 구축하기 전에 컨트롤을 생성하십시오. `container`는 SWI가 대체할 수 있는 영역만을 식별한다. 이 DOM 템플릿은 `textContent`를 사용하여 신뢰할 수 없는 데이터를 안전하게 표시합니다.

```html
<label for="catalog-search">Search products</label>
<input id="catalog-search" type="search">
<div id="catalog-items" class="swi-item-container"></div>
<div id="catalog-pages"></div>
```

```javascript
const catalog = new SWI({
  container: '#catalog-items',
  data: './data.json',
  itemTemplate(item) {
    const card = document.createElement('article');
    card.className = 'swi-item';
    const title = document.createElement('h3');
    title.textContent = item.name;
    const description = document.createElement('p');
    description.textContent = item.description;
    card.append(title, description);
    return card;
  },
  search: { selector: '#catalog-search', searchKey: ['name', 'category'] },
  pagination: { selector: '#catalog-pages', itemsPerPage: 10 }
});

catalog.ready.then(() => {
  catalog.search('electronics');
  catalog.goToPage(2);
}).catch(error => {
  console.error('Catalog initialization failed', error);
});
```

`ready`는 초기화된 인스턴스로 해결됩니다. Fetch, JSON, 데이터 세트 및 초기 템플릿 실패는 이를 거부하고 오류 상태를 표시합니다. 라이브러리는 감시받지 않은 초기화가 처리되지 않은 거부를 발생시키지 않도록 내부적으로 거부를 관찰합니다. 호출자는 여전히 그것을 잡을 수 있습니다. 다시 클릭하면 `ready`의 약속을 대체합니다. 대기 중인 인스턴스를 파괴하면 `AbortError`의 준비성을 거부하고 늦은 렌더링을 방지합니다.

<a id="options"></a>
## 선택 사항

| 옵션 | 받아들여진 가치 | 행동 |
| --- | --- | --- |
| `container` | CSS 선택자 또는 DOM `Element` | 필요성; 반사된 항목 및 상태는 그 내용을 대체합니다. |
| `data` | 0이 아닌 객체의 배열 또는 비공개 JSON URL | 필요해요. 모든 기록이 검증됩니다. 배열은 한 복제입니다. 원격 응답은 성공적이어야 하며 배열을 포함해야 합니다. |
| `itemTemplate` | 함수는 `Element` 또는 HTML 문자열 | 필요한 경우, 각 항목에 대한 별도의 요소 또는 정확히 하나의 루트 요소를 가진 비공개 문자열을 반환합니다. |
| `search` | 롤 또는 구성 객체 | 기본적으로 비활성화; 객체에서 가능하지 않는 한 `enabled: false`. |
| `pagination` | 롤 또는 구성 객체 | 기본적으로 비활성화; 객체에서 가능하지 않는 한 `enabled: false`. |

검색 구성 지원 `selector` (인투 또는 text/search 입력) `searchKey` (전기적으로) `name`), `inputElement`, 선택적으로 `actionElement`. 검색 입력 이벤트는 300ms에 걸립니다. 액션 클릭은 즉시 검색하고 기다리고 있는 debounce를 취소합니다. `search: true` 그 자체로 입력도 생성하지 않습니다. 선택자 및 요소 참조는 렌더링된 항목 컨테이너 밖에서 해결되어야 합니다.

페이지 설정 지원 `selector`, 직접 `containerElement`, 그리고 `itemsPerPage` (전기 10) 페이지 크기는 긍정적 인 안전 정수 수여야 합니다. `pagination: true` 컨트롤을 만들지 않고 데이터 세트를 잘라내며, 탐색을 표시할 수 있는 타겟을 제공한다. 내비게이션 쇼 first/last 현재 페이지의 양쪽에서 최대 2개의 이웃이 있으며,

HTML 문자열은 ** 신뢰할 수 있는 마크업**입니다. SWI는 그들을 해제하지 않습니다. 신뢰할 수 없는 JSON를 문자열에 직접 간섭하지 마십시오. `textContent`를 사용하는 DOM 템플릿을 선호합니다. 선언적 결합과 도서관에서 생성된 메시지는 항상 텍스트를 삽입합니다.

<a id="methods-and-lifecycle"></a>
## 방법 및 생명주기

| 인터페이스 | 행동 |
| --- | --- |
| `ready` | 현재 초기화 또는 재실험에 대한 약속 |
| `search(query, searchKey)` | 구성된 필드에서 케이스 민감한 서브스트링 검색; 페이지를 1으로 재설정합니다. 빈 질문으로 모든 기록이 복구됩니다. 선택적인 필드는 해당 호출에 적용됩니다. |
| `goToPage(page)` | 페이지가 활성화되면 정수 페이지로 이동합니다. invalid/out-of-range 입력값은 무시됩니다. |
| `render()` | 현재 뷰를 재구성하십시오. 유효하지 않은 템플릿 출력은 이전 렌더링 표시를 교체하기 전에 던져집니다. |
| `destroy()` | Abort 로딩, 타이머를 취소하고, 청취자와 선언 등록을 제거하고, 소유된 조상을 클리어합니다. 반복적인 통화는 안전합니다. 나중에 UI 방법이 아무것도 하지 않습니다. |
| `showLoading()` / `hideLoading()` | 수동 show/remove 로딩 상태 및 업데이트 `aria-busy`. 전화 `render()` 수동 로딩 후 물건을 복원합니다. |
| `showError(message, details)` | 텍스트 메시지 및 인스턴스 로컬 리트리 버튼을 표시합니다. |

검색 필드는 문자열, komma와 분리된 문자열 또는 배열을 받아들인다. 필드 주변의 백공간과 빈 필드 항목은 무시됩니다. 빈 필드 목록은 `name`로 돌아갑니다. Missing/null 값은 건너뛰어, 0 및 거짓은 검색이 가능해집니다. 필드 이름은 둥근 경로가 아닌 최고 수준의 특성을 가리킨다.

```javascript
catalog.search('0', ['stock']);
catalog.search('electronics', 'name, category');
```

<a id="html-attributes"></a>
## HTML 속성

| 속성 | 행동 |
| --- | --- |
| `data-swi-id` | 요구되는 고유 인스턴스 식별자 |
| `data-swi-source` | 필요한 JSON URL |
| `data-swi-page-size` | 긍정적 인 정수 숫자; 기본값이 10으로 생략됩니다. |
| `data-swi-search-key` | 검색 필드; `name`. |
| `data-swi-template="item"` | 필요한 숨겨진 템플릿 요소 |
| `data-swi-value="item.prop"` | 템플릿의 뿌리 또는 후손에 대한 텍스트 결합 missing/null 값은 빈 텍스트가 됩니다. |
| `data-swi-search-input` | 이 인스턴스의 선택적 입력 |
| `data-swi-search-action` | 즉각적인 검색을 위한 선택적 버튼 |
| `data-swi-pagination` | 이 사례의 옵션 내비게이션 목표 |

<a id="styling-and-accessibility"></a>
## 스타일링 및 접근성

모든 라이브러리 CSS 클래스는 `swi-` 앞음 일반적인 클래스는 `.swi-item`, `.swi-item-container`, `.swi-grid`, `.swi-search-input`, `.swi-pagination-btn`, `.swi-active`, `.swi-loading`, `.swi-empty-state`, 그리고 `.swi-error`.

```css
.swi-item { border-radius: 8px; }
.swi-pagination-item.swi-active .swi-pagination-btn { background: #205a9b; }
```

SWI는 바쁜 지표, status/error 발표, 현재 페이지의 의미학, 탐색 중점 유지 및 제한된 운동 스타일링을 제공합니다. 사용자 지정 템플릿에서 입력값과 접근 가능한 콘텐츠에 대한 라벨을 제공하십시오. 키보드 사용자는 Tab를 사용하여 네이티브 버튼을 탐색하고 Enter 또는 Space를 사용하여 활성화 할 수 있습니다.

<a id="browser-support-and-examples"></a>
## 브라우저 지원 및 예제

최신 두 버전의 크롬, 파이어폭스, 사파리, 엣지를 목표로 합니다. IE11는 지원되지 않습니다. HTTP를 통해 예제를 제공하여 JSON가 작업을 수행합니다. `file://`는 지원되는 데모 설정이 아닙니다.

- [Z완전 demo](examples/demo.html)
- [ 선언적 예제](examples/declarative.html)
- [ 프로그램 예제](examples/programmatic.html)

<a id="development-and-release"></a>
## 개발 및 발매

Node.js 24와 약속된 잠금 파일을 사용하세요.

```bash
npm ci
npm run dev
npm run build
# Unit tests require explicit authorization under this workspace's AGENTS.md rule.
npm test
npm run verify:package
npm audit
```

빌드 출력은 `dist/swi.js`와 `dist/swi.css`로 구성됩니다. `prepack`는 포장하기 전에 자산을 재건합니다. 패키지 검증은 개발 전용 DOM 환경을 사용하여 실제 타르볼, CommonJS 수입, CDN 글로벌, CSS 및 두 개 초기화 모드를 검사합니다. 시스템 `tar` 명령이 필요합니다. CI는 테스트, 패키지 내용, 의존성 자문 및 약속된 유통 일관성을 검사합니다.

게시하기 전에 키보드 내비게이션을 포함하여 Chrome, Firefox, Safari 및 Edge에서 CI 및 실제 브라우저 검증을 통과해야 합니다. error/retry, 그리고 찢어지는. DOM 회귀 확인은 실제 브라우저에서 검증을 대체하지 않습니다. 보시다시피 [릴리스.md](RELEASE.md) 체크리스트 및 [CHANGELOG.md](CHANGELOG.md) 1.1.0 검증 변경 사항 출판은 별도의 허가된 발매 조치입니다.

<a id="license-and-contributions"></a>
## 면허 및 공여

MIT; [LICENSE](LICENSE) 참조. 철수 요청은 환영합니다. [GitHub 문제 추적자](https://github.com/a-hakim/senangwebs-index/issues)를 통해 문제를 보고하십시오.
