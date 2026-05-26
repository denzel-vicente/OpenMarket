# OpenMarket

OpenMarket is a 100% open-source, fully private, and offline-first Point of Sale (POS) system designed explicitly for small retail businesses, boutique outlets, and kiosks. Engineered as a premium, zero-dependency, single-page web application, it executes entirely within the client's local browser sandbox. There are no remote cloud servers, external api microservices, tracking frames, or diagnostic collection dependencies—retaining your wholesale costs, sales matrices, and target margins privately on local storage hardware.

---

## 🚀 Structural Capabilities

* **Zero-Configuration Portability:** No complicated environment runtimes (`Node.js`/`Python`), deployment binaries, container layers, or database systems to maintain. Open the file to begin operating.
* **Unified Atomic Database Engine:** Embedded natively with a performance-optimized **Dexie.js (v4.4.2)** transactional driver managing the host device's local **IndexedDB** engine safely under strict data safety integrity constraints.
* **Continuous Barcode Processing Engine:** Uses a global window keystroke buffer sequence pipeline capable of processing automated raw keyboard-emulated inputs without relying on specific form inputs or field focus elements.
* **Enterprise Hardware Ready:** Pre-configured with dedicated CSS `@media print` style wrappers optimized for high-contrast presentation output on industrial 80mm thermal receipt printer hardware.
* **Multi-Language UI Localization:** Integrated real-time language engine supporting immediate interface toggling between **English, Portuguese, Spanish, and French** across all menus, alert popups, system settings, and printing fields.
* **Full Inventory Visualization Alerts:** Dynamic stock ledger processing matrices that update real-time stock counts during checkouts, applying visual warning highlights (Yellow warn condition when inventory < 5, Red danger condition when stock balances reach 0).
* **Granular JSON Data Insurance:** Direct state serialization mechanism enabling single-click comprehensive configuration exports and immediate external `.json` snapshot overrides for safe backup transfers.

---

## 🛠️ Technical Stack Specifications

* **Frontend Layer:** Vanilla ECMAScript 6+ JavaScript modules.
* **Interface Utility Engine:** Global Tailwind CSS CDN utility arrays.
* **Database Driver Module:** Embedded Dexie.js Engine (v4.4.2 Release Build Scripting).

---

## 💻 Integrated Terminal Screens

### 1. Terminal Register Suite (`F1`)
* Tracks hotkey input loops while auto-synchronizing incoming barcode scanners.
* Lookahead pattern-matching search array for manually identifying unbarcoded items.
* Inventory-locked shopping carts preventing clerks from overriding real-time store inventory bounds.
* Quick cash-tender utility displays calculating structural dynamic discounts, tax rate values, and instant change requirements.

### 2. Stock Matrix Controller (`F2`)
* Provides structural schema management lifecycle configurations (`CRUD`) tracking core stock parameters.
* Monitored product fields: `id` (Auto-Increment Primary Key), `barcode` (Unique Indexed String Index Key), `name`, `price`, `cost`, and `quantity`.
* Instant visual warning highlights changing row styling states to accurately display diminishing inventory.

### 3. Historical Intelligence Analytics (`F3`)
* Tamper-resistant, timestamped transactional ledger logs tracking historical merchant execution streams.
* Live ledger analytics displaying macro metric indicators across gross revenue lines, net business profit yields, and collected tax aggregates.
* Protected reverse transaction management tools allowing instant item restorations to physical storage arrays upon void events.

### 4. Configuration Preferences (`F4`)
* Dynamic entity identity editors formatting printed layouts (Company Titles, Store Addresses, Contact Phone data, Local Currency Symbols, Universal Discretionary Discounts, Base Tax Percentages).
* Live language engine selection menus routing instant UI terminology shifts.
* Database management utilities supporting schema compilation dumps for absolute offline security.

---

## 🗄️ Database Design Schema

OpenMarket initializes isolated schema collections inside the browser's hardware storage sandbox environment using transactional database boundaries:

```javascript
db.version(1).stores({
  products: '++id, &barcode, name, price, cost, quantity',
  sales: '++id, timestamp, total, profit',
  settings: 'key'
});
