# सुख़न (Sukhan) — विश्व शायरी एवं भावार्थ संग्रह (10,449+ Shayaris | 1L+ Scale Ready)

A curated, scalable Hindi Shayari archive featuring **10,449+ authentic Devanagari shayaris** across **43 legendary poets** from **Indian**, **Pakistani**, **Rumi & Persian/Sufi**, and **World literary traditions** — complete with full **Hindi & English meanings (भावार्थ / अर्थ)** on featured classics and an automatic **180+ word Urdu-to-Hindi poetic glossary (शब्दार्थ)** across the entire archive.

## Curated & Designed By
**Shubham Kumar Singh** (`@skrssixteen`)  
Assistant Professor, Department of Science & Humanities  
S-VYASA Deemed to be University  
Founder, Stred Yoga · योग केन्द्र मैनपुरा (Yoga Centre Mainpura)

## Live Website
**[https://skrssixteen.github.io/sukhan-shayari/](https://skrssixteen.github.io/sukhan-shayari/)**

## Archive Breakdown
- **Total Unique Shayaris:** 10,449 (and architecture built to scale smoothly to **1,00,000+**)
- **भारतीय शायर (Indian Poets — 7,750+):** Mirza Ghalib, Firaq Gorakhpuri, Dagh Dehlvi, Jigar Moradabadi, Bahadur Shah Zafar, Akbar Allahabadi, Waseem Barelvi, Altaf Hussain Hali, Javed Akhtar, Wali Deccani, Jan Nisar Akhtar, Nida Fazli, Mir Taqi Mir, Sahir Ludhianvi, Mir Anees, Kaifi Azmi, Gulzar, Rahat Indori, Bashir Badr, Dushyant Kumar, Amir Khusrau, Sant Kabir
- **पाकिस्तानी शायर (Pakistani Poets — 2,680+):** Jaun Elia, Parveen Shakir, Ahmad Faraz, Mohsin Naqvi, Habib Jalib, Allama Iqbal, Faiz Ahmed Faiz, Naseer Turabi, Naji Shakir, Fahmida Riaz, Noon Meem Rashid, Munir Niazi, Tehzeeb Hafi
- **रूमी व सूफ़ी परंपरा (Rumi & Persian/Sufi):** Maulana Jalaluddin Rumi, Hafez of Shiraz, Omar Khayyam, Baba Bulleh Shah
- **अन्य विश्व कार्य (World & Modern Literary Works):** Kahlil Gibran, Rabindranath Tagore, Harivansh Rai Bachchan

## Scaling to 1,00,000+ Shayaris
The site uses a progressive, chunked JSON architecture (`data/manifest.json` + `data/chunk_001.json` ... `data/chunk_011.json`, 1,000 shers per chunk) with client-side pagination (24 cards/page) so browsers remain fast even at 1 lakh+ entries.

To add more CSV datasets:
```bash
python3 scripts/import_dataset.py path/to/your_shayari.csv
```
This automatically deduplicates new entries, writes new 1,000-item JSON chunks into `data/`, and updates `data/manifest.json`.

## Open Dataset Attribution
Archive couplets include open-license Hindi transliterated classical Urdu poetry from [ReySajju742/Hindi-Poetry-Dataset](https://huggingface.co/datasets/ReySajju742/Hindi-Poetry-Dataset) (MIT License), combined with hand-curated Hindi/English commentaries and poetic glossary definitions.
