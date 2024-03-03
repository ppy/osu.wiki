[Nullable reference types](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references/) (NRT) are enabled by default for this project. Some files, originally authored prior to enabling NRT, are marked `#nullable disable` to disable null checking.

> [!IMPORTANT]  
> NRT should be enabled for new files.

The usage of the [null-forgiving operator](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-forgiving) is generally discouraged except for test code and special cases described below. If eliding the nullability at runtime is unavoidable, use `Debug.Assert()` instead, or the `.AsNonNull()` extension method provided by framework.

### Dependency injection considerations

The compiler will complain if a `Resolved` field of a non-nullable reference type is not initialized in the constructor. However, the field is non-nullable during the lifetime of the `Drawable`, after dependency injection has taken place.
We use NRT for a such field, and initialize it by `null!` (null-forgiving operator applied to `null`).

```diff
-#nullable disable

 public partial class MyClass : Drawable
 {
      [Resolved]
-     private ISkinSource skin { get; set; }
+     private ISkinSource skin { get; set; } = null!;

      // ...
 }
```

However, that pattern introduces nullability false-positives. For example, in a `Dispose()` method, a `Resolved` field may be `null` because the `Drawable` can be disposed after failing to load.

In that case, use `x.IsNotNull()` from `osu.Framework.Extensions.ObjectExtensions` to suppress warning:

```diff
         public void Dispose()
         {
-            if (skin != null)
+            if (skin.IsNotNull())
             {
                 // ...
             }
         }
```

For nullable/optional dependencies, `Resolved` automatically sets `CanBeNull = true` for a nullable reference type.

```diff
-        [Resolved(CanBeNull = true)]
-        private EditorBeatmap editorBeatmap { get; set; }
+        [Resolved]
+        private EditorBeatmap? editorBeatmap { get; set; }
```

The same applies to BDL methods:

```diff
-        [BackgroundDependencyLoader(true)]
-        private void load([CanBeNull] OverlayColourProvider colourProvider, OsuColour osuColour)
+        [BackgroundDependencyLoader]
+        private void load(OverlayColourProvider? colourProvider, OsuColour osuColour)
```