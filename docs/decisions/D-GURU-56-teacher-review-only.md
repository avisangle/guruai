# D-GURU-56: Teacher review is the only human review before voicing
**Status:** Accepted
**Date:** 2026-12-01
**Issue:** GURU-56
**Confluence:** none

**Decision:** Before voicing, a new or changed lesson gets one human review, the primary teacher reviewer (blueprint step 3: accuracy, age fit, anchor words and line grammar). The owner is not in the authoring loop: an LLM drafts following the Authoring rules, and the owner neither edits nor reviews drafts.

**Why:** Product Blueprint v3, "How a lesson gets made", lists teacher review as step 3 and has no owner check. The owner check came from `pending.md` and the GURU-55 Authoring section; the owner dropped it on 2026-12-01: "just keep teacher review". Asked the same day whether the owner edits the LLM drafts, the owner answered: "No, AI drafts only".

**Rejected:** (1) An owner check of anchor words and line grammar before the teacher reviewer (in `pending.md` line 2 and the GURU-55 Authoring section until 2026-12-01): it duplicated the teacher's judgement and is not in the blueprint. (2) The owner editing LLM drafts before teacher review (GURU-55 (g) step 1, "an LLM drafts, the owner edits"): the owner is not in the authoring loop.

**Impact:** Process docs, issues and pending lines must not add an owner review or owner editing step before voicing. New anchor words and child-level vocabulary are the teacher reviewer's call, with no fixed word list.
