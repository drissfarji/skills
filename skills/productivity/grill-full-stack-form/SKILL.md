---
name: grill-full-stack-form
description: Grill the user about a full-stack feature that involves a form, so that the spec produced leaves no UI composition, field-level, or save-lifecycle assumption silent.
---

Grill the user about a full-stack feature until every branch of the form's design tree is resolved. The goal is a spec precise enough that any developer — with no prior context — can implement the correct UI without guessing.

This skill targets the class of bug where a developer builds the **right API** but the **wrong screen** — not because the backend contract was underspecified, but because the UI composition was never described. The canonical failure modes are:

- A **shopping-cart** form built when a **catalogue-grid** was intended (or vice versa).
- Fields **hidden** from a role because a business rule ("role X cannot set field Y") was misread as a display rule ("hide field Y from role X").
- A record created **on page load** when the intent was **on first explicit save** (or vice versa), causing spurious DB writes or confusing 404s.

Work in **rounds** exactly as `grilling` does: settle each prerequisite before asking the questions that depend on it. Number every question, give your recommended answer, and wait for the user before moving on.

```
❓ **Q1** - **<question title>**: <question body>

➡️ <your recommended answer>
```

---

## Round 0 — Scope anchor (always first)

Before anything else, establish which screen and which user you are grilling about.

- What is the screen's name and its entry point (route / nav item)?
- Which user role(s) land on this screen?
- One sentence: what is the user trying to accomplish here?

---

## The four mandatory branches

These four branches **must** reach a settled answer before you write any spec or start any implementation. They correspond to the four classes of silent assumption that most commonly produce wrong UI.

### Branch 1 — Initial / empty state

> What does the screen look like the very first time the user opens it, when **no persisted data exists yet** for this feature?

Probe until you know:

1. **Source of rows**: Are all catalogue/reference items shown by default (catalogue-grid), or does the user start with an empty list and add items one at a time (shopping-cart), or something else?
2. **Pre-population**: Are any fields pre-filled (e.g., a default unit from the product master, the last order's quantity)? Which ones, and from where?
3. **Placeholder content**: Is there a zero-state illustration, an empty-state message, or a prompt to start adding?

Do not conflate "the page loads" with "the user opens a blank form". They are different if the backend call on load can return 404 or an empty list — and how the UI handles each response must be explicit.

### Branch 2 — Field contract per role

> For **each field** in the form, who can see it, who can edit it, what is its default, and who fills it — and when?

For every field the user names, settle:

| Question | Why it matters |
|---|---|
| Visible to role X? | Determines layout; a field being irrelevant ≠ hidden |
| Editable by role X? | Read-only display vs. input control |
| Default value? | Drives the UI default and may differ by role |
| Who fills the final value? | May be a different role at a later workflow stage |
| When is the value finalised? | At draft creation, at submit, at a separate workflow step? |

**Critical distinction**: a business rule that says "role X cannot *set* field Y" does **not** mean "hide field Y from role X". Confirm explicitly whether a restricted field is hidden, shown read-only, or shown editable with a different save path.

### Branch 3 — Save / create lifecycle

> When exactly does a record get written to the database — and what triggers it?

Probe until you know:

1. **On page load** — does opening the screen create anything in the DB, or only read?
2. **On first explicit save** — does the save button create the record (INSERT) or always update (UPSERT)?
3. **Autosave** — are any fields persisted automatically (on blur, on change, on a timer)?
4. **Pre-condition** — can the user save with an empty form, or must at least one field be filled?
5. **No-record response** — when the backend finds nothing yet (404 / null / empty list), exactly what does the UI show, and what does the next user action do?

### Branch 4 — Lifecycle states and read-only transitions

> As the record moves through its status lifecycle (e.g., DRAFT → PENDING → VALIDATED), which parts of the form become read-only, hidden, or locked — and for which roles?

Map every status transition to its UI consequence:

- Which fields become read-only?
- Which action buttons disappear or disable?
- Which roles can still interact with the form after each transition?

A common omission: a form described as "editable" in DRAFT is fully locked after submit, but the spec only describes the DRAFT state. Every transition needs its own row.

---

## Session end

The session is done when every branch above is settled and the user confirms the shared understanding is complete. At that point, produce a **form spec document** with:

1. **Screen overview** — route, roles, one-line purpose.
2. **Initial state** — exactly what the user sees on first open, with the source of each piece of data.
3. **Field table** — one row per field: name, control type, visible-to, editable-by, default value, who finalises, when finalised.
4. **Save lifecycle** — numbered steps from page open → no-record state → first save → subsequent saves → submit.
5. **State transition table** — status × role → which fields and buttons are active.

Write the document to `form-spec-<slug>.md` in the current directory and report the path.
