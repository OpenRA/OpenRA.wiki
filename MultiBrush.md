A MultiBrush is a collection of tiles and actors, along with some additional metadata, that can be used by map generation and map editing tools. For example, MultiBrushes can be used to define how to fill an area with forests or how to tile a sequence of points with beaches.

# Where are they defined?

MultiBrushes are defined in tileset MiniYaml files.

A tileset MiniYaml file can contain a top-level `MultiBrushCollections` node, the children of which are lists of MultiBrush definitions.

These MultiBrush lists can also contain `FromTemplates` and `FromActors` nodes, which are a shorthand for trivial single template and actor MultiBrushes.

```miniyaml
MultiBrushCollections:
  Rocks:
    MultiBrush@Rock1:
      ...
    MultiBrush@Rock2:
      ...
    MultiBrush@Rock3:
      ...
    FromTemplates: 1,2,3,...
```

# What can go inside a MultiBrush?

MultiBrushes can be defined in terms of templates, tiles, actors, or a mixture of these. By default, the positions of templates and tiles have a (0, 0) CVec offset; actors have a (0, 0, 0) WVec offset. The offset can be manually configured if needed. Templates are defined as a template ID, actors are defined using the name of the actor type, and tiles are a combination of a template ID and the index within the template. Although actors aren't defined by tilesets, MultiBrushes can reference actors that are compatible with that tileset.

An example using the RA desert tileset could be:

```miniyaml
MultiBrush@Island:
  Template@TopLeft: 427
  Template@TopRight: 428
    Offset: 4,0
  Template@BottomLeft: 429
    Offset: 0,3
  Template@BottomRight: 430
    Offset: 4,3
  Tile@Bones: 36,0
    Offset: 3,1
  Tile@BurnMarks: 42,1
    Offset: 3,2
  Actor@Hut: v27
    Offset: 2,2
```

![image](https://github.com/user-attachments/assets/9a0253e4-9925-4d89-a15d-6702dced0d3a)

MultiBrushes can be assigned a weight (default value 1000), which adjusts the relative probability of it being picked vs other MultiBrushes. This is supported for both area painting and path tiling, but there may be other factors which influence the selection probability in practice (such as overall size or shape compatibility).

```miniyaml
MultiBrush@CommonTree:
  Actor: t08
  Weight: 10000
MultiBrush@RareHusk:
  Actor: t08.husk
  Weight: 100
```

Segment definitions can be used to describe how MultiBrushes can be stitched together to fit a path. They contain:

- A start type, end type, and optional inner type each with a direction: R, D, L, U, RD, LD, LU, RU. (Right, down, left, up, right-down, left-down, left-up, right-up respectively.) The inner type only needs to be specified if either or both of the start or end are not suitable inner types.
- A sequence of points (typically aligned to cell corners) that defines where the start is and how it moves towards the end. Each step can only move one cell non-diagonally.

Segmented brushes only join together if their start and end type (including the direction) match exactly.

An example of a beach tile in the RA desert tileset:

```miniyaml
MultiBrush@427:
  Template: 427
  Segment:
    Start: Beach.U
    # The inner type for this segment doesn't need to be defined
    # explicitly, as it can be implied from the Start and End.
    # Inner: Beach
    End: Beach.R
    Points: 1,3, 1,2, 2,2, 2,1, 3,1, 4,1
```

![image](https://github.com/user-attachments/assets/02f78eb3-788b-44b7-be10-b4c094d1395c)

# Tips for defining segmented MultiBrushes

Some terrain features have an inside and an outside. For example, beaches have a land side and a water side, and cliffs have a high side and a low side. For these kinds of segments, you should pick a consistent "forward" direction. For example, RA and CnC use the convention that segments progress clockwise around elevated terrain (islands, mountains). Some tools (such as the map generator) may assume a certain convention.

If instead you have a segment which has two equal sides, such as roads or rivers, you instead need to define two MultiBrushes for each template, each going in opposite directions. Note that the point sequences for these two MultiBrushes might not simply be the same point sequences reversed. For example, the way segments are defined for roads in RA and CnC is to follow the right-hand lane in both directions.

In RA and CnC, roads are complicated by having diagonals. The way road tiles fit together ultimately means there are 3 different inter-road connections, meaning multiple start/end types are needed. These are named "Road.Main" for horizontal and vertical, and "Road.In" and "Road.Out" for the diagonals. Naming these under a common "Road" name space has significance to the tooling that consumes MultiBrushes, allowing it to treat them as a group of related types. These also use an explicit Inner type of "Road", as "Road.Main", "Road.In", and "Road.Out" shouldn't be considered Inner types.

Segment definitions cannot meaningfully be applied to junction tiles.