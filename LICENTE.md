# Surse și licențe / Sources and licences

## Dicționarele / Dictionaries: `lex-*.gz`

Din [Wiktionary](https://en.wiktionary.org), scris de contribuitorii lui, prin datele extrase de [kaikki.org](https://kaikki.org) (Tatu Ylonen, *Wiktextract: Wiktionary as Machine-Readable Structured Data*, LREC 2022). Fiecare cuvânt are pagina și autorii lui la `https://en.wiktionary.org/wiki/<cuvânt>`.

**Licență: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)** ([textul](licente/CC-BY-SA-4.0.txt)), aceeași pentru pachetele de aici: le poți folosi și schimba, dacă scrii sursa și păstrezi licența.

Ce s-a schimbat: s-au ales intrările folositoare la citit, s-au scurtat, s-au legat formele de cuvintele de bază și s-au adăugat definiții în română, din traducerile contribuitorilor sau traduse automat (marcate). Exemplele sunt ale contribuitorilor ori citate din lucrări ieșite de sub drepturi de autor, cu sursa lor; citatele moderne s-au scos.

*From Wiktionary and its contributors, through the data extracted by kaikki.org. Licence: CC BY-SA 4.0, also for the packs published here. Changes: entries were selected and shortened, inflected forms were linked to their headwords, and Romanian definitions were added, taken from contributors' translations or machine translated (marked as such). Examples are written by contributors or quoted from works in the public domain, with their source; modern quotations were removed.*

## Traducerea / Translation: `tm-*.gz`

**Limbile moderne / modern languages:** modele din [Firefox Translations](https://github.com/mozilla/translations), © Mozilla și contribuitorii, **licența [MPL 2.0](https://www.mozilla.org/MPL/2.0/)** ([textul](licente/MPL-2.0.txt)), care rămâne valabilă pentru fișierele `tm-*` de mai jos. S-a schimbat numai felul în care sunt așezate datele în fișier (formatul TLM1, citit de [motor.cpp](https://github.com/realbasescu/Citeste-o-carte/blob/main/motor/src/main/cpp/motor.cpp)); numerele modelului sunt cele originale. Originalele:

*Models from Firefox Translations, © Mozilla and contributors, licensed under the MPL 2.0, which continues to apply to the `tm-*` files below. Only the file layout was changed (the TLM1 format, read by motor.cpp). The originals:*

| Pachet / Pack | Model original | Vocabular |
|---|---|---|
| `tm-de-en-1.gz` | [model.deen.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/de-en/retrain_hr2_WZOW24i4QJmIib61LeHfwg/exported/model.deen.intgemm.alphas.bin.gz) | [vocab.deen.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/de-en/retrain_hr2_WZOW24i4QJmIib61LeHfwg/exported/vocab.deen.spm.gz) |
| `tm-el-en-1.gz` | [model.elen.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/el-en/spring-2024_RJucgx7LRMKB9E4oSSzdtA/exported/model.elen.intgemm.alphas.bin.gz) | [vocab.elen.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/el-en/spring-2024_RJucgx7LRMKB9E4oSSzdtA/exported/vocab.elen.spm.gz) |
| `tm-en-de-1.gz` | [model.ende.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-de/retrain_hr_fix_names_SCgGhxUPQ2WAECHLRtzrMg/exported/model.ende.intgemm.alphas.bin.gz) | [vocab.ende.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-de/retrain_hr_fix_names_SCgGhxUPQ2WAECHLRtzrMg/exported/vocab.ende.spm.gz) |
| `tm-en-el-1.gz` | [model.enel.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-el/spring-2024_Y3ThG3XkTxG4ROUQK2LpVg/exported/model.enel.intgemm.alphas.bin.gz) | [vocab.enel.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-el/spring-2024_Y3ThG3XkTxG4ROUQK2LpVg/exported/vocab.enel.spm.gz) |
| `tm-en-es-1.gz` | [model.enes.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-es/retrain_hr_fix_names_CUAEXUHoQum_cFqh-ZAryw/exported/model.enes.intgemm.alphas.bin.gz) | [vocab.enes.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-es/retrain_hr_fix_names_CUAEXUHoQum_cFqh-ZAryw/exported/vocab.enes.spm.gz) |
| `tm-en-fr-1.gz` | [model.enfr.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-fr/retrain_hr_NLIxDbE1TBGyOTI-zwZagw/exported/model.enfr.intgemm.alphas.bin.gz) | [vocab.enfr.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-fr/retrain_hr_NLIxDbE1TBGyOTI-zwZagw/exported/vocab.enfr.spm.gz) |
| `tm-en-he-1.gz` | [model.enhe.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-he/h1-2025_QtanzRiDRISacRVw4WzWYQ/exported/model.enhe.intgemm.alphas.bin.gz) | [vocab.enhe.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-he/h1-2025_QtanzRiDRISacRVw4WzWYQ/exported/vocab.enhe.spm.gz) |
| `tm-en-it-1.gz` | [model.enit.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-it/retrain_hr_fix_names_GPSr_u8PSmC9fOx1ZDCHoA/exported/model.enit.intgemm.alphas.bin.gz) | [vocab.enit.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-it/retrain_hr_fix_names_GPSr_u8PSmC9fOx1ZDCHoA/exported/vocab.enit.spm.gz) |
| `tm-en-ro-1.gz` | [model.enro.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-ro/spring-2024_Ov3G4D_DRJa-4qTlILkPhg/exported/model.enro.intgemm.alphas.bin.gz) | [vocab.enro.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-ro/spring-2024_Ov3G4D_DRJa-4qTlILkPhg/exported/vocab.enro.spm.gz) |
| `tm-en-ru-1.gz` | [model.enru.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-ru/retrain_base-memory_KJ23-iDVTcymG1ZldWY17w/exported/model.enru.intgemm.alphas.bin.gz) | [vocab.enru.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/en-ru/retrain_base-memory_KJ23-iDVTcymG1ZldWY17w/exported/vocab.enru.spm.gz) |
| `tm-es-en-1.gz` | [model.esen.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/es-en/retrain_hr_HbNjJ60BTwmVTbhfFxuduA/exported/model.esen.intgemm.alphas.bin.gz) | [vocab.esen.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/es-en/retrain_hr_HbNjJ60BTwmVTbhfFxuduA/exported/vocab.esen.spm.gz) |
| `tm-fr-en-1.gz` | [model.fren.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/fr-en/retrain_hr_EFgIftH_RrCyzl5gjemVNg/exported/model.fren.intgemm.alphas.bin.gz) | [vocab.fren.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/fr-en/retrain_hr_EFgIftH_RrCyzl5gjemVNg/exported/vocab.fren.spm.gz) |
| `tm-he-en-1.gz` | [model.heen.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/he-en/h1-2025_IZKPrf3xQaKu56F3zmH0cw/exported/model.heen.intgemm.alphas.bin.gz) | [vocab.heen.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/he-en/h1-2025_IZKPrf3xQaKu56F3zmH0cw/exported/vocab.heen.spm.gz) |
| `tm-it-en-1.gz` | [model.iten.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/it-en/retrain_hr_d1nPDwVeSD6t-HdtWA4xNg/exported/model.iten.intgemm.alphas.bin.gz) | [vocab.iten.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/it-en/retrain_hr_d1nPDwVeSD6t-HdtWA4xNg/exported/vocab.iten.spm.gz) |
| `tm-ro-en-1.gz` | [model.roen.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/ro-en/spring-2024_RwH0W_MDRK2BmZA6VzAmBg/exported/model.roen.intgemm.alphas.bin.gz) | [vocab.roen.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/ro-en/spring-2024_RwH0W_MDRK2BmZA6VzAmBg/exported/vocab.roen.spm.gz) |
| `tm-ru-en-1.gz` | [model.ruen.intgemm.alphas.bin.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/ru-en/next26_RSpwfHrcSUC_rKTnhOEXzw/exported/model.ruen.intgemm.alphas.bin.gz) | [vocab.ruen.spm.gz](https://storage.googleapis.com/moz-fx-translations-data--303e-prod-translations-data/models/ru-en/next26_RSpwfHrcSUC_rKTnhOEXzw/exported/vocab.ruen.spm.gz) |

**Latina și greaca veche / Latin and Ancient Greek**, `tm-ine-en-1.gz`: modelul [opus-mt-ine-en](https://huggingface.co/Helsinki-NLP/opus-mt-ine-en) din [OPUS-MT](https://github.com/Helsinki-NLP/Opus-MT) (Universitatea din Helsinki, Jörg Tiedemann și Santhosh Thottingal, 2020), **licența [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)** ([textul](licente/Apache-2.0.txt)). Schimbat: trecut pe 8 biți, păstrate numai bucățile de cuvinte folosite de latină, greacă veche și engleză, mutat în formatul TLM1.

*The opus-mt-ine-en model from OPUS-MT (University of Helsinki), licensed under Apache 2.0. Modified: converted to 8 bits, reduced to the word pieces used by Latin, Ancient Greek and English, and moved to the TLM1 format.*

## Aplicațiile / The apps

Lexicon și Tălmaci folosesc / use Kotlin (JetBrains, Apache 2.0); Tălmaci folosește și / also uses LLVM libc++ (Apache 2.0 with LLVM exception).

## Textul din scanări / Text in scans: `ocr-*.gz`

Fișierele [tessdata_fast](https://github.com/tesseract-ocr/tessdata_fast) ale proiectului Tesseract, © Google Inc. și autorii Tesseract, **licența [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0)** ([textul](licente/Apache-2.0.txt)). Sunt nemodificate: numai arhivate și redenumite. Le folosește „Citește o carte”.

*The tessdata_fast files of the Tesseract project, © Google Inc. and the Tesseract authors, licensed under Apache 2.0. Unmodified: only compressed and renamed. Used by the reader “Citește o carte”.*

| Pachet / Pack | Original |
|---|---|
| `ocr-de-1.gz` | [deu.traineddata](https://github.com/tesseract-ocr/tessdata_fast/blob/main/deu.traineddata) |
| `ocr-el-1.gz` | [ell.traineddata](https://github.com/tesseract-ocr/tessdata_fast/blob/main/ell.traineddata) |
| `ocr-en-1.gz` | [eng.traineddata](https://github.com/tesseract-ocr/tessdata_fast/blob/main/eng.traineddata) |
| `ocr-es-1.gz` | [spa.traineddata](https://github.com/tesseract-ocr/tessdata_fast/blob/main/spa.traineddata) |
| `ocr-fr-1.gz` | [fra.traineddata](https://github.com/tesseract-ocr/tessdata_fast/blob/main/fra.traineddata) |
| `ocr-grc-1.gz` | [grc.traineddata](https://github.com/tesseract-ocr/tessdata_fast/blob/main/grc.traineddata) |
| `ocr-he-1.gz` | [heb.traineddata](https://github.com/tesseract-ocr/tessdata_fast/blob/main/heb.traineddata) |
| `ocr-it-1.gz` | [ita.traineddata](https://github.com/tesseract-ocr/tessdata_fast/blob/main/ita.traineddata) |
| `ocr-la-1.gz` | [lat.traineddata](https://github.com/tesseract-ocr/tessdata_fast/blob/main/lat.traineddata) |
| `ocr-ro-1.gz` | [ron.traineddata](https://github.com/tesseract-ocr/tessdata_fast/blob/main/ron.traineddata) |
| `ocr-ru-1.gz` | [rus.traineddata](https://github.com/tesseract-ocr/tessdata_fast/blob/main/rus.traineddata) |
