# 🐇 Alice's Adventures in Wonderland — NLP Analysis

NLP analysis tracking how Alice's voice changes across Alice's Adventures in Wonderland by Lewis Carroll.

Part of [The Data Cannon](https://medium.com/the-data-cannon), a series using NLP and data visualisation to re-read canonical texts through a feminist lens.

📖 Read the full story on Medium: [When Does a Curious Alice Become Inconvenient?](https://medium.com/the-data-cannon/when-does-a-curious-alice-become-inconvenient-d99d502c6767)

## 🔍 The finding

Alice questions everyone and everything around her, and she does so at a steady rate for the first ten chapters. Wonderland never dampens her curiosity.

Then she reaches the courtroom. Across the trial chapters her question rate collapses: her voice turns inward, her lines shift from spoken dialogue to interior observation, and she stops asking questions almost entirely. Only when she breaks that silence with flat defiance — "Stuff and nonsense!", "Who cares for you?" — does the dream end and Alice wake.

Carroll can sustain a curious girl indefinitely, but not a defiant one. The moment Alice becomes ungovernable, the dream is over.

Alice's question rate holds steady (~0.20) through chapters 1–10, then drops sharply at the trial (chapters 11–12).

## 📁 Method

- Parse the Project Gutenberg HTML with BeautifulSoup and extract the story text.
- Clean the text — normalise non-breaking spaces, collapse whitespace — and slice to the story body using anchor phrases.
- Extract dialogue with a lazy-matched regex over curly quotation marks (1,109 speech fragments), capturing each fragment's character position.
- Bin by chapter by comparing each fragment's position against the chapter-heading offsets.
- Attribute speakers by harvesting the attribution forms Carroll actually uses (said Alice, thought Alice, said the Queen, …) and matching them in a window around each quote. Each fragment is classified as Alice / another named character / unattributed, and the attribution verb is recorded separately so speech and thought can be distinguished.
- Measure register — question rate per chapter, dialogue composition per chapter (Alice vs. authority figures vs. whimsical characters vs. unattributed).

## 🛠️ Tools

Python · BeautifulSoup · NLTK · Matplotlib · regex · Counter · Jupyter / Google Colab

## ⚠️ Limitations

This analysis tries to be transparent about what it can and can't claim:

- Attribution is partial. Roughly 63% of the book's dialogue could not be confidently assigned to a named speaker — Carroll relies heavily on rapid, untagged exchange (the Tea-Party, the trial). - - All per-character figures are therefore not exact totals, and describe the lines that could be attributed.
- Named attribution was manually checked at the climax. The classifier occasionally misattributes lines in fast exchanges (e.g. it initially assigned the Queen's "Off with her head!" to Alice because her name sat nearby). Such cases were caught and corrected by hand in the trial scene.
- A timing confound exists. Authority figures (King, Queen, Duchess) appear disproportionately in the late chapters, while the whimsical characters (Caterpillar, Hatter, Gryphon) cluster mid-book. So "Alice questions whimsy but goes quiet before authority" partly overlaps with "Alice questions more earlier than later." The pattern is real but should not be read as fully disentangled from chapter position.
- Small samples in key chapters. Some chapters have few attributed Alice lines (chapter 11: n=14). Rates in those chapters are shown with their denominators and should be read cautiously.
- Measured vs. interpreted. The question-rate collapse and the thought/speech split are measured. The reading of this as a statement about girlhood and authority is interpretation laid over the data.

## 📚 Related work in the series

[scarlet-letter-nlp](https://github.com/elizrust01/scarlet-letter-nlp)
[pygmalion-nlp](https://github.com/elizrust01/pygmalion-nlp)
[wizard-of-oz-nlp](https://github.com/elizrust01/wizard-of-oz-nlp)
