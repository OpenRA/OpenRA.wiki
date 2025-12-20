The Path Tiler Tool can be used in the map editor (in supported mods and tilesets) to stitch various templates together to fit a path. For example, you can quickly create a long coastline or ridgeline of cliffs.

As of writing, the Path Tiler is only available on the bleed branch, and not yet in a release.

<img alt="image" src="https://github.com/user-attachments/assets/76c50548-b9b8-4719-81e6-3acbdea64883" />

## Path editing

To begin a path, click somewhere on the map to place the first relay point. You can place subsequent relay points by making further clicks around the map. Path points rest on the corners between cells, not on the cells themselves. The relay points are represented by large circles. The first relay is filled in, whilst all others are hollow. You can drag a relay to reposition it.

The medium-sized circles around the first and last relays show the starting and ending directions of the path. If they are grey, the direction is automatic based on the adjoining relays; if they are magenta, they have been manually set. You can manually set the start and end directions by dragging them in a specific direction. You can return the direction to automatic by dragging it into its relay.

If the path is cyan, the path can be tiled, and a preview of the tiling solution will be shown. If the path is red, there is no tiling solution. The smaller yellow circles are the interpolated points between the relays that the tiler will actually try to fit to.

Clicking on the first relay point will toggle a closed loop path. Clicking on any other points will remove them.

You can insert a relay between two relays by clicking on one of the small yellow circles. The whole path can be moved by dragging from one of the small yellow circles.

## Start, inner, and end types

To specify whether you're tiling a cliff, beach, road, or something else, you first set the inner type. If you wish the start and end to be something else, such as a beach that transitions into a cliff, you can set the appropriate start and end types.

Many path types have a chirality. For example, cliffs and beaches face a certain direction based on the direction of tiling. You can reverse the path via the tool panel, which can be used to quickly flip the direction that paths such as cliffs and beaches face.

## Why is my path not tiling?

- Most path types can only start and end going vertical or horizontal, not diagonal. Conversely, some path types may instead require a diagonal, though this is much rarer. Some mods may have path types with other restrictions, such as starting and ending only horizontal. Check the medium-sized circles around the start and/or end relays. You can try dragging them into a different position to adjust the approach angle. Alternatively, place additional relays before or after the points to tweak the implied direction.

- If making a loop, prefer to have the start/end relay somewhere in the middle of a horizontal or vertical straight. This prevents the start and end direction projecting out of a corner or in a suboptimal direction.

- Paths cannot cross over themselves or retrace points. Extremely tight corners or spaces where a path must pass close to itself may also fail.

- The tiling solution must always exactly start and end on the first and last relay points. If the path is quite short, there may not be a valid combination of templates that fit together to connect the start and end together. Try adjusting the start and end position if so.

- Check your max deviation slider in the panel isn't set too low. The default value suits most sane paths. Higher max deviations allow greater localized deviations from the designated path in order to find better overall solutions, or any solution at all.

## Modding guide

The path tiler requires that segmented MultiBrushes are defined for the map's tileset. See [[MultiBrush]].

A mod must also define something akin to the following for the EditorWorld in the rules yaml:

```
EditorWorld:  
    ...  
    TilingPathTool:  
        DefaultStart: Clear  
        DefaultInner: Beach  
        DefaultEnd: Clear  
```