# State of Nature - Integration

**Modpack cohesion mod for State of Nature — makes 450+ mods feel like one game.**

RimWorld 1.6 | No DLC Required | MIT License

---

## What This Does

When you run 450+ mods together, you get duplicate names, scattered research trees, messy architect menus, and content that doesn't know about other content. This mod fixes all of that.

State of Nature - Integration is a pure XML mod (no C#, no DLL) that cleans up the rough edges of running a massive modpack. It works in both **singleplayer and multiplayer** — it does NOT require the State of Nature Patch mod.

### Research Consolidation

- **Medical Supplements:** 35 scattered drug research projects consolidated into 5 thematic branches (Botanical, Precursors, Clinical, Psychoactive, Experimental)
- **VFE Classical:** 18 flat research leaves reorganized into 4 branches (Military, Construction, Culture, Economy) with gateway prerequisites
- **Label collisions fixed:** Deep Wells (Dubs Bad Hygiene vs Rimefeller), Advanced Bionics, and more

### Architect Menu Cleanup

- **Fortifications tab:** 18 buildings from 6 Fortifications mods moved out of Security into their own tab
- **Drug Cabinets** moved to Storage where they belong
- **Drug Chemical Mixer** moved to Production
- **Castle walls** grouped under dropdown (VFEM2 + Fortifications variants)

### Label Disambiguation

- Weapon racks: "primitive weapon rack" vs "neat weapon rack" (was both called "weapon rack")
- Castle walls: distinguished between VFEM2 and Fortifications variants
- Cavalry spikes: "spiked barricade" (was duplicate name)
- Ballistic shields: "deployable ballistic shield" (was duplicate name)

### Economy Expansion

- VTE Bank access extended to 5 additional factions (Eastern Republic, Central Republic, VFEM2 kingdoms, VFE Settlers) with lore-appropriate loan terms

## What It Intentionally Does NOT Change

- **Food variety items** (duplicate kombucha, mayo, flour) — these fuel VFVE's variety system
- **Event pools** — not trimmed unless clearly redundant
- **Faction counts** — Dynamic Factions left uncapped

## Requirements

- [RimWorld 1.6](https://store.steampowered.com/app/294100/RimWorld/)
- The mods this patches (all optional — uses `PatchOperationFindMod` guards)

**No DLC required. No C# dependencies.**

## Load Order

Load this **last** in your mod list — after all content mods and after State of Nature Patch if present.

## Related Mods

- [State of Nature - Patch](https://github.com/HendersonT/StateOfNature-Patch) — Multiplayer sync patches for 450+ mods
- [Tilt the Planet - Mod Parity](https://github.com/HendersonT/TiltThePlanet-ModParity) — Building cost/HP parity with Material Realism

## License

MIT — use it, fork it, learn from it, share it. See [LICENSE](LICENSE).
