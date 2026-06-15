# CLI Cheatsheet

This is the dense, one-page index of **every `aegean` command and its key flags**,
each with a copy-pasteable example. It's the lookup card you keep open while you
work; the [CLI](CLI) page is the guided tour that explains each group with prose.
If you've never used a terminal, start with [Getting Started](Getting-Started).

```bash
pip install "pyaegean[cli]"     # adds typer + rich; the core library stays zero-dependency
aegean --help                   # the command map
aegean --version                # pyaegean 0.8.1
```

If you only ran `pip install pyaegean`, the library works but the `aegean` command
isn't installed until you add the `[cli]` extra.

## Three conventions that hold everywhere

| Convention | What it does | Example |
|---|---|---|
| **`--json`** | Print one machine-readable JSON document and nothing else, so results pipe into `jq`, files, or programs. Greek stays readable (`ensure_ascii=False`). | `aegean info lineara --json` |
| **`-` reads stdin** | Anywhere a command takes a `TEXT` argument, `-` reads it from standard input, so commands compose. | `echo "μῆνιν" \| aegean greek lemmatize -` |
| **Exit codes** | `0` success · `1` a domain error (one line on stderr, prefixed `aegean:`) · `2` a usage error. | `aegean greek scan "λόγος"` → exit `1` |

Every command and group answers `-h` / `--help`. The bundled, **offline-from-install**
corpora are `lineara`, `linearb`, `cypriot`, `cyprominoan`, `greek`; three more
download to the cache on first use: `damos`, `sigla`, `nt`.

---

## At a glance

| Group | Commands |
|---|---|
| **(top level)** | `info` `load` `show` `search` `query` `stats` `dispersion` `keyness` `cache` `balance` `cite` `export` `geo` `sign` `bridge` `plot` `workbench` |
| **`greek`** | `normalize` `betacode` `strip` `tokenize` `syllabify` `accent` `quantities` `scan` `ipa` `tag` `lemmatize` `morph` `parse` `gloss` `gloss-nt` `pipeline` `work` `works` `nt-books` `eval` |
| **`analyze`** | `distance` `align` `compare` `nearest` `assoc` `cooccur` `clusters` `structure` `hands` |
| **`data`** | `list` `fetch` `versions` `cache` |
| **`db`** | `build` `search` |
| **`geo`** | (top-level command — coordinates / GeoJSON) |
| **`ai`** | `translate` `gloss` `hypotheses` `ask` `extract` `eval` `providers` |
| **`workbench`** | (top-level command — serve the web UI) |
| **`aegean-mcp`** | separate console script — serve the tools to AI agents over MCP |

---

## Corpus & analysis (top level)

Every corpus command takes a **corpus id** as its first argument and accepts `--json`.

| Command | What it does | Key flags | One-line example |
|---|---|---|---|
| `info` | Corpus overview: size, provenance, license, citation | `--json` | `aegean info lineara` |
| `load` | Filter by metadata; list matches or export them | `--site --period --scribe --support -o/--output --limit` | `aegean load lineara --site "Haghia Triada"` |
| `show` | One document: metadata + line-by-line tokens | `--json` | `aegean show lineara HT13` |
| `search` | Words matching a wildcard sign pattern (`*` = one sign) | `--json` | `aegean search lineara "KU-*-RO"` |
| `query` | Compound-query engine (AND/OR/NOT predicates) | `--where --output-kind --fields --limit` | `aegean query lineara --where "site-is=Zakros"` |
| `stats` | Frequency table of words (or `--signs`) | `--signs --top` | `aegean stats lineara --signs --top 5` |
| `dispersion` | How evenly an item spreads (Gries' DP) | `--signs --top --min-frequency` | `aegean dispersion lineara KU-RO` |
| `keyness` | Characteristic items vs a reference (G² + log-ratio) | `--reference --site/... --signs --top --min-target` | `aegean keyness lineara --site Zakros` |
| `balance` | Accounting reconciliation (KU-RO / TO-SO vs items) | `--strict --json` | `aegean balance lineara HT13` |
| `cite` | Cite the corpus, or the exact filtered subset | `--style --site/...` | `aegean cite lineara --site Zakros --style bibtex` |
| `export` | Export to JSON / CSV / Parquet / EpiDoc / SQLite | `-f/--format -o/--output --level --site/...` | `aegean export lineara -f csv -o lineara.csv` |
| `geo` | Find-site coordinates; GeoJSON with `-o` | `--level -o/--output --json` | `aegean geo lineara` |
| `sign` | Look up one sign: glyph, codepoint, sound value | `--json` | `aegean sign lineara KU --json` |
| `bridge` | Read a deciphered syllabic word as Greek | `--json` | `aegean bridge linearb po-me` |
| `cache` | Inspect (or `--clear`) the opt-in **analysis** cache | `--clear --json` | `aegean cache` |
| `plot` | Draw one figure to a file (`[viz]` extra) | `-o/--output --signs --top --word --meter --dpi …` | `aegean plot keyness lineara --site Zakros -o k.png` |
| `workbench` | Serve the Linear A Research Workbench locally | `-p/--port --no-browser --force` | `aegean workbench` |

### Verified examples

```bash
aegean info lineara --json
```
```json
{
  "corpus": "lineara",
  "documents": 1721,
  "words": 1381,
  "tokens": 6406,
  "signs_in_inventory": 344,
  "source": "GORILA (Godart & Olivier 1976–1985) via mwenge/lineara.xyz",
  "license": "Apache-2.0 (corpus JSON); facsimile imagery © École Française d'Athènes, not redistributed",
  "citation": "Godart, L. & Olivier, J.-P. (1976–1985). Recueil des inscriptions en linéaire A. — https://github.com/mwenge/lineara.xyz"
}
```

Same fact in Python (every corpus command has an API equivalent):

```python
import aegean
c = aegean.load("lineara")
len(c)                  # 1721
c.provenance.license    # 'Apache-2.0 (corpus JSON); …'
```

```bash
aegean search lineara "KU-*-RO"
# 'KU-*-RO': 1 word(s)   →   KU-MA-RO  (count 1)

aegean stats lineara --signs --top 5
# 𐝫 552 · 𐄁 468 · 1 310 · KU 307 · KA 284

aegean dispersion lineara --top 3
# KU-RO  freq 37  range 34/559  DP 0.850 DPnorm 0.851
# KI-RO  freq 16  range 12/559  DP 0.938 DPnorm 0.938

aegean keyness lineara --site Zakros --top 3
# *28B-NU-MA-RE  3/132 vs 0/1249  G2 14.15  log-ratio +6.05  p 0.00017
# (or compare two corpora: aegean keyness nt --reference greek)

aegean balance lineara HT13
# HT13  KU-RO  stated 130.5  computed 131.0  diff 0.5  balances NO

aegean cite lineara --site "Haghia Triada"
# Godart, L. & Olivier, J.-P. (1976–1985). Recueil… [subset: filter(site='Haghia Triada') → 1110 of 1721 documents]

aegean sign lineara KU --json
# {"label":"KU","glyph":"𐙂","codepoint":"U+10642","phonetic":"ku","attrs":{…}}

aegean bridge linearb po-me
# po-me → ποιμήν   (shepherd)
```

### `query` — queryable fields

Build a query from repeated `--where field=value` rows. Rows **AND** by default;
prefix the field with `or:` to OR a row, or `!` to negate it. List the fields with
`aegean query CORPUS --fields`. `--limit` trims only the human table — `--json`
always emits the full result set, so a pipeline never silently loses rows.

```bash
aegean query lineara --where "site-is=Haghia Triada" --where "or:word-prefix=KU" \
       --output-kind words --json
```

| field | scope | kind |
|---|---|---|
| `id-contains` | inscription | text |
| `site-is` | inscription | site |
| `scribe-is` | inscription | scribe |
| `period-is` | inscription | period |
| `support-is` | inscription | support |
| `has-image` | inscription | boolean |
| `has-annotation` | inscription | boolean |
| `ins-contains-word` | inscription | word |
| `word-contains` | word | text |
| `word-prefix` | word | text |
| `word-suffix` | word | text |
| `word-min-syllables` | word | number |
| `word-max-syllables` | word | number |
| `word-contains-sign` | word | sign |
| `word-cooccurs-with` | word | word |
| `word-sign-pattern` | word | text |

### `export` — formats

```bash
aegean export lineara -f csv -o lineara.csv       # → "wrote 1721 documents to lineara.csv (csv)"
aegean export greek   -f epidoc -o greek.xml      # EpiDoc TEI XML
aegean export lineara -f sqlite -o lineara.db     # same DB as `aegean db build`
```

| `--format` | output | needs |
|---|---|---|
| `json` | lossless, round-trippable corpus | core |
| `csv` | one row per document / token / word (`--level`) | core |
| `parquet` | same, columnar | `[parquet]` extra |
| `epidoc` | EpiDoc TEI XML | core |
| `sqlite` | queryable DB with FTS5 | core |

`--level token` (csv/parquet) emits one row per token and spreads per-token
annotations — the Greek NT's lemma / morph / Strong's / gloss — into columns.

### `plot` — figure kinds (`[viz]` extra)

```bash
pip install "pyaegean[viz]"
aegean plot keyness lineara --site Zakros -o zakros.png
aegean plot scansion "ἄνδρα μοι ἔννεπε, Μοῦσα, πολύτροπον" -o scan.svg --meter hexameter
```

| `KIND` | what it draws | relevant flags |
|---|---|---|
| `freq` | top-N sign or word frequencies | `--signs --top` |
| `dispersion` | DP scatter (annotate top N) | `--signs --top` |
| `keyness` | keyness bars (subset vs rest, or `--reference`) | `--reference --site/... --signs --top` |
| `network` | co-occurrence network | `--word` (ego network) `--min-count` |
| `balance` | accounting reconciliation chart | — |
| `scansion` | metrical scansion grid for one Greek line | `--meter` (second arg is the line; `-` = stdin) |

`--output -o` (required) takes `.png` / `.svg` / `.pdf`; `--dpi` sets raster
resolution for PNG (default 150).

---

## Greek NLP — `aegean greek …`

The full Ancient Greek pipeline from the shell. Zero-dependency stages run the
moment you install; the heavier backends are opt-in flags (below). Every text
argument accepts `-` for stdin, and every command takes `--json`. Full prose lives
on [Greek NLP](Greek-NLP).

| Command | What it does | Key flags | One-line example |
|---|---|---|---|
| `normalize` | Unicode-normalize; `--lenient` repairs OCR/Beta-Code | `--form --lenient` | `aegean greek normalize "λόγoς" --lenient` |
| `betacode` | Beta Code → polytonic Greek (`--reverse` for back) | `--reverse` | `aegean greek betacode "mh=nin"` |
| `strip` | Strip all diacritics | — | `aegean greek strip "μῆνιν"` |
| `tokenize` | Words + punctuation (or `--sentences`) | `--sentences --json` | `aegean greek tokenize "ἐν ἀρχῇ ἦν ὁ λόγος."` |
| `syllabify` | Split word(s) into syllables | `--json` | `aegean greek syllabify εἰσφέρω` |
| `accent` | Accent type, position, classification | `--json` | `aegean greek accent λόγος` |
| `quantities` | Per-syllable metrical quantity | `--json` | `aegean greek quantities πατρός` |
| `scan` | Metrical scansion against a fixed template | `--meter --json` | `aegean greek scan "…" --meter hexameter` |
| `ipa` | Reconstructed IPA pronunciation | `--period` | `aegean greek ipa "λόγος" --period koine` |
| `tag` | POS-tag (UD coarse tags) | `--treebank --tagger --neural --json` | `aegean greek tag "ἐν ἀρχῇ ἦν ὁ λόγος."` |
| `lemmatize` | Lemmatize every word | `--treebank --lemmatizer --neural-lemmatizer --neural --json` | `aegean greek lemmatize "μῆνιν ἄειδε θεά"` |
| `morph` | Candidate morphological parses | `--treebank --json` | `aegean greek morph λόγον` |
| `parse` | Dependency-parse a sentence | `--neural --parser --json` | `aegean greek parse "…" --neural` |
| `gloss` | Short LSJ gloss (~270 MB fetch first use) | `--json` | `aegean greek gloss λόγος` |
| `gloss-nt` | Koine gloss from bundled Dodson lexicon (no download) | `--strongs --full --json` | `aegean greek gloss-nt λόγος --full` |
| `pipeline` | The one-call pipeline: per-token records | `--parse --parser --treebank --tagger --lemmatizer --neural-lemmatizer --neural --json` | `aegean greek pipeline "ἐν ἀρχῇ" --json` |
| `work` | Fetch a real Greek work (Perseus / First1KGreek) | `--ref --source --edition -o --json` | `aegean greek work tlg0012.tlg001 --ref 1.1-1.50` |
| `works` | List the curated catalog of well-known works | `--json` | `aegean greek works` |
| `nt-books` | List the 27 NT books + names the loaders accept | `--json` | `aegean greek nt-books` |
| `eval` | Reproduce the published numbers (heavy) | `--treebank --split --neural --tagger --lemmatizer --neural-lemmatizer --json` | `aegean greek eval ud --neural` |

### Stages that work immediately

```bash
aegean greek betacode "mh=nin a)/eide qea/"      # μῆνιν ἄειδε θεά
aegean greek betacode "μῆνιν" --reverse          # mh=nin
aegean greek strip "μῆνιν"                        # μηνιν
aegean greek syllabify εἰσφέρω                    # εἰσφέρω → εἰσ-φέ-ρω
aegean greek quantities πατρός                    # πατρός → πα:common | τρός:heavy
aegean greek ipa "λόγος" --period koine          # loɣos

aegean greek normalize "λόγoς kai" --lenient
# aegean: lenient normalize: repaired 1 Latin letter(s) in Greek words (o→ο)   [stderr]
# λόγος kai

aegean greek tokenize "ἐν ἀρχῇ ἦν ὁ λόγος."
# ἐν / ἀρχῇ / ἦν / ὁ / λόγος / .   (one token per line)
```

`accent` prints a small table; the same fact in Python:

```python
from aegean import greek
greek.accentuation("λόγος").classification     # 'paroxytone'
greek.betacode_to_unicode("mh=nin")            # 'μῆνιν'
```

### Scansion (`scan`)

```bash
aegean greek scan "ἄνδρα μοι ἔννεπε, Μοῦσα, πολύτροπον, ὃς μάλα πολλὰ"
# —⏑⏑|—⏑⏑|—⏑⏑|—⏑⏑|—⏑⏑|—×
# hexameter: dactyl, dactyl, dactyl, dactyl, dactyl, final; caesura: trochaic

aegean greek scan "ὦ κοινὸν αὐτάδελφον Ἰσμήνης κάρα" --meter trimeter
# ×—⏑—|×—⏑—|×—⏑×
# trimeter: metron, metron, metron; caesura: hephthemimeral

aegean greek scan "λόγος"
# aegean: line does not scan as dactylic hexameter (2 syllables): 'λόγος'   [stderr, exit 1]
```

Synizesis is lexical, not guessed: a line that only fits via synizesis on a word
outside the curated lexicon exits `1` with the reason rather than inventing a fit.
`--meter` accepts:

| name | metre |
|---|---|
| `hexameter` | dactylic hexameter (Homer) — the default |
| `pentameter` | elegiac pentameter (second line of the couplet) |
| `trimeter` | iambic trimeter (tragic/comic dialogue) |
| `glyconic` · `pherecratean` · `adonean` | aeolic cola |
| `sapphic_hendecasyllable` | the Sapphic eleven-syllable line |
| `alcaic_hendecasyllable` · `alcaic_enneasyllable` · `alcaic_decasyllable` | the Alcaic stanza lines |

`scan --json` adds `feet`, `syllables`, `quantities`, `caesura`, `meter`, and an
`ambiguous` flag. The same in Python: `greek.scan_hexameter(line).pattern`.

### Tagging, lemmatizing, parsing, morphology

```bash
echo "μῆνιν ἄειδε θεά" | aegean greek lemmatize -
# μῆνιν   μῆνις
# ἄειδε   ἀείδω
# θεά     θεά

aegean greek tag "ἐν ἀρχῇ ἦν ὁ λόγος."
# ἐν ADP · ἀρχῇ NOUN · ἦν VERB · ὁ DET · λόγος NOUN · . PUNCT

aegean greek morph λόγον
# λόγος [NOUN acc sg masc]   λόγος [NOUN acc sg fem]   λόγος [NOUN nom sg neut]   …

aegean greek pipeline "ἐν ἀρχῇ" --json
# [{"sentence":0,"index":1,"text":"ἐν","upos":"ADP","lemma":"ἐν","lemma_known":true,…}, …]
```

A lemma the lexicon doesn't know is still returned, marked `(fallback)` (and
`"known": false` in JSON), so you can tell a real hit from a heuristic guess.

### Glossing

```bash
aegean greek gloss-nt λόγος               # a word, speech, divine utterance, analogy
aegean greek gloss-nt λόγος --full        # λόγος (G3056): a word, speech, divine utterance, analogy.
aegean greek gloss-nt 3056 --strongs      # look up by Strong's number → same gloss
```

`gloss-nt` uses the **bundled** CC0 Dodson lexicon (no download). The classical
`gloss` command uses the larger LSJ index, activated on first use (~270 MB, or
~15 MB if the `lsj-index` dataset is fetched).

### Backend flags (download/build on first use)

Each flag stands in for a `use_*()` activation in the Python API. The first time
you use one it may download a model or build an index to the cache (a note goes to
stderr); after that it's offline.

| flag | activates | first-use cost |
|---|---|---|
| `--treebank` | the Perseus AGDT lexicon | ~75 MB fetch |
| `--tagger` | the generalizing POS tagger | trains from the AGDT |
| `--lemmatizer` | the edit-tree lemmatizer | trains from the AGDT |
| `--parser` | the pure-Python arc-eager dependency parser | trains from the AGDT |
| `--neural-lemmatizer` | the GreTa seq2seq lemmatizer (`[neural]`) | ~232 MB model |
| `--neural` | the **joint neural pipeline** — best tagger/parser/lemmatizer (`[neural]`) | ~518 MB model |

```bash
# heavy — fetches on first use, then offline:
aegean greek pipeline "ἐν ἀρχῇ ἦν ὁ λόγος." --neural
aegean greek parse "ἐν ἀρχῇ ἦν ὁ λόγος" --neural     # UD dependency tree
aegean greek tag "…" --treebank --tagger             # AGDT lookup + perceptron tagger
```

### Loading real Greek works

`work` fetches a CC BY-SA text from Perseus canonical-greekLit / First1KGreek
(commit-pinned, cached once) and parses it into a corpus. `--ref` selects a
section: `1` (book), `1.2` (chapter), `1.1-1.50` (line range); `--source` is
`auto` / `perseus` / `first1k`; `--edition` picks a specific edition file. Browse
ids at scaife.perseus.org. Full reference: [Greek Works and Books](Greek-Works-and-Books).

```bash
aegean greek works                                # curated catalog (table below)
aegean greek work tlg0012.tlg001                  # heavy: the Iliad, one doc per book
aegean greek work tlg0012.tlg001 --ref 1.1-1.50   # just book 1, lines 1–50
aegean greek work tlg0012.tlg001 -o iliad.json    # save as a corpus file
```

The curated catalog (`aegean greek works`):

| id | author | title |
|---|---|---|
| `tlg0012.tlg001` | Homer | Iliad |
| `tlg0012.tlg002` | Homer | Odyssey |
| `tlg0020.tlg001` | Hesiod | Theogony |
| `tlg0020.tlg002` | Hesiod | Works and Days |
| `tlg0085.tlg004` | Aeschylus | Seven Against Thebes |
| `tlg0085.tlg005` | Aeschylus | Agamemnon |
| `tlg0085.tlg006` | Aeschylus | Libation Bearers |
| `tlg0011.tlg001` | Sophocles | Trachiniae |
| `tlg0011.tlg002` | Sophocles | Antigone |
| `tlg0011.tlg003` | Sophocles | Ajax |
| `tlg0011.tlg004` | Sophocles | Oedipus Tyrannus |
| `tlg0006.tlg001` | Euripides | Cyclops |
| `tlg0006.tlg002` | Euripides | Alcestis |
| `tlg0006.tlg003` | Euripides | Medea |
| `tlg0019.tlg002` | Aristophanes | Knights |
| `tlg0019.tlg003` | Aristophanes | Clouds |
| `tlg0016.tlg001` | Herodotus | Histories |
| `tlg0003.tlg001` | Thucydides | History of the Peloponnesian War |
| `tlg0032.tlg002` | Xenophon | Memorabilia |
| `tlg0032.tlg006` | Xenophon | Anabasis |
| `tlg0059.tlg002` | Plato | Apology |
| `tlg0059.tlg003` | Plato | Crito |
| `tlg0059.tlg004` | Plato | Phaedo |
| `tlg0059.tlg030` | Plato | Republic |
| `tlg0086.tlg010` | Aristotle | Nicomachean Ethics |

This is a starting point, not the whole canon — `work` accepts any valid Perseus /
First1KGreek id.

The 27 NT books (`aegean greek nt-books`) and the names `gloss-nt` / `load_nt`
accept:

| book | accepted names | book | accepted names |
|---|---|---|---|
| Matt | matthew, matt, mt | 1Tim | 1timothy, 1tim, 1ti |
| Mark | mark, mk, mrk | 2Tim | 2timothy, 2tim, 2ti |
| Luke | luke, lk, luk | Titus | titus, tit |
| John | john, jn, jhn | Phlm | philemon, phlm, phm |
| Acts | acts, act | Heb | hebrews, heb |
| Rom | romans, rom, rm | Jas | james, jas, jms |
| 1Cor | 1corinthians, 1cor, 1co | 1Pet | 1peter, 1pet, 1pe |
| 2Cor | 2corinthians, 2cor, 2co | 2Pet | 2peter, 2pet, 2pe |
| Gal | galatians, gal, ga | 1John | 1john, 1jn, 1jhn |
| Eph | ephesians, eph | 2John | 2john, 2jn, 2jhn |
| Phil | philippians, phil, php | 3John | 3john, 3jn, 3jhn |
| Col | colossians, col | Jude | jude, jud |
| 1Thess | 1thessalonians, 1thess, 1th | Rev | revelation, rev, rv, apocalypse |
| 2Thess | 2thessalonians, 2thess, 2th | | |

In Python: `from aegean import greek; greek.load_nt("John", ref="1.1-18")` and
`greek.load_work("tlg0012.tlg001", ref="1.1-1.50")`.

### Reproducing the published numbers (`eval`)

`aegean greek eval TARGET` runs the official evaluators against fetched gold data
(heavy). Targets: `ud`, `proiel`, `nt`, `tagger`, `lemmatizer`, `parser`. For `ud`,
`--treebank` is `perseus` / `proiel` and `--split` is `dev` / `test`.

```bash
aegean greek eval ud --treebank perseus --split test --neural   # heavy
```

The exact figures and how they were measured are on [Greek NLP](Greek-NLP) and
[Limitations](Limitations).

---

## Analysis — `aegean analyze …`

Exploratory **surface** analyses over the (largely undeciphered) Aegean material:
evidence to weigh, not conclusions. Method notes are on [Analysis](Analysis).

| Command | What it does | Key flags | One-line example |
|---|---|---|---|
| `distance` | Weighted phonetic distance in [0,1] (0 = identical) | `--json` | `aegean analyze distance KU-RO KI-RO` |
| `align` | Per-position phonetic alignment | `--json` | `aegean analyze align KU-RO KI-RO` |
| `compare` | Compare two words **across** scripts by sound | `--script-a --script-b --fold-aspiration --json` | `aegean analyze compare po-me ποιμήν` |
| `nearest` | Rank a corpus's words by closeness to WORD | `--script-a --fold-aspiration --top --json` | `aegean analyze nearest qa-si-re-u greek` |
| `assoc` | Doc-level association: χ², G², Fisher, PMI | `--json` | `aegean analyze assoc lineara KU-RO KI-RO` |
| `cooccur` | Words sharing a document with WORD, ranked | `--top --json` | `aegean analyze cooccur lineara KU-RO` |
| `clusters` | Stems with productive-suffix derivations | `--min-size --top --json` | `aegean analyze clusters lineara` |
| `structure` | Heuristic doc categories (accounting/libation/…) | `--json` | `aegean analyze structure lineara` |
| `hands` | Scribal-hand profiles / keyness (e.g. DAMOS) | `--hand --top --min-docs --signs --json` | `aegean analyze hands damos` |

### Verified examples

```bash
aegean analyze distance KU-RO KI-RO
# KU-RO ↔ KI-RO: 0.200

aegean analyze align KU-RO KI-RO
# K K match · U I sub-far · - - match · R R match · O O match

aegean analyze compare po-me ποιμήν
# po-me [linearb] → pome    ποιμήν [greek] → poimēn
# similarity 0.62  (distance 0.383)   [+ a per-position alignment table]

aegean analyze nearest qa-si-re-u greek --top 3 --json
# [{"candidate":"ἱστορίης","distance":0.525},{"candidate":"ἄειδε","distance":0.571},
#  {"candidate":"Ἡροδότου","distance":0.612}]

aegean analyze assoc lineara KU-RO KI-RO
# joint/w1/w2/docs 5/34/12/1721 · chi_squared 78.75 · log_likelihood 23.94 · fisher_p 1.6e-06

aegean analyze cooccur lineara KU-RO --top 5
# KI-RO 5 · *306-TU 4 · KU-PA₃-NU 4 · SA-RA₂ 4 · PA-DE 3

aegean analyze structure lineara
# accounting 134 · libation 15 · list 7 · text 2 · other 1563   (heuristic census)
```

`compare` / `nearest` script options (`--script-a` / `--script-b`): `greek`,
`lineara`, `linearb`, `cypriot`. `--fold-aspiration` maps θ/φ/χ → t/p/k, which is
fairer against defective syllabic spelling. These numbers are exploratory — read
the **alignment and the ranking**, not the absolute distance. The Python
equivalent of `distance`:

```python
from aegean import analysis
analysis.phonetic_distance("KU-RO", "KI-RO")    # 0.2
```

`hands` needs a corpus that records a scribe per document (DAMOS does; the bundled
`lineara` records HT scribes too):

```bash
aegean analyze hands damos                       # profile every hand
aegean analyze hands damos --hand "Knossos 103"  # one hand's characteristic words (keyness)
```

---

## Data — `aegean data …`

The fetch-to-cache layer. Nothing here is bundled; everything downloads on demand
and is sha256-verified.

| Command | What it does | Key flags | One-line example |
|---|---|---|---|
| `list` | The fetchable datasets (name, size note, license) | `--json` | `aegean data list` |
| `fetch` | Fetch a dataset into the cache (idempotent) | `--force` | `aegean data fetch grc-joint` |
| `versions` | Reproducibility manifest: version + sha256 | `--json` | `aegean data versions --json > data-versions.json` |
| `cache` | Cache location + current contents | `--json` | `aegean data cache` |

The fetchable datasets (`aegean data list`):

| name | what | license |
|---|---|---|
| `agdt-derived` | prebuilt AGDT lexicon + tagger/lemmatizer/parser models | CC BY-SA 3.0 (Perseus AGDT) |
| `grc-joint` | joint tagger-parser-lemmatizer, ~518 MB (the `[neural]` extra) | CC BY-SA 4.0 |
| `grc-lemma-neural` | GreTa seq2seq lemmatizer, ~232 MB (the `[neural]` extra) | CC BY-SA 4.0 |
| `lsj-index` | prebuilt LSJ lemma→entry index (~15 MB) | CC BY-SA 4.0 (Perseus) |
| `damos-corpus` | DAMOS Linear B corpus, ~5,900 tablets — `load('damos')` | CC BY-NC-SA 4.0 |
| `sigla-corpus` | SigLA Linear A dataset, 781 docs — `load('sigla')` | CC BY-NC-SA 4.0 |
| `nt-corpus` | Greek NT (Nestle 1904), 260 chapters / ~137,800 tokens — `load('nt')` | CC0-1.0 |
| `lineara-images` | 3,368 facsimile/photo files (~116 MB) | academic reference only |
| `linearb-corpus` | bring-your-own Linear B export (no default source) | per your source |
| `workbench-app` | prebuilt workbench web app (~3 MB) — served by `aegean workbench` | Apache-2.0 |

```bash
aegean data fetch grc-joint                       # pre-fetch before going offline
aegean data versions --json > data-versions.json  # pin every dataset's sha256 for a paper
aegean data cache                                 # cache path + contents (override: PYAEGEAN_CACHE)
```

There are **two** caches: this **data** download cache (`aegean data cache`,
override with `PYAEGEAN_CACHE`) and the opt-in **analysis** memoization cache
(`aegean cache`, enabled with `PYAEGEAN_ANALYSIS_CACHE=1`). Licensing details are
on [Data & Provenance](Data-and-Provenance).

---

## SQLite — `aegean db …`

Build a queryable SQLite database from any corpus (documents + tokens + an FTS5
full-text index) and search it.

| Command | What it does | Key flags | One-line example |
|---|---|---|---|
| `build` | Write a corpus to a SQLite DB | `-o/--output --no-fts` | `aegean db build lineara -o lineara.db` |
| `search` | Full-text search a corpus DB's tokens | `--limit --json` | `aegean db search lineara.db KU-RO` |

```bash
aegean db build lineara -o lineara.db        # → "wrote 1721 documents to lineara.db"
aegean db search lineara.db KU-RO --limit 3
#   doc    pos  text
#   HT9a   25   KU-RO
#   HT9b   20   KU-RO
#   HT11a  7    KU-RO
```

`--no-fts` skips the full-text index. `aegean export CORPUS -f sqlite -o file.db`
writes the same database. Load it back in Python with `Corpus.from_sql(path)`.

---

## AI — `aegean ai …` (exploratory, key-gated)

The generative layer. **Every result is exploratory** — a labeled model hypothesis
carrying its grounding, never a citable fact and never a "decipherment." It needs a
provider SDK (an extra such as `pip install "pyaegean[anthropic]"`) and that
provider's API key in your environment. Without a key the command exits `1` with a
clear message — it never silently calls out. Design notes: [AI Layer](AI-Layer);
hard limits: [Limitations](Limitations).

| Command | What it does | Key flags | One-line example |
|---|---|---|---|
| `providers` | List the registered AI providers | `--json` | `aegean ai providers` |
| `translate` | Hybrid translation (local grounding → LLM) | `--script --target --provider --model --trace --json` | `aegean ai translate "ἐν ἀρχῇ ἦν ὁ λόγος"` |
| `gloss` | Interlinear word-by-word gloss | `--source --provider --model --trace --json` | `aegean ai gloss "μῆνιν ἄειδε θεά"` |
| `hypotheses` | Cautious decipherment hypotheses (strictly exploratory) | `--corpus --provider --model --trace --json` | `aegean ai hypotheses "A-TA-I-*301-WA-JA" --corpus lineara` |
| `ask` | Answer strictly from the supplied grounding | `--corpus --provider --model --trace --json` | `aegean ai ask "What is KU-RO?" --corpus lineara` |
| `extract` | Structured (JSON) extraction, ready to pipe | `--fields --instruction --corpus --provider --model --json` | `aegean ai extract "OLE S 1" --fields commodity,amount` |
| `eval` | Grounded-generation fidelity eval | `--provider --model --json` | `aegean ai eval --provider anthropic` |

```bash
aegean ai providers
# anthropic / gemini / grok / openai

# heavy (needs the provider extra + API key in your environment):
aegean ai translate "KU-RO 130" --script lineara          # exploratory (undeciphered!)
aegean ai ask "What is KU-RO?" --corpus lineara --trace   # answer + grounding provenance
aegean ai extract "OLE S 1" --fields commodity,amount     # → {"commodity":"OLE","amount":…}
```

`--provider` is `anthropic` (default) / `openai` / `grok` / `gemini`; `--model`
overrides the model. `--corpus NAME` grounds the answer on that corpus's frequent
words. `--trace` prints the grounding provenance under the answer, so you can audit
exactly what the model was (and wasn't) told. `extract` always prints JSON.

---

## MCP server — `aegean-mcp`

A separate console script (the `[mcp]` extra) that exposes the toolkit to AI agents
— Claude Code and other MCP clients — over stdio, so an agent can use pyaegean
without writing Python.

```bash
pip install "pyaegean[mcp]"
aegean-mcp                # serve the read/analysis tools over stdio
```

It offers a small set of read/analysis tools: list and inspect corpora, wildcard
sign search, accounting reconciliation, the Greek pipeline, verse scansion, and
Koine glossing.

---

## Quick recipes

```bash
# Keep only the Linear A accounts that DON'T balance
aegean balance lineara --json | jq '[.[] | select(.balances | not)]' > discrepancies.json

# Lemmatize a file, one lemma per line
cat chapter.txt | aegean greek lemmatize - --json | jq -r '.[].lemma'

# Pin every dataset's sha256 for a paper's reproducibility appendix
aegean data versions --json > data-versions.json

# Map a word's distribution and cite the exact subset you used
aegean geo lineara --output sites.geojson
aegean cite lineara --site "Zakros" --style bibtex >> paper.bib
```

More worked pipelines are on [Recipes](Recipes).

---

## Notes & limits

- **`--json` is the contract; the rich tables are for humans.** Don't parse the
  tables — pass `--json` and use `jq`. `--limit` trims only the human view.
- **Heavy commands download on first use.** `--neural`, `greek work`, `greek eval`,
  `gloss`, and the fetched corpora pull data to the cache the first time, with a
  note on stderr; afterwards they're offline. Pre-fetch with `aegean data fetch`.
- **The AI layer is exploratory.** Translations, glosses, and "hypotheses" for
  undeciphered material are labeled model output with grounding, not findings. The
  Aegean scripts remain undeciphered.
- **Metre and accuracy are bounded.** Lyric metres beyond the fixed aeolic
  templates are out of scope, and the trainable backends have measured ceilings —
  both documented on [Limitations](Limitations).

For the guided tour with full prose and more worked output, see [CLI](CLI).
