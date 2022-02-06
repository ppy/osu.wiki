Occasionally we will make changes which require custom rulesets to make amendments to maintain compatibility. Wherever possible, we maintain compatibility via `[Obsolete]` attributes, but it is encouraged that you leave obsolete warnings turned on, and deal with them sooner rather than later. Generally we aim to leave obsolete methods around for 3-6 months after obsoletion.

This page serves to give a list of all breaking/major changes.

# [2022.205.0](https://github.com/ppy/osu/releases/tag/2022.205.0)

## `FramedReplayInputHandler.CollectPendingInputs` renamed to `FramedReplayHandler.CollectReplayInputs`

Accessibility has also changed from `public` to `protected`, however the rest of the method signature remains identical and a simple find-replace can be used to fix existing usages.