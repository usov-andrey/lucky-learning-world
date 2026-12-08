---
id: TASK-039
title: "Add the ‹-ary› Spelling Lesson"
status: TESTED
version: v1.18.0
created: 2026-12-08
github_issue: null
---

# TASK-039: Add the ‹-ary› Spelling Lesson

## Acceptance criteria

- [x] **AC-138**: Append ‹-ary› with all 18 words in the photographed order.
- [x] **AC-139**: Give each card an English definition, explanation, example, hint, original illustration and British Sonia word and definition recordings at -15%.
- [x] **AC-140**: Offer sixteen lessons, open ‹-ary› for new profiles, preserve saved choices and support Learn, Tiles, Digital Test and Paper Test.
- [ ] **AC-141**: Pass the automated suite, coverage gate and Chromium scenario, then publish v1.18.0 and verify the public manifest and all 54 media files.

## Verification

- `tests/spelling-lesson-catalog.test.mjs`
- `tests/spelling-lesson-ui.test.mjs`
- `tests/e2e/full-main-scenario.e2e.mjs`
