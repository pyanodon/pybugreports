# Contributing
This document is centralized in the pybugreports repository for convenience, but applies to all repositories within the pyanodon organization.

## New contributors
If you are new to contributing to pY, we strongly recommend starting with smaller bug fixes or maintenance changes before larger architectural or structural changes. Look for the [good first issue](https://github.com/pyanodon/pybugreports/issues?q=is%3Aissue+state%3Aopen+label%3A"good+first+issue") or [minor](https://github.com/pyanodon/pybugreports/issues?q=is%3Aissue+state%3Aopen+label%3A"minor") labels in bug reports to find a good place to start.

## Pull requests
Maintaining the full mod set is a considerable effort and we owe a lot of thanks to the community contributors who help make this happen. If you wish to write and submit changes, please make sure you follow the guidelines below.

For information on the project layout, setting up your environment, etc., please see the [docs](https://pyanodon.github.io/pybugreports/).

### Before writing code for submission:
- Balance is opinionated, and unsolicited pull requests with balance changes will receive heavy skepticism.
- Balance changes and bugfixes that break existing production lines should be based on and target the `breaking-changes` branch of the respective repository.
- If you need to speak with us about proposed changes, how to approach them, or have general questions, the [development-contributions](https://discord.com/channels/560199483065892894/1358845001169109220) channel in our discord is the best place to reach us for discussion, but a [discussion](https://github.com/pyanodon/pybugreports/discussions/new) here is fine too.
- Large refactors and reorganizations may affect behavior, compatibility, history, or maintenance conventions that are not obvious from the code alone. Please confirm the intended approach with maintainers before beginning substantial structural work.
- Discussing a proposed change with maintainers does not guarantee that a resulting pull request will be accepted. Maintainers may decline changes based on scope, review or testing requirements, compatibility concerns, maintenance cost, or project priorities even when the proposed change is technically sound.
- Please familarise yourself with the license used by the project and understand that, by submitting a pull request, you allow the project to license your work under those terms.

### When writing code for submission:
- Use the [EmmyLua](https://marketplace.visualstudio.com/items?itemName=tangzx.emmylua) extension for the Lua Language Server, and avoid adding warnings where possible. Add annotations to all created methods and variables if possible, and note which ones were not annotated if not.
- Use the [EmmyLuaCodeStyle](https://marketplace.visualstudio.com/items?itemName=CppCXY.emmylua-codestyle) extension for code formatting, and format your code before submitting the PR. It should use the `.editorconfig` file already present in the repository.
- Please keep reviewability in mind. A change that is easy to write may require substantial maintainer effort to verify. Smaller, focused pull requests are generally easier to review and more likely to be merged promptly. If larger pull requests are warranted, please separate changes or features into distinct commits that can be reviewed individually.
- Unless the purpose of the change is specifically to alter behavior, avoid changing existing behavior as a part of refactoring or cleanup. If behavioral changes are unavoidable, document them clearly.
- Avoid unrelated formatting, cleanup, renaming, ore restructuring in a pull request unless directly relevant to your contribution. Keep changes limited to what is necessary for the purpose of the pull request.
- Limit your commits to relevant changes with concise messages. You are welcome to submit a [draft](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests#draft-pull-requests) that doesn't meet this requirement, but please clean it up before marking it as ready for review.
- Do not add changelog entries unless requested. They will be added when the PR is merged to reduce merge conflicts and keep release notes consistent.
- Describe how you tested the change and include reproduction steps, saves, screenshots, or other test material when relevant. If you could not test part of the change, say so.
- Be aware that pull requests containing content written by generative AI (ChatGPT, Copilot, Gemini, etc.) or machine translation (Google Translate, DeepL, etc.) tools will not be accepted. This includes PR descriptions.

### When submitting a pull request:
- Give your pull request a descriptive title - "fix crash from ABC when clicking XYZ" is a useful summary that doesn't require opening the pull request to understand, "fix crash" is not.
- Link to any bug reports that your changes address.
- If you are making changes to multiple project repositories, link to the companion pull requests.
- Be patient with review comments, if any are provided. Comments asking "why" for code logic are not necessarily requesting changes, but seeking to understand your approach.
