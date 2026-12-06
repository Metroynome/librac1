# RAC1 unresolved mobys

10 class IDs remain unresolved. Existing reference labels are not claims of complete runtime verification.
- 0x0137: levels/12_hoven/scene.wad
- 0x0138: levels/12_hoven/scene.wad
- 0x015a: moby_classes/unsorted/346/moby_346.asset; levels/12_hoven/gameplay.instances; levels/12_hoven/overlay.elf
- 0x050f: levels/4_eudora/scene.wad
- 0x0510: levels/4_eudora/scene.wad
- 0x0517: levels/4_eudora/scene.wad
- 0x052d: levels/6_nebula_g34/scene.wad
- 0x05c0: levels/0_veldin_tutorial/scene.wad
- 0x0640: levels/0_veldin_tutorial/scene.wad
- 0x06e7: levels/12_hoven/scene.wad

## Remaining evidence limits

The nine cinematic-only IDs have animation records but no recovered model geometry. Scene casts, actor roots and joint counts do not uniquely establish their visible identities. For 0x050f, 0x0510, 0x0517 and 0x052d, the original US disc level graphics class tables were independently checked across all 19 levels: none contains those IDs. This does not prove absence from every unrecognized global resource bank.

Hoven class 0x015a has one authored placement per scanned region, no recovered model, zeroed authored private variables and an empty US update callback at 0x2ec718. Its original intended purpose is unresolved; an empty callback alone does not prove that no other code uses the instance.

## Legacy-only entries

- 0x018d: Qwarks Starfighter Part 10; retained from the existing header, not observed in the scanned assets or code tables.
- 0x018e: Qwarks Starfighter Part 11; retained from the existing header, not observed in the scanned assets or code tables.
- 0x0279: Tree; retained from the existing header, not observed in the scanned assets or code tables.
- 0x0837: Stalactite; retained from the existing header, not observed in the scanned assets or code tables.
- 0x0838: Cave Rock; retained from the existing header, not observed in the scanned assets or code tables.
- 0x0839: Cave Rock Group; retained from the existing header, not observed in the scanned assets or code tables.
- 0x083a: Cave Roof; retained from the existing header, not observed in the scanned assets or code tables.
