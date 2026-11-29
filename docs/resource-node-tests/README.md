# Resource node bonus playtest

[resource-node-test.yaml](resource-node-test.yaml) opens all 15 mission variants at the start of one seed. It starts with five copies each of Mineral Field Size and Vespene Geyser Size, for a 50% increase in each deposit's remaining resources. Use [client PR #108](https://github.com/archipelago-sc2/Archipelago/pull/108) to generate and launch the missions with [data PR #153](https://github.com/archipelago-sc2/Archipelago-SC2-data/pull/153) installed.

## Run the test

1. Start with All-In (Zerg) and select all three starting Extractors as soon as you have control. Repeat for All-In (Protoss). The bottom-right deposit at `(119.5, 40.5)` has a scripted amount of 11,549 and should hold about 17,324 with the bonus. Record each deposit individually.
2. Launch each remaining mission with `/option skip_cutscenes false`. Check the listed deposits immediately after the intro or when they first become selectable. On maps where an intro plays, launch a fresh run with `/option skip_cutscenes true` and check the same deposits. The [shared mission setup](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/9adc42288045782c7acf67517faa131796e65e18/Mods/ArchipelagoTriggers.SC2Mod/Base.SC2Data/LibABFE498B.galaxy#L1001-L1008) forces the intro skip for race swaps, including both All-In variants.
3. For any ambiguous reading, set both `*_percent_per_item` values in a copy of the YAML to `0` and generate a separate seed. Compare the same deposit at the same point in a fresh mission with the same intro setting. Move workers off the deposits promptly if they auto-harvest. About **1.5×** the 0% reading means the bonus held. About **1.0×** means the deposit is at baseline. Allow for rounding and any resources already mined.

## Deposits to check

The numbers below are baseline amounts from the placed units or the map script. The coordinates are map editor `(x, y)` positions. All-In writes fixed gas amounts. The other maps save and restore deposit amounts during the intro, so whether they carry the bonus depends on when they saved those values. Forbidden Weapon (Protoss) has kept the bonus in playtesting so far.

| Mission | Resource | Suggested deposits and baseline amounts | Restore code |
| --- | --- | --- | --- |
| All-In (Zerg / Protoss) | Gas | Top-right `(118.5, 53.5)` 11,353. Bottom-right `(119.5, 40.5)` 11,549. Bottom-left `(105.5, 42.5)` 10,852. Check all three in both variants. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/WoL/ap_all_in.SC2Map/MapScript.galaxy#L5810-L5837) |
| Forbidden Weapon (Protoss) | Gas and minerals | Gas `(68.5, 19.5)` 4,500. Minerals `(65, 20.5)` 4,000. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/LotV/ap_forbidden_weapon.SC2Map/MapScript.galaxy#L5756-L5766) |
| In Utter Darkness (Protoss) | Gas and minerals | Gas `(20.5, 30.5)` 4,050, `(25.5, 21.5)` 4,450, and `(38.5, 15.5)` 3,950. Minerals `(21, 27.5)` 3,400. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/WoL/ap_in_utter_darkness.SC2Map/MapScript.galaxy#L7100-L7133) |
| Rendezvous (Zerg) | Minerals | `(33, 19.5)` 1,950. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/HotS/ap_rendezvous.SC2Map/MapScript.galaxy#L10147-L10152) |
| Planetfall (Zerg) | Minerals | `(76, 19.5)` 1,450. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/HotS/ap_planetfall.SC2Map/MapScript.galaxy#L6642-L6647) |
| Dark Whispers (Protoss) | Gas and minerals | Gas `(93.5, 27.5)`, measure in the 0% run. Minerals `(93, 24.5)` 1,950. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/LotV/ap_dark_whispers.SC2Map/MapScript.galaxy#L6596-L6606) |
| Ghosts in the Fog (Protoss) | Minerals | `(165, 29.5)` 2,500. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/LotV/ap_ghosts_in_the_fog.SC2Map/MapScript.galaxy#L3894-L3902) |
| The Spear of Adun (Protoss) | Gas and minerals | Gas `(36.5, 107.5)` 3,400. Minerals `(37, 110.5)` 3,000. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/LotV/ap_the_spear_of_adun.SC2Map/MapScript.galaxy#L4714-L4724) |
| Temple of Unification (Protoss) | Gas and minerals | Gas `(53.5, 44.5)` 2,971. Minerals `(40, 50.5)` 3,237. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/LotV/ap_temple_of_unification.SC2Map/MapScript.galaxy#L4056-L4070) |
| Steps of the Rite (Protoss) | Gas and minerals | Gas `(161.5, 62.5)` 3,000. Minerals `(151, 52.5)` 2,450. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/LotV/ap_steps_of_the_rite.SC2Map/MapScript.galaxy#L5560-L5573) |
| Salvation (Protoss) | Gas and minerals | Gas `(105.5, 93.5)` 6,000. Minerals `(100, 103.5)` 6,000. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/LotV/ap_salvation.SC2Map/MapScript.galaxy#L7254-L7270) |
| Sudden Strike (Terran) | Gas and minerals | Gas `(82.5, 71.5)`, measure in the 0% run. Minerals `(76, 76.5)` 1,900. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/NCO/ap_sudden_strike.SC2Map/MapScript.galaxy#L7033-L7037) |
| Enemy Intelligence (Terran) | Gas and minerals | Gas `(56.5, 45.5)` 3,800. Minerals `(53, 46.5)` 3,750. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/NCO/ap_enemy_intelligence.SC2Map/MapScript.galaxy#L11464-L11474) |
| Night Terrors (Terran) | Gas and minerals | Gas `(48.5, 83.5)` 3,000. Minerals `(38, 89.5)` 2,600. | [Map script](https://github.com/archipelago-sc2/Archipelago-SC2-data/blob/a4ad0ded29772510b123d0dc32242d8d23ccbb7e/Maps/ArchipelagoCampaign/NCO/ap_night_terrors.SC2Map/MapScript.galaxy#L12685-L12696) |

## Record results

Use a row per deposit per launch. Include the observed intro behavior, since the setting and the behavior can differ. A map can have both boosted and baseline deposits in the same run.

| Mission and race | Deposit and position | Skip setting / intro played | 0% amount | +50% amount | Result / notes |
| --- | --- | --- | ---: | ---: | --- |
|  |  |  |  |  |  |
