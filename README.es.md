# SenangWebs Index (SWI)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta traducción se ha realizado con ayuda de traducción automática. El [README en inglés](README.md) es la fuente de referencia. Los ejemplos de código y los identificadores de la API se conservan sin cambios.

Una biblioteca de JavaScript con dependencia de tiempo de ejecución cero para visualizaciones HTML en páginas de búsqueda a partir de datos JSON.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<a id="installation"></a>
## Instalación

```bash
npm install senangwebs-index
```

El punto de entrada npm exporta el constructor a través de CommonJS:

```javascript
const SenangWebsIndex = require('senangwebs-index');
// Or use the shorter constructor name:
const SWI = require('senangwebs-index');
```

Para la inclusión directa del navegador, cargue ambos activos. Pinta la versión que ha validado en lugar de utilizar `@latest` en producción. La versión 1.1.0 es la versión no publicada en este repositorio; sus URL de CDN se vuelven disponibles después de su publicación.

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.css">
<script src="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.js" defer></script>
```

El paquete UMD expone `window.SenangWebsIndex`, su alias `window.SWI`, y `window.SWIDeclarativeHandler`. Importar el constructor CommonJS no requiere DOM; crear una instancia requiere un DOM del navegador. No se incluyen las exportaciones nativas de ESM y las declaraciones de TypeScript.

Utilice `new SenangWebsIndex(options)` o `new SWI(options)` en el navegador. Ambos nombres se refieren al mismo constructor y aceptan las mismas opciones. La fuente JavaScript también exporta `SWI` como alias para proyectos que agrupan la fuente.

<a id="declarative-quick-start"></a>
## Inicio rápido de la declaración

Coloque una plantilla oculta dentro de un envase de artículos. Los controles de búsqueda y paginado pertenecen fuera de esa envoltura. Los enlaces insertan texto, incluidos caracteres como `<` y `&`, sin interpretarlo como HTML.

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

Las instancias se inicializan en la preparación de DOM. Llamadas repetidas a `SWIDeclarativeHandler.init()` reutilizar instancias existentes; llamarlo después de añadir marcado declarativo dinámicamente. Los identificadores deben ser únicos. Las instancias anidadas deben estar fuera del envase de los artículos de sus padres.

```javascript
SWIDeclarativeHandler.init();
const products = SWIDeclarativeHandler.getInstance('products');
products.ready.then(() => products.search('electronics')).catch(console.error);
// products.destroy() unregisters the instance and preserves its template for reinitialization.
// SWIDeclarativeHandler.destroyAll() destroys all registered instances.
```

<a id="programmatic-quick-start"></a>
## Programación de inicio rápido

Crear controles antes de construir la instancia. El `container` solo identifica el área que puede reemplazar el SWI. Esta plantilla DOM utiliza `textContent` para renderizar datos no fiables de forma segura.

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

`ready` se resuelve a la instancia iniciada. Los fracasos de Fetch, JSON, conjunto de datos y plantilla inicial lo rechazan y muestran un estado de error. La biblioteca observa el rechazo internamente para evitar que la inicialización sin supervisión produzca un rechazo no manejado; los llamadores aún pueden atraparlo. Hacer clic en Retry recarga sólo esta instancia y reemplaza su promesa `ready`. La destrucción de una instancia pendiente rechaza la preparación con `AbortError` y evita la representación tardía.

<a id="options"></a>
## Opciones

| Opción | Valores aceptados | El comportamiento |
| --- | --- | --- |
| `container` | Selector CSS o DOM `Element` | Se requiere; los artículos y estados renderizados reemplazan su contenido. |
| `data` | Array de objetos no nulos o URL JSON no vacía | Se requiere; todos los registros están validados. Las matrices están copiadas a poca profundidad. Las respuestas remotas deben ser exitosas y contener una matriz. |
| `itemTemplate` | Función que devuelve un `Element` o una cadena de HTML | Requerido; devuelva un elemento separado por elemento o una cadena no vacía con exactamente un elemento raíz. |
| `search` | Objeto booleano o de configuración | Desactivado por defecto; un objeto lo habilita a menos que `enabled: false`. |
| `pagination` | Objeto booleano o de configuración | Desactivado por defecto; un objeto lo habilita a menos que `enabled: false`. |

Soporta configuración de búsqueda `selector` (una entrada o un envase que contenga una text/search de entrada), `searchKey` (por defecto) `name`), `inputElement`, y opcional `actionElement`. Los eventos de entrada de búsqueda se desactivan durante 300 ms; los clics de acción buscan inmediatamente y cancelan la desactivación pendiente. `search: true` por sí solo no crea una entrada. Los selectores y las referencias de los elementos deben resolverse fuera del contenedor de los elementos representados.

Soporta configuración de páginas `selector`, directo `containerElement`, y `itemsPerPage` (por defecto 10). Los tamaños de las páginas deben ser números enteros seguros positivos. `pagination: true` cortar el conjunto de datos sin crear controles; proporcionar un objetivo para mostrar la navegación. Muestras de navegación first/last páginas y hasta dos vecinos a cada lado de la página actual, con elípcias.

Las cadenas de HTML son ** marcado con confianza**. SWI no los desinfecta. Nunca interpolar JSON no confiable directamente en cadenas; prefiere plantillas DOM con `textContent`. Los enlaces declarativos y los mensajes generados por la biblioteca siempre insertan texto.

<a id="methods-and-lifecycle"></a>
## Métodos y ciclo de vida

| Interfaz | El comportamiento |
| --- | --- |
| `ready` | Prometimiento para la inicialización actual o la nueva prueba. |
| `search(query, searchKey)` | búsqueda de substring insensible al caso en los campos configurados; restablezca la página a 1. Las consultas vacías restauran todos los registros. Se aplicarán campos opcionales a esa llamada. |
| `goToPage(page)` | Navegar a una página de números enteros cuando se habilita la paginado; invalid/out-of-range las entradas son ignoradas. |
| `render()` | Reconstruir la vista actual. La salida de plantilla inválida se lanza antes de reemplazar la vista renderizada anterior. |
| `destroy()` | Abort carga, cancelar temporizadores, eliminar escuchadores y registro declarativo, y limpiar la vista propiedad. Las llamadas repetidas son seguras; los métodos de interfaz de usuario posteriores no hacen nada. |
| `showLoading()` / `hideLoading()` | Manualmente show/remove Estado de carga y actualización `aria-busy`. Llamó `render()` después de la carga manual para restaurar los artículos. |
| `showError(message, details)` | Display de mensajes de texto y un botón de Retry local de instancia. |

Los campos de búsqueda aceptan una cadena, una cadena separada por comas o una matriz. El espacio blanco alrededor de los campos y las entradas de campo vacío se ignoran; una lista de campos vacíos vuelve a `name`. Se omiten los valores Missing/null; el cero y el falso siguen siendo buscables. Los nombres de campo se refieren a las propiedades de nivel superior, no a los caminos anidados.

```javascript
catalog.search('0', ['stock']);
catalog.search('electronics', 'name, category');
```

<a id="html-attributes"></a>
## Los atributos de HTML

| El atributo | El comportamiento |
| --- | --- |
| `data-swi-id` | Se requiere un identificador de instancia único. |
| `data-swi-source` | URL JSON requerida. |
| `data-swi-page-size` | Cifras enteras positivas; se omiten los valores predeterminados hasta 10. |
| `data-swi-search-key` | Los campos de búsqueda; `name`. |
| `data-swi-template="item"` | Se requiere un elemento de plantilla oculto. |
| `data-swi-value="item.prop"` | Enlace de texto en la raíz o descendentes de la plantilla; missing/null los valores se vuelven texto vacío. |
| `data-swi-search-input` | Entrada opcional propiedad de esta instancia. |
| `data-swi-search-action` | Botón opcional para la búsqueda inmediata. |
| `data-swi-pagination` | Objetivo de navegación opcional propiedad de esta instancia. |

<a id="styling-and-accessibility"></a>
## Estilo y accesibilidad

Todas las clases de CSS de la biblioteca utilizan el `swi-` El prefijo. Las clases comunes incluyen: `.swi-item`, `.swi-item-container`, `.swi-grid`, `.swi-search-input`, `.swi-pagination-btn`, `.swi-active`, `.swi-loading`, `.swi-empty-state`, y `.swi-error`.

```css
.swi-item { border-radius: 8px; }
.swi-pagination-item.swi-active .swi-pagination-btn { background: #205a9b; }
```

SWI proporciona indicadores de actividad, anuncios status/error, semántica de páginas actuales, retención de enfoque de navegación y estilo de movimiento reducido. Proporcione etiquetas para sus entradas y contenido accesible en plantillas personalizadas. Los usuarios de teclado pueden navegar por los botones nativos utilizando Tab y activarlos usando Enter o Space.

<a id="browser-support-and-examples"></a>
## Soporte de navegador y ejemplos

Apuntar a las dos últimas versiones de Chrome, Firefox, Safari y Edge. IE11 no es compatible. Servir ejemplos sobre HTTP para que JSON obtenga trabajo; `file://` no es una configuración de demostración compatible.

- [Completo demo](examples/demo.html)
- [Ejemplo declarativo](examples/declarative.html)
- [ Ejemplo programático](examples/programmatic.html)

<a id="development-and-release"></a>
## Desarrollo y liberación

Use Node.js 24 y el archivo de bloqueo comprometido.

```bash
npm ci
npm run dev
npm run build
# Unit tests require explicit authorization under this workspace's AGENTS.md rule.
npm test
npm run verify:package
npm audit
```

La salida de construcción consiste en `dist/swi.js` y `dist/swi.css`. `prepack` reconstruye los activos antes de empacarlos. La verificación de paquetes inspecciona el tarball real, la importación de CommonJS, los CDN globales, CSS y ambos modos de inicialización utilizando un entorno DOM solo para desarrollo; requiere el comando `tar` del sistema. El CI comprueba las pruebas, el contenido del paquete, los avisos de dependencia y la consistencia de la distribución comprometida.

Antes de publicar, requiere pasar el CI y la validación del navegador real en Chrome, Firefox, Safari y Edge, incluida la navegación por teclado, error/retry, y la destrucción. Las verificaciones de regresión DOM no sustituyen la validación en el navegador real. Veamos . [RELEASE.md](RELEASE.md) para la lista de verificación y [CHANGELOG.md](CHANGELOG.md) para los cambios de validación 1.1.0. La publicación es una acción de liberación autorizada por separado.

<a id="license-and-contributions"></a>
## Licencia y contribuciones

MIT; véase [LICENSE](LICENSE). Las solicitudes de retirada son bienvenidas. Reporte los problemas a través del rastreador de temas [GitHub](https://github.com/a-hakim/senangwebs-index/issues).
