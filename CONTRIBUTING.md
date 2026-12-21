# Contributing
This document is centralized in the pybugreports repository for convenience, but applies to all repositories within the pyanodon organization.

Maintaining the full mod set is a considerable effort and we owe a lot of thanks to the community contributors who help make this happen.

## New contributors
If you are a new pY contributor, we strongly recommend starting with bug reports marked [good first issue](https://github.com/pyanodon/pybugreports/issues?q=is%3Aissue+state%3Aopen+label%3A"good+first+issue") or [minor](https://github.com/pyanodon/pybugreports/issues?q=is%3Aissue+state%3Aopen+label%3A"minor").
This gives you an opportunity to become familiar with project conventions and maintenance requirements before working on changes with a larger review surface.

## Resources
- For information on the project layout, branches, setting up your environment, etc., please see the [docs](https://pyanodon.github.io/pybugreports/).
- For proposals, questions, and feedback, ask in [#development-contributions](https://discord.gg/6jGuhfszw) or [open a discussion](https://github.com/pyanodon/pybugreports/discussions/new).
  - Some changes may be declined for project management reasons, asking first can save us both a headache.


## Pull requests (PRs)
If you wish to write and submit changes, please make sure you follow the guidelines below.


### What is *not* accepted:
- Most unsolicited balance changes. Balance is intentionally opinionated.
- <ins>AI-generated or machine-translated code, locales, or PR descriptions.</ins>
- Large unsolicited refactors or restructuring. Please [ask](https://discord.gg/6jGuhfszw) first if you have a suggested change.
- Some changes may be declined for project management reasons, even if technically sound.


### When writing code for submission:
- **Keep reviewability in mind**. An easy-to-write change may require substantial maintainer effort to verify. 
  - Smaller, focused pull requests are generally easier to review and more likely to be merged promptly.
  - If larger pull requests are warranted, separate changes or features into distinct commits that can be reviewed individually, and note all changes.
- **Keep changes limited to what is necessary** for the purpose of the pull request.
  - Avoid changing existing behavior as part of refactoring or cleanup.
    - If behavioral changes are unavoidable, document them clearly.
  - Avoid formatting, cleanup, renaming, or restructuring in a pull request unless directly relevant to your contribution.
  - Please clean up temporary changes as needed before marking the pull request as ready for review.
- **Don't add changelog entries**, they will be added when the PR is merged.
- **Consider using [draft pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests#draft-pull-requests)** for works in progress or early feedback.


### When submitting a pull request:
- **Give your pull request a descriptive title**; the goal is a useful summary that doesn't require opening the pull request to understand
  - e.g. "fix crash from ABC when clicking XYZ", not "fix crash"
- **Link to any bug reports** that your changes address.
- **Describe how you tested** the change.
  - Include reproduction steps, saves, screenshots, or other test material when relevant.
  - If you could not test part of the change, say so.
- **Link to any companion PRs** (e.g. if making changes across multiple repositories.)
- **Be patient with review comments**, if any are provided. Comments asking "why" for code logic are not necessarily requesting changes, but seeking to understand your approach.
