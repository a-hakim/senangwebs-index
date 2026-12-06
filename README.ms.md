# SenangWebs Index (SWI)

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Terjemahan ini dibantu mesin. Rujuk [README bahasa Inggeris](README.md) sebagai sumber rujukan utama. Contoh kod dan pengecam API dikekalkan seperti asal.

Pustaka JavaScript yang bergantung pada masa berjalan sifar untuk pandangan HTML yang dapat dicari, berpagin dari data JSON.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

<a id="installation"></a>
## Pemasangan

```bash
npm install senangwebs-index
```

Titik kemasukan npm mengeksport pembina melalui CommonJS:

```javascript
const SenangWebsIndex = require('senangwebs-index');
// Or use the shorter constructor name:
const SWI = require('senangwebs-index');
```

Untuk memasukkan penyemak imbas langsung, memuat kedua-dua aset. Pin versi yang telah anda validasikan daripada menggunakan `@latest` dalam pengeluaran. Versi 1.1.0 adalah versi yang belum dikeluarkan dalam repositori ini; URL CDNnya menjadi tersedia selepas penerbitan.

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.css">
<script src="https://unpkg.com/senangwebs-index@1.1.0/dist/swi.js" defer></script>
```

Kumpulan UMD mendedahkan `window.SenangWebsIndex`, aliasnya `window.SWI`, dan `window.SWIDeclarativeHandler`. Mengimport pembina CommonJS tidak memerlukan DOM; membuat contoh memerlukan DOM pelayar. Eksport ESM asli dan deklarasi TypeScript tidak termasuk.

Gunakan `new SenangWebsIndex(options)` atau `new SWI(options)` dalam penyemak imbas. Kedua-dua nama merujuk kepada pembina yang sama dan menerima pilihan yang sama. Sumber JavaScript juga mengeksport `SWI` sebagai nama alias untuk projek yang mengumpul sumber.

<a id="declarative-quick-start"></a>
## Permulaan cepat deklaratif

Letakkan templat tersembunyi di dalam bungkusan item. Kawalan carian dan halaman berada di luar pembungkus itu. Ikatan memasukkan teks, termasuk watak seperti `<` dan `&`, tanpa menafsirkannya sebagai HTML.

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

Instansi memulakan pada kesediaan DOM. Panggilan berulang ke `SWIDeclarativeHandler.init()` menggunakan semula instansi yang ada; panggil selepas menambah markup deklaratif secara dinamik. Identifier mesti unik. Benda yang terpasang mesti berada di luar pembungkus item ibu bapa mereka.

```javascript
SWIDeclarativeHandler.init();
const products = SWIDeclarativeHandler.getInstance('products');
products.ready.then(() => products.search('electronics')).catch(console.error);
// products.destroy() unregisters the instance and preserves its template for reinitialization.
// SWIDeclarativeHandler.destroyAll() destroys all registered instances.
```

<a id="programmatic-quick-start"></a>
## Program awal cepat

Buat kawalan sebelum membina contoh. `container` hanya mengenal pasti kawasan yang boleh digantikan SWI. Templat DOM ini menggunakan `textContent` untuk memberikan data yang tidak boleh dipercayai dengan selamat.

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

`ready` akan diselesaikan ke contoh yang dimulakan. Fetch, JSON, set data, dan kegagalan templat awal menolaknya dan memaparkan keadaan ralat. Pustaka mengamati penolakan dalaman untuk mengelakkan inisialisasi tanpa pengawasan daripada menghasilkan penolakan yang tidak diurus; penelpon masih boleh menangkapnya. Mengklik Retry memuatkan semula hanya contoh ini dan menggantikan janji `ready`. Menghancurkan contoh yang sedang menunggu menolak kesediaan dengan `AbortError` dan menghalang penyenaraian lewat.

<a id="options"></a>
## Pilihan

| Pilihan | Nilai yang diterima | Perilaku |
| --- | --- | --- |
| `container` | Pemilih CSS atau DOM `Element` | Permintaan; item dan keadaan yang dibuat menggantikan kandungannya. |
| `data` | Array objek bukan nol atau URL JSON yang tidak kosong | diperlukan; setiap rekod divalidasi. Array-array adalah salinan yang dangkal. Jawapan jauh mesti berjaya dan mengandungi susunan. |
| `itemTemplate` | Fungsi yang mengembalikan `Element` atau string HTML | Diperlukan; mengembalikan elemen berasingan setiap item atau senarai yang tidak kosong dengan tepat satu elemen akar. |
| `search` | Objek Boolean atau konfigurasi | Disabled by default; objek mengaktifkannya kecuali `enabled: false`. |
| `pagination` | Objek Boolean atau konfigurasi | Disabled by default; objek mengaktifkannya kecuali `enabled: false`. |

Sokong konfigurasi carian `selector` (penetapan atau pembungkus yang mengandungi text/search input), `searchKey` (default) `name`), `inputElement`, dan pilihan `actionElement`. Acara input carian berhenti selama 300ms; klik tindakan carian segera dan membatalkan berhenti menunggu. `search: true` sendiri tidak mencipta input. Selector dan rujukan elemen mesti diselesaikan di luar bekas item yang dihasilkan.

Sokong konfigurasi halaman `selector`, langsung `containerElement`, dan `itemsPerPage` (peranda 10). Ukuran halaman mestilah bilangan bulat selamat positif. `pagination: true` mengiris set data tanpa mencipta kawalan; menyediakan sasaran untuk memaparkan navigasi. Tampilan navigasi first/last halaman dan sehingga dua jiran di kedua-dua sisi halaman semasa, dengan elips.

Senarai HTML adalah **markup yang dipercayai**. SWI tidak mencemari mereka. Jangan pernah menginterpolasi JSON yang tidak dipercayai secara langsung ke dalam senar; lebih suka templat DOM dengan `textContent`. Ikatan deklaratif dan mesej yang dihasilkan pustaka sentiasa memasukkan teks.

<a id="methods-and-lifecycle"></a>
## Kaedah dan kitaran hayat

| Antara muka | Perilaku |
| --- | --- |
| `ready` | Janji untuk permulaan semasa atau percubaan semula. |
| `search(query, searchKey)` | Pencarian substring yang tidak sensitif terhadap kes di seluruh medan yang dikonfigurasi; menetapkan semula halaman ke 1. Soalan kosong mengembalikan semua rekod. Bidang pilihan berlaku untuk panggilan itu. |
| `goToPage(page)` | Bernavigasi ke halaman bilangan bulat apabila paginasi diaktifkan; invalid/out-of-range input diabaikan. |
| `render()` | Membina semula pandangan semasa. Keluar templat yang tidak sah dibuang sebelum menggantikan pandangan yang dihasilkan sebelumnya. |
| `destroy()` | Abort loading, membatalkan timer, membuang pendengar dan pendaftaran deklaratif, dan membersihkan pandangan milik. Panggilan berulang adalah selamat; kaedah UI kemudian tidak melakukan apa-apa. |
| `showLoading()` / `hideLoading()` | Secara manual show/remove keadaan loading dan kemas kini `aria-busy`. Hubungi `render()` selepas dimuatkan secara manual untuk memulihkan barang-barang. |
| `showError(message, details)` | Tampilkan mesej teks dan butang Retry tempatan instansi. |

Bidang carian menerima senar, senar yang dipisahkan koma, atau susunan. Ruang putih di sekitar medan dan entri medan kosong diabaikan; senarai medan kosong jatuh kembali ke `name`. Nilai Missing/null diabaikan; sifar dan palsu kekal boleh dicari. Nama medan alamat sifat peringkat teratas, bukan laluan berbangkit.

```javascript
catalog.search('0', ['stock']);
catalog.search('electronics', 'name, category');
```

<a id="html-attributes"></a>
## Atribut HTML

| Atribut | Perilaku |
| --- | --- |
| `data-swi-id` | Identiti contoh unik yang diperlukan. |
| `data-swi-source` | URL JSON yang diperlukan. |
| `data-swi-page-size` | Angka bilangan bulat positif; lalai dihilangkan kepada 10. |
| `data-swi-search-key` | Kawasan carian; lalai untuk `name`. |
| `data-swi-template="item"` | Element templat tersembunyi diperlukan. |
| `data-swi-value="item.prop"` | Pengikat teks pada akar atau keturunan templat; missing/null nilai menjadi teks kosong. |
| `data-swi-search-input` | Input pilihan milik instansi ini. |
| `data-swi-search-action` | butang pilihan untuk carian segera. |
| `data-swi-pagination` | sasaran navigasi pilihan milik instansi ini. |

<a id="styling-and-accessibility"></a>
## Gaya dan kebolehcapaian

Semua kelas CSS pustaka menggunakan `swi-` Prefiks. Kelas biasa termasuk `.swi-item`, `.swi-item-container`, `.swi-grid`, `.swi-search-input`, `.swi-pagination-btn`, `.swi-active`, `.swi-loading`, `.swi-empty-state`, dan `.swi-error`.

```css
.swi-item { border-radius: 8px; }
.swi-pagination-item.swi-active .swi-pagination-btn { background: #205a9b; }
```

SWI menyediakan penunjuk sibuk, pengumuman status/error, semantik halaman semasa, pemuliharaan fokus navigasi, dan gaya gerak yang dikurangkan. Menyediakan label untuk input anda dan kandungan yang boleh diakses dalam templat tersuai. Pengguna papan kekunci boleh menavigasi butang asli menggunakan Tab dan mengaktifkannya menggunakan Enter atau Space.

<a id="browser-support-and-examples"></a>
## Sokongan pelayar dan contoh

Memasarkan dua versi terbaru Chrome, Firefox, Safari, dan Edge. IE11 tidak disokong. Berkhidmat contoh melalui HTTP supaya JSON mendapatkan kerja; `file://` bukan setup demo yang disokong.

- [Komplet demo](examples/demo.html)
- [ Contoh deklaratif](examples/declarative.html)
- [ Contoh program ](examples/programmatic.html)

<a id="development-and-release"></a>
## Pembangunan dan pelepasan

Gunakan Node.js 24 dan fail kunci yang diperuntukkan.

```bash
npm ci
npm run dev
npm run build
# Unit tests require explicit authorization under this workspace's AGENTS.md rule.
npm test
npm run verify:package
npm audit
```

Keluaran pembinaan terdiri daripada `dist/swi.js` dan `dist/swi.css`. `prepack` membina semula aset sebelum kemasan. Pengesahan pakej memeriksa tarball sebenar, import CommonJS, global CDN, CSS, dan kedua-dua mod permulaan menggunakan persekitaran DOM yang hanya digunakan untuk pembangunan; ia memerlukan perintah sistem `tar`. IC memeriksa ujian, kandungan pakej, nasihat ketergantungan, dan konsistensi pengedaran yang komited.

Sebelum menerbitkan, memerlukan lulus CI dan pengesahan penyemak imbas sebenar di Chrome, Firefox, Safari, dan Edge, termasuk navigasi papan kekunci, error/retry, dan pemecah. Pemeriksaan regresi DOM tidak menggantikan pengesahan penyemak imbas sebenar. Lihat [RELEASE.md](RELEASE.md) untuk senarai semak dan [CHANGELOG.md](CHANGELOG.md) untuk perubahan pengesahan 1.1.0. Penerbitan adalah tindakan pelepasan yang dibenarkan berasingan.

<a id="license-and-contributions"></a>
## Lesen dan sumbangan

MIT; lihat [LICENSE](LICENSE). Permintaan menarik adalah dialu-alukan. Lapor masalah melalui pelacak isu [GitHub](https://github.com/a-hakim/senangwebs-index/issues).
