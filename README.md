# uznorm — oʻzbek tilidagi taʼlimiy resurslarni qidiruv uchun qayta ishlash

Repozitoriyda ikki modul bor:
- **uznorm** — kirill va lotin yozuvidagi oʻzbek matnlarini yagona kanonik shaklga keltirish;
- **uzstruct** — DOCX va PDF formatidagi taʼlimiy hujjatlarning boʻlim tuzilmasini aniqlash va metamaʼlumot olish.

## uznorm

Kirill, 1995 va 2026-yilgi lotin yozuvidagi oʻzbek matnlarini qidiruv uchun bitta kanonik shaklga
(2026-yilgi lotin) keltiradigan algoritm. U apostrof va qoʻshtirnoq variantlariga, kirill va lotin
harflari aralashuviga, bosh harflar va koʻrinmas belgilarga chidamli, turli soʻzlarni (oʻt – ot) esa birlashtirmaydi.

**Maqolalar:**
1. Namozova N.Sh., Eshankulov H.I. «Kirill va lotin yozuvidagi oʻzbek matnlarini qidiruv uchun yagona kanonik shaklga keltirish algoritmi» (topshirilgan).
2. Namozova N.Sh., Eshankulov H.I. «Oʻzbek tilidagi taʼlimiy hujjatlarning boʻlim tuzilmasini aniqlash va metamaʼlumot olish algoritmi» (topshirilgan).

---

## Fayllar

| Fayl | Nima qiladi |
|---|---|
| `uznorm.py` | **Asosiy dastur — algoritm.** Matnni yagona kanonik shaklga keltiradi. Boshqa fayllar shundan foydalanadi. |
| `uzstruct.py` | **2-modul — boʻlim tuzilmasi.** DOCX/PDF hujjatdan sarlavhalar, darajalar, boʻlimlar daraxti va metamaʼlumotni oladi. |
| `corpus_stats.py` | **Korpus statistikasi.** Hujjatlar papkasidagi muammolar ulushini hisoblaydi (maqoladagi 3-jadval). |
| `experiments/exp.py` | **Asosiy tajriba.** Algoritmni mavjud vositalar bilan solishtiradi (maqoladagi 5, 6, 7-jadvallar). |
| `experiments/stem_exp.py` | **Soʻz asosini olish tajribasi.** UzMorphAnalyser va UzbekStemmer ni solishtiradi (maqoladagi 7.4-band). |
| `experiments/lexc.py` | **Yordamchi.** Apertium lugʻatidan soʻzlar roʻyxatini chiqaradi (`exp.py` dan oldin bir marta ishga tushiriladi). |
| `experiments/struct/prepare.py` | **2-maqola toʻplami.** Darslik Markdown manbasidan sarlavhalari belgilangan 35 ta hujjat tuzadi. |
| `experiments/struct/render.py` | Har bir hujjatni 3 yozuv × 3 formatda (uslubli DOCX, uslubsiz DOCX, PDF) yaratadi. |
| `experiments/struct/eval3.py` | **2-maqola tajribasi.** uzstruct ni 4 ta mavjud usul bilan solishtiradi (3, 4, 6, 7-jadvallar). |
| `tools/belgilash_tayyorlash.py` | **Real hujjatlarni belgilash.** Fayllardan sarlavha boʻlishi mumkin boʻlgan qisqa qatorlarni Excel jadvalga chiqaradi. |
| `tools/belgilash_baholash.py` | Toʻldirilgan jadval asosida algoritmni real hujjatlarda baholaydi (P/R/F1, daraja, kappa). |
| `tools/sorovlar_tekshirish.py` | **4-maqola uchun.** Yigʻilgan soʻrovlar jadvalini tekshiradi: takrorlar, yozuv, taqsimotlar. |
| `tools/tashxis.py` | Xatolar tahlili
| `results/results3.json`, `results/levels.json` | eval3.py natijalari. |
| `results/results.json` | `exp.py` natijalari — maqoladagi raqamlar shu yerdan olingan. |
| `results/stem_results.json` | `stem_exp.py` natijalari. |
| `LICENSE` | MIT litsenziyasi. |
| `CITATION.cff` | Dasturga qanday havola berish. |

---

## 1. Algoritmdan foydalanish (`uznorm.py`)

Talab: Python 3.8 yoki undan yangi. Boshqa kutubxona kerak emas.

```python
from uznorm import normalize, query_variants

normalize("ЎҚИТУВЧИ o'qituvchi öqituvçi ‘togʻ’")
# ['öqituvçi', 'öqituvçi', 'öqituvçi', 'toğ']

normalize("субъект лицей ер юзи")
# ['subyekt', 'litsey', 'yer', 'yuzi']

query_variants("ер")
# [['yer'], ['ep']]   — yakka soʻrovning yozuvi aniqlanmaydi, ikkala oʻqilishda qidiriladi
```

Bosqichma-bosqich natijani koʻrish:
```python
words, steps = normalize("о'qituvchi", trace=True)
# steps: (kirish, yozuv, H va A dan keyin, T dan keyin, kanonik shakl)
```

Faylni oʻzi ishga tushirilsa, misollar va tekshiruvlar chiqadi:
```
python uznorm.py
```

---

## 1b. Boʻlim tuzilmasini aniqlash (`uzstruct.py`)

Talab: `pip install python-docx pymupdf scikit-learn`.

```python
import uzstruct as S
blocks = S.parse_docx("maruza.docx")          # yoki S.parse_pdf("maruza.pdf")
F, body = S.features(blocks)
model = S.HeadingModel(w=[9.74, 2.96, 5.59, 2.60, 0.56, 5.35, -9.28, -1.88, -6.89, 2.98, 5.47, -2.45, 0.88],
                       b=0.43, tau=0.74)
is_h = model.predict(F)
levels = S.assign_levels(blocks, F, is_h, body)
tree = S.build_tree(blocks, levels)            # boʻlimlar daraxti
print(S.metadata(blocks, levels, F))           # dc:title, yozuv, dc:type, ...
for path, idx in S.sections(tree):             # (sarlavha yoʻli, bloklar) — indekslash uchun
    print(" › ".join(path), len(idx))
```
Vaznlar va `bias` qiymati `results/results3.json` faylida (`weights`, `bias`).
Oʻz hujjatlaringizda qayta oʻqitish uchun `HeadingModel().fit(X, y)` dan foydalaning.

---

## 2. Korpus statistikasi (`corpus_stats.py`)

### Nima qiladi
Papkadagi barcha hujjatlarni (`.docx`, `.pdf`, `.txt`, `.html`) oʻqiydi, soʻzlarga ajratadi va har bir soʻzni tekshiradi:
qaysi yozuvda yozilgan, apostrof qaysi belgi bilan yozilgan, harflar aralashganmi, koʻrinmas belgi bormi.

### Qanday ishlatiladi
1. Moodle’dagi oʻquv resurslarini bitta papkaga yuklab oling (masalan, `moodle_fayllar`).
2. `corpus_stats.py` va `uznorm.py` bitta papkada turishi kerak.
3. Ishga tushiring:
```
python corpus_stats.py moodle_fayllar
```
PDF fayllar uchun `pdftotext` (Poppler) kerak, DOCX uchun `pip install python-docx`.
Skanerlangan PDF fayllarda matn qatlami boʻlmagani uchun ular oʻqilmaydi.

### Nima chiqadi
Natija ekranga chiqadi va `corpus_stats.json` fayliga yoziladi:

- **Korpus hajmi:** fayllar soni; yozuv boʻyicha hujjatlar soni (kirill, amaldagi lotin, yangi lotin, aralash);
  soʻzlar (tokenlar) soni; turli soʻz shakllari soni. Hujjatda ikkinchi yozuv kamida 5% boʻlsa, u «aralash» hisoblanadi.
- **Muammolar ulushi** (barcha soʻzlar ichida, %) — maqoladagi 3-jadval:

| Belgi | Nimani sanaydi | Misol |
|---|---|---|
| M1 | kirill yoki yangi lotin yozuvidagi soʻzlar | ўқитувчи, öqituvçi |
| M2 | soʻz ichida nostandart apostrof (' ` ‘ ’) | o'qish, o`qish |
| M3 | soʻz chetida apostrof yoki qoʻshtirnoq | ‘togʻ’ |
| M4 | bitta soʻzda kirill va lotin harflari aralash | lotin soʻz ichida kirill «о» |
| M5 | е yoki ц harfi bor kirill soʻz | ер, цех |
| M6 | koʻrinmas belgi bor soʻz | yumshoq chiziqcha (U+00AD) |

- **Apostrof belgilari taqsimoti:** U+0027, U+0060, U+2018, U+2019, U+02BB, U+02BC belgilarining har biri necha foiz.

---

## 3. Tajribalarni takrorlash (`experiments/`)

Maqoladagi 5–7-jadvallardagi barcha raqamlar shu skriptlar chiqishidan olingan (tasodifiy jarayonlar uchun seed = 2026).

### Maʼlumotlar (`data/` papkasiga joylanadi, repozitoriyga kiritilmagan)
| Belgi | Maʼlumot | Qayerdan olinadi |
|---|---|---|
| D1 | Inson huquqlari umumjahon deklaratsiyasi, kirill va lotin matni (`uzn_cyrl.txt`, `uzn_latn.txt`) | https://github.com/nltk/nltk_data → `packages/corpora/udhr2.zip` → `data/udhr2/` |
| D2 | lotin-kirill kutubxonasi istisnolari (1078 juft) | `cd data/lk && npm init -y && npm install lotin-kirill@1.2.0` |
| D3 | Apertium oʻzbek lugʻati (GPL-3.0) | `git clone https://github.com/apertium/apertium-uzb data/apertium-uzb` |

### Vositalar
```
pip install UzTransliterator==2.0.2 UzMorphAnalyser UzbekStemmer
```
Node.js 18 yoki undan yangi (lotin-kirill uchun).

### Ishga tushirish (repozitoriy ildizidan)
```
python experiments/lexc.py        # data/apertium_lex.txt ni yaratadi
python experiments/exp.py         # results/results.json  (5, 6, 7-jadvallar)
python experiments/stem_exp.py    # results/stem_results.json (7.4-band)
```

### `exp.py` nimalarni oʻlchaydi
- **Transliteratsiya aniqligi** (D1, D2): kirilldan 1995 va 2026-yilgi lotinga oʻgirishda soʻz aniqligi va belgi xatoligi (CER).
- **Invariantlik IR** (D1): bitta soʻzning uch yozuvdagi shakli bitta shaklga kelgan ulushi, 95% ishonch oraligʻi, McNemar testi.
- **Lugʻatlar kesishmasi J** (D1): kirill va lotin matnlari normallashtirilgandan keyin umumiy soʻzlar ulushi.
- **Shovqinga chidamlilik** (D3, 51 539 soʻz): apostrof almashtirish, kirill harfi aralashtirish, bosh harflar, qoʻshtirnoq, koʻrinmas belgi.
- **Notoʻgʻri birlashish MR** (423 minimal juft, masalan jon – joʻn): turli soʻzlar bitta shaklga tushib qolgan ulushi.
- **Tezlik:** sekundiga qayta ishlangan tokenlar soni.

Solishtiriladigan usullar: S0–S2 (oddiy usullar), S3 — UzTransliterator, S3b — lotin-kirill, S4 — taklif etilgan algoritm,
S4−H va S4−A — bosqichlarni olib tashlab tekshirish.

---

## 4. Boʻlim tuzilmasi tajribasini takrorlash (`experiments/struct/`)

Maʼlumot: «The Modern JavaScript Tutorial» oʻzbekcha tarjimasi. Muallif ruxsatisiz qayta tarqatilmaydi,
shuning uchun repozitoriyga kiritilmagan, skript bilan qayta yaratiladi:
```
git clone https://github.com/javascript-tutorial/uz.javascript.info data/uz.javascript.info
python experiments/struct/prepare.py     # data/corpus/gold — 35 hujjat
python experiments/struct/render.py      # 3 yozuv × 3 format (LibreOffice va lotin-kirill kerak)
python experiments/struct/eval3.py       # results/results3.json
```

## 5. Real hujjatlarda baholash (`tools/`)
```
pip install python-docx pymupdf pymupdf4llm scikit-learn openpyxl
python tools/belgilash_tayyorlash.py  real_hujjatlar  belgilash.xlsx
# belgilash.xlsx da sarlavha qatorlariga daraja (1–4) yoziladi, qolganlari boʻsh qoldiriladi
python tools/belgilash_baholash.py   real_hujjatlar  belgilash.xlsx  [belgilash_2.xlsx]
```
Natija `real_natijalar.json` fayliga yoziladi. Jadvalda algoritm natijasi koʻrsatilmaydi, belgilash mustaqil boʻladi.

## Litsenziya
Dastur MIT litsenziyasi ostida. Tajribalarda ishlatilgan uchinchi tomon maʼlumotlari oʻz litsenziyalariga ega
va bu repozitoriyga kiritilmagan.
