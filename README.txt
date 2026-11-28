Smart Route & Toll Optimizer v6

Fix: removed an obsolete route-comparison JavaScript block left behind after the comparison panel was removed in v5. That block attempted to attach an event handler to a missing element and stopped the rest of the app script from running, including the toll corridor suggestion button.

Replace index.html and sw.js; keep/replace manifest.json and the three PNG icons in repository root. The v5 corridor filtering and auto-selected candidate plazas are retained.
