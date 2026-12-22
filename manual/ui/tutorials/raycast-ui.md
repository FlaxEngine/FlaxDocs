# HOWTO: Raycast UI

UI controls implement `RayCast` utility method that can perform the precise checks for the mouse-content intersections. This can be useful when checking whether the mouse interacts with UI or the gameplay.

```cs
using FlaxEngine;
using FlaxEngine.GUI;

/// <summary>
/// Sample UI ray casting script.
/// </summary>
public class TestCanvasRayCast : Script
{
    /// <inheritdoc/>
    public override void OnUpdate()
    {
        var ui = RootControl.GameRoot;
        var pos = Input.MousePosition;
        if (ui.RayCast(ref pos, out var hit))
        {
            Debug.Log("UI hit over: " + hit.GetType().Name);
        }
    }
}
```

### Control raycast

Each `UI Control` can raycast its own hierarchy with a custom predicate callback (eg. to filter specific layers or actor tags). Example script:

```cs
public class TestUIRaycast : Script
{
    public LayersMask Layers = new LayersMask(uint.MaxValue);

    /// <inheritdoc/>
    public override void OnUpdate()
    {
        var mousePos = Input.MousePosition;
        var predicate = Layers.Mask != uint.MaxValue ? (Func<UIControl, bool>)(a => Layers.HasLayer(a.Layer)) : null;
        if (Actor.As<UIControl>().RayCast(mousePos, out var hit, predicate))
        {
            Debug.Log(string.Format("UI Raycast hit! Actor: {0}", hit?.GetNamePath() ?? "<null>"));
        }
    }
}
```
