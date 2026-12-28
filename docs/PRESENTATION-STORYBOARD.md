# UNTOLD presentation storyboard

A 12-slide presentation structure for a concise academic or project-review presentation.

1. **Cover** — UNTOLD, “Every story has a place.” Introduce the quiet-side-of-the-internet concept.
2. **Problem** — identity pressure, unclear visibility and unwanted responses.
3. **Solution** — four pillars and nine spaces; distinguish current workflows from future concepts.
4. **Architecture** — React + Vite, Spring Boot REST API, MySQL + Flyway; explain trust boundaries.
5. **Data flow** — private writing path versus community submission and approval path.
6. **Privacy and safety** — BCrypt, sessions, CSRF, AES-256-GCM, ownership checks, report/block and moderation audit.
7. **Data model** — users, private writings, posts, reports, blocks and moderation audit. Label as logical ER view pending exact migration verification.
8. **Implementation status** — implemented foundations, partial UI and unfinished production controls.
9. **Testing strategy** — authentication, ownership, encryption, moderation, abuse controls and responsive UX. Never present planned tests as passed tests.
10. **Roadmap** — finish private writing, moderator dashboard, community V1, then additional modules.
11. **Live demonstration** — test-account workflow from registration through moderation.
12. **Closing** — “Protect the private. Moderate the public. Make consent visible.”

## Presentation integrity

- Use actual screenshots only when captured from the exact tested build.
- Label conceptual mockups and logical diagrams as such.
- Put the exact commit SHA and CI run URL on the implementation/testing slide when presenting results.
- Do not state that all nine modules are implemented.
- Do not state that UNTOLD is fully anonymous or production-ready.
