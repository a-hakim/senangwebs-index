# SenangWebs Index (SWI)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> أُنجزت هذه الترجمة بمساعدة الترجمة الآلية. يُرجى الرجوع إلى [ملف README باللغة الإنجليزية](README.md) بوصفه المرجع الأساسي. تبقى أمثلة الشيفرة ومعرّفات API كما هي.

مكتبة جاواسكريبت ذات اعتماد صفر على وقت تشغيل لعروض HTML قابلة للبحث والصفحات من بيانات JSON.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<a id="installation"></a>
## التثبيت

```bash
npm install senangwebs-index
```

نقطة دخول npm تصدر البناء عبر CommonJS:

```javascript
const SenangWebsIndex = require('senangwebs-index');
// Or use the shorter constructor name:
const SWI = require('senangwebs-index');
```

لإدراج المتصفح المباشر، قم بتحميل كل من الأصول. ضبط النسخة التي قمت بتصديقها بدلاً من استخدام `@latest` في الإنتاج. الإصدار 1.1.0 هو الإصدار غير المصدر في هذا المخبز؛ تصبح عناوين URL CDN متاحة بعد النشر.

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.css">
<script src="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.js" defer></script>
```

مجموعة UMD تعرض `window.SenangWebsIndex`، أسمائها `window.SWI`و `window.SWIDeclarativeHandler`. لا يتطلب استيراد بناء CommonJS أي DOM؛ إنشاء مثال يتطلب DOM المتصفح. لا يتم تضمين الصادرات الأصلية لـ ESM وإعلانات TypeScript.

استخدم إما `new SenangWebsIndex(options)` أو `new SWI(options)` في المتصفح. كلتا الأسماء تشير إلى نفس المصنّع وتقبل نفس الخيارات. المصدر JavaScript أيضا تصدير `SWI` باسم مستعار للمشاريع التي تجمع المصدر.

<a id="declarative-quick-start"></a>
## البدء السريع الإعلاني

ضع نموذجاً مخفياً داخل غلاف المنتج. أجهزة التحكم في البحث والصفحات تنتمي إلى خارج ذلك الملف إدخال الارتباطات نصًا ، بما في ذلك الأحرف مثل `<` و `&` ، دون تفسيرها على أنها HTML.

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

تم تشغيل الحالات عند استعدادها. المكالمات المتكررة إلى `SWIDeclarativeHandler.init()` إعادة استخدام الحالات القائمة؛ استدعاها بعد إضافة علامة الإعلانية بشكل ديناميكي. يجب أن تكون المعرفات فريدة من نوعها يجب أن تكون الحالات المتعظمة خارج غلاف المنتج الذي يحتوي عليه الوالد.

```javascript
SWIDeclarativeHandler.init();
const products = SWIDeclarativeHandler.getInstance('products');
products.ready.then(() => products.search('electronics')).catch(console.error);
// products.destroy() unregisters the instance and preserves its template for reinitialization.
// SWIDeclarativeHandler.destroyAll() destroys all registered instances.
```

<a id="programmatic-quick-start"></a>
## البدء السريع البرمجي

إنشاء التحكمات قبل بناء الحالة. يحدد `container` فقط المنطقة التي يمكن أن تستبدلها SWI. يستخدم هذا الشكل DOM `textContent` لتقديم البيانات غير الموثوق بها بأمان.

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

يصل `ready` إلى الحالة المبدئية. فشل Fetch، JSON، مجموعة البيانات، والقوالب الأولية ترفضها وتعرض حالة خطأ. تلاحظ المكتبة الرفض داخليا لمنع البدء غير المراقب من إنتاج رفض غير المعالجة؛ يمكن للمتصلين أن يلتقطوا ذلك. النقر على إعادة تشغيل هذه الحالة فقط ويستبدل وعد `ready`. تدمير حالة معلقة يرفض الاستعداد مع `AbortError` ويمنع التعبير المتأخر.

<a id="options"></a>
## الخيارات

| الخيار | القيم المقبولة | السلوك |
| --- | --- | --- |
| `container` | اختيار CSS أو DOM `Element` | المطلوب؛ العناصر والحالات التي تم عرضها تحل محل محتوياتها. |
| `data` | صف من الأشياء غير صفر أو URL JSON غير فارغة | مطلوب، كل سجل معتمد النسخة غير عميقة يجب أن تكون الاستجابات عن بعد ناجحة وتحتوي على صف. |
| `itemTemplate` | الوظيفة التي تعيد `Element` أو سلسلة HTML | مطلوب؛ اعادة عنصر منفصل لكل عنصر أو سلسلة غير فارغة مع عنصر جذري واحد بالضبط. |
| `search` | كائن بولي أو تشكيل | تم تعطيلها افتراضيًا ، يتم تمكينها من قبل جسم ما إذا لم يكن `enabled: false`. |
| `pagination` | كائن بولي أو تشكيل | تم تعطيلها افتراضيًا ، يتم تمكينها من قبل جسم ما إذا لم يكن `enabled: false`. |

دعم تشكيل البحث `selector` (دخل أو غلاف يحتوي على text/search المدخلات) `searchKey` (بالتعيين) `name`), `inputElement`، و اختياري `actionElement`. تحطيم الأحداث المدخلة للبحث لمدة 300ms؛ النقرات الإجراءية البحث على الفور وإلغاء التحطيم المنتظر. `search: true` وحدها لا تخلق مدخل. يجب أن يتم تحديد المقاطع والإشارات إلى العناصر خارج حاوية البنود المقدمة.

دعم تكوين الصفحات `selector`، مباشرة `containerElement`و `itemsPerPage` (المثال الافتراضي 10). يجب أن يكون حجم الصفحة عدداً صحيحاً آمناً `pagination: true` يقطع مجموعة البيانات دون إنشاء عناصر التحكم؛ توفير هدف لعرض الملاحة. تظهر الملاحة first/last الصفحات و ما يصل إلى جيران على كل جانب من الصفحة الحالية، مع الأقواس.

السلاسل HTML هي **تعريف موثوق به**. SWI لا يطهرهم لا تتقاطع أبداً JSON غير موثوق بها مباشرةً في السلاسل؛ تفضل نماذج DOM مع `textContent`. الالتزامات الإعلانية والرسائل التي تم إنشاؤها من المكتبة دائما إدراج النص.

<a id="methods-and-lifecycle"></a>
## الأساليب ودورة الحياة

| واجهة | السلوك |
| --- | --- |
| `ready` | الوعد لبدء التشغيل الحالي أو إعادة المحاولة. |
| `search(query, searchKey)` | البحث عن السلسلة الفرعية غير الحساسة للقضية عبر المجالات الموضحة ؛ إعادة تعيين الصفحة إلى 1. الأسئلة الفارغة تعيد جميع السجلات. يتم تطبيق الحقول الاختيارية على تلك المكالمة. |
| `goToPage(page)` | التنقل إلى صفحة كاملة عندما يتم تمكين الصفحات invalid/out-of-range يتم تجاهل المدخلات |
| `render()` | اعيد بناء الرؤية الحالية يتم إلقاء خروج نموذج غير صالح قبل استبدال الرؤية السابقة. |
| `destroy()`| إزالة التحميل، إلغاء المواعيد، إزالة المستمعين والتسجيل الإعلاني، وتطهير الرؤية المملوكة. المكالمات المتكررة آمنة؛ أساليب UI لاحقة لا تفعل أي شيء. |
| `showLoading()` / `hideLoading()` | يدويًا show/remove حالة التحميل وتحديثها `aria-busy`. اتصل `render()` بعد التحميل اليدوي لإعادة العناصر. |
| `showError(message, details)` | عرض رسائل نصية وزرقة الاحتفاظ المحلية. |

حقول البحث تقبل سلسلة أو سلسلة منفصلة عن العنصرات، أو صف. يتم تجاهل الفضاء البيضاء حول الحقول وإدخالات الحقول الفارغة؛ وتعود قائمة الحقول الفراغية إلى `name`. يتم تخطي قيم Missing/null؛ لا يزال يمكن البحث عن الصفر والكاذب. أسماء الحقول تعني خصائص المستوى العلوي، وليس مسارات مستمرة.

```javascript
catalog.search('0', ['stock']);
catalog.search('electronics', 'name, category');
```

<a id="html-attributes"></a>
## صفات HTML

| سمة | السلوك |
| --- | --- |
| `data-swi-id` | مطلوب معرف مثيل فريد. |
| `data-swi-source` | مطلوب URL JSON. |
| `data-swi-page-size`| أرقام كاملة إيجابية؛ تم حذف الإعدادات الافتراضية إلى 10. |
| `data-swi-search-key` | حقول البحث؛ الافتراضات `name`. |
| `data-swi-template="item"` | عنصر مخبأ مخفي مطلوب. |
| `data-swi-value="item.prop"` | إرتباط النص على جذور الشكل أو أحداثها؛ missing/null القيم تصبح نص فارغ. |
| `data-swi-search-input` | المدخل الاختياري المملوك لهذه الحالة. |
| `data-swi-search-action` | زر اختياري للبحث الفوري. |
| `data-swi-pagination` | هدف الملاحة الاختياري المملوك لهذه الحالة. |

<a id="styling-and-accessibility"></a>
## التصميم والوصول

جميع فئات المكتبة CSS تستخدم `swi-` المقبلات الفئات المشتركة تشمل `.swi-item`, `.swi-item-container`, `.swi-grid`, `.swi-search-input`, `.swi-pagination-btn`, `.swi-active`, `.swi-loading`, `.swi-empty-state`و `.swi-error`.

```css
.swi-item { border-radius: 8px; }
.swi-pagination-item.swi-active .swi-pagination-btn { background: #205a9b; }
```

توفر SWI مؤشرات الشغف ، وإعلانات status/error ، وترجمة الصفحة الحالية ، والاحتفاظ بالتركيز على الملاحة ، وتقليل الحركة. إعطاء العلامات للمدخلات والمحتوى المتاحة في القوالب المخصصة. يمكن لمستخدمي لوحة المفاتيح التنقل على الأزرار الأصلية باستخدام Tab وتفعيلها باستخدام Enter أو Space.

<a id="browser-support-and-examples"></a>
## دعم المتصفحات ومثلة

استهدف الإصدارين الأخيرين من كروم و فايرفوكس و سفاري و إيدج IE11 غير مدعوم خدمة الأمثلة على HTTP بحيث JSON يحصل على العمل؛ `file://` ليس إعداد التجربة المدعومة.

- [ كامل demo](examples/demo.html)
- [مثال إعلاني](examples/declarative.html)
- [مثال البرنامج](examples/programmatic.html)

<a id="development-and-release"></a>
## التطوير والإفراج

استخدم Node.js 24 وملف القفل الملتزم.

```bash
npm ci
npm run dev
npm run build
# Unit tests require explicit authorization under this workspace's AGENTS.md rule.
npm test
npm run verify:package
npm audit
```

إنتاج البناء يتكون من `dist/swi.js` و `dist/swi.css`. تقوم `prepack` بإعادة بناء الأصول قبل التعبئة. تفتيش التحقق من الحزمة الفعلية، استيراد CommonJS، CDN عالمية، CSS، وكلاهما أوضاع البدء باستخدام بيئة DOM لتطوير فقط؛ فإنه يتطلب نظام `tar` أمر. يقوم المؤسسة بتحقق من الاختبارات ومحتوى الحزمة وإشعارات الاعتماد والتزامن المشترك في التوزيع.

قبل النشر، تتطلب تمرير CI والتحقق من المصفح الحقيقي في Chrome و Firefox و Safari و Edge، بما في ذلك الملاحة على لوحة المفاتيح error/retry، و تدمير لا تحل عمليات التحقق من تراجع DOM محل التحقق المثالي في المتصفح. انظر [إطلاق سراح](RELEASE.md) لقائمة التحقق [CHANGELOG.md](CHANGELOG.md) لتغييرات التحقق من التحقق 1.1.0. النشر هو عمل منفصل يسمح بإصدار.

<a id="license-and-contributions"></a>
## الترخيص والمساهمات

MIT؛ انظر [LICENSE](LICENSE). طلبات السحب مرحب بها إبلاغ عن المشكلات من خلال متابعة مشكلات [GitHub](https://github.com/a-hakim/senangwebs-index/issues).
