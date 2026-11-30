# Extraction Royale V2 · City damage tracker

**Review status:** asset routing and medium/low floor counts inventoried. The map reference is the city at `a9f6943`. No V2 texture bake or device performance result has been signed off.

The swap covers surface scorch marks and bullet-impact artwork. Medium is the visual reference. Preserve each missing chunk, standing and fallen pillar, broken pane, chipped tile and exposed gravel bed. Repeated buildings may share a damage pattern. Treat the colosseum as the named landmark exception and reproduce its existing marks individually.

## Which assets get each treatment?

| Asset or surface | Technique | Bake target and review scope |
|---|---|---|
| All city buildings, from small houses to tall towers | 1 · shared bake | Bake soot and impact colour into a city damage variant of the existing appropriate wall or trim sheet. The surveyed target families are listed below. Reuse the variant across matching buildings. |
| Underground-entry bunker buildings | 1 · shared bake | Give matching exterior bunker shells and entrance surrounds the same damage finish. The tunnel opening, cut masonry, ramp shape and physical access stay intact. Include any marked interior building surface in the receiver audit. |
| Tall freestanding pillars and perimeter architecture | 1 · shared bake | Start with `SM_Megacity_Column_01`, `SM_Megacity_CityWall_Column`, `SM_Megacity_CityWall_01`, `_02`, and `SM_Megacity_CityWall_Gate`. Bake standing and fallen shaft surfaces using their existing UVs. Keep the exposed break faces. |
| Colosseum ring, integrated columns, doors, ramps and stairs | 2 · placement-specific | Preserve the approved position, silhouette and density of every mark across the ring. Include `Arena_Wall_Merged`, `Arena_Door_Merged`, `Arena_Ramp_Merged`, arena floors and the broken coliseum column assemblies on tile 104. Landmark membership overrides the generic pillar rule. |
| General floor tiles, streets, pad plazas and connecting walks | 2 · placement-specific | Keep the repeating stone detail. Bake the marks at their current coordinates into a mask per local section. Includes the mesh called `Fractured city road and plazas`, the `SM_Megacity_FullRaodsFloor` receiver and the existing `Floor burns` groups. Preserve the clear pads and the varied scorch spacing. |
| Other marked assets | 2 · placement-specific | Apply individually to freestanding props, rune stones, bridges, separate ramps and other non-building receivers that actually carry marks. Where an asset has unique UVs, composite directly into its owning texture. Use a local mask where its base texture repeats. |
| Glass and cloth with bullet or soot artwork | Follow the owning asset | Inspect the material slot first. Composite onto surviving glass or fabric while preserving authored opacity, holes and edges. The underlying glass may itself use transparency. Preserve finishes already baked into the base material. |

### Building and bunker inventory

The baseline building survey flags 40 target placements, including one colosseum ring. Ordinary target families include:

- `PF_Megacity_OctBuildingFull`, `PF_Megacity_OctBuildingFull_02`, `PF_Megacity_FullBuilding_01`, `PF_Megacity_Building_01`, `PF_Megacity_Building_03`, and `SM_Megacity_Building_01`.
- `P_MegaCity_BuildingMerged_` variants `01`, `02`, `03`, `04`, `5`, `06`, `07`, `08`, `10`, `11`, and `Tower_02`, plus `M_MegaCity_BuildingMerged_09`.
- Seven authored **City chipped bunker** mesh groups: `103_63-3-1`, `103_63-5-1`, `104_91-15-1`, `104_91-16-1`, `104_91-26-1`, `119_272-2`, and `120_60-340-0`. Cross-check them against the placed `SM_Megacity_Underground_Tunnel_Entry` / entrance prefab before assigning material slots. A mesh group is not a count of distinct entrances.

The building survey records structural targets. Additional buildings with surface marks alone also use Technique 1. Use the actual receiving surface when a single marking mesh spans multiple buildings, props or floor tiles.

## What draws transparently today?

The inspected **Exposed masonry** and **Fissured stone floor** materials declare opaque rendering, depth writes on and alpha clipping off. A cut in masonry is geometry, and a fissure drawn in an opaque material stays opaque. **City ground soot** explicitly alpha-blends with depth writes off. **Wall scorch and impacts** has a transparent render queue of 3160. During conversion, inspect each affected slot so a transparent mark over a crack can be removed independently of the crack underneath.

## Direct swap and distance behaviour

1. Capture the original view near the asset, on both sides of Tom’s mark cutoff, and in the streamed distant tile. Record the owning tile, receiver, material slot and mark group.
2. **Technique 1:** composite the mark into the existing base-colour/trim pixels offline. Bind the baked variant to the intended architecture. Check UV reuse, mirrored panels and mip bleed. This can use the original opaque shader and texture sample count. A new sheet variant can still cost texture memory, download size or batching. Check that unrelated clean props do not acquire the bake.
3. **Technique 2:** project each existing mark onto its actual receiving triangles. Bake directly where the surface already has unique texture space. Otherwise use a compact non-repeating damage mask sampled in the owning opaque pass. Keep sufficient texels for small bullet impacts. Stop at material edges and genuine openings.
4. Keep the established near/far distances from the PlanetX LOD Batch Profile. Replace old overlays only after comparing the new near pass with the reference. At the existing mark cutoff, use the clean material or disable the mask contribution. If a receiver’s own LOD switches elsewhere, explicitly reproduce the mark cutoff before retiring the overlay. Check both streamed tiers and the supporting surface independently.
5. Compare matched Unity screenshots, an oblique view and the Frame Debugger. Record material passes, texture memory, bundle size and GPU frame time on the same phone and camera route. Visual approval and device results are separate milestones.

## Medium and low phone packs

Medium keeps the complete current floor layout. Low keeps roughly half the **number of floor scorch placements** at their original size, opacity and coordinates. Keep the same distance rules. Use a fixed spatially distributed subset, retaining distinctive impacts in each plaza and street. This count applies to the numbered floor-burn manifest. Reconcile any additional unnumbered floor-only marks before final pack sign-off.

| Terrain tile | Medium marks | Low target |
|---|---:|---:|
| 87 | 36 | 18 |
| 88 | 36 | 18 |
| 103 | 36 | 18 |
| 104 | 112 | 56 |
| 105 | 34 | 17 |
| 119 | 36 | 18 |
| 120 | 57 | 28 |
| 121 | 14 | 7 |
| **Total** | **361** | **180** |

361 is odd, so the low target rounds down. A sparser mask at the same resolution can still have the same sampling and memory cost. Measure the low pack and test smaller masks or omission of empty mask pages where the visual result allows it.

## Step tracker

| Step | Status | Evidence or next check |
|---|---|---|
| Record baseline and technique assignments | Inventoried | Building, wall-impact, street-damage and floor-burn manifests in the game repository’s docs directory. |
| Resolve marked receivers and shared UV/material use | Open | Record tile, renderer, material slot and whether each mark is already baked. Identify any mixed floor/wall groups. |
| Pilot one tall pillar and one tunnel-entry bunker | Open | Compare near and far views. Verify the shared trim stays within the intended parts. |
| Pilot one colosseum bay and the east pad plaza | Open | Match medium against V1 from the same cameras, including Tom’s distance boundary. |
| Convert remaining buildings, walls, props and floors | Open | Record converted assets and retire the corresponding transparent renderers in authoring and streamed data. |
| Produce the low floor set | Open | Record retained mark IDs per tile and compare medium/low views. |
| Unity verification and phone profiling | Open | Record device, route, quality pack, frame time, texture memory and bundle delta. |
