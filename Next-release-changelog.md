
## Code Quality

#### Switch `SampleStore` `ConcurrentDictionary` usage to be a normal `Dictionary` (ppy/osu-framework#5233 by @peppy)

#### Add blacklisted auto-import rules which conflict with osu!/osu!framework naming (ppy/osu#18601 by @peppy)

#### Refactor `ChatLine` and fix `DrawableChannel` flow padding (ppy/osu#18610 by @jai-x)

#### Enable nullable types in `ChatLine` and update timestamp colours to match design (ppy/osu#18622 by @jai-x)

## Editor

#### Fix osu!taiko circle fills missing after rewind (ppy/osu#18604 by @smoogipoo)

## Framework

#### Reset shader stack every frame to silence assertion (ppy/osu-framework#5230 by @smoogipoo)

#### Fix and cleanup android touch handling (ppy/osu-framework#5229 by @Susko3)

#### Implicitly confine the cursor when it can't leave to another display (ppy/osu-framework#5210 by @Susko3)

#### Properly set `IsPrecise` for SDL scroll events (ppy/osu-framework#5236 by @Susko3)

#### Update framework (ppy/osu#18640 by @peppy)

## Gameplay

#### Avoid beatmap load timeouts triggering when a user loads a beatmap (ppy/osu#18629 by @smoogipoo)

The timeout is now only applied for background tasks like difficulty calculation.

## Gameplay (osu!)

#### Fix spinner bonus tick sample not balanced again (ppy/osu#18595 by @frenzibyte)

## Gameplay (osu!mania)

#### Calculate true combo value in ManiaDifficultyCalculator (ppy/osu#18533 by @smoogipoo)

## Multiplayer

#### Support mod/ruleset combinations in multiplayer gameplay leaderboard (ppy/osu#18496 by @smoogipoo)

## Online

#### Fix message notifier not handling unresolved PM channels (ppy/osu#18612 by @frenzibyte)

#### Use new own profile statistics in difficulty recommender (ppy/osu#18623 by @LittleEndu)

#### Update Discord RPC ranking value depending on the ruleset (ppy/osu#18498 by @tornac1234)

#### Update spectator/multiplayer endpoint in line with new deployment (ppy/osu#18648 by @peppy)

We are now deploying the server components in a way which ensures old multiplayer rooms and spectator sessions aren't interrupted. Also, this should fix intermittent disconnections during multiplayer games (which were caused by cloudflare).

## Performance

#### Rename "unlimited" to "basically unlimited" and add sane frame limiter (ppy/osu-framework#5235 by @peppy)

#### Fix song select carousel invalidating every frame during global overlay dimming (ppy/osu#18602 by @peppy)

#### Fix performance overhead of large collections (ppy/osu#18619 by @peppy)

Users with larger collections may have seen various components in the game unusable for seconds or minutes at startup. This fixes collections potentially taking minutes to load (will now take <1 second).

## Platform

#### Use precise delta values for SDL scroll events (ppy/osu-framework#5186 by @frenzibyte)

#### Fix audio stuttering on iOS (ppy/osu-framework#5238 by @frenzibyte)

#### Fix app version not updating on windows uninstaller entry (ppy/osu#18641 by @Joehuu)

## Reliability

#### Fix potential null reference in skin editor if target screen is null (during exit) (ppy/osu#18586 by @peppy)

#### Ensure `ChannelManager` has access to API from point of construction (ppy/osu#18620 by @peppy)

## Settings

#### Add button to delete all beatmap videos (ppy/osu#18320 by @Sublimelime)

#### Add button to delete the current skin (ppy/osu#18609 by @ALANVF)

This adds a menu option to delete the selected skin. I ran into this a few days ago and thought it was easy enough to add, but this is my first time working with this codebase and I might have missed something (though it seems pretty easy to work with which is nice!)

#### Fix latency certifier potentially reporting infinite mouse polling rate (ppy/osu#18644 by @frenzibyte)

`OnMouseMove` could be fired more than once at the same frame (happens for me when applying extra force to moving my mouse on macOS), which leads to polling rate reporting infinity due to not guarding against that.

#### Add multiple display modes (including circle gameplay) to latency certification (ppy/osu#18635 by @peppy)

Scrolling mode will follow but be very similar in implementation if there's no issues with this one.

## Skin Editor

#### Fix skin editor not accounting for aspect ratios in base-game sizing logic (ppy/osu#18587 by @peppy)

Closes #18534

https://user-images.githubusercontent.com/191335/172135300-284277af-eaba-48b4-92cc-29433152b7ba.mp4

## Skinning

#### Change `skin.ini` boolean parsing to match osu!stable (ppy/osu#18589 by @peppy)

Closes https://github.com/ppy/osu/issues/18579.

I'm not sure it's worth adding test coverage for such a broken case, but it can easily be added if we want it.

## Song Select

#### Add placeholder when no results are visible at song select (ppy/osu#18603 by @peppy)

This is a first implementation of this placeholder. Design is obviously temporary (as song select is going to be redesigned I don't feel it deserves too much immediate attention). Functionality is only part of what I'd see this evolving to, but trying to add everything in one goes seems like a bad idea.

I've left inline TODOs for the features which I'd foresee adding in the near future.

https://user-images.githubusercontent.com/191335/172332859-8dca55ac-4891-4fd1-acbe-b211e479909a.mp4


Closes https://github.com/ppy/osu/issues/18581.

Loosely depends on #18602.

## Spectator

#### Fix combo starting at 0 when spectating (ppy/osu#18584 by @smoogipoo)

Fixes https://github.com/ppy/osu/issues/18376

## Testing

#### Isolate "server-side" multiplayer rooms in testing (ppy/osu#18547 by @smoogipoo)

#### Attempt to fix `TestSceneVideo` incorrectly failing due to intermittent state changes (ppy/osu-framework#5234 by @peppy)

## UI

#### Update chat date separator to use new design throughout (ppy/osu#18567 by @jai-x)

#### Truncate difficulty name in score panel (ppy/osu#18599 by @hlysine)

Closes #18598

I found #8919 right after posting the issue, so I fixed this in the same manner.

![image](https://user-images.githubusercontent.com/25472513/172293918-439c3b16-84fb-423e-a6cf-4b240c3a0c36.png)

#### Always show mod selector on beatmap info leaderboards regardless of supporter (ppy/osu#18627 by @Joehuu)

## UX

#### Allow using arrow keys to navigate volume controls when controls are already visible (ppy/osu#18554 by @peppy)

Closes #18552 (removing weird broken behaviour).

#### Isolate nested sample screens from main game to avoid toolbar interactions (ppy/osu#18618 by @peppy)

Alternative to and closes #18571 (I think this approach is cleaner).
Closes #18568.

#### Add latency certifier system (ppy/osu#18606 by @peppy)

Will add more view modes as follow-up as this is already quite large.

This also bump the framework with the unlimited frame limiter change.

https://user-images.githubusercontent.com/191335/172407724-220d3f17-a70d-44d0-9106-0aa08cf20b20.mp4
