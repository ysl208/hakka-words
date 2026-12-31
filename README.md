# Ngai hok Hakka fa! · Hear the words

The pronunciation page for the picture book **Ngai hok Hakka fa! (My first 200 Hakka words)**.
Scan the QR code on the book's sound guide, or open:

**https://ysl208.github.io/hakka-words/**

Each word and phrase in the book has a ▶ button, grouped by book page. A grey button means there's no recording yet.
To jump straight to one page, add its number to the address, e.g. `https://ysl208.github.io/hakka-words/14/`.

---

## Add or replace a recording

1. **Record** the word on your phone (Voice Memos or any recorder).
   - One word or phrase per file. Leave about half a second of quiet before and after.
   - A quiet room, phone about 20 cm from your mouth.
2. **Name the file** using the *file name* column in [`recording-list.csv`](recording-list.csv),
   for example `pi-gung.mp3` for pi-gung (nose). Phone recordings saved as **.m4a** work too (`pi-gung.m4a`).
3. **Upload it** on GitHub: open the [`audio`](audio) folder → **Add file** → **Upload files** →
   drag the files in → **Commit changes**. A file with the same name replaces the old one.
4. Wait a minute or two, then reload the page. The button turns colourful and plays.

### Replacing a dictionary recording

About 110 words have a stand-in recording from the Taiwan Ministry of Education Hakka dictionary.
These are marked *"dictionary voice (Taiwan, Sixian accent)"* on the page, because that accent isn't ours.
When you upload the family's version:

1. Upload the file as above. Use the same name, so it replaces the dictionary file.
2. Open [`standins.json`](standins.json) → ✏️ edit, delete that word's entry (its name plus the `{ … }` block, and the comma before or after it), then **Commit changes**.
   The "dictionary voice" note then disappears for that word.


## Songs (book 2)

The songs page is at **https://ysl208.github.io/hakka-words/songs/** (titles and players only; the lyrics are in the book).
Upload each song recording into [`audio/songs`](audio/songs) the same way as the words, named:

| Song | File name |
|---|---|
| Nyat gong-gong (Moon song) | `nyat-gong-gong.mp3` |
| Dap ban-e (Pat the dough) | `dap-ban-e.mp3` |
| Gong gong gong (Swing song) | `gong-gong-gong.mp3` |
| Yong-gok-gi (Pigtails) | `yong-gok-gi.mp3` |
| Yim-fo-tsung (Firefly) | `yim-fo-tsung.mp3` |
| A, B, C (Curry song) | `a-b-c.mp3` |
| Chet chika (Cut, scoop and chew) | `chet-chika.mp3` |
| Baby chao (Baby chew) | `baby-chao.mp3` |
| Hakka nyin tsong Hakka go (Hakka people sing Hakka songs) | `hakka-nyin-tsong-hakka-go.mp3` |

.m4a works too. A song without a file shows "recording coming soon".

---

## What's in this repository

| File / folder | What it is |
|---|---|
| `index.html` | The page itself (all words, play buttons, layout) |
| `audio/` | One recording per word, named as in `recording-list.csv` |
| `recording-list.csv` | Every word and phrase in the book with its file name. Open it in Excel or Numbers and use the last column as a checklist |
| `standins.json` | Which recordings are dictionary stand-ins |
| `2/` … `21/` | Short links that jump to one book page |

The word list comes from the book files. When the book's words or spellings change, the page is rebuilt from them
(ask Claude in the book project). Don't edit `index.html` by hand, because a rebuild would overwrite it.
Recordings whose word keeps the same spelling stay; if a spelling changes, its file name changes too.

## Credits

- Words, spellings and family recordings: the Liang family (Meixian Hakka as spoken in Kolkata).
- Stand-in recordings: 教育部《臺灣客家語常用詞辭典》(四縣腔), [CC BY-ND 3.0 TW](https://creativecommons.org/licenses/by-nd/3.0/tw/), via [moedict.tw](https://www.moedict.tw). Used unchanged.
