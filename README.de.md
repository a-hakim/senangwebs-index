# SenangWebs Index (SWI)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Diese Übersetzung wurde maschinell unterstützt. Das [englische README](README.md) ist die maßgebliche Referenz. Codebeispiele und API-Bezeichner bleiben unverändert.

Eine JavaScript-Bibliothek mit null Laufzeit-Abhängigkeit für durchsuchbare, paginierte HTML-Ansichten aus JSON-Daten.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Installation

```bash
npm install senangwebs-index
```

Der Npm-Eingangspunkt exportiert den Konstruktor über CommonJS:

```javascript
const SenangWebsIndex = require('senangwebs-index');
// Or use the shorter constructor name:
const SWI = require('senangwebs-index');
```

Für die direkte Browser-Inklusion laden Sie beide Assets. Schließen Sie die von Ihnen validierte Version anstatt `@latest` in der Produktion zu verwenden. Version 1.1.0 ist die unveröffentlichte Version in diesem Repository; seine CDN-URLs werden nach der Veröffentlichung verfügbar.

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.css">
<script src="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.js" defer></script>
```

Das UMD-Bündel zeigt `window.SenangWebsIndex`, seine Alias `window.SWI`und `window.SWIDeclarativeHandler`. Das Import des CommonJS-Konstruktors erfordert kein DOM; die Erstellung einer Instanz erfordert ein Browser-DOM. Native ESM-Exporte und TypeScript-Erklärungen sind nicht enthalten.

Verwenden Sie entweder `new SenangWebsIndex(options)` oder `new SWI(options)` im Browser. Beide Namen beziehen sich auf den gleichen Konstruktor und akzeptieren die gleichen Optionen. Die JavaScript-Quelle exportiert auch `SWI` als benannte Alias für Projekte, die die Quelle bündeln.

<a id="declarative-quick-start"></a>
## Erläuterung schneller Start

Stellen Sie eine verborgene Vorlage in einem Gegenstandsverpackung. Die Such- und Pagingsteuerungen gehören außerhalb dieses Umschlags. Bindungen geben Text ein, einschließlich Zeichen wie `<` und `&`, ohne es als HTML zu interpretieren.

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

Instanzen werden bei der Bereitschaft des DOM initialisiert. Wiederholte Anrufe an `SWIDeclarativeHandler.init()` wiederverwenden bestehende Instanzen; rufen Sie sie nach dynamischem Hinzufügen der deklarativen Markup. Die Identifikatoren müssen einzigartig sein. Die eingetretenen Instanzen müssen außerhalb der Verpackung der Gegenstände ihres Elternteils liegen.

```javascript
SWIDeclarativeHandler.init();
const products = SWIDeclarativeHandler.getInstance('products');
products.ready.then(() => products.search('electronics')).catch(console.error);
// products.destroy() unregisters the instance and preserves its template for reinitialization.
// SWIDeclarativeHandler.destroyAll() destroys all registered instances.
```

<a id="programmatic-quick-start"></a>
## Programmatischer Schnellstart

Erstellen Sie Kontrollen, bevor Sie die Instanz erstellen. `container` identifiziert nur die Fläche, die SWI ersetzen kann. Diese DOM-Vorlage verwendet `textContent`, um unzuverlässige Daten sicher darzustellen.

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

`ready` löst sich auf die initialisierte Instanz. Die Fehler bei Fetch, JSON, Datensatz und ersten Vorlagenfehler werden abgelehnt und ein Fehlerzustand angezeigt. Die Bibliothek beobachtet die Ablehnung intern, um zu verhindern, dass eine unbeaufsichtigte Initialisierung eine unbehandelte Ablehnung hervorruft; Anrufer können sie immer noch erfassen. Wenn Sie auf Retry klicken, wird nur diese Instanz neu geladen und ersetzt das `ready`-Versprechen. Die Zerstörung einer anhängigen Instanz lehnt die Bereitschaft mit `AbortError` ab und verhindert eine verspätete Darstellung.

<a id="options"></a>
## Optionen

| Auswahl | Akzeptierte Werte | Verhalten |
| --- | --- | --- |
| `container` | CSS-Selektor oder DOM `Element` | Erforderlich; erstellte Gegenstände und Zustände ersetzen ihren Inhalt. |
| `data` | Array von nicht-Null-Objekten oder nicht leeren JSON URL | Erforderlich; jeder Bericht ist validiert. Die Arrays sind oberflächlich kopiert. Die Fernantworten müssen erfolgreich sein und ein Array enthalten. |
| `itemTemplate` | Funktion, die eine `Element` oder HTML-String | Erforderlich; ein separates Element pro Punkt oder eine nicht leere Zeichenfolge mit genau einem Wurzelelement zurückgeben. |
| `search` | Boolean- oder Konfigurationsobjekt | Standardmäßig deaktiviert; ein Objekt aktiviert es, wenn `enabled: false`. |
| `pagination` | Boolean- oder Konfigurationsobjekt | Standardmäßig deaktiviert; ein Objekt aktiviert es, wenn `enabled: false`. |

Unterstützung von Suchkonfiguration `selector` (ein Eingang oder ein Umschlag mit einem text/search Eingabe) `searchKey` (Standard) `name`), `inputElement`, und optional `actionElement`. Such Eingabe-Ereignisse dauern 300 ms; Aktionsklicks suchen sofort und stornieren die laufende Debuse. `search: true` Alleine erzeugt keine Eingabe. Die Auswahl- und Elementeverweise müssen sich außerhalb des abgebildeten Artikelbehälters abspielen.

Unterstützung von Pagina-Konfigurationen `selector`, direkt `containerElement`und `itemsPerPage` (Standard 10) Seitengrößen müssen positive sichere ganze Zahlen sein. `pagination: true` Schnitt der Datensätze ohne die Schaffung von Steuerungen; ein Ziel zur Anzeige der Navigation. Navigationsanzeigen first/last Seiten und bis zu zwei Nachbarn auf jeder Seite der aktuellen Seite mit Ellips.

Die HTML-Strings sind **verlässliche Markup**. SWI entwässert sie nicht. Interpolieren Sie niemals unzuverlässige JSON direkt in Strings; bevorzugen Sie DOM-Vorlagen mit `textContent`. Die Erklärung und die von der Bibliothek erzeugten Nachrichten fügen immer Text ein.

<a id="methods-and-lifecycle"></a>
## Methoden und Lebenszyklus

| Schnittstelle | Verhalten |
| --- | --- |
| `ready` | Versprechen für die aktuelle Initialisierung oder Neuerversuch. |
| `search(query, searchKey)` | Fallunempfindliche Unterstringsuche über konfigurierte Felder hinweg; Setz die Seite auf 1. Leere Abfragen wiederherstellen alle Aufzeichnungen. Für diesen Anruf gelten optionale Felder. |
| `goToPage(page)` | Wenn die Paginierung aktiviert ist, navigieren Sie auf eine ganze Seite. invalid/out-of-range Die Eingaben werden ignoriert. |
| `render()` | Wiederaufbau der aktuellen Ansicht. Unzulässige Vorlage-Ausgabe wird vor der Ersetzung der vorherigen dargestellten Ansicht geworfen. |
| `destroy()` | Abort-Lade, Stornierung von Timern, Entfernung von Hörern und Erklärungsergebnissen und Löschung der Eigentumsansicht. Wiederholte Anrufe sind sicher; spätere Benutzeroberfläche tun nichts. |
| `showLoading()` / `hideLoading()` | Handschrift show/remove der Belastungszustand und die Aktualisierung `aria-busy`. Ruf . `render()` nach manueller Belastung zur Wiederherstellung von Gegenständen. |
| `showError(message, details)` | Anzeigen von Textnachrichten und einer instantiellen lokalen Retry-Taste. |

Suchfelder akzeptieren eine Zeichenfolge, eine durch Komma getrennte Zeichenfolge oder ein Array. Weißraum um Felder und leere Feld-Einträge werden ignoriert; eine leere Feldliste fällt auf `name` zurück. Die Missing/null-Werte werden übersprungen; Null und Falsch bleiben nachvollziehbar. Feldnamen adressieren Eigenschaften der obersten Ebene, nicht verschachtelte Wege.

```javascript
catalog.search('0', ['stock']);
catalog.search('electronics', 'name, category');
```

<a id="html-attributes"></a>
## HTML-Attribute

| Eigenschaft | Verhalten |
| --- | --- |
| `data-swi-id` | Einzigartiger Instanzidentifikator erforderlich. |
| `data-swi-source` | erforderliche JSON-URL. |
| `data-swi-page-size` | Positive ganze Zahlen; Ausgegebenenfalls bis 10. |
| `data-swi-search-key` | Suchfelder; Standard für `name`. |
| `data-swi-template="item"` | Notwendiges verstecktes Vorlageelement. |
| `data-swi-value="item.prop"` | Textbindung auf der Wurzel oder den Nachkommen der Vorlage; missing/null Werte werden zu leerem Text. |
| `data-swi-search-input` | Optional Eingabe, die dieser Instanz gehört. |
| `data-swi-search-action` | Optionelle Taste für sofortige Suche. |
| `data-swi-pagination` | Optional Navigationsziel, das dieser Fall gehört. |

<a id="styling-and-accessibility"></a>
## Styling und Zugänglichkeit

Alle CSS-Klassen der Bibliothek verwenden die `swi-` Vorzeichen. Zu den allgemeinen Klassen gehören: `.swi-item`, `.swi-item-container`, `.swi-grid`, `.swi-search-input`, `.swi-pagination-btn`, `.swi-active`, `.swi-loading`, `.swi-empty-state`und `.swi-error`.

```css
.swi-item { border-radius: 8px; }
.swi-pagination-item.swi-active .swi-pagination-btn { background: #205a9b; }
```

SWI liefert Bewegungsindikatoren, status/error-Ankündigungen, Semantik für aktuelle Seiten, Navigationsfokus-Retention und reduziertes Motion-Styling. Bereitstellen Sie Etiketten für Ihre Eingabe und zugängliche Inhalte in benutzerdefinierten Vorlagen. Tastaturbenutzer können mit Tab die nativen Tasten navigieren und sie mit Enter oder Space aktivieren.

<a id="browser-support-and-examples"></a>
## Browserunterstützung und Beispiele

Ziel sind die beiden neuesten Versionen von Chrome, Firefox, Safari und Edge. IE11 wird nicht unterstützt. Servieren Sie Beispiele über HTTP, so dass JSON Arbeit holt; `file://` ist kein unterstütztes Demo-Setup.

- [ Vollständige Demo](examples/demo.html)
- [Erklärendes Beispiel](examples/declarative.html)
- [ Programmbeispiel](examples/programmatic.html)

<a id="development-and-release"></a>
## Entwicklung und Veröffentlichung

Nutzen Sie Node.js 24 und die verpflichte Schließdatei.

```bash
npm ci
npm run dev
npm run build
# Unit tests require explicit authorization under this workspace's AGENTS.md rule.
npm test
npm run verify:package
npm audit
```

Die Ausgabe besteht aus `dist/swi.js` und `dist/swi.css`. `prepack` baut die Vermögenswerte vor der Verpackung wieder auf. Die Paketverifizierung überprüft den tatsächlichen Tarball, CommonJS-Import, CDN-Globals, CSS und beide Initialisierungsmodi mit einer nur für die Entwicklung verwendeten DOM-Umgebung; es erfordert den Systembefehl `tar`. Die CI prüft Tests, den Inhalt der Packungen, Abhängigkeitsberichte und die verpflichten Vertriebskonsistenz.

Vor der Veröffentlichung müssen Sie die Übergabe von CI und die Validierung des realen Browsers in Chrome, Firefox, Safari und Edge erfordern, einschließlich der Tastaturnavigation. error/retryUnd das Teardown. DOM-Regressionsprüfungen ersetzen die Validierung im realen Browser nicht. Siehst du ? [Release.md](RELEASE.md) für die Checkliste und [CHANGELOG.md](CHANGELOG.md) für 1.1.0 Validierungsänderungen. Die Veröffentlichung ist eine separate, autorisierte Freigabeaktion.

<a id="license-and-contributions"></a>
## Lizenz und Beiträge

MIT; siehe [LICENSE](LICENSE). Anfragen sind willkommen. Berichte über Probleme durch den [GitHub-Emissionsverfolgungsgerät](https://github.com/a-hakim/senangwebs-index/issues).
