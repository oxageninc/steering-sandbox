---
schema: steering-record/v1
lineage: sandbox.git.plain-commit-messages
label: Write plain commit messages
description: Commit subjects are short plain sentences, with no prefixes or emoji.
kind: preference
force: should
scope: workspace
load: relevant
status: active
origin: user
provenance:
  source: import
  uri: github.com/oxageninc/steering-sandbox
---
Write each commit subject as one short, plain sentence in the imperative, such as "Add retry to the upload step".
Leave out type prefixes, ticket tags and emoji.
Put the reason for the change in the body when it is not obvious.
