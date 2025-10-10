Every new temporary container [isolates local data](https://wiki.mozilla.org/Security/Contextual_Identity_Project/Containers#What_is_.28and_isn.27t.29_separated_between_Containers) (cookies, localStorage, indexedDB, cache, etc.; excluding HSTS & OCSP). When the last tab in a temporary container closes the container is scheduled for deletion (default 15‑minute grace so you can undo close). On deletion all associated site data is removed.

Isolation rules (navigation or mouse click) can optionally force referer stripping and open targets in a fresh container—see [Global Isolation](Global-Isolation) / [Per-Domain Rules](Per-Domain-Rules).

Security benefits: compartmentalization reduces cross‑site request forgery exposure and limits persistence of ambient credentials in unrelated browsing contexts.

Compare approaches: [Comparison](Comparison) | Fingerprinting context: [Browser Fingerprinting](Browser-fingerprinting)

Related configuration pages: [General Settings](General-Settings) (container deletion timing), [History Deletion Containers](History-Deletion) (adds global history removal layer).