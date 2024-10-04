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
        <td>Hit window is equal to a <code>hit50</code></td>
        <td>Act as a normal hit circle with full judgement range</td>
    </tr>
    <tr>
        <td><b>Scoring</b></td>
        <td>hit=30<br/> miss=0</td>
        <td><strong>hit=300(Great)/100(Good)/50(Meh) + combo_bonus</strong><br/> miss=0</td>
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
        <td><strong>hit=30(LargeTick) + combo_bonus</strong><br/> miss=0</td>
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
        <td>hit=30(LargeTick) <strong>+ combo_bonus</strong><br/> miss=0</td>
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
        <td>Occurs exactly <code>min(36, slider_duration / 2)</code>ms before end of slider</td>
        <td><strong>Occurs at any point in the <a href="https://github.com/ppy/osu/pull/24966">last 36ms of the slider</a></strong></td>
    </tr>
    <tr>
        <td><b>Scoring</b></td>
        <td>hit=300/100/50 depending on tick count<br/> miss=0</td>
        <td><i>Without classic mod:</i><br/>hit=<strong>150(SliderTailHit) + combo_bonus</strong><br/> miss=0<br/><i>With classic mod:</i><br/>hit=<strong>10(SmallTickHit)</strong><br/> miss=0</td>
    </tr>
    <tr>
        <td><b>Combo</b></td>
        <td>hit=+1<br/> miss=0</td>
        <td><i>Without classic mod:</i><br/>hit=+1<br/>miss=0<br/><i>With classic mod:</i><br/><b>hit=0</b><br/>miss=0</td>
    </tr>
    <tr>
        <td colspan=3><b>Entire slider</b></td>
    </tr>
    <tr>
        <td><b>Judgement</b></td>
        <td><code>hit300/100/50</code> depending on proportion of ticks hit</td>
        <td><i>Without classic mod:</i><br/><strong>No judgement</strong><br/><i>With classic mod:</i><br/><code>hit300/100/50</code> depending on proportion of ticks hit</td>
    </tr>
    <tr>
        <td><b>Scoring</b></td>
        <td>hit=300(Great)/100(Good)/50(Meh) + combo_bonus<br/> miss=0</td>
        <td><i>With classic mod:</i><br/><strong>hit=0 miss=0</strong><br/><i>With classic mod:</i><br/>hit=300(Great)/100(Good)/50(Meh) + combo_bonus<br/> miss=0</td>
    </tr>
    <tr>
        <td><b>Combo</b></td>
        <td>hit=0<br/> miss=0</td>
        <td><i>Without classic mod:</i><br/>hit=0<br/> miss=0<br/><i>With classic mod:</i><br/><b>hit=+1</b><br/> miss=0</td>
    </tr>
</table>


Summarising the current differences in slider behaviour which are not unanimously accepted, in order of importance:

- **The tail seemingly gives a combo [even on a miss with classic mod applied](https://github.com/ppy/osu/issues/11769).** This is caused by the entire slider's judgement giving combo, which it didn't on stable. In order to keep total maximum combo on the map the same as stable, this combo is thus shifted from the slider tail, but doing that does have the net effect of the tail seemingly giving combo even when missed.
- **Combo bonus is added to ticks/repeats where it wasn't on stable.** This can lead to score discrepancies based on hit ordering.
- **Ticks give less score on stable when compared to lazer.** Not sure how much this matters.
