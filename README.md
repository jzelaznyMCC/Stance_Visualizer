# Stance network

A single-page app that maps a research literature by stance. You type a claim, and it:

1. Writes an OpenAlex search from the claim, or uses one you supply.
2. Pulls matching papers from [OpenAlex](https://openalex.org): authors, citations, references and abstracts.
3. Uses Claude to classify each paper as supportive, neutral or critical toward the claim, with a one-line reason.
4. Draws a force-directed network. Each dot is an author with N or more papers, sized by citations and coloured by stance, linked by co-authorship and citation.

## Run it

Open `index.html` in Chrome or Firefox, or visit the GitHub Pages site for this repo. There is nothing to install.

## Keys

You need two keys. Both are stored only in your own browser (localStorage) and are never committed here.

- **OpenAlex API key** (free): sign up at openalex.org. Without one, a search stops at 100 papers.
- **Anthropic API key**: from console.anthropic.com. This is billed separately from a Claude subscription, and you need credit on the account. A run of 1,000 papers on Haiku costs roughly $1–2.

You can skip the Anthropic key by choosing "Export papers, import labels". That route exports the papers, has Claude label them elsewhere, and imports the labels back.

**Never commit a copy that has keys in it.** The "Save copy with my keys" button writes `Stance-Network-with-keys.html`, and `.gitignore` blocks that file.

## Caveats

- The classifier reads only titles and abstracts. Hand-check a sample of its labels, using the reasons in each author card, before trusting the overall picture.
- "Direction of findings" counts partial evidence. "Explicit conclusion only" is stricter and marks far more papers neutral.
- An author's colour is whichever of supportive or critical has more of their papers. It is neutral when the two are tied.

## Student version: Thesis explorer

`thesis-explorer.html` is a version for first-year students. In place of the claim box, it walks students through building a **working thesis**:

1. Topic
2. Question
3. Working thesis, built from a cause-and-effect, value or policy template
4. Why it matters
5. Check: Claude tests the working thesis for being arguable, specific, researchable and neutrally worded. It asks guiding questions rather than rewriting the thesis, and shows how much research exists.

6. Find my keywords: the working thesis is split into its main ideas, one column of search terms per idea. Each term has a definition from Wikipedia and a tip on why researchers use it. Students tick, untick or add words, and the search string (OR inside a column, AND between columns) and the study count update live.

The right side shows the working thesis being built, part by part, then the keyword chart. After Search and classify, it switches to the sources map. The keys are the same as for the main app.
