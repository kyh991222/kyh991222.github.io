# Collaboration workflow

Use only the stages appropriate to the task: interpret, configure, plan, write or implement, review, revise, finalize.

For writing, establish the purpose, intended audience, scope, central question or claim, and allowed intervention as needed. The current task may change while article-level decisions remain stable. Keep this working context in the conversation; no persistent instance or template is required.


Treat initial writing decisions as provisional until sufficiently validated through drafting and review. Preserve confirmed decisions across subsequent revisions. Apply established feedback consistently to analogous issues without requiring the user to repeat it.

Distinguish article-specific decisions from reusable writing principles. After a substantial writing task, identify potential improvements to shared instructions when appropriate. Do not modify shared instructions without authorization.

For development, inspect the existing implementation and identify the requested scope before changes. Specific development conventions are deferred until separately agreed.

Before completion, check the result against the selected guidelines, verify evidence and references where relevant, and identify unresolved issues, assumptions, and unperformed checks. Distinguish suggestions from changes actually made. Keep simple edits lightweight; do not force planning or confirmation for every request.

## Branch conventions

- `main`: integration and publication baseline. Keep it deployable; integrate reviewed work via pull requests.
- `dev`: persistent working branch for site architecture, navigation, design, configuration, implementation, CI/CD, development guidelines and common instruction infrastructure.
- `writing`: persistent working branch for article content, figures, references, scholarly documentation and writing guidelines.
- Classify changes by purpose, not file extension. Separate development and writing changes where practical; use a temporary branch for substantial cross-domain or independent work when needed.
- Classify instruction changes by purpose and scope, not by directory or instruction layer. Writing-related instruction changes belong to `writing`, including meta-layer changes specifically concerning writing workflows. Development-related instruction changes belong to `dev`. Changes to shared instruction infrastructure affecting multiple domains belong to `dev`.
- Before starting work, inspect the target branch and synchronize it with the latest main without discarding unmerged work. Open a PR from the working branch to main when a coherent change is ready.
- After merging, keep dev and writing; synchronize each with main as appropriate. Avoid merging dev directly into writing or vice versa, force-pushing, or deleting persistent branches. Do not merge or delete branches without the user's authorization.
