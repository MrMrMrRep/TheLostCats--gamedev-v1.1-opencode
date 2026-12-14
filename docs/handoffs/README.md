# Handoffs — the two-way context channel

One file per exchange. Never delete or edit another agent's file.

Filename: YYYY-MM-DD-<from>-to-<to>-<slug>.md
  from/to: architect | builder

First lines of every file (the header):

---
from: builder
to: architect
date: 2026-12-14
status: open | answered | done
topic: short topic
---

Body: what happened, what you need, what's next.
The REPLY goes in a new file, `to` swapped, `status: answered`,
referencing the original filename.

Latest state: keep `docs/handoffs/STATUS.md` updated by whoever
writes last — one paragraph each: architect view, builder view.
