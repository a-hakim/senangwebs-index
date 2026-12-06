# SenangWebs Index (SWI)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 本译文由机器辅助翻译。[英文 README](README.md) 是权威参考。代码示例和 API 标识符保持原样。

基于JSON数据的可搜索,页面化HTML视图的零运行时间依赖JavaScript库.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<a id="installation"></a>
## 安装

```bash
npm install senangwebs-index
```

npm入口点通过CommonJS出口构造器:

```javascript
const SenangWebsIndex = require('senangwebs-index');
// Or use the shorter constructor name:
const SWI = require('senangwebs-index');
```

对于直接浏览器的包含,加载两个资产. 在生产中使用`@latest`而不是将您验证的版本粘贴. 1.1.0版本是本库未发布的版本;其CDNURL在发布后可用.

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.css">
<script src="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.js" defer></script>
```

UMD 捆绑曝光 `window.SenangWebsIndex`其他名字 `window.SWI`并且 `window.SWIDeclarativeHandler`. 进口CommonJS构造器不需要DOM;创建实例需要浏览器DOM. 不包括本地ESM出口和TypeScript声明.

在浏览器中使用`new SenangWebsIndex(options)`或`new SWI(options)`. 这两个名称都指同一个构造者,并接受相同的选择. JavaScript源还将`SWI`出口为组合源的项目.

<a id="declarative-quick-start"></a>
## 声明快速开始

在物品包装中放置一个隐藏的模板. 搜索和页面控制器属于包装外面. 绑定插入文本,包括字符如`<`和`&`,而不解释为HTML.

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

在DOM准备时启动实例. 重复调用`SWIDeclarativeHandler.init()`的现有实例; 动态地添加声明标记后调用它. 标识符必须是独特的. 嵌套的实例必须在父母的物品包装外.

```javascript
SWIDeclarativeHandler.init();
const products = SWIDeclarativeHandler.getInstance('products');
products.ready.then(() => products.search('electronics')).catch(console.error);
// products.destroy() unregisters the instance and preserves its template for reinitialization.
// SWIDeclarativeHandler.destroyAll() destroys all registered instances.
```

<a id="programmatic-quick-start"></a>
## 程序快速启动

在构建实例之前创建控制. `container`只确定SWI可以替代的区域. 本DOM模板使用`textContent`以安全地呈现不可信的数据.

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

发动时,将 `ready` 解决为初始化实例. 提取,JSON,数据集和初始模板失败拒绝并显示错误状态. 图书馆内部观察拒绝,以防止未经监督的初始化产生未经处理的拒绝; 单击重试只重新加载了这个实例,并取代了它的`ready`承诺. 摧毁一个待发的实例会拒绝使用`AbortError`的准备性,并防止延迟染.

<a id="options"></a>
## 选项

| 选择 | 接受值 | 行为 |
| --- | --- | --- |
| `container` | CSS选择器或DOM `Element` | 要求;表现的物件和状态取代其内容. |
| `data` | 不为零的对象数组或不为空的JSONURL | 每个记录都得到验证. 这些阵列是浅写的. 远程响应必须是成功的,并包含一个阵列. |
| `itemTemplate` | 返回函数 `Element` 或HTML字符串 | 要求:每项单独的元素或一个包含一个根元素的无空字符串. |
| `search` | 布尔或配置对象 | 默认禁用;一个对象使其实现,除非 `enabled: false`. |
| `pagination` | 布尔或配置对象 | 默认禁用;一个对象使其实现,除非 `enabled: false`. |

支持搜索配置 `selector` (含有的输入或包装 text/search 输入) `searchKey` (默认情况下 `name`), `inputElement`, 且可选 `actionElement`. 搜索输入事件延迟300ms;动作点击立即搜索并取消待定的延迟. `search: true` 单独不会产生输入. 选择器和元素引用必须在呈现的物品容器外解决.

页面配置支持`selector`,直接 `containerElement`和`itemsPerPage` (默认10). 页面大小必须是正值安全整数. `pagination: true`在不创建控制器的情况下切断数据集;提供目标来显示导航. 导航显示first/last页面和当前页面的两侧最多两个邻居,有圆.

HTML字符串是**可靠标记**. SWI不消毒它们. 永远不要直接插入不值得信赖的JSON在字符串中;更喜欢使用`textContent`的DOM模板. 声明键和图书馆生成的消息总是插入文本.

<a id="methods-and-lifecycle"></a>
## 方法和生命周期

| 接口 | 行为 |
| --- | --- |
| `ready` | 现在的初始化或重新尝试. |
| `search(query, searchKey)` | 在配置的字段中搜索案例不敏感的子字符串;重新设置页面为1. 在空调查询中恢复了所有记录. 选项领域适用于该呼叫. |
| `goToPage(page)` | 在页面化启用时导航到整数页面; invalid/out-of-range 输入被忽视. |
| `render()` | 恢复当前的观点. 在更换之前的显示视图之前,无效的模板输出丢弃. |
| `destroy()` | 停止加载,取消计时器,删除听者和申报登记, 复制通话是安全的;后来的UI方法没有帮助. |
| `showLoading()` / `hideLoading()` | 手动使用 show/remove 装载状态和更新 `aria-busy`. 电话 `render()` 在手动加载后恢复物品. |
| `showError(message, details)` | 显示短信和实例本地复试按. |

搜索字段接受字符串,逗号分离的字符串或阵列. 忽略了字段周围的空白空间和空格字段入口;空格字域列表返回`name`. 跳过Missing/null值;零和错误仍然可搜索. 字段名称的地址是顶级属性,而不是嵌套路径.

```javascript
catalog.search('0', ['stock']);
catalog.search('electronics', 'name, category');
```

<a id="html-attributes"></a>
## HTML属性

| 属性 | 行为 |
| --- | --- |
| `data-swi-id` | 需要一个独特的实例标识符. |
| `data-swi-source` | 需要JSONURL. |
| `data-swi-page-size` | 有正整数,未删除默认到10 |
| `data-swi-search-key` | 搜索字段; 默认到 `name`. |
| `data-swi-template="item"` | 需要隐藏的模板元素. |
| `data-swi-value="item.prop"` | 模板根或后代的文字结合; missing/null 价值变得是空文本. |
| `data-swi-search-input` | 在此实例所拥有的可选输入. |
| `data-swi-search-action` | 选项按即时搜索. |
| `data-swi-pagination` | 选项导航目标属于本案. |

<a id="styling-and-accessibility"></a>
## 风格和可访问性

所有库 CSS 类都使用 `swi-` 预写 一般类别包括 `.swi-item`, `.swi-item-container`, `.swi-grid`, `.swi-search-input`, `.swi-pagination-btn`, `.swi-active`, `.swi-loading`, `.swi-empty-state`并且 `.swi-error`.

```css
.swi-item { border-radius: 8px; }
.swi-pagination-item.swi-active .swi-pagination-btn { background: #205a9b; }
```

SWI提供繁忙指标,status/error公告,当前页面语义,导航重点保留和减少运动风格. 在自定义模板中提供输入和可访问内容的标签. 键盘用户可以使用Tab导航本地按,并使用Enter或Space激活它们.

<a id="browser-support-and-examples"></a>
## 浏览器支持和示例

针对最新的两个版本的Chrome,Firefox,Safari和Edge. IE11是不支持的. 通过HTTP提供示例,以便JSON获取工作; `file://`不是支持的演示设置.

- [完整的演示](examples/demo.html)
- [声明例](examples/declarative.html)
- [方案示例](examples/programmatic.html)

<a id="development-and-release"></a>
## 开发和发布

使用Node.js 24和承诺的锁文件.

```bash
npm ci
npm run dev
npm run build
# Unit tests require explicit authorization under this workspace's AGENTS.md rule.
npm test
npm run verify:package
npm audit
```

构建输出由`dist/swi.js`和`dist/swi.css`组成. 在包装之前,`prepack`重建资产. 包验证检查了实际的球,CommonJS进口,CDN全球,CSS和两个启动模式,使用仅用于开发的DOM环境;它需要系统`tar`命令. 产量化检查测试,包装内容,依赖性建议以及承诺的分布一致性.

在发布之前,需要通过CII和Chrome,Firefox,Safari和Edge的实浏览器验证,包括键盘导航, error/retry,和拆除. 对于实际浏览器验证,DOM回归检查并非替代. 看看 [释放.md](RELEASE.md) 对检查清单和 [变化.md](CHANGELOG.md) 对于 1.1.0 验证变化. 发布是一个单独的授权释放行动.

<a id="license-and-contributions"></a>
## 许可证和捐款

麻省理工学院;见 [许可证](LICENSE). 提取请求是受欢迎的. 报告问题通过 [GitHub 问题追踪器](https://github.com/a-hakim/senangwebs-index/issues).
