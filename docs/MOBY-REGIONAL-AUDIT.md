# RAC1 regional moby audit - 2026-12-05

1376 total IDs: 1369 observed in scanned data, 7 retained only from the existing header. 1366 labeled; 10 unresolved.

The earlier identification pass added documented native update-function roles, direct cinematic/animation references and explicitly marked visual model descriptions. Native evidence comprises 221 direct US-address matches, 211 documented shared-function mappings and 39 explicit PAL dispatch-role mappings. Three additional radial-ripple variants are independently verified by local callback byte comparison and their distinct registered renderers. Of those native roles, 180 identify tumbling debris behavior without claiming the original owner object. Visual descriptions identify appearance only. Exact gameplay identities remain unverified where the evidence basis says so.

A further pass resolved 36 of the remaining 60 IDs using native callback bodies and consumers, recovered regional models, authored placements, and original movie footage correlated with native cinematic actor IDs. These include help and particle controllers, reflection effects, water controllers, destructible housing, a bridge plank, a cockpit interior, and named cinematic characters and props. That pass left 24 explicit UNKNOWN identifiers. Evidence bases distinguish functional verification from model and placement correlation.

The preceding pass resolved 11 further IDs, leaving 13 unresolved. Direct creation references establish the vendor purchase frame, drain-cover attachment, hero glow attachment and three Pokitaru deployment components. Authored water-group membership and the group-height consumer identify the Veldin water helper. Exact texture and vertex comparisons support the vendor-orb shell and robot-scrap shell. Two cockpit rigs are explicitly marked as family inferences based on distinctive cinematic bounds, actor structure and exclusive pairing with known ships; their meshes were not recovered.

A terrain reconstruction pass resolves 3 more IDs, leaving 10 unresolved. Recovered meshes at their authored transforms identify Kalebo tank-wall sections and vent louvers, plus a textured grime decal beneath the Veldin Orbit walkway. These names describe observed geometry and placement; they do not infer tank contents, grime cause or runtime effects. Nine remaining IDs are cinematic-only rigs without recovered models; the other is a Hoven class with an empty update callback and no recovered model. No speculative names were substituted for these ten.

All 19 level overlays per build were scanned for native class dispatch tables. Extracted class definitions, placements, per-level gadget models and regional model/texture hashes were inventoried. Cinematic NTSC and PAL streams are counted separately; shared model IDs and repeated streamed records are not additional classes. Movie files are listed as coverage evidence; their pixels do not supply numeric moby IDs.

| Build | Overlays | Placed instances | Recovered model slots | Movie files | Cinematic actor records |
|---|---|---|---|---|---|
| rac_scus_971_99 | 19 | 16232 | 1593 | 84 | 17829 |
| rac_sces_509_16_v1 | 19 | 16232 | 1593 | 84 | 17829 |
| rac_sces_509_16_v2 | 19 | 16232 | 1595 | 84 | 17829 |
| rac_scps_150_37 | 19 | 16232 | 1595 | 39 | 9112 |

## Evidence and limitations

Names retain source attribution. Unknown IDs remain explicit. Model hash differences indicate asset differences, not automatically distinct playable skins. Existing enum names and values remain available as aliases; unrelated header declarations are preserved.

Cinematic scanner coverage details:

| Build | Level stream records | Level chunks | Shared lumps | Shared chunks | Distinct cinematic IDs |
|---|---|---|---|---|---|
| rac_scus_971_99 | 275 | 4081 | 48 | 234 | 143 |
| rac_sces_509_16_v1 | 275 | 4081 | 48 | 234 | 143 |
| rac_sces_509_16_v2 | 275 | 4081 | 48 | 234 | 143 |
| rac_scps_150_37 | 136 | 2006 | 48 | 234 | 142 |

RAC1 scene records use the native 15-record layout with separate NTSC/PAL sector lists. Shared scenes include globals/anim_looking_thing_2 and globals/things. The extracted globals/spaceships packages are uncompressed resource banks, not scene streams; no semantic class mapping was inferred from them. This is an inventory of the scanned data, not a claim that every byte of every resource bank has been interpreted.

Ten additional source-enum labels absent from the local class, placement, cinematic and dispatch inventory were not added as observed classes. The seven pre-existing unobserved header IDs remain available for compatibility.
