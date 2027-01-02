# Web-Based Corpus Analyzer (WBCA) — Version 2

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Made with HTML/CSS/JS](https://img.shields.io/badge/Made%20with-HTML%2FCSS%2FJS-orange)](https://developer.mozilla.org/en-US/docs/Web)
[![Runs in browser](https://img.shields.io/badge/Runs-100%25%20in%20browser-brightgreen)](#-privacy--security)

**From word keyness to phraseological keyness.**

WBCA Version 2 is a free, open-source, browser-based corpus linguistics tool. It extends the KWIC-centred workflow of Version 1 from single words to **lemmas, n-grams, p-frames, and POS-grams**, so that word-level and phrase-level keyness can be computed and compared under one consistent statistical setting. The whole tool is a **single HTML file**: there is nothing to install, no server, and no account. **All processing happens locally in your browser — your texts are never sent anywhere.**

---

## 🌐 Access the Tool

| | Link |
|---|---|
| **▶ Run WBCA in your browser** (always opens the latest build) | <https://ishitatu.github.io/Web-based-corpus-analyzer-VER2/> |
| **Latest build — HTML file (view / download)** | <https://github.com/ishitatu/Web-based-corpus-analyzer-VER2/blob/main/WBCA_1-8_ver2_20270102.html> |
| **Demo corpus** (ZIP; plain-text and tagged versions of the same texts) | Plain text: <https://github.com/ishitatu/Web-based-corpus-analyzer-VER2/blob/main/English_corpus_demo_public_20270102.zip><br>Tagged: <https://github.com/ishitatu/Web-based-corpus-analyzer-VER2/blob/main/English_corpus_demo_public_20270102-tagged-marked.zip> |
| **Tag lists and comparison tables** (Excel: the POS tags used in WBCA and how they correspond, and the built-in lists of stopwords and abbreviations) | English: <https://github.com/ishitatu/Web-based-corpus-analyzer-VER2/blob/main/WBCA_Tag_Lists_and_Comparison_Tables_1-8_20270101.xlsx><br>Japanese (日本語): <https://github.com/ishitatu/Web-based-corpus-analyzer-VER2/blob/main/WBCA_%E3%82%BF%E3%82%B0%E4%B8%80%E8%A6%A7%E3%81%A8%E6%AF%94%E8%BC%83%E8%A1%A8_1-8_20270101.xlsx> |
| **Google Site (documentation + embedded tool)** | <https://sites.google.com/view/web-basedcorpusanalyzerver2/> |
| **This repository** | <https://github.com/ishitatu/Web-based-corpus-analyzer-VER2> |
| **Version 1** | <https://github.com/ishitatu/Web-based-corpus-analyzer-> |
| **Google Colab — WBCA_POS_Tagger_20261230.ipynb** (POS tagging and lemmatisation; English and Japanese) | Open in Google Colab: <https://colab.research.google.com/drive/1MHGq_iNO2FepouLpW4sa5ZA0v-lVmVOS?usp=sharing><br>Notebook file: <https://github.com/ishitatu/Web-based-corpus-analyzer-VER2/blob/main/WBCA_POS_Tagger_20261230.ipynb> |

**Latest build:** `WBCA_1-8_ver2_20270102.html`.

**Offline use**: open the HTML file page above, click **Download raw file** (the ⬇ icon at the top right of the file view), and open the downloaded `WBCA_1-8_ver2_YYYYMMDD.html` in any modern browser (double-click). The GitHub file page itself only shows the file (it is too large to preview), so use the GitHub Pages link to run the tool online. Everything, including the built-in reference corpora, is embedded in the file, so it works without an internet connection (the one exception is the optional kuromoji analyser for Japanese; see [Privacy & Security](#-privacy--security)).

> The file name carries the build date (e.g. `20270102`). The repository holds the latest build; earlier builds remain in the [commit history](https://github.com/ishitatu/Web-based-corpus-analyzer-VER2/commits/main) for reproducibility (open a commit and choose **Browse files**). To keep exactly the build used in a study, download the file and archive it with your data.

### 📁 Files in this repository

| File | What it is |
|---|---|
| `index.html` | The page behind the GitHub Pages address: it opens the latest build |
| `WBCA_1-8_ver2_20270102.html` | **The tool** (latest build, Sections 1–8) |
| `English_corpus_demo_public_20270102.zip` | Demo corpus, plain text: 130 public-domain English texts in 13 folders (10 files each), with `README.md` and `sources.csv` |
| `English_corpus_demo_public_20270102-tagged-marked.zip` | The same demo corpus, POS-tagged and lemmatised with the code of the POS Tagger notebook (`word_POSd_POSs_lemma`, with spacing marks), with `README.md` and `sources.csv` |
| `WBCA_POS_Tagger_20261230.ipynb` | The Google Colab notebook that tags and lemmatises plain texts for WBCA (English and Japanese) |
| `WBCA_Tag_Lists_and_Comparison_Tables_1-8_20270101.xlsx` | Tag lists and comparison tables (English) |
| `WBCA_タグ一覧と比較表_1-8_20270101.xlsx` | The same tables in Japanese (タグ一覧と比較表) |
| `README.md` | This guide |
| `LICENSE` | The MIT License |

---

## 🚀 Quick Start (5 minutes)

1. **Open** WBCA (the link above, or the downloaded file).
2. **Section 1**: leave *Data Type* on **Auto-detect** (default) and choose a **folder** under *Folder upload* whose sub-folders are your corpora (e.g. `Move1/`, `Move2/`, `Intro/`, `Discussion/`). Plain `.txt` files are enough to start. Then click **Load & Parse Corpus**. (Some browsers ask whether to "upload" the folder; the files are only read inside your browser.)
3. **Section 2** shows the mode (Plain text / Tagged corpus) and the numbers of files, tokens, types, and source tokens, with a per-file table — a quick sanity check that the corpus parsed as expected.
4. **Section 3a**: tick which folders are **Target** and which are **Reference** (a folder may be ticked on both sides). Optionally drag rows by their ⋮⋮ handle to reorder the folders, or give them shorter names with **✎ Rename folders**.
5. **Section 8a**: choose a feature type (word / lemma / n-gram / p-frame / POS-gram, …), tick one or more keyness measures, and click **Compute Keyness / Frequency**.
6. Click any row to see its concordance lines in **KWIC (Section 4)**; click a KWIC line to read the whole text in **Original Text (Section 5a)**.
7. **Copy** any table to the clipboard, or **export** it to Excel / CSV (APA 7th or MLA 9th formatting can be chosen under *Formatting Tables* in Section 1).
8. To repeat the analysis later, click **Save** (*Settings profile*, at the top of the page) and keep the JSON file.

**Try it with the demo corpus**: the demo corpus comes in two versions of the same texts (links above). `English_corpus_demo_public_20270102.zip` is plain text: unzip it and choose the folder `English corpus` in step 2. `English_corpus_demo_public_20270102-tagged-marked.zip` is the same corpus tagged with the code of the POS Tagger notebook, in the `word_POSd_POSs_lemma` format (e.g. `errors_NNS_NOUN_error`) and with spacing marks: unzip it and choose the folder `English corpus-tagged`, so that lemma and POS features can be demonstrated. Each version holds 130 texts in 13 folders of 10 files each (about 1.14 million words, excluding punctuation): `Literature Corpus`, `phineas_and_ferb_corpus` (children's literature), `history copus`, `Religion and Philosophy Corpus`, `Social Science & Society corpus`, `education and reference corpus`, `medicine & health`, `art culture corpas`, `Lifestyle & Hobbies corpus`, `speach corpus` (American political speeches), `english speach corpus` (addresses to students), `mayor speech corpus` (US Presidents' annual messages) and `football corpus`; in the tagged version the folder names end in `-tagged`. For example, set `Literature Corpus` as Target and `history copus` as Reference.

**About the demo corpus:** all 130 texts are in the public domain: the beginnings of books (up to the end of the paragraph with the 10,000th word) and speeches, published before 1930 by authors, translators and editors who died before 1958 (and F. D. Roosevelt's inaugural address of 1933, a work of the US government). Title pages, contents, headings on a line of their own, footnotes, advertisements, and the text added by the digitisers were removed. The ZIPs include `README.md` (contents of the folders, length, copyright, with a note for countries where copyright lasts 70 years after death, and preparation) and `sources.csv` (every file with its folder, title, author and number of words). The tags in the tagged version were assigned automatically (spaCy, `en_core_web_trf` 3.8.0, with the code of the POS Tagger notebook).

For lemma / POS-based features (lemma, POS-gram, Word+POS, Advanced KWIC), first run your texts through the companion Colab notebook (**POS Tagger**), which outputs `word_POSd_POSs_lemma` tagged text for English and Japanese. The name of every tagged file it writes ends with the model (for Japanese, the analyser and dictionary) and its version, after two underscores (`article01.txt` becomes `article01__en_core_web_sm-3.8.0.txt`); the text inside is the same whatever the name, and WBCA shows the name as the file name. The tags it gives are listed and compared in the **tag lists** (Excel, link above).

---

## ✨ What's New in Version 2

| Area | Version 1 | Version 2 |
|---|---|---|
| Feature types | Word-centred (with basic n-gram/p-frame support) | **Word (surface / lemma), n-gram, p-frame, cluster, POS and POS-gram (simple / detailed), and Word / n-gram + POS combinations** for frequency lists and keyness; KWIC, concordance plots, and collocation search words, lemmas, n-grams, p-frames, POS tags, POS-grams, and regular expressions |
| Keyness measures | Freq-LL, Text-LL, MTK | **20+ measures**: Freq-LL(2)/(4), Text-LL(2)/(4), BH q (FDR), χ² (± Yates), BIF(2)/(4), LogRatio, FreqDiff(%), Odds/Risk Ratio, MTK, ELL, Dice, Cosine, MI, CSM, McNemar, Fightin' Words z, Wilcoxon (p / BH q), rank-biserial r |
| Corpus sizes | — | **Selectable**: normalised frequencies and statistics can each be based on the number of words (default), lemmas, n-grams of the same length, or the features themselves |
| Dispersion | Range, Juilland's D, Gries's DP | + **DP_norm, Carroll's D₂, Rosengren's S, KL divergence, DispRatio, DispBIF, DispLogR**, computed separately for the Target and Reference side |
| Reference corpus | Uploaded Reference only | + **Built-in general corpora**: BNC1994 (whole / written / spoken), BNC2014, AmE06, BE06, Brown (lower-case and mixed-case) — word/surface level |
| Multi-corpus comparison | — | **8b) Multi-Corpus Keyness**: each Target folder scored independently against one merged Reference, in a single summary table, with an overlap matrix and a feature profile across corpora |
| Measure comparison | — | **8c) Multi-Measure Analysis** (Chujo & Utiyama 2006-style): overlap matrix, Kendall's τ correlations, top-N lists per measure, frequency-band profile |
| Lexical diversity | Token / Type / TTR | + **Guiraud's R, CTTR, Herdan's C, Maas a², Dugast's U, Brunet's W, STTR, MATTR, MTLD, HD-D, vocd-D, Yule's K / I**, lexical density |
| Collocation statistics | ~10 measures | **26 statistics** incl. MU, MS, Cohen's d, Log Ratio, log odds ratio, Fisher's Exact, Poisson-Stirling, Tanimoto (numeric Jaccard), Cosine, Simpson, DKL — with **CPN (Collocation Parameters Notation)** support |
| Preprocessing | Basic tokenisation | + **Three word-definition modes, editable abbreviation lists and boundary marks, punctuation marks and symbols as optional units, number handling (4 modes), apostrophe and hyphen unification, British ↔ American spelling normalisation, editable stopword lists (English and Japanese), Japanese corpus mode, APA 7th / MLA 9th export formatting** |
| Reproducibility | — | Every Excel export includes a **settings sheet** (CSV files carry the same record as `#` lines); **settings profiles** (JSON) can be saved and loaded; **CPN** strings for collocations; **p-value columns** with UCREL critical values; a **Statistics reference** documenting every formula inside the tool |

---

## 🧭 Design Principles

- **One workflow, many units.** The same Target-vs-Reference logic, the same measures, and the same thresholds apply whether the unit of analysis is a word, a lemma, an n-gram, a p-frame, or a POS-gram. Results for different units are therefore directly comparable.
- **Quantitative → qualitative in one click.** Every frequency, collocation, or keyness row links back to KWIC lines and to the full original text, so statistical results can always be verified against actual usage.
- **Transparent statistics.** All formulas are documented in the in-tool Statistics reference; nothing is a black box.
- **Local-only processing.** Suitable for unpublished, learner, spoken, clinical, or otherwise sensitive corpora.

---

## 🌟 Core Functions (Sections 1–8)

| Section | Feature | Description |
|---|---|---|
| 1 | **Data Type & Upload** | Plain / Tagged modes with auto-detect; folder or multi-file upload; sentence-ending marks and abbreviation lists; word definition and tokenisation, number handling, apostrophe and hyphen unification, spelling normalisation, table formatting for exports, stopword customisation, Japanese corpus mode |
| 2 | **Corpus Summary** | Mode, file, token, type, and source-token counts, sortable per-file table — an instant sanity check before analysis |
| 3 | **Corpus Overview** | 3a) Target/Reference selection per folder (reordering, renaming, merged Target groups) with descriptive statistics, lexical-diversity metrics, and charts; 3b) POS-tag distribution (Tagged mode) with charts |
| 4 | **KWIC** | Exact / Wildcard / Regex search on words, lemmas, n-grams, p-frames, POS tags, and POS-grams; Advanced `surface_POSd_POSs_lemma` patterns; positional filters (L1–L5 / node / R1–R5); sorting; colour-coded context |
| 5 | **Text Data** | 5a) full original text of any hit; 5b) concordance (dispersion) plot grouped by file or folder |
| 6 | **Collocation Analysis** | Target vs Reference collocate profiles; 26 statistics; window, window boundary, window-size adjustment (a/b), and C/NC thresholds mapped to CPN |
| 7 | **High-Frequency Features** | Frequency lists for any feature type; ties handling; general-corpus comparison; feature and POS filters; bar charts |
| 8 | **Keyness Analysis** | 8a) standard Target-vs-Reference keyness with 20+ measures; 8b) Multi-Corpus Keyness; 8c) Multi-Measure Analysis |

This public release contains Sections 1–8. An extended research build (Sections 9 and above: frequency-table import/export, visualisation, TSV/Stanza-Biber input, multi-dimensional analysis, and other experimental analyses) exists separately; please contact the author if you are interested.

### Tools on every page

- **🧭 jump to…** — each section heading has a menu that jumps to any other section; the round **↑** button (bottom right) returns to the top.
- **Settings profile (JSON)** — **Save** / **Load** at the top of the page (see [Section 1](#-section-1-data-input)).
- **↺ Reset** (bottom left) — clears every computed result in Sections 4–8 to free memory before the next run, and stops the computations that are still running. The loaded corpus, folder selections, and settings are kept.

---

## 📥 Section 1: Data Input

### Input modes

| Mode | Format | Enables |
|---|---|---|
| **Plain text** | untagged `.txt` | word / n-gram / p-frame / cluster (surface forms) |
| **Tagged** | `word_POSd_POSs_lemma` (produced by the companion [POS Tagger notebook](https://colab.research.google.com/drive/1MHGq_iNO2FepouLpW4sa5ZA0v-lVmVOS?usp=sharing)) | + lemma, POS, POS-gram, Word+POS, and n-gram+POS features; Advanced KWIC; 3b) tag distribution |
| **Japanese** | plain Japanese text with **Japanese corpus** ticked, or tagged Japanese (`word_POSd_POSs_lemma` from the POS Tagger notebook, `word_POS` from other tools) | word boundaries from spaces (already segmented text), the browser's own word segmenter, or kuromoji (which also adds POS and base forms) |

`POSd` is the detailed (Penn Treebank-style) tag and `POSs` the simple (Universal POS) tag, e.g. `analysed_VBD_VERB_analyse`. A tagged token is read from the right, so a multi-word unit such as `chronic_kidney_disease_NN_NOUN_disease` keeps its underscores. **Auto-detect** (default) samples the first file and selects the mode automatically. The tags that each tagger gives (spaCy for English; kuromoji with the IPA dictionary, and MeCab + UniDic or SudachiPy for Japanese) and how the detailed tags map to the simple ones are listed in the **tag lists** (Excel, English and Japanese).

**Spacing marks.** For English, the POS Tagger notebook also keeps the spaces and the line breaks of the source text in the tagged file (as thin and hair spaces, which other programs read as ordinary white space). WBCA then makes the words, the sentences, and the n-grams of the tagged corpus exactly as it does for the plain text, so with the same settings both versions of a corpus have the same Tokens, Types, and n-gram totals, apart from rare forms that the tagger divides in its own way (in the demo corpus, seven words of 1.14 million, for example the dialect form `you'm`). Tagged files without these marks can be used as before.

### Upload options

- **Folder upload**: each sub-folder of the selected parent folder becomes an independent corpus (e.g. `Move1`, `Move2`, or `L1`, `L2`). This is the recommended way to set up a Target/Reference design.
- **Multiple files**: files uploaded without a folder are grouped into a single virtual folder called *Ungrouped*.
- Hidden files (`.DS_Store`, `__MACOSX`, …), system files (`Thumbs.db`, `desktop.ini`, …), empty files, and non-text files (`.docx`, `.pdf`, images, …) are left out automatically, and WBCA lists what it left out.
- Text files should be UTF-8 (with or without BOM) or UTF-16 with BOM; other files are read as Shift_JIS (when they look Japanese) or Windows-1252, with a warning.
- Punctuation and SPACE tokens are not counted as words (punctuation marks and symbols can be counted as units of their own; see *Punctuation and symbols* below).

### Preprocessing settings

- **P-frame settings**: whether the `*` slot may stand at the first / last position, with a live table of the generated patterns (e.g. for 4-word frames: `1 * 3 4`, `1 2 * 4`, `1 2 3 *`). Frames with several `*` slots are made with the *Stars (\*)* setting in 7) and 8).
- **Line breaks in the text**: one choice of three. *Join the lines of a paragraph* (default): a sentence, an n-gram, and a KWIC context go on into the next line and stop at an empty line. *Merge short lines*: joins all the lines of a file, also over empty lines (subtitles with punctuation that have an empty line after every caption). *Line breaks are boundaries*: every line is a unit (subtitles without punctuation, lyrics, lists). When a file has (almost) no sentence-ending marks, a note says that its number of sentences cannot be known
- **Sentence-ending marks**: an editable list of the marks that end a sentence (**Default** restores it); it applies to plain and tagged text, English and Japanese. By default a sentence does not end after an initial (`David J. Malan`)
- **Sentences of a tagged corpus**: as in plain text (default, for files with spacing marks) or the sentences of the tagger
- **⚙ Customize Abbreviations**: three editable lists — abbreviations **before a name or a label**, which never end a sentence (e.g. `Dr.`, `Fig.`, `i.e.`); abbreviations **that can end a sentence**, which end it only before a capital letter or at the end of a line (e.g. `et al.`, `U.S.`, `p.m.`); and abbreviations **before a number** (`p. 5`, `No. 3`, `Vol. 2`). Each list has **Apply** and **Default**; the first and the third can also be loaded from a `.txt` or `.csv` file and downloaded as CSV / txt. *Keep listed abbreviations as one word* treats `Fig.`, `U.S.`, `et al.` as single words.
- **Respect sentence boundaries** for n-grams, p-frames, and POS-grams (on by default): n-grams do not cross the sentence-ending marks, nor the marks listed under **Also stop at these marks** (by default semicolons, colons, brackets, quotation marks, and dashes, with separate lists for English and Japanese; add a comma to stop there too)
- **Word definition** (all modes, plain and tagged), three modes:
  - **Default** (loosest): letter/number runs, with decimal numbers, thousands separators (`1,000`), and dotted abbreviations (`U.S.`, `e.g.`, `Ph.D.`) kept together; four options, all on by default, treat hyphenated forms (`state-of-the-art`) and apostrophe forms (`can't`, `we'll`, `patient's`) as one word, merge listed symbols that stand between two words (`AT&T`, `and/or`, `5:30`), and attach a symbol at the edge of a word (`$5.50`, `50%`, `C++`)
  - **Word-character based**: symbols are word boundaries (`U.S.` → `u` + `s`); `-`, `'`, or listed symbols can be kept inside a word
  - **Custom regex** (strictest): only word units that fully match your own pattern are kept (case-insensitive option)
- **Unify apostrophes / hyphens**: converts typographic apostrophes (’ ‘ ʼ ＇) to `'` so that `don't` and `don’t` are counted as one type, and hyphen variants (‐ ‑ －) to `-`; dashes and minus signs (‒ – — −) optionally too. **Apply word settings** rebuilds the word units in place (no re-upload) and clears earlier results in 4)–8).
- **Punctuation and symbols**: Sections 4, 6, 7, and 8 can count them as units of their own, with *Punctuation* and *Symbols* set to Exclude (default) / Include / Only (Exclude / Include in Section 4); *Count them in the corpus size* adds them to the corpus size. The same mark repeated without a space (`...`, `!!`) is one unit. By default a run of different sentence-ending marks (`?!`, `？…`) is one unit too, and the full-width and half-width forms of a mark (`？` `?`) are one item
- **Part of speech of a joined word**: which tag a word made of several tokens (`don't`, `off-the-shelf`) takes in POS-grams, Word+POS, and n-gram+POS
- **Number handling**: keep as-is / replace pure-number tokens with `#` / replace every digit with `#` / ignore pure-number tokens. A "pure number" consists only of digits and `.` `,` `-` separators (`2014`, `3.5`, `1,000`, `-12`). The setting also decides whether numbers count as words in Tokens / Types / TTR, and the KWIC lines show it.
- **Spelling**: no change, British → American, or American → British normalisation (2,936 built-in word-form pairs, downloadable; surface forms only — lemmas are untouched)
- **Japanese corpus**: word boundaries Auto / Spaces (already segmented) / Browser segmenter (`Intl.Segmenter`) / kuromoji (words, POS, and base forms); the segmented or kuromoji-tagged text can be downloaded as `.txt` files and loaded again later. The browser segmenter does not divide every word in the same way in every browser (Firefox and Chrome differ): use one browser for a whole study, or load the downloaded segmented text
- **Formatting Tables**: APA 7th, MLA 9th, or plain (User edition) styling for the tables on the screen and the look of the Excel files, with an optional title and note; formatted tables can also be saved as HTML. **Decimals** sets how many decimals are seen (Auto: two, and two significant digits below 0.1; or 2, 3, 4), and **Rounding** how they are rounded (round half up by default; truncate, round down, or round up). Only what is seen is rounded: CSV and Copy Table always hold the full computed values, and so do the cells of Excel with round half up.
- **⚙ Customize Stopwords**: built-in lists that can be edited, loaded from a `.txt` / `.csv` file, and downloaded (CSV / txt), chosen separately for surface forms and lemmas:

  | Language | Surface lists (entries) | Lemma lists (entries) |
  |---|---|---|
  | English | Integrated ★ (359), Gensim (337), spaCy (326), scikit-learn (318), Function words (short contexts) (286), Elasticsearch-default (33) | Integrated ★ (361), Gensim (339), spaCy (328), scikit-learn (320), Function words (short contexts) (286), Elasticsearch-default (33) |
  | Japanese | Integrated ★ (201), Function words (short contexts) (213), spaCy-ja (154), stopwords-iso-ja (134) | Integrated ★ (208), Function words (short contexts) (213), spaCy-ja (160), stopwords-iso-ja (137) |

  ★ = recommended (all sources combined). A separate **Function words** list (English 231, Japanese 93) tells function words from content words for the *Word class* filter; it can optionally be added to *Exclude stopwords* as well. The stopword lists filter Word (surface) and Word (lemma) features; n-grams are filtered by *Word class* instead.

> ✅ Each setting states when it takes effect — when the corpus is loaded (**Load & Parse Corpus**), with **Apply**, or at the next **Compute** — and Apply rebuilds the word units in place, so large corpora do not have to be re-uploaded.

> 💾 **Settings profile**: **Save** / **Load** at the top of the page store every on-screen setting (including Target/Reference choices, folder names, abbreviation lists, and stopword lists) as a JSON file, so an analysis can be set up again exactly. The corpus itself is not stored; after loading a profile, load the corpus and the folder selections are applied to it.

---

## 🎯 Sections 2–3: Corpus Summary & Overview

### Section 2: Corpus Summary

- Mode (Plain text / Tagged corpus), number of files, Tokens, Types, and **Source tokens** (the original loaded units, including punctuation and SPACE, before word grouping)
- Per-file table (Folder, File, Tokens, Types, Source tokens), sortable by folder, file, or tokens

### Section 3a: Corpus Information

- Per-folder Target/Reference checkboxes (a folder may serve on both sides), "All" toggles, and drag-and-drop reordering (⋮⋮); the folder order is shared with 8a–8c
- Synchronisation: Target selections are synchronised in two independent pairs (3a ↔ 8a, and 8b ↔ 8c); Reference selections are shared by all four sections
- **Merge targets**: combine several folders into one Target corpus without re-uploading (**+ Add group**, **Auto pair**, **Initialize**); groups are made in 3a and used by the linked sections
- **✎ Rename folders**: give folders new names (e.g. shorter labels for tables and figures); the names are used in every section, table, figure, and file, are kept in the settings profile, and **Reset** gives back the names of the folders on disk (renaming reloads the corpus from the chosen files, so press Compute again; Target / Reference choices and the folder order stay as they were)
- Descriptive statistics per folder: files, sentences, paragraphs, min / max / median / mean tokens per file, Tokens, Types, TTR, sentence and word length (min / max / median / mean / SD); in Tagged mode also lemma tokens / types / TTR and lexical density
- **Compute lexical-diversity stats** (off by default, for speed) or **⚙ Compute all metrics** adds Guiraud's R, CTTR, Herdan's C, Maas a², Dugast's U, Brunet's W, STTR, MATTR, MTLD, HD-D, vocd-D, Yule's K / I; the STTR and MATTR windows (default 1,000 and 500 words), the exponent of Brunet's W (default 0.165), and, in Tagged mode, how lexical density is counted (words or tagger tokens) can be changed and the metrics recomputed. 📖 **Metric definitions** explains every index.
- **Normalized frequency**: per 100 … 10,000,000 words (default: per million), used by 3b, 7, 8a, and 8b
- Copy Table / Export to Excel / Export to CSV
- 📊 **Charts**: bar chart (folder values), pie chart (folder shares), TTR growth curve, radar (lexical-diversity profile), heatmap (folders × metrics), and box plots of sentence length and word length; the folders and metrics to plot can be chosen

### Section 3b: Tag Distribution (Tagged mode)

- Two tables: **POS (simple)** — Universal POS tags — and **POS (detailed)** — Penn Treebank tags
- Values as raw frequency, normalised frequency, or percentage of folder tokens; either orientation (folders × tags or tags × folders); Top 10 / 20 / 50 or all tags; optionally tags outside the standard set; **Exclude punctuation**; ⚙ **Tag visibility** to hide tags from the table and charts
- Charts: stacked bar (all folders), pie (all folders as a grid, or a single folder), and heatmap (folders × tags), optionally with values

---

## 🔍 Sections 4–5: KWIC & Text Data

- **Search modes**: Exact (`cell|cells`), Wildcard (`*ing`, `b?t`), Regex (`stud(y|ies|ied)`), with a case-insensitive toggle (one setting for Sections 4 to 8: the toggles change together); feature types word / lemma / n-gram / p-frame / POS / POS-gram / Regex
- **Advanced mode** (Tagged): `surface_POSd_POSs_lemma` patterns, e.g. `as_IN_ADP_*`, `*_NN|NNS_NOUN_*`, `*_*_*_analyse`, with one input per token (**Hide Token Inputs** folds them away)
- **Display**: max lines in the table (Export to Excel always outputs every line), left / right context size, scope (Target only / Reference only / All folders / specific folders), surface or tagged view, and three highlight colours (blue / red / green), each assigned to a position (L5…L1, node, R1…R5); **Range** colours every word from L1 / R1 up to the chosen position
- **Positional filters**: Left / Node / Right; Exact / Partial / Wildcard / POS (simple / detailed) / POS-gram (simple / detailed) matching; any position in the context shown, a single position (L1–L5, R1–R5), or every position from L1 / R1 up to it (**Range**); **Exclude** to keep only lines that do *not* match (e.g. "`the` at L1 and no noun at R1")
- **Sorting**: by the N-th word on the left, the node, or the right (A→Z / Z→A), with a list of the most frequent sort keys, or by clicking the Folder / File column headers
- **Export**: copy lines or nodes; Excel / CSV with all hits
- Clicking a row in 7) or 8) fills in the search and shows its KWIC lines; clicking a collocate in 6) narrows the lines to that collocate
- **5a) Original Text**: click any KWIC line to open the full source text, colour-coded in the same way, with the hit highlighted
- **5b) Concordance Plot**: barcode-style dispersion plot of any feature type (or an Advanced-mode pattern, synced with KWIC) in the Target and/or Reference, grouped by file or folder, optionally hiding files with no hits; click a bar to open its KWIC lines; copy, or save as JPEG / SVG (optionally black & white)

---

## 🔗 Section 6: Collocation Analysis (Target vs Reference)

- Node = a word, lemma, n-gram, p-frame (e.g. `in the *`), POS tag / POS-gram, or regex, or an Advanced-mode pattern (Tagged); collocates counted as surface / lemma / POS (simple / detailed); window L1–5 / R1–5
- **Window boundary**: whole file / line breaks / sentence-ending marks (`.` `!` `?`) and line breaks / those plus `;` `:` / any punctuation
- **Statistics (26)**: Frequency, MU, t-score, z-score, MI, MI², MI³, LL(G²)-2 / -4, LogDice, Dice, MS, Delta P (both directions), Cohen's d, Log Ratio, Log Odds Ratio, χ², Fisher's Exact, Poisson-Stirling, Log-Log, Tanimoto (numeric Jaccard), Cosine, Simpson, DKL / Reverse DKL contribution
- **Corpus size (total)** used by the statistics: by default the number of words, or of lemmas when the collocates are lemmas; it can also be fixed to words or lemmas. The sizes used are shown beside the setting
- **Window-size adjustment**: Valid context slots (*b*, default, window-size adjusted: the context slots that remain within the window boundary) vs Node frequency (*a*, unadjusted)
- **Thresholds**: Min score / Min C (collocate frequency) / Min NC (co-occurrence frequency); **Collocate POS filter** (UD or Penn Treebank tags)
- Settings map directly to **CPN**, shown under the results — e.g. `4b–MI2(3), L5–R5, C5–NC1; POS simple: NOUN/VERB/ADJ` (Brezina et al., 2015) — so that analyses can be reported and replicated exactly
- Target and Reference collocate lists are shown side by side (all positions and each of L5…R5), making it easy to see which collocates are specific to the Target; click a collocate to narrow the KWIC lines to that position (highlighted in purple)
- Copy Table / Export to Excel / Export to CSV (the CPN string is included)
- 📖 The in-tool **Statistics reference** documents every formula

---

## 📈 Section 7: High-Frequency Features

- Feature types: word / lemma / n-gram / p-frame / cluster / POS / POS-gram, and Word or n-gram + POS combinations; `n`, number of Stars (`*`) with *exactly* / *up to* modes
- For p-frames, the words filling each `*` (`Fillers_T` / `Fillers_R`) are listed per frame, shown as the full n-gram or as the filler words only, all or the top *k*; each filler opens its KWIC lines
- **Cluster**: n-grams that contain a search word (`*`, `?`, `|` allowed) at any position, at the start, or at the end
- Minimum frequency per side, minimum range (files), Top N with **ties handling** (include / exclude / strict) and tie order (alphabetical / generation order)
- **General reference corpora** (built in): BNC1994 (whole 90M / written 85M / spoken 4.4M), BNC2014 (102M), AmE06 (1M), BE06 (1M), Brown (1M; lower-case or mixed-case) — word/surface level
- Stopword exclusion; **Word class** filter (all / content only / function only / mixed only); POS columns
- **Feature filter** (exact or partial match, applied to all folders, the Target only, or the Reference only) and **POS filter** (simple and/or detailed tags combined with OR / AND, exact or partial; counting tagged occurrences only or all occurrences; *main* ignores a word's rare tags, those under a set percentage of its occurrences, as likely tagging errors)
- **Corpus size for the normalized frequency**: the words (default; Biber 1988), the lemmas, the n-grams of the same length, or the features themselves; the size used is shown beside the setting
- Output columns per side: `freq`, `freq%`, `cum%`, `norm` (per million by default), `range`, `range%`; delete selected rows / restore them; Stop a long computation
- 📊 **Bar charts** for the Target and Reference lists: Top N, raw or normalised frequency, either axis orientation, optional cumulative % line
- Copy Table / Export to Excel / Export to CSV

---

## 📊 Section 8: Keyness Analysis

### 8a) Standard (Target vs Reference)

Any combination of measures can be selected (**All** / **None**):

| Category | Measures |
|---|---|
| Significance (token-based) | Freq-LL(2) / (4), χ² (± Yates), **BH q** (Benjamini–Hochberg FDR-corrected) |
| Significance (text-based) | Text-LL(2) / (4), Wilcoxon p / BH q, rank-biserial r |
| Bayesian | BIF(2) / (4) — BIC approximation to twice the log Bayes factor (Wilson 2013) |
| Effect size | LogRatio (Hardie 2014), FreqDiff (%), Odds Ratio, Risk Ratio, ELL |
| Association / similarity | Dice, Cosine, MI, CSM, McNemar (Chujo & Utiyama 2006), **Fightin' Words z** (informative Dirichlet prior; Monroe et al. 2008) |
| Dispersion-aware | **MTK** (Mean Text Frequency Keyness; Larsson, Kim & Egbert 2025); Range, Juilland's D, DP, DP_norm, Carroll's D₂, Rosengren's S, KL; DispRatio, DispBIF, DispLogR |

- The "(2)" and "(4)" suffixes indicate whether the measure is computed from a 2-cell (Target vs Reference frequencies) or a 4-cell (full contingency) table.
- **Corpus size for the statistics** and **Corpus size for the normalized frequency** are set separately (also in 8b; 8c has the first). By default both use the number of words, for n-grams, p-frames, clusters, and POS-grams as well (as in Larsson, Kim & Egbert 2025); the statistics of lemmas use the number of lemmas, and those of POS tags the number of tokens. The n-grams of the same length, or the features themselves, can be chosen instead
- **Frequency of 0** (*if 0*, beside LogRatio): what is added before a ratio is taken when a feature is missing on one side — 0.5 on the zero side only (default; Hardie 2014), 0.5 on both sides, or amounts in proportion to the two corpus sizes. It applies to LogRatio, FreqDiff, Risk Ratio, and DispLogR in 8a–8c and to Log Ratio in 6
- **Show p-values** adds p columns (UCREL critical values: 3.84 / 6.63 / 10.83 / 15.13 for *p* < .05 / .01 / .001 / .0001, df = 1)
- **Use MTK** (with an optional *Weighted pooled SD*; the unweighted default follows Larsson, Kim & Egbert 2025), **Advanced Statistics (Dispersion)** for the dispersion measures of both sides, and the **Dirichlet prior mass** of Fightin' Words (default 1,000)
- Feature type, `n`, Stars (*exactly* / *up to*), Min freq (fT), Top N (0 = all) with ties handling, case-insensitive matching, and a built-in **general corpus as the Reference** (word/surface level)
- Click a row to open its lines in **KWIC (4)**, and a KWIC line to open the **Original Text (5a)**, for immediate qualitative verification
- For p-frames, filler distributions (`Fillers_T` / `Fillers_R`) are listed per frame, each filler clickable through to KWIC
- Results can be sorted by any column, limited by the Target frequency (Min freq (fT)), and narrowed with stopword, word-class, cluster (search word and position), feature, and POS filters; rows can be deleted from the table and its exports
- Long computations show a progress bar and can be stopped (**Stop** / **Cancel**)

### 8b) Multi-Corpus Keyness (Summary Table)

- Each Target folder is scored **independently** against one merged Reference (or a built-in general corpus) — e.g. every rhetorical move against all other moves, or every L1 group against a native-speaker corpus
- **Exclude Target from Reference** option (prevents a folder from being compared against itself when Target folders are also part of the Reference)
- The **ranking measure** is chosen separately from the **statistics exported**, so tables can be ranked by one measure and reported with several (p and q values, DP, DP_norm, and KL are ranked from the smallest; all others from the largest)
- Top N (columns), Max rows kept, ties handling; cells can show the frequency, the normalised frequency, and the range (also in the exports)
- Filters on |stat|, |frequency|, |norm| (dim the other cells, or leave them out and rank again); search in the table (exact or partial, with Exclude); POS filter; **⇄ Transpose**; Copy (features only / with values); Excel / CSV export (summary sheet and detail sheets)
- **Overlap Matrix** (shared top-N features between corpora) and **Feature Profile** (one feature looked up across all corpora, exact / partial / wildcard, from the existing results)
- Cells click through to KWIC with the relevant folder (or merge-group members) pre-selected

### 8c) Multi-Measure Analysis

Reproduces a Chujo & Utiyama (2006)-style comparison of keyness measures on the same data:

- **Table 1 (Overlap)**: number of shared items among each measure's top-N₂ lists
- **Table 2 (Correlations)**: Kendall's τ rank-correlation matrix over the top-N₁ features
- **Table 3 (Top-N words)**: each measure's actual top-N₂ items side by side, with summary rows (average general-corpus frequency / % function words / average word length); optionally with the value of each statistic, a search box that highlights matches, and click-through to KWIC
- **Table 4 (Freq-Band)**: distribution of the top-N₃ items across general-corpus frequency bands (band width adjustable; percentages or counts)

The Reference can be the selected folders (any feature type) or a built-in general corpus (word/surface level); the general corpus is also used for the average frequency in Table 3 and the bands in Table 4. The four tables can be shown in a drop-down, as tabs, or stacked, and an **Overlap Matrix** counts the top-N features shared by each pair of statistics. Measures, ties handling, word class, POS filter, and MTK options are the same as in 8a.

This section makes it easy to see which measures favour high-frequency function words, which favour rare content words, and how far different measures agree — a useful step when choosing and justifying a measure for a study.

---

## 💾 Export

- 📋 **Copy Table** on every table (8b: features only, or with values); pastes cleanly into Excel, Google Sheets, or Word
- Export to **Excel** (`.xlsx`) or **CSV**, with APA 7th / MLA 9th / plain table formatting (the look of Excel; all files hold the full values); every Excel file also contains a `setting` sheet recording the file name and the settings used, and CSV files carry the same record as `#` lines
- **Export formatted tables (HTML)** (Section 1) saves the formatted tables as a web page
- Concordance lines, node lists, keyness tables with all selected statistics, collocate tables (with their CPN), frequency lists, and corpus summaries
- Figures (charts and concordance plots) as JPEG or SVG (vector; text stays editable), optionally in black & white, or copied to the clipboard
- Lists (stopwords, abbreviations, spelling mapping) and segmented or tagged Japanese text as `.txt` / `.csv`; settings profiles as JSON

---

## 🔒 Privacy & Security

**All data processing happens locally in your browser.**

- ✅ Your texts are never uploaded to any server. The tool makes no network requests after the page loads, with one opt-in exception: choosing *Word boundaries = kuromoji* for a Japanese corpus downloads the kuromoji analyser and its dictionary from `cdn.jsdelivr.net` (the texts themselves are still analysed in your browser)
- ✅ No internet connection is required after loading the page; the downloaded file works fully offline (without a connection, a Japanese corpus is split with the browser's own word segmenter instead of kuromoji)
- ✅ Suitable for unpublished, learner, spoken, or otherwise sensitive corpora
- ✅ No account, no cookies, no tracking

---

## 🛠️ Technical Notes

- Any modern browser with ES6+ support (Chrome, Firefox, Edge, Safari); JavaScript must be enabled. Chrome or Edge are recommended for large corpora.
- The HTML file is about 24 MB because the general reference corpora (word-frequency lists) are embedded in it; the first load may take a few seconds.
- Corpus size is bounded by the browser's memory. Corpora of several million tokens work comfortably on an ordinary laptop; for tens of millions of tokens, consider splitting the corpus or closing other tabs. **↺ Reset** frees the memory held by earlier results.
- Long computations show a progress bar and can be interrupted with **Stop / Cancel**.
- Because the tool is a single self-contained file, it can be archived together with a study's data to guarantee that the exact version used remains available.

---

## 📚 Key References

- Benjamini, Y., & Hochberg, Y. (1995). Controlling the false discovery rate: A practical and powerful approach to multiple testing. *Journal of the Royal Statistical Society: Series B*, 57(1), 289–300.
- Biber, D. (1988). *Variation across speech and writing*. Cambridge University Press.
- Brezina, V. (2018). *Statistics in corpus linguistics: A practical guide*. Cambridge University Press.
- Brezina, V., McEnery, T., & Wattam, S. (2015). Collocations in context: A new perspective on collocation networks. *International Journal of Corpus Linguistics*, 20(2), 139–173.
- Chujo, K., & Utiyama, M. (2006). Selecting level-specific specialized vocabulary using statistical measures. *System*, 34(2), 255–269.
- Egbert, J., & Biber, D. (2019). Incorporating text dispersion into keyword analyses. *Corpora*, 14(1), 77–104.
- Gabrielatos, C., & Marchi, A. (2012). Keyness: Appropriate metrics and practical issues. *CADS International Conference 2012*, Bologna.
- Gries, S. Th. (2008). Dispersions and adjusted frequencies in corpora. *International Journal of Corpus Linguistics*, 13(4), 403–437.
- Hardie, A. (2014). Log Ratio – an informal introduction. *CASS Briefings*. <https://cass.lancs.ac.uk/log-ratio-an-informal-introduction/>
- Larsson, T., Kim, T., & Egbert, J. (2025). Introducing and comparing two techniques for key lexical bundles analysis. *Research Methods in Applied Linguistics*, 4(3), 100245. <https://doi.org/10.1016/j.rmal.2025.100245>
- Monroe, B. L., Colaresi, M. P., & Quinn, K. M. (2008). Fightin' words: Lexical feature selection and evaluation for identifying the content of political conflict. *Political Analysis*, 16(4), 372–403.
- Paquot, M., & Bestgen, Y. (2009). Distinctive words in academic writing: A comparison of three statistical tests for keyword extraction. In A. H. Jucker, D. Schreier, & M. Hundt (Eds.), *Corpora: Pragmatics and discourse* (pp. 247–269). Rodopi.
- Wilson, A. (2013). Embracing Bayes factors for key item analysis in corpus linguistics. In M. Bieswanger & A. Koll-Stobbe (Eds.), *New approaches to the study of linguistic variability* (pp. 3–11). Peter Lang.

---

## 📌 How to Cite

**Version 2 (this tool):**

> Ishii, T. (2026). From word keyness to phraseological keyness: Version 2 of the Web-Based Corpus Analyzer (WBCA). Paper presented at the *6th Asia Pacific Corpus Linguistics Conference (APCLC 2026)*, Toyama, Japan, 8–11 September 2026. <https://smartconf.jp/host/file/paper/21598256dc134c48b9478c99cbb35b34>

**Version 1 (background and design):**

> Ishii, T. (2025). Developing Version 1 of the Web-Based Corpus Analyzer (WBCA): A browser-based corpus analysis tool with integrated workflow of KWIC, collocation, and keyness analysis. *Journal of Corpus-based Lexicology Studies*, 8, 1–20.

**Software:**

```
Ishii, T. (2026). Web-Based Corpus Analyzer (WBCA), Version 2 [Computer software].
https://ishitatu.github.io/Web-based-corpus-analyzer-VER2/
```

When reporting results, please also state the build date shown in the file name (e.g. `WBCA_1-8_ver2_20270102`) and, for collocation analyses, the CPN string displayed by the tool. The `setting` sheet of each Excel export records the file name and the settings used.

---

## 🤝 Contributing & Feedback

Bug reports, feature requests, and pull requests are welcome via [GitHub Issues](https://github.com/ishitatu/Web-based-corpus-analyzer-VER2/issues). When reporting a bug, please include the build date, your browser, the input mode (Plain / Tagged), and, if possible, a settings profile (**Save** at the top of the page) and a small sample that reproduces the problem.

## 📄 License

WBCA software is licensed under the MIT License — see the LICENSE file for details. The texts of the demo corpus are in the public domain (see `README.md` and `sources.csv` in the plain-text ZIP); the tags in the tagged version are the automatic output of the tagging tools.

## 🙏 Acknowledgments

- The corpus linguistics community for methodology and feedback
- The compilers of the BNC1994, BNC2014, Brown, AmE06, and BE06 corpora, whose frequency data underlie the built-in reference corpora
- Companion Google Colab notebooks for POS tagging and lemmatisation
- Open-source software used in the tool: SheetJS (Excel export, built into the file), kuromoji.js (optional Japanese analysis), and the stopword lists of spaCy, scikit-learn, Gensim, Elasticsearch, and stopwords-iso

---

**Happy corpus analyzing! 📖🔬**
