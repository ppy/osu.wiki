# Creating an editor for a Ruleset

This guide will detail the minimum viable implementation of an editor, allowing a user to place, select and modify hitobjects for an arbitrary ruleset.

We assume that you already have a working, playable implementation of a ruleset, following standard practices.

The examples here will use osu!taiko as an example, so classes will use the `Taiko` prefix.

## Create basic structure and editor visual test

A [HitObjectComposer](https://github.com/ppy/osu/blob/master/osu.Game/Rulesets/Edit/HitObjectComposer.cs) is the main component of an editor implementation. Think of this as a central hub for displaying the ruleset portion of the compose screen and also the class with overridable methods to construct specialised classes for various editor functionalities (specifically `CreateBlueprintContainer` and `CreateDrawableRuleset`).

Create a new `HitObjectComposer` class in your ruleset project:

```csharp
public class TaikoHitObjectComposer : HitObjectComposer<TaikoHitObject>
{
    public TaikoHitObjectComposer(TaikoRuleset ruleset)
        : base(ruleset)
    {
    }

    protected override IReadOnlyList<HitObjectCompositionTool> CompositionTools => Array.Empty<HitObjectCompositionTool>();
}
```

and update your Ruleset class to point to it:

```csharp
public class TaikoRuleset : Ruleset, ILegacyRuleset
{

...

    public override HitObjectComposer CreateHitObjectComposer() => new TaikoHitObjectComposer(this);

}
```

Let's start by making a visual test class for our editor. For sake of simplicity, this guide will create a high level editor test. More targeted tests can be made but require a slight amount of local implementation (see [TestSceneHitObjectComposer](https://github.com/ppy/osu/blob/master/osu.Game.Tests/Visual/Editing/TestSceneHitObjectComposer.cs) as one example).

Create a new `TestSceneEditor` class in your test project:

```csharp
[TestFixture]
public class TestSceneEditor : EditorTestScene
{
    public TestSceneEditor()
        : base(new TaikoRuleset())
    {
    }
}
```

Running your visual tests, you should now see the editor in a relatively good visual state. You should also notice that basic object movement in the timeline should work as expected, as long as you are doing all `DrawableHitObject` visual update logic in `UpdateState`. This is because `HitObject`'s `StartTime` bindable handling is done for you.

## Making selection and movement work in the compose area

If you are a scrolling ruleset, you will also benefit from selection logic automatically working in the main compose area too.

If not, *todo*

## Keeping DrawableHitObjects compatible with the editor

*todo*

## Creating a custom selection handler

*todo*

## Creating composer blueprints

*todo*


## Creating placement tools

*todo*