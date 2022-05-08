## Chat

- Clamp maximum and minimum height the chat overlay can be resized to (ppy/osu#18110)

## Code Quality

- Replace `NET6_0` with `NET6_0_OR_GREATER` instead (ppy/osu-framework#5149)
- Split `SearchTextBox` implementation for reusability  (ppy/osu#18063)
- Add xmldoc and rename methods in `IPositionSnapProvider` for legibility (ppy/osu#18099)
- Wrap `BeatmapOnlineLookupQueue` cache request in a task (ppy/osu#18102)
- Move caching specification to interface for several editor interfaces (ppy/osu#18101)
- Add xmldoc for `IDistanceSnapProvider` and related properties (ppy/osu#18100)
- Fix several issues with new mod select reference replacement logic (ppy/osu#18126)
- Enforce code style analysis shipped with .NET SDK (ppy/osu#18065)
- Simplify and centralise hiding logic for mod overlay (ppy/osu#18145)

## Editor

### Add `Ctrl`+`Y` as an alternative binding for "redo" (ppy/osu-framework#5159)

We've supported `Ctrl`+`Shift`+`Z` since the beginning, but some users prefer using `Ctrl`+`Y`.

### Improve editor grid rendering (ppy/osu#18085)

The editor grid looked really blurry and uneven due to it being rendered in scale game pixels. To bring back the sharp feel that mappers are used to, grid lines are now rendered using hairline 1px lines. Note that this might look *too* thin on high DPI devices – we're planning to fix this in the future.

### Smaller changes

- Display toast notification on editor distance spacing changes (ppy/osu#18071)
- Fix clicks and drags around editor toolboxes resulting in unexpected interactions (ppy/osu#18088)
- Fix toolbox expand being interrupted by gaps between groups (ppy/osu#18118)
- Fix editor drag box visuals (ppy/osu#18121)
- Fix distance snapping grid providing incorrect time values for non-1.0x spacing (ppy/osu#18103)
- Fix user-contracted toolbox groups in editor incorrectly expanding on hover (ppy/osu#18120)
- Highlight distance snap grid rings that are close to the current time value (ppy/osu#18117)

## Framework

- Use ubuntu:16.04 for linux FFmpeg builds (ppy/osu-framework#5148)
  - This improves compatibility with older linux installs.
- Move caching specifications of markdown interfaces to be attached to the interfaces (ppy/osu-framework#5151)
- Add support for constraining game window size (ppy/osu-framework#4308)
- Clarify usage of `[Cached]` when placed on classes/interfaces in xmldoc (ppy/osu-framework#5160)

## Gameplay (osu!)

- Improve "Alternate" mod to reset at first object after break (ppy/osu#18017)
- Add "distance spacing" support in editor for osu! ruleset (ppy/osu#16576)
- Fix Autoplay and Cinema not showing incompatibility with Alternate on hover, and made Alternate incompatible with Relax (ppy/osu#18097)
- Remove weird strict tracking icon and reword description to explain what the mod does (ppy/osu#18098)

## Input

- Add keybind for handling distance spacing scrolls in editor (ppy/osu#18070)

## Localisation

- Add ability to transform localisable strings to sentence case (ppy/osu-framework#5127)
- Add basic localisation strings for new mod select (ppy/osu#18131)

## Multiplayer

### Fix countdown stopping at first completed minute rather than actual last minute (ppy/osu#18056)

## Performance

- Reduce sorting worst-case time complexity in difficulty calculation (ppy/osu#18067)

## Reliability

- Fix dialogs pushed to `DialogOverlay` too early potentially doing cross-thread transforms (ppy/osu#18093)
- Fix toggling mods after exiting first run setup overlay at UI scale step causing stack overflow (ppy/osu#18141)

## Skinning

- Move difficulty graph toggle to individual skin settings (ppy/osu#17586)

## Song Select

### New "mod select" overlay (ppy/osu#18111)

Months in the making, meet the new mod select overlay! Aimed to better support the growing number of mods available in osu!, this initial implementation is only the beginning of what is to come. More features like search will come online in the near future.

We are aware of a few rough edges and will work to fix these over the coming releases, but feel free to provide feedback on how you find the new interface to use!

### Add key binding for moving between groups in song select (ppy/osu#18082)

This can be found as global key bindings "Select next group" and "Select previous group". Currently they will work at song select and to switch between volume controls, but more usages will likely pop up in the future.

### Smaller changes

- Fix footer random button autosizing to text length (ppy/osu#18054)
- Port test coverage from old mod select overlay to new design (ppy/osu#18081)
- Close new design's mod customisation area on escape press before exiting  (ppy/osu#18108)
- Fix mod panels not hovering correctly after closing customisation area via mouse on new mod select (ppy/osu#18119)
- Remove leftover border thickness spec in mod settings area (ppy/osu#18122)
- Add back select/deselect all mods buttons to new mod select design (ppy/osu#18130)
- Add local back button to new mod select design (ppy/osu#18132)
- Change mod scrolling behaviour to not scroll horizontally on columns/settings (ppy/osu#18133)
- Fix skin editor overlay showing behind mod select overlay (ppy/osu#18142)
- Fix mod panel samples playing when using autoplay shortcut (ppy/osu#18151)
- Scroll mod select slightly into view on first display (ppy/osu#18152)

## Testing

- Adjust `GameExitTest` to attempt to understand CI failures (ppy/osu-framework#5152)
- Fix intermittent test failures in `GameExitTest` due to race condition (ppy/osu-framework#5153)
- Fix `PlatfomAction` test not highlighting actions that map to the same key combination (ppy/osu-framework#5162)

## UI

- Update overlay ruleset selector inline with osu-web design (ppy/osu#18021)
- Adjust sheared button visuals to improve disabled / mousedown state (ppy/osu#18053)
- Fix clicking anywhere in the beatmap overlay incorrectly dismissing it (ppy/osu#18052)
- Implement new sheared search textbox design (ppy/osu#17915)
- Fix side overlay offset not affecting fullscreen overlays (ppy/osu#18125)

## UX

- Add support for traversing playlist items using next/previous bindings (ppy/osu#18090)
- Implement basic layout and behaviour of new chat overlay (ppy/osu#18033)
- Fix clicking a guest user avatar opening a random user's profile page (ppy/osu#18116)
- Fix first-run overlay's song select applying track adjustments (ppy/osu#18051)
- Make exiting multiplayer a dangerous operation, requiring hold (ppy/osu#18069)
