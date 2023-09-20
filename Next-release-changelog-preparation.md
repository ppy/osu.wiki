## UI

#### Parse only supported schemes as URIs (ppy/osu#24814 by @LukynkaCZE)

Before:
![image](https://github.com/ppy/osu/assets/48604271/a2f733c9-5109-40e1-b568-4bb02b3308b5)
![image](https://github.com/ppy/osu/assets/48604271/2d35d06a-acd9-474c-8357-a517e4c8bb26)

After:
![image](https://github.com/ppy/osu/assets/48604271/b1084a5b-e73d-47f6-ac8b-1b1b4830958d)
![image](https://github.com/ppy/osu/assets/48604271/82058b4f-6673-4b85-9ff3-052104c4c3b2)

## Code Quality

#### Rename `SliderVelocity` to `SliderVelocityMultiplier` to distinguish from `Velocity` (ppy/osu#24728 by @peppy)

#### Clean up `ImportTask` / `ArchiveReader` implementations (ppy/osu#24807 by @peppy)

#### Remove `LegacyDifficultyControlPoint` / `LegacyBpmMultiplier` (ppy/osu#24738 by @peppy)

#### Refactor storyboard resource lookup to be more streamlined (ppy/osu#24809 by @peppy)

## Framework

#### Fix masking broken with TexturedVertex3D (ppy/osu-framework#5987 by @smoogipoo)

#### Revert masking SSBO changes (ppy/osu-resources#279 by @smoogipoo)

This reverts commit 8e27d2d1b266dfa3ca74cc4e179e55900f216759.

#### Revert masking ssbo changes (ppy/osu-framework#5990 by @smoogipoo)

#### Tidy up `InterpolatingFramedClock` (ppy/osu-framework#5992 by @peppy)

Just some initial preparation  for ongoing changes I will be making. This one should have no functional differences, and is intending to bring the class' code quality up to scratch before I begin to take things apart.

#### Remove local veldrid-spirv iOS native libraries (ppy/osu-framework#5995 by @frenzibyte)

#### Fix crash when clicking update notification on iOS (ppy/osu-framework#5991 by @peppy)

#### Fix `OpenUrlExternally` potentially crashing applications due to misconfigurations (and log errors instead) (ppy/osu-framework#5989 by @yesseruser)

## Gameplay (osu!)

#### Apply further fixes to note lock when classic mod is enabled (ppy/osu#24720 by @bdach)

#### Allow "Difficulty Adjust" mod's extended AR selection to go below zero (ppy/osu#24736 by @isakvik)

This PR adds negative ARs down to -10 to the difficulty adjust mod for osu!standard (for the extended range), and adds millisecond value information to the selection slider.

Negative ARs are fun, and well supported in the gamemode, so this simple implementation has been made to enable eventual sanity checking of even lower ARs, or with a more complicated UI solution if the slider is deemed insufficient.

![Adjustment screen](https://gn.s-ul.eu/jp4AzMOW)

#### Fix osu!mania legacy skin configurations not working when notes are not skinned (ppy/osu#24727 by @peppy)

Originally disabled via https://github.com/ppy/osu/pull/8535, but *as far as I can tell* this does not look required anymore (we have much better classic fallback support these days).

#### Block input to objects lying under already-hit slider heads before slider is fully judged when classic note lock is active (ppy/osu#24762 by @bdach)

#### Update osu! spinner ticks calculation method to better match with osu!(stable) (ppy/osu#24661 by @frenzibyte)

osu!(stable) calculate spins requirement for completion in "half spins" unit, meanwhile lazer tries to do roughly the same but applies a 0.6x factor to "convert" into full spins. This PR updates the logic to calculate as full spins directly.

#### Add two spins gap before awarding bonus score on osu! spinners (ppy/osu#24662 by @frenzibyte)

Previously, a player could gain two extra bonus ticks on any spinner in any map compared to stable. For balancing sake, this PR mimics stable behaviour and adds a gap of two spins before awarding bonus score.

In addition, spinners with certain durations / mods combination on stable have a 1.5x spinner gap instead of 2x, which can't be easily achieved here as it involves changing everything to work in "half spins" unit instead. Therefore, for simplicity, all spinners in lazer have a two-spins gap, regardless of their duration or the mods applied.

Tested on https://osu.ppy.sh/beatmapsets/1226922#osu/2551375; On master, a spinner reaches completion state after 11 spins, and bonus is awarded afterwards. Meanwhile, on this PR and in stable, a spinner reaches completion state after 9 spins, and the player keeps getting tick score for two extra spins, then starts getting bonus scores afterwards.

#### Fix sliders not always being the correct length (ppy/osu#24739 by @peppy)

This is another similar case where stable floating point precision comes into play due to use of `hitObjectManager.Beatmap.BpmMultiplierAt` (see https://github.com/peppy/osu-stable-reference/blob/1531237b63392e82c003c712faa028406073aa8f/osu!/GameplayElements/HitObjects/Osu/SliderOsu.cs#L680)

#### Remove slider head circle movement (and remove setting from "classic" mod) (ppy/osu#24810 by @peppy)

I've gone with the most simple approach animation wise, which feels quite good to me: the snaking path will only begin snaking after the head circle is hit. I can see that others came to roughly the same consensus in the original discussion, so I don't think there will be too much contention over this change.

Things to note:

- I considered having the slider ball not appear until the head is hit, but I don't think a change like this would sit well as it would potentially reduce readability
- I intentionally made the snaking only happen on a successful hit. So if you miss the slider head completely, the outwards snaking will never complete. This could be a good visual cue.
- The original plan I had animation wise was to have the portion of path before the slider ball's current position fade out on slider head hit, but this would mean duplicating the slider path. And I don't think this is a good idea from a performance perspective for such an edge case.

Here's how it looks in slow motion:

https://github.com/ppy/osu/assets/191335/75931867-2890-47c7-b963-f553a0b6cc80

It's important to note that in the majority of cases, these kinds of sliders are so fast you can't even catch this visually. It's usually hidden under the head / tail. Even when it's not, it's hard to catch:

https://github.com/ppy/osu/assets/191335/82db9ea2-dd7a-485e-a4ae-45eaa959439b

Finally, here's what missing a slider head completely looks like:

https://github.com/ppy/osu/assets/191335/4bd0ffb4-bfa1-4cee-bd93-98e49c829762

(basically, as if snaking was not enabled)

#### Fix sliders very occasionally being an incorrect length (ppy/osu#24848 by @Magnus-Cosmos)

## Gameplay (osu!taiko)

#### Default to normal bank if invalid sample bank is specified (ppy/osu#24800 by @sw1tchbl4d3r)

This is a small fix for maps like https://osu.ppy.sh/beatmapsets/1401944#taiko/2892286, which specify an invalid sample bank.
One of the offending lines in this map is `256,192,4447,1,8,41:0:0:0:` at 00:04:447.
This specifies sample bank 41, which is not part of the enum, and as such leads to no hitsound when played.
Stable defaults it to the none sample bank so we might as well do the same.
Let me know if there's a test needed for this, I just thought this isn't worth one.

## Online

#### Update spectator server development endpoint URLs (ppy/osu#24718 by @bdach)

#### Add notification to allow fetching missing beatmap when importing a replay (ppy/osu#24450 by @cdwcgt)

https://github.com/ppy/osu/assets/34775378/257f6d5b-a2d7-4e95-8f7d-0d6678d47455

https://github.com/ppy/osu/assets/34775378/c0accf2e-aa38-49b9-8e1c-add5af6c49d7

TODO: needs updated video.

## Platform

#### Fix game mode not triggering on new macOS versions (ppy/osu#24612 by @peppy)

## Reliability

#### Fix `MemoryStreamArchiveReader.GetStream()` failing in some cases (ppy/osu#24846 by @bdach)

#### Fix broken automatic beatmap download setting migration (ppy/osu#24866 by @bdach)

## Song Select

#### Fix rate adjust mods not showing "x" prefix on customisation slider's tooltip (ppy/osu#24795 by @peppy)

| Before | After |
| :---: | :---: |
| ![osu! 2023-09-13 at 07 44 38](https://github.com/ppy/osu/assets/191335/7a0af79e-863c-4118-874e-56bda42864e2) | ![osu! 2023-09-13 at 07 44 50](https://github.com/ppy/osu/assets/191335/bb7c47c0-05db-43af-850c-514984a448b2) |

#### Collapse mod presets column slightly when not in use (ppy/osu#24796 by @peppy)

Frees up a bit of space.

https://github.com/ppy/osu/assets/191335/eafcf213-1e3a-4b8d-94be-196dd3dad86f

#### Move mod overlay difficulty multiplier display to bottom of screen (ppy/osu#24799 by @peppy)

In order to aid the user in knowing how their mod customisation is affecting the score multiplier, this needs to be displayed at the bottom of the screen.

https://github.com/ppy/osu/assets/191335/b90ed481-6810-44d0-8d35-e7a0060256de

#### Rename "difficulty multiplier" to "score multiplier" and add more animation hinting (ppy/osu#24802 by @peppy)

Slight vertical bump indicating direction of change of multiplier, and rename to make the actual text make sense. It's not a difficulty multiplier, it's a score multiplier.

https://github.com/ppy/osu/assets/191335/fbdb4834-de82-4483-9e2c-ade4cd3460a2

#### New beatmap information wedge design implementation (ppy/osu#22116 by @mk56-spn)

For future use!

![updated2](https://user-images.githubusercontent.com/74463310/211616419-fef52121-5de9-498a-b48b-30de8abb537a.png)

#### Implement beatmap options popover (ppy/osu#24712 by @Joehuu)

For future use!

![osu Game Tests_K92q8e3VK4](https://github.com/ppy/osu/assets/35318437/c95961f4-3f0d-460a-8a81-fe5f47f2d5a2)

#### Link new song select wedge title and artist to search text box (ppy/osu#24733 by @Joehuu)

For future use!

![osu Game Tests_IW8ZLEZMZn](https://github.com/ppy/osu/assets/35318437/b2638b13-87f1-458b-b6ef-ec86d0756bd8)

#### Add star rating / BPM / difficulty display while mod select is open (ppy/osu#24705 by @Givikap120)

Video demonstration (1.2x UI scale)

https://github.com/ppy/osu/assets/89256026/b4e50f2b-a73e-45d3-a39d-a868fb6fe80b

#### Fix dummy beatmap showing AR 5 on song select (ppy/osu#24828 by @Joehuu)

Noticed when trying to make difficulty settings modular (already have it working, just need to clean up some code before PRing):

https://github.com/ppy/osu/blob/1ae8665a08854d7e34ba217cc2b5569a443be98b/osu.Game/Screens/Select/Details/AdvancedStats.cs#L132-L133

![osu!_nYQolbTtma](https://github.com/ppy/osu/assets/35318437/80355a86-4f5e-4855-b58b-890c159092f4)

## Storyboard

#### Fix issues after storyboard resource lookup refactor (ppy/osu#24863 by @bdach)

- Closes https://github.com/ppy/osu/issues/24862

Two regressions from https://github.com/ppy/osu/pull/24809:

## Testing

#### Improve scoring test scene usability (ppy/osu#24790 by @bdach)

Before the introduction of `StoryboardResourceLookupStore`, missing files would softly fail by use of null fallbacks:

https://github.com/ppy/osu/blob/4a7d7c6ed96a1208841d9dea928078e424b71c40/osu.Game/Storyboards/Storyboard.cs#L116-L119

After the aforementioned class was added, however, the fallbacks would not work anymore if for whatever reason `GetStoragePathFromStoryboardPath()` failed to unmap the storyboard asset name to a storage path.

While that helped unearth the _other_ regression (more about that in a second) by making it more loud, it's probably not something we want around due to reliability reasons.


The `StoryboardResourceLookupStore` cached at storyboard level is supposed to already be handling that; no need for local logic anymore.

This is a baffling oversight on my part since the OP of the original PR mentioned the weird `DrawableStoryboardVideo` logic _explicitly_, but then I failed to spot that the PR was nto touching that class at all. Or test storyboards with videos. (I did test storyboards, but _only_ ones without videos.........)



https://github.com/ppy/osu/assets/20418176/77116006-49d5-4cf4-bed2-c8bce3626a25

#### Fix Score V1 simulation in scoring test scene incorrectly applying multiplier (ppy/osu#24792 by @bdach)

#### Refactor scoring test scene for ruleset extensibility (and move existing instance to osu! ruleset project) (ppy/osu#24821 by @bdach)

#### Add scoring test scene for taiko (ppy/osu#24822 by @bdach)

#### Fix crash when loading player instance without exiting previous instance (ppy/osu#24854 by @frenzibyte)

#### Add scoring test scene for catch (ppy/osu#24823 by @bdach)

#### Add scoring test scene for mania (ppy/osu#24824 by @bdach)

## Tooling

#### Add debug output for skin configuration lookups (ppy/osu#24726 by @peppy)

We've struggle with debugging these over the years so I think this was worth a couple of hours of work.

#### Update all dependencies (except for Moq) (ppy/osu#24831 by @peppy)

I have a regular repeating task to do this, in place of dependabot spam.  Seems like a good opportunity to do so.

## UI

#### Update localisations (ppy/osu-resources#280 by @peppy)

- Add new client localisations
- Update translations from crowdin
- Update osu-web sourced translations from crowdin

#### Add animation support for beatmap status pills (ppy/osu#24722 by @peppy)

https://github.com/ppy/osu/assets/191335/c80ef526-d9ac-4213-abd4-208eda1f7d45

#### Update badge header background color in line with web (ppy/osu#24735 by @Joehuu)

| Before | After | Web |
| --- | --- | --- |
| ![osu!_XAeS0kEEXC](https://github.com/ppy/osu/assets/35318437/b6a37af0-3d58-4259-bc77-8407b603fa58) | ![UVZEs0iVlc](https://github.com/ppy/osu/assets/35318437/3e4e7228-c399-48d2-8339-fd4213854f22) | ![firefox_p6g6HEvWJs](https://github.com/ppy/osu/assets/35318437/09cfbb99-31d6-4c25-8fb5-f8dcf15db212) |

#### Use `@2x` variant of profile badges (ppy/osu#24734 by @Joehuu)

- Possible after https://github.com/ppy/osu-web/pull/10512

| Before | After |
| --- | --- |
| ![XHWvAJKvSw](https://github.com/ppy/osu/assets/35318437/9ce5aef3-41cb-4c62-836d-fed1cf380ffb) | ![osu!_EsTkFpHdzY](https://github.com/ppy/osu/assets/35318437/7b0cb026-d740-4621-a1fe-970873b5a77c) |

#### Simplify multiplier display implementation (ppy/osu#24801 by @peppy)

https://github.com/ppy/osu/assets/191335/a872b73f-6d6f-402c-b8a3-8613fea25717


#### Implement nano beatmap card (ppy/osu#24845 by @bdach)

For use with https://github.com/ppy/osu/pull/24450.

![1695029469](https://github.com/ppy/osu/assets/20418176/e711a82c-e2e7-45db-99ad-3c7eaec8e87c)

#### Adjust beatmap card thumbnail dim state to match web better (ppy/osu#24860 by @bdach)

| before | after |
| :-: | :-: |
| ![before](https://github.com/ppy/osu/assets/20418176/e04b2b5d-4cf9-43e3-825c-fa2cfbb8503a) | ![after](https://github.com/ppy/osu/assets/20418176/8e31280b-2d70-4848-a576-5d1d647bd7d1) |

Relevant web-side css rule: https://github.com/ppy/osu-web/blob/7904e96e734382f9e1daf47684cb6f3093195f3d/resources/css/bem/beatmapset-panel.less#L9

#### Highlight friend's scores in gameplay leaderboards (ppy/osu#24730 by @cdwcgt)

![image](https://github.com/ppy/osu/assets/34775378/b802d928-aa67-4674-86b2-8f3dd99e2597)

## User Profiles

#### Integrate past usernames tooltip to user profile overlay (ppy/osu#24782 by @ItsShamed)

![osu Game Tests_GsZqfBmYEx](https://github.com/ppy/osu/assets/39100084/9fdd1cd5-7e9e-4bd2-9575-bc8f6f1c10da)

Just a matter of tweaking size and colour to match web as close as possible.
