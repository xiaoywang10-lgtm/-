# Header Start Button Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a persistent header `开始游戏` button that starts the existing snake game without changing current controls or game behavior.

**Architecture:** The single-file page already exposes a `start()` function and binds the existing overlay and bottom buttons to it. Add one header button using the existing `.primary` style, then bind that new element to `start()` alongside the existing controls. Validate using a temporary Node.js check script and live browser inspection.

**Tech Stack:** HTML, CSS, vanilla JavaScript, Node.js, browser dev server.

## Global Constraints

- Modify only `index.html` for the application change.
- Preserve the existing overlay, bottom start button, pause/restart controls, keyboard controls, touch controls, game state, and local-storage best score behavior.
- The header button must use the existing primary visual style and must not overflow at a viewport width of 320px.
- Do not add runtime dependencies.

---

### Task 1: Header Start Control

**Files:**
- Modify: `index.html:45-47`, `index.html:159-164`, `index.html:244-245`
- Create: `.__check.js` (temporary, ignored by `.gitignore`)

**Interfaces:**
- Consumes: Existing `start()` function and `.primary` button style in `index.html`.
- Produces: `headerStartButton`, an `HTMLButtonElement` whose click listener calls `start()`.

- [ ] **Step 1: Write the failing check**

Create `.__check.js` that loads the page's real inline script into a minimal browser-like environment. It must click the header button and assert that the overlay hides and the game status changes from its initial value:

```js
const fs = require('fs');
const html = fs.readFileSync('index.html', 'utf8');

function assert(condition, message) {
  if (!condition) throw new Error(message);
}

const initialStatus = context.statusTitle.textContent;
context.headerStartButton.click();

assert(context.overlay.classList.contains('hidden'), 'Header start button did not hide the overlay');
assert(context.statusTitle.textContent !== initialStatus, 'Header start button did not start the game');
console.log('Header start button starts the game');
```

- [ ] **Step 2: Run the check to verify it fails**

Run: `node .__check.js`

Expected: FAIL with `Header start button did not hide the overlay`.

- [ ] **Step 3: Implement the minimal page change**

Add the header action directly after the title content:

```html
<button class="primary header-start" id="headerStartButton">开始游戏</button>
```

Add a responsive `.header-start` rule that keeps the button compact and prevents flex shrink. In the script, query it with:

```js
const headerStartButton = document.getElementById('headerStartButton');
```

Bind it to the existing function:

```js
headerStartButton.addEventListener('click', start);
```

Keep the temporary integration check unchanged, then rerun it.

- [ ] **Step 4: Run checks and inspect responsive layout**

Run: `node .__check.js`

Expected: `Header start button starts the game`.

Start a local server with `npx http-server -p 4173 -c-1` or `node` equivalent, open `http://localhost:4173`, and verify:

1. At a desktop viewport, the header button is visible at the right of the title and visually matches the primary controls.
2. Clicking it hides the overlay and changes the status to the running game state.
3. At a 320px viewport, the header stacks without horizontal overflow.
4. Overlay start, bottom start, pause, restart, keyboard, and touch controls remain present and usable.

- [ ] **Step 5: Remove the temporary check and commit the application change**

Run: `Remove-Item -LiteralPath .__check.js`

Then commit only the completed page change and plan document:

```powershell
git add index.html docs/superpowers/plans/2026-08-14-header-start-button.md
git commit -m "Add header start game button"
```
