Sliders are quite complex objects, and behave differently over different implementations. This page aims to track the current state of sliders with the end goal of unifying/improving behaviour.

Portions which differ on lazer are highlighted in bold.

<table>
    <tr>
        <th></th>
        <th>stable</th>
        <th>lazer</th>
    </tr>
    <tr>
        <td colspan=3><b>Head</b></td>
    </tr>
    <tr>
        <td><b>Judgement</b></td>
        <td>Hit window is equal to a `hit50`</td>
        <td>Act as a normal hit circle with full judgement range</td>
    </tr>
    <tr>
        <td><b>Scoring</b></td>
        <td>hit=30<br/> miss=0</td>
        <td><span style="color:#FF0000">hit=300(Great)/100(Good)/50(Meh) + combo_bonus</span><br/> miss=0</td>
    </tr>
    <tr>
        <td><b>Combo</b></td>
        <td colspan=2>hit=+1<br/> miss=reset</td>
    </tr>
    <tr>
        <td colspan=3><b>Tick</b></td>
    </tr>
    <tr>
        <td><b>Judgement</b></td>
        <td colspan=2>At precise point in time</td>
    </tr>
    <tr>
        <td><b>Scoring</b></td>
        <td>hit=10<br/> miss=0</td>
        <td><span style="color:#FF0000">hit=30(LargeTick) + combo_bonus</span><br/> miss=0</td>
    </tr>
    <tr>
        <td><b>Combo</b></td>
        <td colspan=2>hit=+1<br/> miss=reset</td>
    </tr>
    <tr>
        <td colspan=3><b>Repeat</b></td>
    </tr>
    <tr>
        <td><b>Judgement</b></td>
        <td colspan=2>At precise point in time</td>
    </tr>
    <tr>
        <td><b>Scoring</b></td>
        <td>hit=30<br/> miss=0</td>
        <td>hit=30(LargeTick) <span style="color:#FF0000">+ combo_bonus</span><br/> miss=0</td>
    </tr>
    <tr>
        <td><b>Combo</b></td>
        <td colspan=2>hit=+1<br/> miss=reset</td>
    </tr>
    <tr>
        <td colspan=3><b>Tail</b></td>
    </tr>
    <tr>
        <td><b>Judgement</b></td>
        <td>Occurs exactly `min(36, slider_duration / 2)`ms before end of slider</td>
        <td><span style="color:#FF0000">Occurs at any point in the <a href="https://github.com/ppy/osu/pull/24966">last 36ms of the slider</a></span></td>
    </tr>
    <tr>
        <td><b>Scoring</b></td>
        <td>hit=300/100/50 depending on tick count<br/> miss=0</td>
        <td>hit=<span style="color:#FF0000">10(SmallTick) + combo_bonus</span><br/> miss=0</td>
    </tr>
    <tr>
        <td><b>Combo</b></td>
        <td>hit=+1<br/> miss=reset</td>
        <td><span style="color:#FF0000">hit=0</span><br/> miss=0</td>
    </tr>
</table>


Summarising the current differences in slider behaviour which are not unanimously accepted, in order of importance:

- **Tail doesn't give combo on lazer.** This leads to max combo discrepancies on all beatmaps. (In addition, tail gives a combo [even on a miss with classic mod applied](https://github.com/ppy/osu/issues/11769))
- **Combo bonus is added to ticks/repeats where it wasn't on stable.** This can lead to score discrepancies based on hit ordering.
- **Ticks give less score on stable when compared to lazer.** Not sure how much this matters.Sliders are quite complex objects, and behave differently over different implementations. This page aims to track the current state of sliders with the end goal of unifying/improving behaviour.

Portions which differ on lazer are highlighted in bold.

<table>
    <tr>
        <th></th>
        <th>stable</th>
        <th>lazer</th>
    </tr>
    <tr>
        <td colspan=3><b>Head</b></td>
    </tr>
    <tr>
        <td><b>Judgement</b></td>
        <td>Hit window is equal to a `hit50`</td>
        <td>Act as a normal hit circle with full judgement range</td>
    </tr>
    <tr>
        <td><b>Scoring</b></td>
        <td>hit=30<br/> miss=0</td>
        <td><span style="color:#FF0000">hit=300(Great)/100(Good)/50(Meh) + combo_bonus</span><br/> miss=0</td>
    </tr>
    <tr>
        <td><b>Combo</b></td>
        <td colspan=2>hit=+1<br/> miss=reset</td>
    </tr>
    <tr>
        <td colspan=3><b>Tick</b></td>
    </tr>
    <tr>
        <td><b>Judgement</b></td>
        <td colspan=2>At precise point in time</td>
    </tr>
    <tr>
        <td><b>Scoring</b></td>
        <td>hit=10<br/> miss=0</td>
        <td><span style="color:#FF0000">hit=30(LargeTick) + combo_bonus</span><br/> miss=0</td>
    </tr>
    <tr>
        <td><b>Combo</b></td>
        <td colspan=2>hit=+1<br/> miss=reset</td>
    </tr>
    <tr>
        <td colspan=3><b>Repeat</b></td>
    </tr>
    <tr>
        <td><b>Judgement</b></td>
        <td colspan=2>At precise point in time</td>
    </tr>
    <tr>
        <td><b>Scoring</b></td>
        <td>hit=30<br/> miss=0</td>
        <td>hit=30(LargeTick) <span style="color:#FF0000">+ combo_bonus</span><br/> miss=0</td>
    </tr>
    <tr>
        <td><b>Combo</b></td>
        <td colspan=2>hit=+1<br/> miss=reset</td>
    </tr>
    <tr>
        <td colspan=3><b>Tail</b></td>
    </tr>
    <tr>
        <td><b>Judgement</b></td>
        <td>Occurs exactly `min(36, slider_duration / 2)`ms before end of slider</td>
        <td><span style="color:#FF0000">Occurs at any point in the <a href="https://github.com/ppy/osu/pull/24966">last 36ms of the slider</a></span></td>
    </tr>
    <tr>
        <td><b>Scoring</b></td>
        <td>hit=300/100/50 depending on tick count<br/> miss=0</td>
        <td>hit=<span style="color:#FF0000">10(SmallTick) + combo_bonus</span><br/> miss=0</td>
    </tr>
    <tr>
        <td><b>Combo</b></td>
        <td>hit=+1<br/> miss=reset</td>
        <td><span style="color:#FF0000">hit=0</span><br/> miss=0</td>
    </tr>
</table>


Summarising the current differences in slider behaviour which are not unanimously accepted, in order of importance:

- **Tail doesn't give combo on lazer.** This leads to max combo discrepancies on all beatmaps. (In addition, tail gives a combo [even on a miss with classic mod applied](https://github.com/ppy/osu/issues/11769))
- **Combo bonus is added to ticks/repeats where it wasn't on stable.** This can lead to score discrepancies based on hit ordering.
- **Ticks give less score on stable when compared to lazer.** Not sure how much this matters.