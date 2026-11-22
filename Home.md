# Bulgarian Language & Script Corpus (`blsc-core`)

Welcome to the official documentation wiki of the **Bulgarian Language & Script Corpus (BLSC)** — an open, structured historical dataset of Bulgarian texts (1762–1945) designed for linguistic research, digital preservation, and generative AI / NLP training[cite: 2].

🌐 **Interactive Web Reader:** [neshkov.com/blsc/reader.html](https://neshkov.com/blsc/reader.html) | [GitHub Pages Mirror](https://blsc-org.github.io/blsc-core/)[cite: 5]

---

## 1. Project Goals / Цели на проекта

* **Preservation of Historical Orthography:** Diplomatic transcriptions preserving pre-1945 Bulgarian Cyrillic characters such as *yat* (`ѣ`), *big yus* (`ѫ`), *little yus* (`ѧ`), decimal *i* (`і`), and final *yers* (`ъ`, `ь`).
* **Parallel Normalization:** Sentence- and paragraph-aligned modernized texts (`normalized/`) alongside unmodified historical originals (`raw/`) for machine translation, OCR training, and LLM benchmarking.
* **Structured Linguistic Metadata:** Standardized JSON metadata (`v1.1`) capturing historical periodization, orthographic norms, genre, and provenance.

---

## 2. Dataset Architecture (`v1`)

| Directory | Contents | Encoding |
| :--- | :--- | :--- |
| `raw/` | Unmodified diplomatic transcriptions of original historical sources (`sampleXXX.txt`). | UTF-8 (no BOM) |
| `normalized/` | Modernized spelling with preserved historical morphology and syntax (`sampleXXX.txt`). | UTF-8 (no BOM) |
| `metadata/` | JSON metadata files (`sampleXXX.json`) validated against `schema.json` (Draft 2020-12). | UTF-8 (no BOM) |
| `facsimiles/` | Optional archival scans and high-resolution photographs of original documents. | `.jpg`, `.png`, `.pdf` |

---

## 3. Historical Periodization / Историческа периодизация

1. **`early_modern` (1762–1878):** National Revival literature, early printed books, manuscripts, and pre-Liberation periodicals (e.g., *в. „Български гласъ“*, 1876)[cite: 1].
2. **`transitional_1878` (1878–1899):** Early post-Liberation state and parliamentary records, Drinov orthography (e.g., *Правилник на Учредителното събрание*, 1879).
3. **`interwar_1920s` / `pre_reform_1899` (1899–1945):** Official Ivanchev orthography prior to the February 1945 spelling reform (e.g., *Учредителен акт на кооперация „Виделина“*, 1925).

---

## 4. License & Attribution

All texts and archival transcriptions in `blsc-core` are released under **Public Domain** / open academic use unless explicitly noted otherwise in the document's metadata file.

* **Repository:** [github.com/blsc-org/blsc-core](https://github.com/blsc-org/blsc-core)[cite: 2]
* **Contact:** `blsc-org@proton.me`[cite: 2]