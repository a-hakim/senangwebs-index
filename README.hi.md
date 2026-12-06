# SenangWebs Index (SWI)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> यह अनुवाद मशीन की सहायता से किया गया है। [अंग्रेज़ी README](README.md) को मुख्य संदर्भ मानें। कोड के उदाहरण और API पहचानकर्ता मूल रूप में रखे गए हैं।

JSON डेटा से खोज योग्य, पृष्ठबद्ध HTML दृश्यों के लिए शून्य रनटाइम-निर्भरता जावास्क्रिप्ट पुस्तकालय।

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<a id="installation"></a>
## स्थापना

```bash
npm install senangwebs-index
```

npm प्रवेश बिंदु कॉमनजेएस के माध्यम से कंस्ट्रक्टर का निर्यात करता हैः

```javascript
const SenangWebsIndex = require('senangwebs-index');
// Or use the shorter constructor name:
const SWI = require('senangwebs-index');
```

प्रत्यक्ष ब्राउज़र समावेशन के लिए, दोनों संपत्ति लोड करें। उत्पादन में `@latest` का उपयोग करने के बजाय आपके द्वारा सत्यापित संस्करण को पिन करें। संस्करण 1.1.0 इस रिपॉजिटरी में अप्रकाशित संस्करण है; इसके CDN URL प्रकाशन के बाद उपलब्ध हो जाते हैं।

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.css">
<script src="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.js" defer></script>
```

UMD बंडल उजागर करता है `window.SenangWebsIndex`, इसके उपनाम `window.SWI`और `window.SWIDeclarativeHandler`. कॉमनजेएस कंस्ट्रक्टर को आयात करने के लिए कोई DOM की आवश्यकता नहीं है; एक इंस्टेंस बनाने के लिए ब्राउज़र DOM की जरूरत होती है। मूल ईएसएम निर्यात और टाइपस्क्रिप्ट घोषणाएं शामिल नहीं हैं।

ब्राउज़र में या तो `new SenangWebsIndex(options)` या `new SWI(options)` का उपयोग करें। दोनों नाम एक ही निर्माता को संदर्भित करते हैं और एक ही विकल्प स्वीकार करते हैं। जावास्क्रिप्ट स्रोत स्रोत को बंडल करने वाले परियोजनाओं के लिए एक नामित उपनाम के रूप में `SWI` भी निर्यात करता है।

<a id="declarative-quick-start"></a>
## घोषणात्मक त्वरित शुरुआत

किसी आइटम के लपेटने के अंदर एक छिपा टेम्पलेट रखें। खोज और पेजिंग नियंत्रण उस रैपर के बाहर हैं। बंधन पाठ को सम्मिलित करते हैं, जिसमें `<` और `&` जैसे वर्ण शामिल होते हैं, इसे HTML के रूप में व्याख्या किए बिना।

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

DOM की तैयारी में इंस्टेंस शुरू करें। `SWIDeclarativeHandler.init()` पर दोहराए गए कॉल मौजूदा उदाहरणों का पुनः उपयोग करें; डायनामिक रूप से घोषणात्मक मार्कअप जोड़ने के बाद इसे कॉल करें। पहचानकर्ता अद्वितीय होना चाहिए। घोंसले हुए उदाहरणों को उनके माता-पिता के आइटम के पैक के बाहर होना चाहिए।

```javascript
SWIDeclarativeHandler.init();
const products = SWIDeclarativeHandler.getInstance('products');
products.ready.then(() => products.search('electronics')).catch(console.error);
// products.destroy() unregisters the instance and preserves its template for reinitialization.
// SWIDeclarativeHandler.destroyAll() destroys all registered instances.
```

<a id="programmatic-quick-start"></a>
## कार्यक्रम त्वरित प्रारंभ

इंस्टेंस बनाने से पहले नियंत्रण बनाएँ। `container` केवल उस क्षेत्र की पहचान करता है जिसे SWI प्रतिस्थापित कर सकता है। इस DOM टेम्पलेट में `textContent` का उपयोग अविश्वसनीय डेटा को सुरक्षित रूप से प्रस्तुत करने के लिए किया जाता है।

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

`ready` आरंभिकरण उदाहरण पर हल करता है. Fetch, JSON, डेटासेट और प्रारंभिक टेम्पलेट विफलता इसे खारिज कर देती है और त्रुटि स्थिति प्रदर्शित करती है। पुस्तकालय अनियंत्रित आरंभिकरण को अनियंत्रित अस्वीकृति उत्पन्न करने से रोकने के लिए आंतरिक रूप से अस्वीकृति का निरीक्षण करता है; कॉल करने वाले अभी भी इसे पकड़ सकते हैं। पुनः प्रयास पर क्लिक करने से केवल यह उदाहरण पुनः लोड हो जाता है और इसका `ready` वादा बदल जाता है। एक लंबित उदाहरण को नष्ट करने से `AbortError` के साथ तत्परता को खारिज कर दिया जाता है और देर से रेंडरिंग को रोका जाता है।

<a id="options"></a>
## विकल्प

| विकल्प | स्वीकार किए गए मूल्य | व्यवहार |
| --- | --- | --- |
| `container` | सीएसएस चयनकर्ता या डीओएम `Element` | आवश्यक; प्रस्तुत वस्तुओं और राज्यों ने इसकी सामग्री को प्रतिस्थापित किया है। |
| `data` | गैर-शून्य वस्तुओं का सरणी या गैर-खाली JSON URL | आवश्यक है; हर रिकॉर्ड सत्यापित किया जाता है। सरणियों को क्षैतिज रूप से कॉपी किया गया है। रिमोट प्रतिक्रियाएं सफल होनी चाहिए और इसमें एक सरणी होनी चाहिए। |
| `itemTemplate` | फ़ंक्शन रिटर्न `Element` या HTML स्ट्रिंग | आवश्यक; प्रति आइटम एक अलग तत्व या एक शून्य स्ट्रिंग लौटाएं जिसमें एक मूल तत्व ही है। |
| `search` | बुल या विन्यास वस्तु | डिफ़ॉल्ट रूप से अक्षम; एक वस्तु इसे सक्षम करता है जब तक `enabled: false`. |
| `pagination` | बुल या विन्यास वस्तु | डिफ़ॉल्ट रूप से अक्षम; एक वस्तु इसे सक्षम करता है जब तक `enabled: false`. |

खोज विन्यास समर्थित `selector` (एक इनपुट या लपेट जिसमें एक text/search इनपुट), `searchKey` (पूर्वनिर्धारित `name`), `inputElement`, और वैकल्पिक `actionElement`. खोज इनपुट घटनाएं 300ms के लिए डिबोनस; कार्रवाई क्लिक खोज तुरंत और लंबित डिबोनर रद्द करें। `search: true` अकेले कोई इनपुट नहीं बनाता है। चयनकर्ता और तत्व संदर्भों को रेंडर किए गए आइटम कंटेनर के बाहर हल किया जाना चाहिए।

पृष्ठ विन्यास समर्थन `selector`, प्रत्यक्ष `containerElement`और `itemsPerPage` (पूर्वनिर्धारित 10) पृष्ठ का आकार सकारात्मक सुरक्षित पूर्णांक होना चाहिए। `pagination: true` नियंत्रण बनाए बिना डेटासेट को स्लाइड करता है; नेविगेशन प्रदर्शित करने के लिए एक लक्ष्य प्रदान करता है। नेविगेशन दिखाएँ first/last वर्तमान पृष्ठ के दोनों पक्षों पर दो प्रतिभागियों तक, जिसमें दीर्घवृत्त होते हैं।

एचटीएमएल स्ट्रिंग ** भरोसेमंद मार्कअप** हैं। SWI उन्हें साफ नहीं करता है। अविश्वसनीय JSON को सीधे स्ट्रिंग में कभी भी इंटरपोलेट न करें; `textContent` के साथ DOM टेम्पलेट्स पसंद करें। घोषणात्मक बंधन और पुस्तकालय द्वारा उत्पन्न संदेश हमेशा पाठ सम्मिलित करते हैं।

<a id="methods-and-lifecycle"></a>
## विधि और जीवन चक्र

| इंटरफेस | व्यवहार |
| --- | --- |
| `ready` | वर्तमान आरंभिकरण या पुनः प्रयास के लिए वादा। |
| `search(query, searchKey)` | कॉन्फ़िगर किए गए फ़ील्ड में केस-असंवेदनशील सबस्ट्रिंग खोज; पृष्ठ को 1 पर रीसेट करें। रिक्त प्रश्न सभी रिकॉर्ड को बहाल करते हैं। उस कॉल पर वैकल्पिक फ़ील्ड लागू होते हैं। |
| `goToPage(page)` | पृष्ठीकरण सक्षम होने पर पूर्णांक पृष्ठ पर नेविगेट करें; invalid/out-of-range इनपुट को अनदेखा किया जाता है। |
| `render()` | वर्तमान दृश्य का पुनर्निर्माण करें। अमान्य टेम्पलेट आउटपुट पहले प्रस्तुत दृश्य को बदलने से पहले फेंक दिया जाता है। |
| `destroy()` | Abort लोडिंग, टाइमर रद्द करना, श्रोताओं और घोषणात्मक पंजीकरण को हटाना, और स्वामित्व वाले दृश्य को साफ करना। बार-बार कॉल करना सुरक्षित है; बाद में यूआई विधियां कुछ नहीं करती हैं। |
| `showLoading()` / `hideLoading()` | मैन्युअल show/remove लोड स्थिति और अद्यतन `aria-busy`. कॉल `render()` वस्तुओं को बहाल करने के लिए मैन्युअल लोड करने के बाद। |
| `showError(message, details)` | पाठ संदेश और एक उदाहरण-स्थानीय रिट्री बटन प्रदर्शित करें। |

खोज फ़ील्ड एक स्ट्रिंग, अल्पविराम से अलग स्ट्रिंग या सरणी को स्वीकार करते हैं। फ़ील्ड्स के आसपास का सफेद स्थान और खाली फ़ील्ड प्रविष्टियों को अनदेखा किया जाता है; एक खाली फ़ील्डर सूची `name` पर वापस आती है। Missing/null मानों को छोड़ दिया जाता है; शून्य और गलत खोज योग्य रहते हैं। फ़ील्ड नाम शीर्ष-स्तरीय गुणों को संबोधित करते हैं, घोंसले हुए पथ नहीं।

```javascript
catalog.search('0', ['stock']);
catalog.search('electronics', 'name, category');
```

<a id="html-attributes"></a>
## HTML गुण

| विशेषता | व्यवहार |
| --- | --- |
| `data-swi-id` | आवश्यक अद्वितीय उदाहरण पहचानकर्ता। |
| `data-swi-source` | आवश्यक JSON URL। |
| `data-swi-page-size` | सकारात्मक पूर्णांक अंक; डिफ़ॉल्ट को 10 तक छोड़ दिया गया। |
| `data-swi-search-key` | खोज क्षेत्र; डिफ़ॉल्ट रूप से `name`. |
| `data-swi-template="item"`| आवश्यक छिपे हुए टेम्पलेट तत्व। |
| `data-swi-value="item.prop"` | टेम्पलेट रूट या वंशजों पर पाठ बाध्यकारी; missing/null मान खाली पाठ बन जाते हैं। |
| `data-swi-search-input` | इस उदाहरण के स्वामित्व में वैकल्पिक इनपुट। |
| `data-swi-search-action` | तत्काल खोज के लिए वैकल्पिक बटन। |
| `data-swi-pagination` | इस उदाहरण के स्वामित्व में वैकल्पिक नेविगेशन लक्ष्य। |

<a id="styling-and-accessibility"></a>
## स्टाइलिंग और उपलब्धता

सभी पुस्तकालय सीएसएस कक्षाओं का उपयोग `swi-` उपसर्ग। सामान्य वर्गों में शामिल हैं `.swi-item`, `.swi-item-container`, `.swi-grid`, `.swi-search-input`, `.swi-pagination-btn`, `.swi-active`, `.swi-loading`, `.swi-empty-state`और `.swi-error`.

```css
.swi-item { border-radius: 8px; }
.swi-pagination-item.swi-active .swi-pagination-btn { background: #205a9b; }
```

SWI व्यस्त संकेतक, status/error घोषणाएं, वर्तमान पृष्ठ अर्थशास्त्र, नेविगेशन फोकस प्रतिधारण, और कम गति शैली प्रदान करता है। कस्टम टेम्पलेट में अपने इनपुट और सुलभ सामग्री के लिए लेबल प्रदान करें। कीबोर्ड उपयोगकर्ता टैब का उपयोग करके मूल बटन पर नेविगेट कर सकते हैं और उन्हें एंटर या स्पेस का उपयोग करके सक्रिय कर सकते हैं।

<a id="browser-support-and-examples"></a>
## ब्राउज़र समर्थन और उदाहरण

क्रोम, फ़ायरफ़ॉक्स, सफारी और एज के दो नवीनतम संस्करणों को लक्षित करें। IE11 समर्थित नहीं है। HTTP पर उदाहरणों की सेवा करें ताकि JSON काम लाए; `file://` एक समर्थित डेमो सेटअप नहीं है।

- [पूर्ण demo](examples/demo.html)
- [घोषणात्मक उदाहरण](examples/declarative.html)
- [प्रोग्राम उदाहरण](examples/programmatic.html)

<a id="development-and-release"></a>
## विकास और विमोचन

Node.js 24 और प्रतिबद्ध लॉक फ़ाइल का उपयोग करें।

```bash
npm ci
npm run dev
npm run build
# Unit tests require explicit authorization under this workspace's AGENTS.md rule.
npm test
npm run verify:package
npm audit
```

बिल्ड आउटपुट में `dist/swi.js` और `dist/swi.css` शामिल हैं। `prepack` पैकेजिंग से पहले संपत्ति का पुनर्निर्माण करता है। पैकेज सत्यापन केवल विकास-केवल डीओएम वातावरण का उपयोग करके वास्तविक टारबॉल, कॉमनजेएस आयात, सीडीएन ग्लोबल, सीएसएस और दोनों आरंभिकरण मोड का निरीक्षण करता है; इसके लिए सिस्टम `tar` कमांड की आवश्यकता होती है। आईसी परीक्षण, पैकेज सामग्री, निर्भरता सलाह और प्रतिबद्ध वितरण स्थिरता की जांच करता है।

प्रकाशन से पहले, कीबोर्ड नेविगेशन सहित क्रोम, फ़ायरफ़ॉक्स, सफारी और एज में आईसी पास करना और वास्तविक ब्राउज़र सत्यापन करना आवश्यक है। error/retry, और टुकड़े-टुकड़े. DOM प्रतिगमन जांच वास्तविक ब्राउज़र सत्यापन के स्थान पर नहीं है। देखिये [रिलीज़.md](RELEASE.md) चेकलिस्ट के लिए और [CHANGELOG.md](CHANGELOG.md) 1.1.0 सत्यापन परिवर्तन के लिए। प्रकाशन एक अलग अधिकृत विमोचन कार्य है।

<a id="license-and-contributions"></a>
## लाइसेंस और योगदान

एमआईटी; देखें [LICENSE](LICENSE). निकालने के अनुरोधों का स्वागत है। [GitHub issue tracker](https://github.com/a-hakim/senangwebs-index/issues) के माध्यम से मुद्दों की रिपोर्ट करें।
