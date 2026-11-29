---
id: TASK-038
title: "Add Schwa ‹il› and ‹-ery› Spelling Lessons"
status: TESTED
version: v1.17.0
created: 2026-11-29
github_issue: null
---

# TASK-038: Add Schwa ‹il› and ‹-ery› Spelling Lessons

## Acceptance criteria

- [x] **AC-134**: Append Schwa ‹il› then ‹-ery› with all 18 words per photograph in printed order, including capitalised April.
- [x] **AC-135**: Provide an English definition, explanation, example, hint, illustration and British Sonia recordings of the word and definition at -15% for each card.
- [x] **AC-136**: Offer fifteen lessons, default to ‹-ery› for a fresh profile, restore valid saved choices and support Learn, Tiles, Digital Test and Paper Test.
- [ ] **AC-137**: Pass the unit suite, coverage gate and Chromium scenario. Publish v1.17.0 and verify both manifests and all 108 media files on GitHub Pages.

## Verification

- `tests/spelling-lesson-catalog.test.mjs`
- `tests/spelling-lesson-ui.test.mjs`
- `tests/e2e/full-main-scenario.e2e.mjs`
