# oxageninc/steering-sandbox

This is a sandbox steering repository for testing Oxagen.
Oxagen publishes it when a steering PR merges.
Nothing here takes effect before that.

## Write a record

- One idea per file: steering/<any folder>/<lineage>.md, lineage like sandbox.git.plain-commit-messages.
- Frontmatter fields and kinds: https://oxagen.sh/schemas/steering-record/v1.json
- Write the body to the agent that will read it, in the imperative.
- Do not type id or hash. Oxagen writes them on merge.
- Run `oxagen check` before you push.
