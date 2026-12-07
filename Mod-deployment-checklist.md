# All mods

- [ ] Mod icon considerations:
  - You will need a vector asset (preferably `.svg`) with the mod icon.
  - Position the mod icon on a 120x84 canvas (compare [figma](https://www.figma.com/design/gjt79VMELJMl0CdTOmF7ng/Master-Library?node-id=18898-7814)).

    The positioning of the icon inside the canvas is significant because the icons are sized and positioned *optically* and not *absolutely* - which means that the icons do *not* have uniform sizing (some are larger, some smaller), and some icons with unbalanced shapes are not positioned dead center of the canvas for better optical alignment.

    See video below for example on how to do this in figma:

    https://github.com/user-attachments/assets/40ce31fc-5b48-44e2-bf1a-8729b0dbefd8
  - For the game client (`osu`):
     - export the 120x84 asset to `.png`
     - run [`osu-resources/osu.Game.Resources/Textures/Icons/render.sh`](https://github.com/ppy/osu-resources/blob/master/osu.Game.Resources/Textures/Icons/render.sh) on it
     - put it in [`osu-resources/osu.Game.Resources/Textures/Icons/Mods`](https://github.com/ppy/osu-resources/tree/master/osu.Game.Resources/Textures/Icons/Mods).
  - For the website (`osu-web`):
     - export the 120x84 asset to `.svg`
     - put it in [`osu-web/master/public/images/badges/mods`](https://github.com/ppy/osu-web/tree/master/public/images/badges/mods)
     - add an appropriate mixin declaration in [`osu-web/resources/css/bem/mod.less`](https://github.com/ppy/osu-web/blob/0c3266b8ad1f710817c83bef8393004e9beff375/resources/css/bem/mod.less#L109-L181)
- [ ] Deploy a new `osu` tag with the mod in it.
- [ ] Update the mod definition database in `osu-web`.
  - If this is not done, no plays with the new mod will submit, and no playlists or multiplayer rooms will be able to use this mod.
  - This update is semi-automated via [the "Update osu-web mod definitions" CI job in `osu`](https://github.com/ppy/osu/actions/workflows/update-web-mod-definitions.yml). Any new tag triggers a run of this job.
  - Ensure that this job has actually ran to completion. The job relies on [a command in `osu-tools`](https://github.com/ppy/osu-tools/blob/master/PerformanceCalculator/Difficulty/ModsCommand.cs); if `osu-tools` cannot build against the `osu` tag due to some sort of breaking change, the job will fail.
- [ ] Update the game packages in `osu-server-spectator`
  - If this is not done, users in multiplayer will not be able to use this mod.
- [ ] Update the game packages in `osu-queue-score-statistics`
  - If this is not done, score processing will not be aware of the new mod, and may do incorrect things due to e.g. not being aware of the correct score multiplier of the new mod.

# Ranked mods

- [ ] Does the mod require new difficulty attributes?
   - If yes, then
       - new cached rows for a new set of mod combinations **must** be added to the database, or
       - realtime difficulty calculation **must** be active.
- [ ] Does the mod have settings which influence difficulty attributes and which don't unrank the mod?
   - If yes, then realtime difficulty calculation **must** be active.
- [ ] Does the mod strictly not require new difficulty attributes, but it *should* reuse difficulty attributes of another mod?
   - Example: Daycore and Half Time share difficulty attributes as the underlying concept is similar, the only difference is auditory in nature.
   - If yes, a server-side change performing this aliasing **must** be made (compare: https://github.com/ppy/osu-queue-score-statistics/pull/177)
- [ ] Can the mod be described as "difficulty reduction"?
   - [The server-side method checking pass criteria of challenge packs](https://github.com/ppy/osu-queue-score-statistics/blob/4100014dafb31346b115244b1dbab3e0fa79c51b/osu.Server.Queues.ScoreStatisticsProcessor/Helpers/MedalHelpers.cs#L63-L74) **must** be adjusted.
   - If `mod.Type != ModType.DifficultyReduction`:
     - it **must** be changed to such, or
     - [the server-side method determining if a mod is difficulty reduction for medal purposes](https://github.com/ppy/osu-queue-score-statistics/blob/4100014dafb31346b115244b1dbab3e0fa79c51b/osu.Server.Queues.ScoreStatisticsProcessor/Helpers/MedalHelpers.cs#L9-L28) **must** be adjusted.