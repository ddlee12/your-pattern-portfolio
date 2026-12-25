# Your Pattern · Testing a content experience before a larger build

**Hypothesis: users need to understand a result in their own language and identify a useful next step before its personalized value can be assessed.**

[Product walkthrough · Korean](https://your-pattern-review-oct30.dlee21.chatgpt.site) · [Bilingual sample demo](https://danny-product-demos.dlee21.chatgpt.site/saju.html) · [Sample source](demo/index.html)

Your Pattern explores personalized saju content—a traditional Korean interpretation based on birth information.

## One-minute walkthrough

1. Open the product walkthrough to review the landing page and fictional result structure.
2. In the bilingual sample demo, choose **Sample B · Builder** and **English**.
3. Click **Show sample result** to see the title, body and reflection question. **Close result** closes the result.

The original walkthrough uses Korean. The portfolio demo has English controls and opens with English selected; Korean sample results are optional. Both use fixed fictional content, rather than live AI generation, birth-data processing or payments.

## My role and prototype scope

As product owner, I set the direction and review scope and used AI coding tools to implement and iterate. The small public demo was created separately to review content display and language selection.

| Decision | Why | Implementation scope |
| --- | --- | --- |
| Use fictional personas | Review the reading experience without personal data | Fixed samples A and B |
| Align the Korean and English structure | Preserve the role of each section across languages | Title, body and reflection question |
| Use fixed content before completing APIs | Review the interface and copy early | Exclude API calls and payments |
| Label the output as a sample | Prevent confusion with a personal result | Notice remains visible with the result |

## What the code shows

- `samples`: content organized by persona and language.
- `sampleFor`: looks up the selection; unsupported values return null.
- Select controls and button events: update and close the result.
- `textContent`: displays content as text.
- A single HTML/CSS/JavaScript file with no API keys or installation dependencies.

Download `demo/index.html` and open it in a browser. Cross-project navigation uses the public website.

## Completed checks and current state

| Item | Evidence |
| --- | --- |
| Original implementation material | Private repository README and source archive confirmed |
| Outstanding scope | Original README reviewed December 25, 2026 lists AI-generation and localization API integration as pending |
| Sample-data logic | December 25: both personas × both languages contain title, body and question; unsupported persona returns null |
| Browser checks | December 25: Korean A and English B results displayed |
| Recheck · December 26 | English B title, body and question displayed; close-result interaction worked |
| Original review-page link | December 26: landing page and fictional result structure displayed |

These checks establish that the sample display works. They do not validate saju calculations, live AI output quality or actual user comprehension.

## Proposed customer experiment · not yet run

**Question:** can a target user explain the meaning of the result and a useful next action in their own words?

- Ask users in each language to read a fixed result and describe its meaning, what they remember and what they would do next.
- Start with five participants per language; record misunderstood phrases and points of confusion.
- Proposed decision rule: if four of five per language explain the core meaning, move to a personalized-result experiment. Otherwise, revise the structure and copy first.

These are small exploratory studies, not claims of statistical significance or conversion gains.

## Public scope

Birth information, real reports, QA records, databases, API keys, passwords, private links, operational source and original Git history are excluded. Saju is traditional interpretive content; this project does not establish scientific predictive accuracy.

### English-demo check · December 26, 2026

The public deployment opened with English selected. Sample A and Sample B both displayed English titles, body copy and reflection questions. Close result hid the result. No personal data or API credentials were entered.
