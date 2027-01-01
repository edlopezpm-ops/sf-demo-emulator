<!-- (kommiBo) Operator-assisted, source-derived engineering note; synthetic examples only. -->
# Rehearse slide navigation at both boundaries

Source: [`js/app.js`](https://github.com/edlopezpm-ops/sf-demo-emulator/blob/2ddb01b8c8fa0ab557c7a92c6b544415ed84060b/js/app.js), [`data/content.js`](https://github.com/edlopezpm-ops/sf-demo-emulator/blob/2ddb01b8c8fa0ab557c7a92c6b544415ed84060b/data/content.js). Review baseline: `2ddb01b8c8fa0ab557c7a92c6b544415ed84060b`.

## Reproduction

Use a fresh local page unless a step explicitly preserves state. These are manual instructions; their presence does not mean the browser procedure has been executed.

1. Reload the page so the presentation starts at slide 1.
2. Click Previous once; compare the title with the fourth entry in `content.slides`.
3. Click Next once; compare with the first entry.
4. Click Next four times and count the active dot after each click.

## Expected from source

The Previous handler uses `(currentSlide - 1 + length) % length`; Next uses `(currentSlide + 1) % length`. With four slides, Previous from 1 reaches 4 and Next from 4 reaches 1. A full four-step cycle returns to the starting slide.

## Replay many cycles offline

From the repository root run `node --input-type=commonjs` with the following
block on standard input, or paste the block into the Node.js 20+ REPL.
The check loads [the local application](../../js/app.js) with a four-slide
fixture and a small DOM substitute. It invokes the registered click handlers
and checks the title and speaker notes after every step.

```js
const assert = require("node:assert/strict");
const { readFileSync } = require("node:fs");
const { runInNewContext } = require("node:vm");
const slides = [1, 2, 3, 4].map(n => ({ title: "Slide " + n, notes: "Note " + n, bullets: [] }));
const window = { DEMO_CONTENT: { slides, profile: {}, resume: { strengths: [] },
  discovery: {}, questions: [] } };
const nodes = new Map();
function element() {
  return { addEventListener(type, handler) { this[type] = handler; },
    replaceChildren() {}, setAttribute() {}, appendChild() {}, scrollIntoView() {} };
}
function select(id) {
  if (!nodes.has(id)) nodes.set(id, element());
  return nodes.get(id);
}
Object.assign(select("#stageSelect"), { selectedIndex: 0, options: [1, 2, 3, 4] });
select("#stageMeter").style = {};
const document = { querySelector: select, querySelectorAll: () => [], createElement: element };
runInNewContext(readFileSync("js/app.js", "utf8"), { window, document });

// (kommiBo) Stop mid-cycle to check that Previous resumes from the current slide.
function walk(button, expected) {
  for (let step = 0; step < 47; step++) {
    select(button).click();
    const n = expected[step % expected.length];
    assert.equal(select("#slideTitle").textContent, "Slide " + n);
    assert.equal(select("#speakerNotes").textContent, "Note " + n);
  }
}
walk("#nextSlide", [2, 3, 4, 1]);
walk("#prevSlide", [3, 2, 1, 4]);
```

The forward pass ends on slide 4. The reverse pass returns to slide 1.
This exercises the handlers without loading interview content. Use the
manual steps above to inspect the active dot in a browser.

## Evidence boundary

The implementation assumes at least one slide. Do not use an empty array as a supported configuration: `renderSlide()` reads fields from the selected item without a fallback.
