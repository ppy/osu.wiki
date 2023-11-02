Sliders are quite complex objects, and behave differently over different implementations. This page aims to track the current state of sliders with the end goal of unifying/improving behaviour.

## Head

|  | stable | lazer |
|--------|--------|--------|
| Judgement | Hit window is equal to a `hit50` | Act as a normal hit circle with full judgement range |
| Scoring | hit=30, miss=0 | hit=300(Great)/100(Good)/50(Meh) + combo_bonus, miss=0 |
| Combo | hit=+1, miss=reset | hit=+1, miss=reset |

## Tick

|  | stable | lazer |
|--------|--------|--------|
| Judgement | At precise point in time | At precise point in time |
| Scoring | hit=10, miss=0 | hit=30(LargeTick) + combo_bonus, miss=0 |
| Combo | hit=+1, miss=reset | hit=+1, miss=reset |

## Repeat

|  | stable | lazer |
|--------|--------|--------|
| Judgement | At precise point in time | At precise point in time |
| Scoring | hit=30, miss=0 | hit=30(LargeTick) + combo_bonus, miss=0 |
| Combo | hit=+1, miss=reset | hit=+1, miss=reset |

## Tail

|  | stable | lazer |
|--------|--------|--------|
| Judgement | Occurs exactly `min(36, slider_duration / 2)`ms before end of slider | Occurs at any point in the [last 36ms of the slider](https://github.com/ppy/osu/pull/24966)  |
| Scoring | hit=10, miss=0 | hit=10(SmallTick) + combo_bonus, miss=0 |
| Combo | hit=+1, miss=0 | hit=+1, miss=0 |
