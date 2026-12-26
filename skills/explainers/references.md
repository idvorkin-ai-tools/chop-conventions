# What this skill rests on

A log to check against, so a rule doesn't outlive its reason. One row for each outside source: what we took from it, how good the
evidence is, and what would change our mind. When you check a row, update its dates. If it no longer holds, change the rule first,
then the row, and say why in the commit.

**Evidence**: _measured_ (somebody counted, and we say who), _claimed_ (only the maker says so), _opinion_ (people who tried it, or
our own taste).

| Source                                                                                                                              | What we took                                                                                      | Evidence                                                                                                                  | Checked    | Check again | What would change it                                                       |
| ----------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ---------- | ----------- | -------------------------------------------------------------------------- |
| [Google demolab, frontend design](https://github.com/google-gemini/demolab/tree/main/skills/gemini-frontend-design) at `5fea8df`    | The look comes from the subject; three text sizes, two typefaces; the list of things to leave out | _Claimed_: people chose its designs 67% of the time over no skill. Google's own test, on Gemini 4                         | 2026-12-24 | 2027-03     | An independent test, or a newer version of the skill that drops a rule     |
| [Google demolab, research visuals](https://github.com/google-gemini/demolab/tree/main/skills/research-visuals) at `5fea8df`         | No words or numbers inside generated pictures; charts are drawn from the data                     | _Claimed_: better in 78 of 80 comparisons, judged by an AI, on 40 topics. Google's own test                               | 2026-12-24 | 2027-03     | Image models that place labels correctly every time                        |
| [visual-explainer](https://github.com/nicobailon/visual-explainer) at `916b212`                                                     | The step-through: one event per step, with its reason                                             | _Opinion_: its author's. We found no reports from users                                                                   | 2026-12-24 | 2027-03     | Readers who skip the steps, or a reader test where plain text does as well |
| [video-explainer](https://github.com/petergyang/video-explainer)                                                                    | Nothing yet                                                                                       | _Opinion_: two users on X showed videos they had made and liked the skill; another reader said watching loses to building | 2026-12-24 | 2027-03     | Trying it on one of our explainers                                         |
| [Simon Willison, interactive explanations](https://simonwillison.net/guides/agentic-engineering-patterns/interactive-explanations/) | Something to play with, not only to read                                                          | _Opinion_                                                                                                                 | 2026-04-16 | 2027-03     |                                                                            |
| Our own pages                                                                                                                       | Limits for long text: 65 words a paragraph, 130 before a break, 7 to 13 sections                  | _Opinion_: from a handful of our explainers, not tested on readers                                                        | 2026-12-23 | 2027-03     | Where readers stop, once enough of them have come                          |

## Log

- **2026-12-24.** Log started. X was searched for people who had used explainer skills. Most posts were by the makers. Nobody showed
  a page made with Google's skills, so its praise is for the idea and the examples.
- **2026-12-26.** Looked at the first screens of fifteen of our pages at 390 and 1280, and three all the way down. The ones people
  liked show a real object large, in colours of their own, and say their answer in the headline. The dark field maps share one
  typeface, one near-black ground and one kind of headline ("…, mapped"), then give 40 to 90 words before anything to press. The
  Robert Moses atlas opens on an empty map. This is our own taste, looking at our own pages, not a reader test.
- **2026-12-26, the test.** A fresh Opus helper got only this skill and "why do airplane windows have round corners?". Its page says the answer
  in the headline, lets you round the corner on the first screen, and uses real photographs of the wreck. It went from 1,321 words to 1,191
  in the last cut, and the second reader's one-sentence summary matched the headline. What it tripped over is fixed: a word minimum that
  fought the cut, doubts in small notes that the reader wanted gone, no question about what confused, and `gen-image`'s mascot script.
  One page, judged by us; the changed wording has not been tested on a second one.
