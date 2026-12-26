---
name: explainers
description: Use when making or redoing a web page or site that explains something to a curious reader - an explainer, breakdown, deep dive, field map, "help me understand X", "make a page about this paper", "turn this course, lecture or video into a site" - or when an explainer reads as a wall of text or looks like a template.
allowed-tools: Bash, Read, Edit, Write, Glob, Grep, WebFetch, Agent
---

# Explainers

A page that makes one subject clear, that people play with first and read to the end. Static HTML, no build step.

Other skills: `ui-design` for screens people work in (its checker is used here), `gen-image` for the pictures.

## 1. Pick the kind

Ask what the reader wants, and take the first row that fits. Say which one you picked. [More on each](https://idvorkin-ai-tools.github.io/kinds.html).

| Kind              | When the reader wants             | The first screen                                                          | Example                                                                                                                     |
| ----------------- | --------------------------------- | ------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **One question**  | an answer, or what to do          | The answer as the headline, and one tap that shows it's true              | [Rating a feeling](https://idvorkin-ai-tools.github.io/measuring-explainer/)                                                |
| **Case study**    | to fix the same bug               | The symptom in the words they'd search for; the bad and good side by side | [AirPods](https://idvorkin-ai-tools.github.io/airpods-mic-explainer/)                                                       |
| **Post-mortem**   | to skip somebody's costly mistake | What was believed, and that it died                                       | [Plan mode is dead](https://www.aymannadeem.com/artificial/intelligence,/developer/tools/2026/09/24/plan-mode-is-dead.html) |
| **Bake-off**      | to choose                         | The winner, and every result from the same input, same size               | [Image models](https://idvorkin-ai-tools.github.io/gutter-model-playground/)\*                                              |
| **Close reading** | to know what a famous text says   | The famous words, large; tap a phrase for what it means                   | [The Man in the Arena](https://idvorkin-ai-tools.github.io/man-in-the-arena/)\*                                             |
| **Atlas**         | to see when and where             | The map or time strip itself, set to its most telling moment, never empty | [Robert Moses](https://idvorkin-ai-tools.github.io/robert-moses-atlas/)\*                                                   |
| **Parable**       | several ideas that lock together  | Scene one: somebody with a problem, and Next                              | [Hierarchy of Money](https://idvorkin-ai-tools.github.io/hierarchy-of-money-field-map/)\*                                   |
| **Field map**     | a whole course, book or author    | What the whole thing argues, one picture, and "start here"                | [CS336](https://idvorkin-ai-tools.github.io/cs336-field-map/)\*                                                             |

\* Copy its structure, not its look or its first screen.

A field map is many pages: read [`field-map.md`](field-map.md) too. Its pages follow everything below.

## 2. What makes a page look good

Open [Rating a feeling](https://idvorkin-ai-tools.github.io/measuring-explainer/), [Give a tired voice a straw](https://idvorkin-ai-tools.github.io/voice-care-explainer/)
and, for contrast, [Why we invented clowns](https://idvorkin-ai-tools.github.io/clowns-explainer/), at 390 and 1280 wide. The first
does all of this, the second all but the control on the first screen, and the third none of it, though its text is just as good.

1. **The headline is the answer.** "Rating a feeling 1 to 10 tells you little more than 1 to 5", not "Scales, explained" and not a
   riddle. It uses the subject's own name, and a stranger gets it without the next line.
2. **The first screen shows the thing itself, and you can play with it.** Four things on it and no more: the headline, at most 25 words,
   one picture, one control. The picture is the strange thing, large: a clock reading 23:59:60, not the Earth in a pocket watch. If it
   needs labels, it is the wrong picture. The control does one thing in one touch, shows the surprise at once, and says in words what
   changed. A button that only scrolls down is not a control.
3. **One picture idea for the whole page**, from the subject: a pen on a ruler, a paper-cut straw. It comes back further down. Same
   for the comparison in the words: one, carried all the way. If it would mislead, choose a better one.
4. **Real pictures over boxes and arrows.** A thermometer, two pears, a stopwatch. Draw a diagram only for how parts move or connect,
   and a chart only from data.
5. **Its own colours and letters.** Take them from the subject's real materials. Share neither with the last three explainers. Not
   near-black with neon, not cream with rust, not the default system font.
6. **Colour all the way down.** Each section has its own full-width ground, light and dark in turn, at most two alike in a row. Vary the
   layout too. No section leaves half of 1280 empty, and the last screen is as cared-for as the first.

The details:

- Text: three sizes below the headline. Body 17 to 18 px, small never under 13, one size for all running text. Two typefaces at most:
  one for the page, one only for the source's own words. Host the fonts yourself, with their licence.
- Pictures carry no words; labels are HTML beside them. Ask for the subject alone on a transparent ground, so the page's colour runs
  behind it. Say on the page that AI made them, and never pass one off as a photograph of the real thing. With `gen-image`, pass your
  own `--style`: its default is a mascot. No picture tool? Use real public-domain photographs, credited, or draw the object in SVG.
- Leave out: small labels above headings, badges you can't press, `01 02 03`, rows of three cards, boxes in boxes, a strip of
  statistics, small spaced capitals, movement that never stops.
- Motion under 240 ms, off for `prefers-reduced-motion`. Everything works by touch and keyboard, and the page makes sense untouched.

## 3. Understand it, then write it

**Notes first**, in `docs/research/findings.md`: each fact with its link, the exact words, the date checked, and its kind. _Measured_:
somebody counted; say who and on whom. _Claimed_: the only source has a stake. _Disputed_: good sources disagree; give both. The page
says which, in plain words beside the claim. If the subject can be run or tried, do that first.

**Then the headings, before any text.** Each says what its section shows. Read alone, they tell the whole story. Start from what the
reader already knows.

**Then each section**: the claim (its heading); the plainest case of it, a person, an object or a number; why it is so; something that
isn't a paragraph (a thing to play with, a picture, a pair, a short table, the source's words set large); how sure we are, in small text.

| Limits                                |                                        |
| ------------------------------------- | -------------------------------------- |
| a paragraph                           | 65 words, usually 15 to 30             |
| prose before something else breaks it | 130 words                              |
| a line of text                        | 65 characters                          |
| the page (each page, in a field map)  | 7 to 13 sections, 1,500 to 2,500 words |

- Explain a new word in the sentence that first uses it. One word for one thing, all the way.
- **A process gets a step-through**: one event per step, 4 to 8 steps, the drawing changes at each, and the caption says what happened
  and **because** of what. Start from [`templates/step-through.html`](templates/step-through.html).
- **Credit.** Your own explanation, never a close paraphrase. Quote briefly and exactly, linked to the place:
  `<a href="source#place"><q>the words</q></a>`. A video is cited to the second: `https://youtu.be/<id>?t=<sec>`.
- **Captions get names wrong.** Check every name and number from a transcript against another source, or drop it.

## 4. Check it

```bash
<this skill>/check_explainer.py <site>/index.html   # quotations against their sources, links, text over pictures
<ui-design>/check_page.py <url>                     # tap areas, contrast, sideways scroll; ignore its text sizes and gaps
```

Fix every line of the first. Then look at pictures of the whole page at 390 and 1280, and of the first screen at 390 × 664:

- Cover the headline: could this be the last explainer you made?
- Is any screen only paragraphs, plain, or empty on one side?
- Drag every control to both ends. Does the text beside it stay true?

## 5. The last cut, by a second reader

Give a fresh helper, or a person, only the page: not your notes, not this skill. Ask:

> What does this page claim, in one sentence? What did you touch first, and what did it show you? Where did you start skimming? Which
> words did you not know? Which sentences, controls or sections would you not miss? Name at least a seventh of the words.

If the first answer isn't your headline, fix the first screen. Make the cuts unless one removes a source or makes a claim false. Then
run section 4 again.

## 6. Show it, then publish it

- **Private first**, on a local or private address. A public repo or GitHub Pages waits for a yes.
- [`templates/plain-html/`](templates/plain-html/) has the folders, `justfile` and footer. Its look is a placeholder.
- Every explainer loads `<script src="https://idvorkin-ai-tools.github.io/assets/annotate.js" defer></script>`, so readers can comment.
  `?annotate=1` on an https address adds Chat and Talk to Larry for the owner. Its buttons sit top right: they must cover nothing at 390.
- The footer names the sources and the date checked, says the page is unofficial if it explains somebody else's work, and links the
  repo and [idvork.in/explainers](https://idvork.in/explainers). Add the page to that list.

More: [`methodology.md`](methodology.md), code to start from, runnable demos, hosting. [`references.md`](references.md), what these rules
rest on; check it before a big change here. [`NOTICE.md`](NOTICE.md), what is adapted from Google's demolab skills (Apache 2.0).
