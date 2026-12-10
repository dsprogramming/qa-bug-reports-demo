# Bug filed as a sub-issue of a feature

Found while testing feature #5, so `parent: #5` makes it a sub-issue of that feature, and `blocked by` fills the board field.
Short dropdown values in any letter case (`minor`, `sometimes`) are expanded to the form's full options.
It became issue #6.
Text above the first `---` block, like this note, is not published.

---
form: bug
build: 2.3.0 (41)
environment: Dev
device: Pixel 8, Android 15
parent: #5
area: Catalog
work type: Bug
status: Backlog
blocked by: Payment sandbox is down
---

---
title: Saved card is not preselected at checkout
severity: minor
reproducibility: sometimes
---

### Steps to reproduce
1. Open the cart with a saved card on the account.
2. Tap "Checkout".

### Expected
The saved card is selected.

### Actual
No card is selected in 2 of 5 attempts.
