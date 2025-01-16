## Requesting for review

Using the github review request system can help other developers understand when a pull request is already getting review attention, and avoid doubling-up of work. In order to ensure everyone knows what it means when a review is requested, we follow some rules:

- Self review means that you are either actively reviewing a pull request, or *strongly request* that you are able to review before merge.
- Requesting a review of another user specifically is desirable if you believe they will be able to handle the review more efficiently than others.
- If a review was requested of you but you don't think it was correct, remove yourself (and optionally add a team request instead)

## Preparing pull requests for changelog

At the end of a release cycle, peppy goes through all changes since last release to re-categorise and rewrite things to be parseable by an end user.

Any developers can help with this process via the following means:

### Add a user-facing description of the change

In the opening post of a pull request, add a section to the top of the description separated by a `---` line separator which should be shown to the user (example [here](https://github.com/ppy/osu/pull/31508)).

- This section can include images or video.
- Leave all original content below the line separator, unless it was copied above.
- If the existing description already reads well for an end user, it's fine to just leave it in place. If there's no `---` separator the whole post will be copied verbatim.

### Mark notable changes

In the changelog, major changes are highlighted to the user with larger text and a yellow header. These can be marked by anyone with triage permissions by adding the [notable feature](https://github.com/ppy/osu/pulls?q=is%3Apr+is%3Aopen+label%3A%22notable+feature%22) tag.