# Vocabulary → Anki

Turns a list of words you are learning into finished Anki cards: a simple definition, translations
into your language, example sentences, synonyms and antonyms, verb forms, a picture and a recording.

<img src="docs/card-example.png" alt="The back of a finished card for 'doughnut'" width="360">

Almost nothing on a card is invented. A dictionary decides what a word means, a graded word list
decides its level, and a frequency table decides which words come first. A language model only fills
what no source publishes: simpler wording, translations and the like.

> [!TIP]
> **📚 Ready-made decks, no setup:
> [all shared decks on AnkiWeb →](https://ankiweb.net/shared/by-author/1484375566)**
>
> The author studies the English and Spanish decks for Russian speakers. The rest were built for
> friends and are not checked. An LLM writes the simple definitions and translations, so expect some
> mistakes. Built your own deck with this pipeline? Open a pull request and add it here.

## Languages

You pick a **target** language (the one you learn) and your **native** one, as two-letter codes.

| | ready today | any other code |
|---|---|---|
| target | `en`, `es`, `de`, `ru` | stops at the dictionary step — see [Adding a language](#adding-a-language) |
| native | any language the model can translate into | — |
| card headings | `ru`, `en`, `pl`, `ar` | headings stay in English |

## Quick start

The example builds a Spanish deck for an English speaker. Change the two codes for your pair.

**1. Install.** You need Python 3.11 or newer.

```
git clone https://github.com/nistepanov/my_anki.git
cd my_anki
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

**2. Set up Anki.** Install [Anki](https://apps.ankiweb.net/) and the
[AnkiConnect](https://ankiweb.net/shared/info/2055492159) add-on. Keep Anki open when you push. The
build creates the note type and decks itself.

**3. Set the keys (optional).** Without a model key you
[answer the model's questions yourself](#answering-the-models-questions).

```
export ANTHROPIC_API_KEY=...
export PIXABAY_API_KEY=...   # one more picture source
```

**4. Write your words** into `words/<target>.txt`, one per line — here `words/es.txt`. The files
there are the author's lists; replace them with yours. Your own translation can follow after a tab:
it helps the build pick the right meaning.

```
casa
el perro
correr<TAB>to run
```

**5. Build.**

```
python build.py --target es --native en
```

The defaults are `en` and `ru`. `--no-push` builds without Anki, `--images` also looks for pictures
(slow), `--skip-media` skips recordings too.

**6. Answer the questions and build again.** The build stops when it needs a model and names the
task directories to answer. Repeat until it pushes the deck.

```
python -m pipeline.llm data/es/sense_choice
python build.py --target es --native en
```

You can add words and run the build again at any time: it does only the new work.

**7. Make the deck yours (optional).** Put the deck name, the card types and the levels you have
finished into [`languages/es.en.json`](#languagestargetnativejson--facts-about-one-learner):

```json
{
  "deck": "Spanish",
  "card_templates": ["recognition", "recall"]
}
```

## The cards

| card | asks |
|---|---|
| recognition | the bare word — what does it mean? |
| context | a sentence with the word marked — what does the marked word mean? |
| recall | your own language — what is the word? |

You choose the types per deck. Where a word has a good sentence, the context card replaces the
recognition one.

Each CEFR level gets its own subdeck, so Anki shows easier levels first. Inside a level, common words
come first. Cards of the levels you have finished are suspended, not deleted.

To see a card without Anki:

```
python -m pipeline.preview --target en --word resilience
```

## Sharing a deck

Your own deck holds content you may study but not give away, so do not export it from Anki. This
command writes an `.apkg` file to `data/<target>/` with only the parts you may share, and prints how
much it left out:

```
pip install genanki
python -m pipeline.export --target en --deck "English vocabulary"
```

- Text stays only if its source is open: Wiktionary, Tatoeba, the model, the open CEFR lists.
- Pictures stay only if they came from Openverse or Wikipedia under CC0, public domain, CC BY or
  CC BY-SA.
- Words taken from a book stay out unless you add `--with-books`.
- Recordings stay out. The card uses Anki's text-to-speech instead.
- Each note names its sources in a `Credits` field. The deck description states the licence:
  CC BY-SA 4.0, or CC BY-NC-SA 4.0 when a level comes from a non-commercial list.

## Where things live

| | |
|---|---|
| `words/` | your word lists |
| `languages/` | one config per language, plus one per learner of it |
| `templates/` | how a card looks; `templates/<code>/` overrides one deck's design |
| `sources/` | raw imports, such as an app's backup or an ebook; not in the repository |
| `pipeline/` | the stages |
| `data/` | everything generated, one directory per language; not in the repository |
| `.agents/` | how the pipeline works and why |

You can delete `data/` and rebuild it, but then you pay for every lookup again.

## Running one stage

Every stage is a module. All take `--target` (required) and `--native` (default `ru`). Many take
`--limit N` to try a few rows first.

Stages pass a table along in `data/<target>/`: `words.tsv` (the words) → `enriched.tsv` (plus
dictionary data) → `cards.tsv` (the finished rows that go to Anki).

### Getting words in

```
python -m pipeline.wordlist words/en.txt --target en            # your own list; build.py runs this
python -m pipeline.goethe --target de                           # the Goethe-Institut list, German only
python -m pipeline.reword sources/my.backup --target es         # a vocabulary app's SQLite backup
```

Run the German list once, before the first build. It brings a level, the grammar and an example with
every word.

You can also take the words you do not know yet from a book you are reading, each with a phrase from
it. This works for English only:

```
python -m pipeline.book_import tasks --target en --directory data/en/book_x --epub sources/book.epub
# answer each task_NN.json with an answer_NN.json beside it, then:
python -m pipeline.book_import rows --target en --directory data/en/book_x --subdeck 'Book X'
```

`--epub` also takes a plain-text file; for a PDF, run `pdftotext book.pdf book.txt` first.
`pipeline.llm` cannot read these tasks: answer them by hand or in an agent session.

### Filling a card from published data

These are free, use no model and cache their lookups. `--refresh` makes `dictionaries` and
`frequency` redo filled rows.

```
python -m pipeline.dictionaries --target en   # definitions, synonyms, antonyms, corpus sentences
python -m pipeline.frequency --target en      # the frequency band
python -m pipeline.graded_lexicon --target en # the CEFR level, from a published graded list
python -m pipeline.transcription --target en  # the phonetic transcription
python -m pipeline.inflections --target es    # a verb's forms
python -m pipeline.context_cards --target en  # the sentence for a context card
```

### Answering the model's questions

These stages write numbered task files with an `INSTRUCTIONS.md` beside them, and wait for
`answer-NN.json` files:

| stage | asks for | task directory | build waits |
|---|---|---|---|
| `pipeline.sense_choice` | which sense a new word's card teaches | `data/en/sense_choice` | yes |
| `pipeline.model` | the fields no dictionary publishes, and simpler wording | `data/en/llm` | yes |
| `pipeline.translations` | the missing example translations | `data/en/examples` | yes |
| `pipeline.relations` | synonyms sorted and glossed | `data/en/relations` | |
| `pipeline.senses` | the headword's other meanings | `data/en/senses` | |
| `pipeline.primary_sense` | whether a card teaches the sense met first | `data/en/primary_sense` | |

The steps are the same for each. `build.py` does the first and the last one for the stages it waits
for:

```
python -m pipeline.model --target en --plan                    # write the questions
python -m pipeline.llm data/en/llm --batch                     # answer them through the API
python -m pipeline.model --target en --from-json data/en/llm   # merge the answers
```

- `--batch` costs half as much, but the answers take longer. `--model` picks another model.
- Without an API key, write the answer files yourself or let an agent session do it.
- `--slices N` splits the questions into more, smaller files.
- `--plan` moves the previous round into a dated `done-…` subdirectory.
- `./enrich.sh` answers and merges `relations`, `model` and `translations` from a crontab. It never
  touches Anki.

### Pictures and recordings

```
python -m pipeline.media --target en               # recordings and curated pictures
python -m pipeline.media --target en --only audio  # or --only image
python -m pipeline.reword_media sources/my.backup --target es  # media out of the app's backup
```

A picture found by search needs a review, by you or an agent session, before it reaches a card:

```
python -m pipeline.images --target en --plan-queries            # ask for search phrases
python -m pipeline.llm data/en/image_queries --batch            # the model answers those
python -m pipeline.images --target en --plan --queries-from data/en/image_queries
# look at the pictures in data/en/candidates/ and write the answer files, then:
python -m pipeline.images --target en --from-json data/en/image_review
```

`--retry-rejected` searches again for words whose pictures were turned down. `--audit`, then
`--audit-from data/en/image_audit`, checks the pictures already on cards.

### Repairing what is already built

```
python -m pipeline.duplicates --target en --dry-run     # fold cards that teach one word twice
python -m pipeline.sense_pruning --target en --dry-run  # drop related words of another meaning
```

Drop `--dry-run` to apply the change. A folded row stays in the table and records which card it went
into.

### Into Anki

```
python -m pipeline.anki --target en                  # add new notes and update existing ones
python -m pipeline.anki --target en --design-only    # only refresh templates and styling
python -m pipeline.anki --target en --replace-media  # overwrite pictures and recordings too
python -m pipeline.ordering --target en              # order the new cards by frequency
python -m pipeline.mastered --target en              # suspend the levels you have finished
```

Without `--replace-media`, a push keeps the media already on a note, so your own changes in Anki
survive. `--url` points at a different AnkiConnect endpoint.

## Adding a language

Start by running the build. Without a config file it uses defaults based on the language code. Then
fix what the run tells you.

```
python build.py --target pl --native ru --no-push --skip-media
```

Expect to spend the effort on four things, in this order:

1. **The dictionary.** The build stops if it has no parser for the language's own Wiktionary edition.
   Write one. Do not use an edition in another language: it gives one-word translations instead of
   definitions.
2. **The CEFR level.** Look for an official graded word list. Without one, the level is the model's
   guess based on frequency.
3. **The corpus.** Check how many sentences are translated into your language. Often there are far
   fewer than into English.
4. **The word lists in the config** (the last five keys below). Write them once you can see which
   sentences the deck lets through.

The book importer and the app-backup importer work only for English and Russian, and the
Goethe-Institut importer only for German. No other stage depends on them.

### `languages/<target>.json` — facts about the language

Every key is optional. See `en.json`, `es.json`, `de.json` and `ru.json` for examples; the `*_note`
keys there explain each value.

| | |
|---|---|
| `wiktionary_host` | a different edition, when the language's own has no parser |
| `wiktionary_section` | how that edition names this language in its headings |
| `articles` | the articles to split off a headword |
| `graded_lexicon` | published word lists that state a CEFR level |
| `media` | which picture and recording providers to use, best first |
| `inflection` | which rows of a conjugation table reach the card, and their labels |
| `grammar_words` | words a learner reads without being taught them |
| `filler_words` | words that appear in every definition |
| `inflection_endings` | endings that do not make a word harder to read, as `[ending, replacement]` |
| `definition_openers` | phrases in a definition that only announce a part of speech |
| `participle_suffix` | the ending a noun's definition uses where a verb's uses the stem |

The last five are safe to leave out: fewer sentences qualify and fewer duplicates are found, but
nothing wrong gets in.

### `languages/<target>.<native>.json` — facts about one learner

Merged over the language's own file. The `*.ru.json` files are the author's and apply only to Russian
speakers; `en.ru.json` is a good example.

| | |
|---|---|
| `deck` | what your deck is called in Anki |
| `mastered_deck` | a separate top-level deck for the levels you have finished |
| `mastered_levels` | those levels |
| `card_templates` | which card types you want |
| `superseded_cards` | which card replaces which, where both could be built |

## Licence and sources

The code is MIT — see `LICENSE`. Two things in the repository are not:

- `words/en.txt` includes words from the [CEFR-J Wordlist](https://github.com/openlanguageprofiles/olp-en-cefrj)
  (free to use with a citation: *The CEFR-J Wordlist Version 1.5, compiled by Yukio Tono, Tokyo
  University of Foreign Studies*) and from the Octanove Vocabulary Profile C1/C2
  ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)). That file is shared under
  CC BY-SA 4.0.
- `docs/card-example.png` shows text from Wiktionary (CC BY-SA 4.0) and Tatoeba (CC BY 2.0 FR),
  and a CC0 photo by Foodie Girl on StockSnap.

The repository holds no dictionary data, sentences, pictures or recordings. The build downloads
them to `data/` on your machine, and each source keeps its own terms:

| source | gives | terms |
|---|---|---|
| [Wiktionary](https://www.wiktionary.org/) | definitions, synonyms, verb forms, IPA | CC BY-SA 4.0 |
| [Tatoeba](https://tatoeba.org/) | example sentences and translations | CC BY 2.0 FR |
| [wordfreq](https://github.com/rspeer/wordfreq) | word frequency | code Apache 2.0, data CC BY-SA 4.0 |
| CEFR-J, Octanove | English levels | see above |
| [EFLLex, ELELex](https://cental.uclouvain.be/cefrlex/) | English and Spanish levels | CC BY-NC-SA 4.0 — non-commercial |
| [Goethe-Institut word lists](https://www.goethe.de/) | German words and levels | copyrighted PDFs — personal use |
| [rae-api.com](https://rae-api.com/) | Spanish definitions | unofficial API; content © Real Academia Española — personal use |
| [Openverse](https://openverse.org/), [Pixabay](https://pixabay.com/) | pictures | per picture; the search asks only for commercial-use licences |
| Wikipedia | pictures, as a fallback | per picture; free pictures only, licence and author recorded |
| Wikimedia Commons | recordings | per file, mostly CC BY-SA |
| Google Translate TTS, SpanishDict | synthesized pronunciation | unofficial endpoints, no licence — personal use |
| Super Español | Spanish pictures and recordings | no licence stated — personal use |
| Anthropic API | simple definitions, translations | your output, under Anthropic's terms |

The media manifest (`data/<target>/media.tsv`) records the licence and author of each picture
where the source gives them.

**For your own study, all of this is fine.** To give a deck to others, see
[Sharing a deck](#sharing-a-deck).
