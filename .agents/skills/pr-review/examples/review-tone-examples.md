# Review Tone & Structure Examples

Use these examples to calibrate tone, structure, and scoping when writing PR reviews.

---

## 1. Writing Natural, Actionable Inline Comments

Weave three things naturally into a collegial developer voice: **what the code is doing**, **the concrete real-world consequence**, and **a clear path forward** (with a code snippet when helpful).

**Do NOT** use robotic headings (`Situation:`, `Impact:`, `Suggestion:`, `Decision:`, `Caveat:`), blunt dismissals (*"this is wrong"*), or walls of `===`.

### Avoid (Robotic / Academic)
> **[Major] Client closed inside helper**
> * **Situation:** `fetchRepoMetadata()` wraps the injected `client` in a `with` block.
> * **Impact:** The caller's shared HTTP client gets closed after the first call.
> * **Suggestion:** Remove the `with` block.

### Recommended (Natural Developer Voice)
> **`[Major]` Caller-owned HTTP client gets closed on exit**
>
> Wrapping `self._client` in `with self._client:` closes the shared HTTP client as soon as `fetch_metadata()` finishes—even when the caller injected a pooled client (like in batch runs or tests). Any subsequent request using that client will fail with `RuntimeError: Cannot send a request, as the client has been closed`.
>
> Only close the client when this class created it internally, or leave lifecycle management to the caller:
>
> ```python
> if self._owns_client:
>     with self._client as client:
>         return self._fetch(client)
> return self._fetch(self._client)
> ```

---

## 2. Respecting Author Intent When an Intentional Choice Has a Risk

### Recommended
> **`[Critical]` Read-then-write update can resurrect a cancelled record**
>
> I see you kept `refresh()` simple by reading the record and writing back the new expiry, which matches the in-memory fake cleanly. Under concurrent requests, though, if a cancellation happens between the read and the write, this unconditional update will silently reactivate a cancelled record.
>
> We can keep the same interface while making the write conditional on the record still being active inside a single atomic update.

---

## 3. Two-Bucket Architectural Note (Non-Blocking Follow-Up)

When a patch safely fixes the linked issue, but reveals a larger cross-cutting root cause outside this PR's scope, do **not** block the PR with `REQUEST_CHANGES`. Surface it clearly in `architectural_notes`:

> **Duplicated ignore-pattern logic across walkers (Follow-up candidate)**
> This PR cleanly fixes `.gitignore` handling in the file-tree command, which resolves the linked issue safely. Right now the same ignore-matching logic is hand-repeated in three different modules, making it easy for future commands to drift. Consider a small follow-up issue to centralize path filtering in one shared helper.

---

## 4. Clean Zero-Finding Approval (Top-Level General Comment Only)

When a PR passes verification and has zero high-confidence defects, **do not force inline comments**—approve cleanly with a concise top-level summary:

> Solid, focused change—adds deterministic `.gitignore` filtering to the repository scanner and backs it up with negative test cases covering nested ignore files and negated patterns.
>
> **What went well:**
> * Strong edge-case coverage in the test suite rather than only testing the happy path.
> * Keeps the diff tight and scoped cleanly to the linked issue.
