# Hacker's Keyboard word suggestion dictionaries

Optional main dictionaries for the word suggestions of Hacker's Keyboard 2 AZ
(Android package `kr.jcb1ee.hackerskeyboard2`), one file per language, in AOSP LatinIME's
binary dictionary format (version 2). The app ships English; the languages below are
downloads from this repository.

## Files

Everything is in [`dicts/`](dicts). [`SHA256SUMS`](SHA256SUMS) has their checksums
(`sha256sum -c SHA256SUMS` from the repository's root); [`NOTICE.txt`](NOTICE.txt) has
each file's source, licence and changes.

| File | Language | Words | Source | Licence |
|---|---|---:|---|---|
| main_cs.dict | Čeština | 171,544 | AOSP cs_wordlist | Apache 2.0 |
| main_da.dict | Dansk | 178,449 | AOSP da_wordlist | Apache 2.0 |
| main_de.dict | Deutsch | 205,888 | AOSP de_wordlist | Apache 2.0 |
| main_el.dict | Ελληνικά | 184,303 | AOSP el_wordlist | Apache 2.0 |
| main_es.dict | Español | 236,193 | AOSP es_wordlist | Apache 2.0 |
| main_fi.dict | Suomi | 223,363 | AOSP fi_wordlist | Apache 2.0 |
| main_fr.dict | Français | 190,425 | AOSP fr_wordlist | Apache 2.0 |
| main_hr.dict | Hrvatski | 210,081 | AOSP hr_wordlist | Apache 2.0 |
| main_it.dict | Italiano | 172,831 | AOSP it_wordlist | Apache 2.0 |
| main_lt.dict | Lietuvių | 198,160 | AOSP lt_wordlist | Apache 2.0 |
| main_lv.dict | Latviešu | 200,570 | AOSP lv_wordlist | Apache 2.0 |
| main_nb.dict | Norsk bokmål | 171,008 | AOSP nb_wordlist | Apache 2.0 |
| main_nl.dict | Nederlands | 178,444 | AOSP nl_wordlist | Apache 2.0 |
| main_pl.dict | Polski | 195,099 | AOSP pl_wordlist | Apache 2.0 |
| main_pt.dict | Português (Brasil) | 170,044 | AOSP pt_BR_wordlist | Apache 2.0 |
| main_pt_pt.dict | Português (Portugal) | 218,457 | AOSP pt_PT_wordlist | Apache 2.0 |
| main_ro.dict | Română | 1,125,204 | AOSP ro_wordlist | Apache 2.0 |
| main_ru.dict | Русский | 220,492 | AOSP ru_wordlist | Apache 2.0 |
| main_sl.dict | Slovenščina | 59,998 | AOSP sl_wordlist | Apache 2.0 |
| main_sr.dict | Српски | 191,608 | AOSP sr_wordlist | Apache 2.0 |
| main_sv.dict | Svenska | 196,739 | AOSP sv_wordlist | Apache 2.0 |
| main_tr.dict | Türkçe | 180,841 | AOSP tr_wordlist | Apache 2.0 |
| main_uk.dict | Українська | 200,000 | Leipzig ukr_news 2022 + 2023 | CC BY 4.0 |
| main_bg.dict | Български | 200,000 | Leipzig bul_news 2020 + 2022 | CC BY 4.0 |
| main_hu.dict | Magyar | 200,000 | Leipzig hun_news 2022 + 2023 | CC BY 4.0 |
| main_sk.dict | Slovenčina | 200,000 | Leipzig slk_newscrawl 2015 + 2016 | CC BY 4.0 |
| main_ca.dict | Català | 136,335 | Leipzig cat_newscrawl 2016 + cat_news 2022 | CC BY 4.0 |
| main_iw.dict | עברית | 94,728 | AOSP iw_wordlist, cleaned up | Apache 2.0 |
| main_ar.dict | العربية | 150,000 | Leipzig ara_news 2020 + ara_wikipedia 2021 | CC BY-SA 4.0 |

## Licences

These files are data and carry their sources' licences, not one for the whole repository:

- **AOSP word lists** (the 23 files marked Apache 2.0): the word lists of
  [AOSP LatinIME](https://android.googlesource.com/platform/packages/inputmethods/LatinIME)
  (`dictionaries/<list>_wordlist.combined.gz`, commit `127336e9f29d69607eab55982324b210279ae8c5`),
  Copyright (C) The Android Open Source Project, under the
  [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0). Converted unchanged,
  except Hebrew: words with Latin letters or digits, and run-together words with a final
  letter inside, dropped.
- **Leipzig Corpora Collection** (uk, bg, hu, sk, ca): word frequency lists of the
  [Leipzig Corpora Collection](https://wortschatz.uni-leipzig.de/en/download) (Wortschatz,
  Leipzig University), news corpora only, under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); these dictionaries are CC BY 4.0
  too. Changes (merging, filtering, reducing to the most frequent words) are described in
  NOTICE.txt. Please cite: D. Goldhahn, T. Eckart, U. Quasthoff: *Building Large Monolingual
  Dictionaries at the Leipzig Corpora Collection: From 100 to 200 Languages.* LREC 2012.
- **Arabic** (main_ar.dict): word frequencies of the Leipzig Corpora Collection's
  `ara_news_2020_1M` (CC BY 4.0) and `ara_wikipedia_2021_1M` corpora; Wikipedia text is
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), so this dictionary is
  CC BY-SA 4.0. Changes (diacritics removed, Arabic letters only, the 150,000 most frequent
  words) are in NOTICE.txt.

## How they are built

With the app's `tools/mkdicts.sh` (`./gradlew optionalDicts` in the
app's source, which is private), which uses AOSP's own
dicttool (`tools/aosp-dicttool/makedict.sh`, built from LatinIME at the commit above) and,
for the Leipzig languages, `tools/mkcombined.py` to turn the corpora's `*-words.txt` into a
word list first. The build is deterministic (the header date is fixed), so the same sources
give byte-identical files and the same SHA256SUMS. Its output (`main_*.dict`, NOTICE.txt,
SHA256SUMS) is copied here unchanged, the files into `dicts/`.

## How the app uses them

The keyboard has no INTERNET permission and never downloads anything itself. Its
Dictionaries screen (Settings > Word suggestions > Dictionaries) has, per language,
**Download**, which opens the file's raw URL in this repository in the browser, pinned to a
commit:

    https://raw.githubusercontent.com/AnessZurba/hkr-dictionaries/<commit>/dicts/main_<lang>.dict

and **Browse**, which imports the downloaded file. The app checks that the file is a
dictionary for that language and compares its SHA-256 with the checksum it ships, so it can
tell the published file from any other. Because the URL names a commit, a file cannot change
under a released app; a new version of a dictionary goes in a new commit, and the app is
updated to that commit and its checksums.
