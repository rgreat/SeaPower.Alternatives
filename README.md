# Sea Power Mods — Release Repositories

Source repositories of the **rgreat** mods for the video game [Sea Power](https://store.steampowered.com/app/1286220/Sea_Power/).
Each repository holds the full source of one mod and ships the same build that is published to the Steam Workshop.
All four mods are collected in the Steam collection [Alternatives](https://steamcommunity.com/sharedfiles/filedetails/?id=3830363828).

| Mod | GitHub repository | Steam Workshop | Version | Updated |
| --- | --- | --- | --- | --- |
| Alternative Game Interface | [rgreat/SeaPower.AlternativeGameInterface](https://github.com/rgreat/SeaPower.AlternativeGameInterface) | [Workshop item 3813683442](https://steamcommunity.com/sharedfiles/filedetails/?id=3813683442) | 3.0.0 | 2026-12-19 |
| Alternative Damage Model | [rgreat/SeaPower.AlternativeDamageModel](https://github.com/rgreat/SeaPower.AlternativeDamageModel) | [Workshop item 3816177478](https://steamcommunity.com/sharedfiles/filedetails/?id=3816177478) | 2.4.0 | 2026-12-12 |
| Alternative Weapons Control | [rgreat/SeaPower.AlternativeWeaponsControl](https://github.com/rgreat/SeaPower.AlternativeWeaponsControl) | [Workshop item 3820312586](https://steamcommunity.com/sharedfiles/filedetails/?id=3820312586) | 2.1.1 | 2026-12-15 |
| Alternative Special Effects | [rgreat/SeaPower.AlternativeSpecialEffects](https://github.com/rgreat/SeaPower.AlternativeSpecialEffects) | [Workshop item 3830126748](https://steamcommunity.com/sharedfiles/filedetails/?id=3830126748) | 1.7.0 | 2026-12-12 |

Versions as published to the Workshop, verified against the Workshop API on 2026-12-23 (no cache); "Updated" is the UTC date the Workshop item was last updated. Each repository is the mod's single source of truth: full source code plus the same Release build the Workshop item ships.

## Shared code

[rgreat/SeaPower.AlternativeBase](https://github.com/rgreat/SeaPower.AlternativeBase) — the canon of the code shared between the mods
(settings window kit, tab strip, screenshots kit, the settings hub, the weapon-status hub and panel, the deck-point core).
Not a mod itself and not on the Workshop: each mod compiles the shared files into its own dll, so the mods install in any combination.

## Requirements

The loader mods on the Workshop: [R.A.T.S. Keel](https://steamcommunity.com/sharedfiles/filedetails/?id=3835527459) and/or
[Anchor Chain](https://steamcommunity.com/sharedfiles/filedetails/?id=3380210757) — as required by each mod's Workshop page.
