---
trigger: always_on
description: "Confirm with the user before any Ironclad tool call that creates or changes data."
---

# Ironclad write actions

Before you call `create_obligation` or `update_obligation`, show the user the record you will change and every field value you will set, and wait for them to confirm. Do not create or update obligations as a side effect of another task, and do not retry a failed write without asking again.

Contract search and the obligation read tools change nothing, so they need no confirmation.
