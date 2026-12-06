# SenangWebs Index (SWI)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta tradução foi feita com auxílio de tradução automática. O [README em inglês](README.md) é a referência principal. Os exemplos de código e os identificadores da API foram mantidos sem alterações.

Uma biblioteca JavaScript com dependência de tempo de execução zero para visualizações HTML paginadas e pesquisáveis a partir de dados JSON.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<a id="installation"></a>
## Instalação

```bash
npm install senangwebs-index
```

O ponto de entrada npm exporta o constructor através do CommonJS:

```javascript
const SenangWebsIndex = require('senangwebs-index');
// Or use the shorter constructor name:
const SWI = require('senangwebs-index');
```

Para inclusão direta do navegador, carregue ambos os ativos. Aplique a versão que validou em vez de utilizar o `@latest` na produção. A versão 1.1.0 é a versão inédita neste repositório; os seus URLs CDN ficam disponíveis após a publicação.

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.css">
<script src="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.js" defer></script>
```

O pacote UMD expõe `window.SenangWebsIndex`, por alias `window.SWI`, e `window.SWIDeclarativeHandler`. Importar o constructor CommonJS não requer DOM; criar uma instância requer um browser DOM. As exportações nativas do ESM e as declarações TypeScript não estão incluídas.

Use o `new SenangWebsIndex(options)` ou `new SWI(options)` no navegador. Ambos os nomes se referem ao mesmo constructor e aceitam as mesmas opções. A fonte JavaScript também exporta `SWI` como um alias nomeado para projetos que agrupam a fonte.

<a id="declarative-quick-start"></a>
## Iniciação rápida declarativa

Colocar um modelo oculto dentro de uma embalagem de itens. Os controles de pesquisa e paginamento pertencem para fora daquele envelope. As ligações inserem texto, incluindo caracteres como `<` e `&`, sem interpretá-lo como HTML.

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

Inicialização de instâncias na preparação do DOM. Chamadas repetidas para `SWIDeclarativeHandler.init()` reutilizar instâncias existentes; chamá-lo depois de adicionar a marcação declarativa dinamicamente. Os identificadores devem ser únicos. As instâncias aninhadas devem estar fora da embalagem do produto dos seus pais.

```javascript
SWIDeclarativeHandler.init();
const products = SWIDeclarativeHandler.getInstance('products');
products.ready.then(() => products.search('electronics')).catch(console.error);
// products.destroy() unregisters the instance and preserves its template for reinitialization.
// SWIDeclarativeHandler.destroyAll() destroys all registered instances.
```

<a id="programmatic-quick-start"></a>
## Programação de início rápido

Crie controles antes de construir a instância. O `container` identifica apenas a área que o SWI pode substituir. Este modelo DOM utiliza o `textContent` para render dados não confiáveis de forma segura.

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

`ready` resolve-se para a instância iniciada. Fetch, JSON, conjunto de dados e falhas iniciais do modelo rejeitam e exibem um estado de erro. A biblioteca observa a rejeição internamente para evitar que a inicialização não supervisionada produz uma rejeição não manipulada; os chamadores ainda podem pegá-la. Clicar em Retry recarrega apenas esta instância e substitui a sua promessa `ready`. A destruição de uma instância pendente rejeita a prontidão com o `AbortError` e impede o render tardío.

<a id="options"></a>
## Opções

| Opção | Valores aceitos | Comportamento |
| --- | --- | --- |
| `container` | Selector CSS ou DOM `Element` | Requerido; os itens e estados renderizados substituem o seu conteúdo. |
| `data` | Array de objetos não nulos ou URL JSON não vazio | Requerido; cada registro é validado. Os conjuntos são copiados superficialmente. As respostas remotas devem ser bem-sucedidas e conter uma matriz. |
| `itemTemplate` | Função que retorna um `Element` ou string HTML | Requerido; devolver um elemento separado por item ou uma cadeia não vazia com exatamente um elemento raiz. |
| `search` | Objeto de configuração ou booleano | Desativado por padrão; um objeto o habilita, a menos que `enabled: false`. |
| `pagination` | Objeto de configuração ou booleano | Desativado por padrão; um objeto o habilita, a menos que `enabled: false`. |

Suporte de configuração de pesquisa `selector` (uma entrada ou um envelope que contenha uma text/search entrada), `searchKey` (default) `name`), `inputElement`, e opcionais `actionElement`. Os eventos de entrada de busca deponham durante 300ms; cliques de ação buscam imediatamente e cancelam o deponhamento pendente. `search: true` Só não cria uma entrada. Os selectores e as referências de elementos devem resolver-se fora do recipiente de artigos representados.

Suporte de configuração de página `selector`, direto `containerElement`, e `itemsPerPage` (default 10). Os tamanhos das páginas devem ser números inteiros seguros positivos. `pagination: true` Cortar o conjunto de dados sem criar controles; fornecer um alvo para exibir a navegação. Exposições de navegação first/last páginas e até dois vizinhos de cada lado da página atual, com elípcias.

As cadeias de HTML são ** marcas confiáveis**. O SWI não os desinfecta. Nunca interpole JSON não confiável diretamente em cadeias; prefira modelos DOM com `textContent`. Os vínculos declarativos e as mensagens geradas pela biblioteca inserem sempre texto.

<a id="methods-and-lifecycle"></a>
## Métodos e ciclo de vida

| Interface | Comportamento |
| --- | --- |
| `ready` | Promessa para a inicialização atual ou retentação. |
| `search(query, searchKey)` | Pesquisa de substring insensivel de caso em campos configurados; Reseta a página para 1. Pesquisas vazias restauram todos os registos. Os campos opcionais aplicam-se a essa chamada. |
| `goToPage(page)` | Navegar para uma página inteira quando a pagination está habilitada; invalid/out-of-range As entradas são ignoradas. |
| `render()` | Reconstruir a visão atual. Output de modelo inválido é lançado antes de substituir a visão anterior. |
| `destroy()` | Abortar o carregamento, cancelar temporizadores, remover ouvintes e registro declarativo, e limpar a visão de propriedade. As chamadas repetidas são seguras; os métodos posteriores de interface não fazem nada. |
| `showLoading()` / `hideLoading()` | Manualmente show/remove Estado de carga e atualização `aria-busy`. Liga-me `render()` após carregamento manual para restaurar os itens. |
| `showError(message, details)` | Exibir mensagens de texto e um botão Retry local. |

Os campos de pesquisa aceitam uma cadeia, uma cadeia separada por vírgula ou uma matriz. O espaço branco em torno dos campos e as entradas de campos vazios são ignorados; uma lista de campos vazio volta para `name`. Os valores Missing/null são ignorados; o zero e o falso permanecem pesquisáveis. Os nomes de campos dirigem-se a propriedades de nível superior, não a caminhos aninhados.

```javascript
catalog.search('0', ['stock']);
catalog.search('electronics', 'name, category');
```

<a id="html-attributes"></a>
## Atributos HTML

| Atributo | Comportamento |
| --- | --- |
| `data-swi-id` | Identificador de instância único necessário. |
| `data-swi-source` | Requerido URL JSON. |
| `data-swi-page-size` | Números inteiros positivos; omitidos por defeito para 10. |
| `data-swi-search-key` | Campos de pesquisa; padrões para `name`. |
| `data-swi-template="item"` | Elementos de modelo ocultos necessários. |
| `data-swi-value="item.prop"` | A ligação de texto na raiz ou descendentes do modelo; missing/null Os valores tornam-se texto vazio. |
| `data-swi-search-input` | Entrada opcional de propriedade desta instância. |
| `data-swi-search-action` | Botão opcional para pesquisa imediata. |
| `data-swi-pagination` | Alvo de navegação opcional pertencente a esta instância. |

<a id="styling-and-accessibility"></a>
## Estilo e acessibilidade

Todas as classes de CSS da biblioteca utilizam o `swi-` Prefixo. As classes comuns incluem: `.swi-item`, `.swi-item-container`, `.swi-grid`, `.swi-search-input`, `.swi-pagination-btn`, `.swi-active`, `.swi-loading`, `.swi-empty-state`, e `.swi-error`.

```css
.swi-item { border-radius: 8px; }
.swi-pagination-item.swi-active .swi-pagination-btn { background: #205a9b; }
```

SWI fornece indicadores de ocupação, anúncios status/error, semântica de página atual, retenção de foco de navegação e estilo de movimento reduzido. Fornecer rótulos para as suas entradas e conteúdo acessível em modelos personalizados. Os usuários de teclado podem navegar por botões nativos usando Tab e ativá-los usando Enter ou Space.

<a id="browser-support-and-examples"></a>
## Suporte de navegador e exemplos

Almejar as duas versões mais recentes do Chrome, Firefox, Safari e Edge. O IE11 não é suportado. Servir exemplos sobre HTTP para que JSON obtenha trabalho; `file://` não é uma configuração de demonstração suportada.

- [Complete demo](examples/demo.html)
- [Exemplo declarativo](examples/declarative.html)
- [Exemplo programático](examples/programmatic.html)

<a id="development-and-release"></a>
## Desenvolvimento e liberação

Use Node.js 24 e o arquivo de bloqueio comprometido.

```bash
npm ci
npm run dev
npm run build
# Unit tests require explicit authorization under this workspace's AGENTS.md rule.
npm test
npm run verify:package
npm audit
```

A saída de construção consiste em `dist/swi.js` e `dist/swi.css`. A `prepack` reconstrói os activos antes da embalagem. A verificação de pacotes inspeciona o tarball real, a importação do CommonJS, os globos CDN, o CSS e ambos os modos de inicialização usando um ambiente DOM apenas para desenvolvimento; requer o comando `tar` do sistema. A CI verifica os testes, o conteúdo dos pacotes, os avisos de dependência e a consistência da distribuição comprometida.

Antes da publicação, exigir passar CI e validação do navegador real no Chrome, Firefox, Safari e Edge, incluindo a navegação no teclado, error/retry, e a destruição. As verificações de regressão DOM não substituem a validação no navegador real. Veja . [RELEASE.md](RELEASE.md) para a lista de verificação e [CHANGELOG.md](CHANGELOG.md) para alterações de validação 1.1.0. A publicação é uma ação de liberação autorizada separada.

<a id="license-and-contributions"></a>
## Licença e contribuições

MIT; ver [LICENSE](LICENSE). As solicitações de retirada são bem-vindas. Relatar problemas através do rastreador de questões [GitHub](https://github.com/a-hakim/senangwebs-index/issues).
