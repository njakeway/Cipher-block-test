# Cipher Solver

A browser-based tool that automatically decodes classical ciphers. Paste in the raw code and it ranks the most English-looking results. Everything runs locally in the page; nothing is uploaded.

## What it tests

- Caesar, Atbash, affine, Vigenère and Beaufort (key lengths 2–40), on the text forwards and reversed. Beaufort (each letter is keyword minus text) is reported with its key, for example `SYROS`
- Simple substitution (any scrambled alphabet), solved by hill-climbing on word shapes and letter patterns. If the text keeps its spaces and punctuation, the decoded text keeps them too
- Progressive-shift (Trithemius-style) ciphers, where the shift grows by a fixed step at every letter (equivalent to a 26-letter keyword that walks through the alphabet), and longer Vigenère keywords (up to 40 letters)
- Playing-card ciphers: a run of cards (rank plus suit, X for 10) where each pair of cards gives the grid positions of two letters in two scrambled 4 x 6 grids. The app converts the cards to two interleaved 24-symbol substitutions and solves them, recovering both grids
- ADFGVX-style ciphers: three-symbol "needle" text (such as \ / |) or six-letter ADFGVX/ADFGX text. The app finds the block or columnar transposition itself, turns triples/letters into labels, pairs them and solves the substitution (tested on Challenge 10B)
- Polybius-square ciphers written as pairs of digits (such as 21 54 32), keeping spaces and punctuation, with the keyed grid recovered
- Bifid ciphers written as digits (for example groups like 22211 45125): the app finds the block period itself, undoes the row/column mixing and solves the keyed 5 x 5 square (also plain digit-pair Polybius without spaces)
- Bifid ciphers written as letters (25 different letters, no J, often in groups of five): the app finds the block period from the gaps between repeated groups, then hill-climbs the keyed 5 x 5 square. Several squares can decode the same message, so the square shown may differ from the original key square
- Rail fence
- Plain grid transposition (widths up to 150)
- Keyed columnar transposition (column order found by hill-climbing)
- Block permutations with optional block reversal, such as "reverse every second block in each group of three"

Results are scored on English letter patterns, split into words, and given a confidence rating based on how much of the text lands in known words.

## Word forming and formatting

Decoded letters are split into words using a dictionary of about 120,000 English words, plus a boost for very common words. Names found in the dictionary are capitalised, and the first word and "I" are too. Contractions are restored from the letters ("dont" becomes "don't", "couldnt" becomes "couldn't"), and a lone "s" after a word is attached as a plural. An optional rule-based pass then guesses punctuation (greeting and sign-off, sentence breaks before words like "I" and "he", commas before "but" and after opening clauses, question marks, paragraphs). It is a best guess and can be switched off. Anything unrecognised is shown underlined, and repeated letter groups that look like names are offered as one-click suggestions. The output box is editable, so you can tidy any remaining words by hand. Add names the dictionary lacks under **Extra words** (comma-separated, capitalise to keep the capital) and press **Apply words**; they are remembered in your browser.

## Accuracy notes

The word splitter was tuned against a letter with a known plaintext and now reproduces its word boundaries exactly. It also builds -ed, -ing, -ly, plural and prefixed forms from base words, restores possessives for names ("Hartford's"), and capitalises titles before names ("Miss Hartford"). Remaining errors are mostly genuine ambiguities (for example "the rest and" versus "there stand") or names the dictionary lacks, which you can add under Extra words.

## Better letter-pattern model

The solvers now score candidate text using letter patterns learned from the built-in dictionary as well as common letter pairs and triples. This made substitution solving much more reliable on short texts (600 letters or more now solve in testing).

## Student mode and clues

Student mode shows the type of cipher (for example “Bifid cipher, written as digits”) under the confidence figure; untick **Show cipher type** to hide it. Student mode is on by default (untick it for the full answer straight away). It also shows how confident the app is, for example "The app has decoded the message with about 99% confidence" (based on how much of the decoded text forms known English words). The app finds the answer but hides it, then gives clues one at a time (letter count, index of coincidence, which official BOSS tools to use, the type of cipher, its parameters, the first few words and finally the key). After the last clue a **Show answer** button appears.

Clues that mention a tool also offer **Build your own tool**: a step-by-step walkthrough (Excel and Python tabs) for the cipher in question, explaining what each formula or line of code does. The frequency clue offers a guide to building a frequency and IC counter.

Some clues offer an **Excel helper**: a spreadsheet generated for that type of cipher (Caesar/affine, Vigenère with a column-frequency table, block permutation with reversals, grid transposition). Students edit the highlighted input cells and watch the plaintext appear. The helpers use `TEXTJOIN`, so they need Excel 2019/365, Google Sheets or LibreOffice. Downloads work when the app is hosted on GitHub Pages and the page can load the SheetJS script from cdnjs.

The repository also includes `Block_cipher_helper.xlsx`, a ready-made example for an 8-letter block cipher.

## Known key mode

If you already know the key, open **I already know the key**. Enter the key (for example `85723146`), choose which block to reverse in each group, and decrypt or encrypt.

The included cipher works like this:

1. Remove spaces and divide the text into blocks of eight letters.
2. Reverse every second block in each group of three.
3. Rearrange each block by selecting positions 8, 5, 7, 2, 3, 1, 4, 6.
4. Join the letters and restore the spaces.

## Host on GitHub Pages

1. Create a new repository and add `index.html`, `README.md` and `LICENSE`.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute the app is live at `https://<your-username>.github.io/<repo-name>/`.

No build step or dependencies. To run it locally, open `index.html` in a browser.

## Limitations

English only. The built-in word list is small, so names and rare words appear in capitals as unrecognised.
