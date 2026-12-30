# Assembly design

## Establish a shared coordinate system

Reuse the project's dimensional source. For a new scripted build, a small JSON file is enough. [The slider example](../assets/slider.json) describes a blockout with full box dimensions and world-space centers at rest. Keep project data in the project, not in the installed skill.

- Record length units, origin, up and forward directions and whether rotations are local or world-space. Convert units once at the Blender boundary. With one Blender unit per meter, multiply millimeters by 0.001.
- Give each functional group a stable identifier, parent, rest transform and allowed volume. Describe repeated features with count, spacing and starting position. Record mirror planes explicitly for asymmetric details.
- Define each interface in one place. A rotating joint needs a center, axis, mating radii and travel limits. A flat contact needs a plane and overlapping footprint. Describe designed gaps and intentional penetrations separately.
- Derive dependent dimensions from the same parameters. For example, both a shaft and its mating hole use one shaft radius plus the specified radial clearance on the hole. Decide which component owns shared hardware.

## Check the design before detail

For an axis-aligned box with center coordinate `c` and full extent `s`, the interval on that axis is `[c - s/2, c + s/2]`. Reject missing IDs, inconsistent units, nonpositive sizes, unresolved contacts and impossible travel. Compare each pair of intervals using

```text
overlap = min(high_a, high_b) - max(low_a, low_b)
```

A negative result gives separation on that axis. For two solid, axis-aligned boxes, face contact requires near-zero overlap on one axis and positive overlap on both others. Use a numerical tolerance smaller than the smallest intentional gap. For curved, hollow or rotated geometry, overlapping world bounds only identify candidates. Check the actual surfaces or analytical profiles.

### Worked check

The example's rail ends at x = ±100 mm. The stops are 8 mm wide and centered at ±96 mm. Their inner faces are at ±92 mm. With a 40 mm carriage and 2 mm required clearance, the furthest permitted center is `92 - 40/2 - 2 = 70` mm in either direction.

At both extremes, the carriage underside stays at z = 20 mm, on the top of the rail. Its footprint still overlaps the rail. Increasing the carriage width to 46 mm without adjusting travel produces a 1 mm penetration at each corresponding end. Reduce the limit to ±67 mm to restore the clearance if travel is flexible. If both dimensions are fixed, flag the conflict before choosing which requirement to change.

For a rotating assembly, test intermediate angles as well as stops. A corner can sweep through a housing even when both end poses fit. For a linkage, check the swept path of every attached part, including fasteners and cables.

## Organize the build

For large assemblies, separate the scene entry point, shared geometry helpers, materials, shot setup and one builder per functional group. Give each builder its dimensions, owned objects, forbidden volumes and close-up requirements. Build parents and pivots before children. Keep blockout and detailed geometry interchangeable under the same root transforms, and exclude the blockout from the final render.

Validate the assembled scene again after modifiers and animation. Report observed dimensions alongside their targets, with the frame and object names for any discrepancy.
