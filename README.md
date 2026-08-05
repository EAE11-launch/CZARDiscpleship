# Czar's Journey — A Discipleship Website

A calm, offline, autism-friendly website for walking through the Christian faith
with Czar, one gentle step at a time.

## How to open it

No installation needed. Just double-click **`index.html`** (or open it in any
web browser). Every page works fully offline — nothing is loaded from the
internet, so it will work anywhere, anytime.

To share it with Czar on another device, copy the whole folder (all the
`.html` files, plus the `css` and `js` folders) — they all need to stay
together.

## Pages included

Home · About Jesus · The Gospel · My Journey · Bible Reading ·
Memory Verses · Prayer Room · Art with God · Reflection Journal ·
Questions for My Discipler · Fun Bible Quiz · Fruits of the Spirit ·
Armor of God · Heroes of Faith · My Prayer List · Encouragement ·
For My Discipler (private)

## "For My Discipler" page

Open **`discipler.html`** (or tap "For My Discipler" in the footer of any
page). The default password is:

```
grace123
```

**To change the password:** open `discipler.html` in a text editor, find the
line near the bottom that says:

```js
const CZAR_ADMIN_PASSWORD = "grace123";
```

and change the text between the quotes. This is a *casual privacy* lock only
(a determined person could read it in the page's code) — it is not meant to
protect sensitive information.

From that page you can:
- Leave an encouragement note that appears on Czar's Home page
- Log completed in-person sessions
- Add new lessons to "My Journey"
- Add new Reflection Journal questions
- Review what Czar has written in his Questions and Journal pages

## How progress is saved

Everything Czar does — checked-off lessons, journal entries, memorized
verses, quiz progress, prayer lists, artwork gallery entries — is saved
using the browser's LocalStorage, right on the device he's using. It is
private to that browser and that device, and stays there between visits.
Clearing browser data/history will erase it, so avoid that if you want to
keep his progress.

## Adding more content later

- **New verses / encouragements / lessons / heroes / fruits / quiz
  questions:** edit `js/data.js` — every list is commented and easy to
  extend by copying an existing entry's format.
- **Visual style:** all colors, spacing, and fonts live at the top of
  `css/styles.css` under "Design Tokens" — change a value there and it
  updates everywhere.
- **New discipler-editable content:** see the comment block at the top of
  the `<script>` in `discipler.html` for the pattern to follow.

## Accessibility features built in

Dark mode, adjustable text size, a "reading mode" that hides decorative
illustrations, full keyboard navigation, visible focus outlines, alt text
and ARIA labels throughout, no autoplay sound, no flashing content, and a
"prefers-reduced-motion" check that turns off animation for anyone whose
system has that setting enabled.

---

*Built with care, for Czar's journey of discovering Jesus — one step at a
time.*
