# SenangWebs Index (SWI)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Cette traduction a été réalisée avec une assistance automatique. Le [README en anglais](README.md) fait référence. Les exemples de code et les identifiants de l’API sont conservés tels quels.

Une bibliothèque JavaScript de dépendance à temps d'exécution zéro pour les vues HTML paginées et recherchables à partir de données JSON.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Installation

```bash
npm install senangwebs-index
```

Le point d'entrée npm exporte le constructeur via CommonJS:

```javascript
const SenangWebsIndex = require('senangwebs-index');
// Or use the shorter constructor name:
const SWI = require('senangwebs-index');
```

Pour l'inclusion directe du navigateur, charger les deux actifs. Pin la version que vous avez validée au lieu d'utiliser `@latest` dans la production. La version 1.1.0 est la version inédite de ce référentiel; ses URL CDN deviennent disponibles après publication.

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.css">
<script src="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.js" defer></script>
```

Le paquet UMD expose `window.SenangWebsIndex`, son alias `window.SWI`, et `window.SWIDeclarativeHandler`. L'importation du constructeur CommonJS ne nécessite aucun DOM; la création d'une instance nécessite un DOM du navigateur. Les exportations ESM natives et les déclarations TypeScript ne sont pas incluses.

Utilisez `new SenangWebsIndex(options)` ou `new SWI(options)` dans le navigateur. Les deux noms font référence au même constructeur et acceptent les mêmes options. La source JavaScript exporte également `SWI` comme alias nommé pour les projets qui regroupent la source.

<a id="declarative-quick-start"></a>
## Déclaration rapide

Placez un modèle caché à l'intérieur d'une enveloppe. Les commandes de recherche et de pagination appartiennent à l'extérieur de cet emballage. Les liaisons insèrent du texte, y compris des caractères tels que `<` et `&`, sans l'interpréter comme HTML.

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

Les instances sont initialisées à la préparation du DOM. Les appels répétés à `SWIDeclarativeHandler.init()` réutilisent les instances existantes; appeler après avoir ajouté dynamiquement le marquage déclaratif. Les identifiants doivent être uniques. Les instances nichées doivent être en dehors de l'emballage de leur parent.

```javascript
SWIDeclarativeHandler.init();
const products = SWIDeclarativeHandler.getInstance('products');
products.ready.then(() => products.search('electronics')).catch(console.error);
// products.destroy() unregisters the instance and preserves its template for reinitialization.
// SWIDeclarativeHandler.destroyAll() destroys all registered instances.
```

<a id="programmatic-quick-start"></a>
## Début rapide du programme

Créer des commandes avant de construire l'instance. Le `container` ne désigne que la zone que le SWI peut remplacer. Ce modèle DOM utilise `textContent` pour rendre les données non fiables en toute sécurité.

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

`ready` se résolve à l'instance initialement. Les défaillances de récupération, JSON, ensemble de données et modèle initial le rejettent et affichent un état d'erreur. La bibliothèque observe le rejet à l'intérieur pour empêcher une initialisation non surveillée de produire un rejet non traité; les appelants peuvent toujours le saisir. Cliquez sur Retry pour recharger uniquement cette instance et remplacer sa promesse `ready`. La destruction d'une instance en attente rejette la préparation avec `AbortError` et empêche le rendu tardif.

## Options

| Option | Vérités acceptées | Le comportement |
| --- | --- | --- |
| `container` | Sélecteur CSS ou DOM `Element` | Il est nécessaire; les éléments rendus et les états remplacent son contenu. |
| `data` | Array d'objets non nuls ou URL JSON non vide | Il est nécessaire, chaque dossier est validé. Les séquences sont copiées à peu de profondeur. Les réponses à distance doivent être efficaces et contenir un tableau. |
| `itemTemplate` | La fonction qui renvoie un `Element` ou chaîne HTML | Retour à un élément séparé par élément ou une chaîne non vide avec exactement un élément racine. |
| `search` | Objet de boole ou de configuration | Désactivé par défaut; un objet le permet à moins que `enabled: false`. |
| `pagination` | Objet de boole ou de configuration | Désactivé par défaut; un objet le permet à moins que `enabled: false`. |

Prise en charge de la configuration de recherche `selector` (une entrée ou un emballage contenant une text/search entrée), `searchKey` (par défaut) `name`), `inputElement`, et facultatif `actionElement`. Les événements d'entrée de recherche se débattent pendant 300 ms; les clics d'action recherchent immédiatement et annulent le débattement en attente. `search: true` seule ne crée pas d'entrée. Les sélecteurs et les références d'éléments doivent se résoudre en dehors du conteneur d'élément rendu.

Prise en charge de la configuration des pages `selector`, direct `containerElement`, et `itemsPerPage` (par défaut 10). Les tailles de page doivent être des nombres entiers sûrs positifs. `pagination: true` coupe le jeu de données sans créer de contrôles; fournir une cible pour afficher la navigation. Affichages de navigation first/last pages et jusqu'à deux voisins de chaque côté de la page actuelle, avec ellipses.

Les chaînes HTML sont ** marquage fiable**. SWI ne les désinfecte pas. Ne jamais interpoler JSON non fiable directement dans des chaînes; préférer les modèles DOM avec `textContent`. Les liaisons déclaratives et les messages générés par la bibliothèque insèrent toujours du texte.

<a id="methods-and-lifecycle"></a>
## Méthodes et cycle de vie

| Interface | Le comportement |
| --- | --- |
| `ready` | Promesse pour l'initialisation ou la réessaye actuelle. |
| `search(query, searchKey)` | Recherche de sous-chaîne insensible au cas dans les champs configurés; réinitialise la page à 1. Les requêtes vides restaurent tous les enregistrements. Les champs facultatifs s'appliquent à cet appel. |
| `goToPage(page)` | Naviger vers une page entière lorsque la pagination est activée; invalid/out-of-range les entrées sont ignorées. |
| `render()` | Reconstruire la vue actuelle. La sortie de modèle invalide est lancée avant de remplacer la vue rendue précédente. |
| `destroy()` | Aborter le chargement, annuler les temporisateurs, supprimer les auditeurs et l'enregistrement déclaratif, et effacer la vue propriétaire. Les appels répétés sont sûrs; les méthodes ultérieures de l'interface utilisateur ne font rien. |
| `showLoading()` / `hideLoading()` | À la main show/remove l'état de chargement et la mise à jour `aria-busy`. Appelez `render()` après chargement manuel pour restaurer les articles. |
| `showError(message, details)` | Afficher des messages texte et un bouton de retrait local d'instance. |

Les champs de recherche acceptent une chaîne, une chaîne séparée par des virgules ou un tableau. L'espace blanc autour des champs et les entrées de champs vides sont ignorés; une liste de champs vide revient à `name`. Les valeurs Missing/null sont ignorées; les valeurs zéro et fausse restent recherchables. Les noms de champs s'adressent aux propriétés de haut niveau, pas aux chemins encastrés.

```javascript
catalog.search('0', ['stock']);
catalog.search('electronics', 'name, category');
```

<a id="html-attributes"></a>
## Attributs HTML

| Attribut | Le comportement |
| --- | --- |
| `data-swi-id` | Identificateur unique d'instance requis. |
| `data-swi-source` | URL JSON requise. |
| `data-swi-page-size` | chiffres entiers positifs; les défauts omis à 10. |
| `data-swi-search-key` | champs de recherche; par défaut `name`. |
| `data-swi-template="item"` | élément de modèle caché requis |
| `data-swi-value="item.prop"` | Le texte liant sur la racine ou les descendants du modèle; missing/null Les valeurs deviennent un texte vide. |
| `data-swi-search-input` | Entrée facultative détenue par cette instance. |
| `data-swi-search-action` | Bouton facultatif pour une recherche immédiate. |
| `data-swi-pagination` | Cible de navigation facultative détenue par cette instance. |

<a id="styling-and-accessibility"></a>
## Le style et l'accessibilité

Toutes les classes CSS de bibliothèque utilisent le `swi-` préfixe. Les classes communes comprennent: `.swi-item`, `.swi-item-container`, `.swi-grid`, `.swi-search-input`, `.swi-pagination-btn`, `.swi-active`, `.swi-loading`, `.swi-empty-state`, et `.swi-error`.

```css
.swi-item { border-radius: 8px; }
.swi-pagination-item.swi-active .swi-pagination-btn { background: #205a9b; }
```

SWI fournit des indicateurs d'occupation, des annonces status/error, la sémantique de la page actuelle, la rétention de l'orientation de la navigation et le style à motion réduite. Fournir des étiquettes pour vos entrées et le contenu accessible dans des modèles personnalisés. Les utilisateurs de clavier peuvent naviguer sur les boutons natifs à l'aide de Tab et les activer à l'utilisation d'Enter ou d'Espace.

<a id="browser-support-and-examples"></a>
## Soutien au navigateur et exemples

Tirez sur les deux dernières versions de Chrome, Firefox, Safari et Edge. IE11 est non pris en charge. Servez des exemples sur HTTP afin que JSON apporte du travail; `file://` n'est pas une configuration de démonstration prise en charge.

- [Completé démo](examples/demo.html)
- [Exemple déclaratif](examples/declarative.html)
- [ Exemple de programme](examples/programmatic.html)

<a id="development-and-release"></a>
## Développement et libération

Utilisez Node.js 24 et le fichier verrouillé engagé.

```bash
npm ci
npm run dev
npm run build
# Unit tests require explicit authorization under this workspace's AGENTS.md rule.
npm test
npm run verify:package
npm audit
```

La sortie de construction est constituée de `dist/swi.js` et `dist/swi.css`. `prepack` reconstruit les actifs avant l'emballage. La vérification des paquets inspecte le tarball réel, l'importation CommonJS, les globes CDN, CSS et les deux modes d'initialisation en utilisant un environnement DOM uniquement destiné au développement; elle nécessite la commande `tar` du système. L'IC vérifie les tests, le contenu des emballages, les avis de dépendance et la cohérence de la distribution engagée.

Avant de publier, il est nécessaire de passer le CI et la validation du navigateur réel dans Chrome, Firefox, Safari et Edge, y compris la navigation sur clavier, error/retry, et le déchirement. Les vérifications de régression DOM ne remplacent pas la validation en navigateur réel. Vous voyez ? [RELEASE.md](RELEASE.md) pour la liste de contrôle et [Le changement](CHANGELOG.md) pour les modifications de validation 1.1.0. La publication est une action de libération autorisée distincte.

<a id="license-and-contributions"></a>
## Licence et cotisations

MIT; voir [LICENSE](LICENSE). Les demandes de retrait sont les bienvenues. Rapportez les problèmes à l'aide du traqueur de problèmes [GitHub](https://github.com/a-hakim/senangwebs-index/issues).
