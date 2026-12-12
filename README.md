# bcr-skipcheck-authz-poc

Isolated reproduction of the Bazel Central Registry `skip_check` authorization gap.
The workflow is BCR's `skip_check.yml` wired to the real `bcr-pr-reviewer` action at the
same pinned SHA. A comment `@bazel-io skip_check <x>` from any user triggers the privileged
bot to add the corresponding `skip-*-check` label — with no commenter authorization.
