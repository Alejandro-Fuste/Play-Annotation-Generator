# Play-Annotation-Generator Annotation Review — OnsideKickRecovery_34

**Overall Status:** FAILED

## 1. Clip & Validation Summary

- **Video:** `OnsideKickRecovery_34`
- **Frame Range:** 0 to 239 (240 total frames)
- **Play:** `Play_SpecialTeams_OnsideKickRecovery`
- **Result:** `Result_Unknown`
- **Result Frame:** 239
- **Player Tracks:** 31
- **Ball Tracks:** 0
- **Action Segments:** 92
- **Validation Warnings:** 119
- **Validation Errors:** 2
- **Overall Status:** FAILED

## 2. Action Annotation Audit

<details>
<summary><strong>Open Action Audit</strong></summary>

### Audit Summary
- **Input Action Events:** 3
- **Exact Matches:** 2
- **Group Expanded Events:** 0
- **Boundary-Terminated Events:** 0
- **Priority-Adjusted Events:** 0
- **Start-Frame Differences:** 0
- **Missing Segments:** 0
- **Ambiguous Matches:** 1
- **Global Events (no player segment expected):** 0
- **Inferred Coverage Segments (Action_None):** 89
- **Unmatched Unexpected Segments:** 0

### Player / Track Mapping

| Status | Action | Position | Team | actor_track_id | xml_track_id |
| --- | --- | --- | --- | --- | --- |
| ⚠️ AMBIGUOUS MATCH | `Action_KickBall` | Position_Unknown | Team_Unknown | `14` | `14` |
| ✅ EXACT | `Action_AttemptRecovery` | Position_Unknown | Team_Unknown | `25` | `23` |
| ✅ EXACT | `Action_SecureRecovery` | Position_Unknown | Team_Unknown | `25` | `23` |

### Timing Mapping

| Status | Action | Position | actor_track_id | xml_track_id | Annotated Frame | Annotated Role | Generated Start | Generated End |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ⚠️ AMBIGUOUS MATCH | `Action_KickBall` | Position_Unknown | `14` | `14` | 9 | START | 9 | 11 |
| ✅ EXACT | `Action_AttemptRecovery` | Position_Unknown | `25` | `23` | 66 | START | 66 | 70 |
| ✅ EXACT | `Action_SecureRecovery` | Position_Unknown | `25` | `23` | 71 | START | 71 | 113 |

### Output Segments Without Matching Input

None.

</details>

## 3. Player Action Timelines

<details>
<summary><strong>Offense</strong></summary>

*(No offensive player tracks)*

</details>

<details>
<summary><strong>Defense</strong></summary>

<details>
<summary>Kick_Returner — actor_track_id `1`</summary>

- **xml_track_id:** `1`
- **actor_track_id:** `1`
- **team_side:** `defense`
- **Visible Frames:** 0–120
- **Visible Samples:** 120

| Action | Start | End | Duration | Source |
| --- | --- | --- | --- | --- |
| `Action_PreSnap` | 0 | 8 | 9 | inferred_complete_timeline |
| `Action_None` | 9 | 56 | 48 | inferred_complete_timeline |
| `Action_None` | 58 | 120 | 63 | inferred_complete_timeline |

</details>

<details>
<summary>Onside_Recovery_Front1 — actor_track_id `2`</summary>

- **xml_track_id:** `2`
- **actor_track_id:** `2`
- **team_side:** `defense`
- **Visible Frames:** 0–34
- **Visible Samples:** 35

| Action | Start | End | Duration | Source |
| --- | --- | --- | --- | --- |
| `Action_PreSnap` | 0 | 8 | 9 | inferred_complete_timeline |
| `Action_None` | 9 | 34 | 26 | inferred_complete_timeline |

</details>

<details>
<summary>Onside_Recovery_Front2 — actor_track_id `6`</summary>

- **xml_track_id:** `6`
- **actor_track_id:** `6`
- **team_side:** `defense`
- **Visible Frames:** 0–120
- **Visible Samples:** 121

| Action | Start | End | Duration | Source |
| --- | --- | --- | --- | --- |
| `Action_PreSnap` | 0 | 8 | 9 | inferred_complete_timeline |
| `Action_None` | 9 | 120 | 112 | inferred_complete_timeline |

</details>

<details>
<summary>Onside_Recovery_Front3 — actor_track_id `11`</summary>

- **xml_track_id:** `11`
- **actor_track_id:** `11`
- **team_side:** `defense`
- **Visible Frames:** 0–120
- **Visible Samples:** 119

| Action | Start | End | Duration | Source |
| --- | --- | --- | --- | --- |
| `Action_PreSnap` | 0 | 8 | 9 | inferred_complete_timeline |
| `Action_None` | 9 | 23 | 15 | inferred_complete_timeline |
| `Action_None` | 26 | 120 | 95 | inferred_complete_timeline |

</details>

<details>
<summary>Onside_Recovery_Front4 — actor_track_id `10`</summary>

- **xml_track_id:** `10`
- **actor_track_id:** `10`
- **team_side:** `defense`
- **Visible Frames:** 0–120
- **Visible Samples:** 121

| Action | Start | End | Duration | Source |
| --- | --- | --- | --- | --- |
| `Action_PreSnap` | 0 | 8 | 9 | inferred_complete_timeline |
| `Action_None` | 9 | 120 | 112 | inferred_complete_timeline |

</details>

<details>
<summary>Onside_Recovery_Front5 — actor_track_id `5`</summary>

- **xml_track_id:** `5`
- **actor_track_id:** `5`
- **team_side:** `defense`
- **Visible Frames:** 0–120
- **Visible Samples:** 121

| Action | Start | End | Duration | Source |
| --- | --- | --- | --- | --- |
| `Action_PreSnap` | 0 | 8 | 9 | inferred_complete_timeline |
| `Action_None` | 9 | 120 | 112 | inferred_complete_timeline |

</details>

<details>
<summary>Onside_Recovery_Front6 — actor_track_id `7`</summary>

- **xml_track_id:** `7`
- **actor_track_id:** `7`
- **team_side:** `defense`
- **Visible Frames:** 0–120
- **Visible Samples:** 121

| Action | Start | End | Duration | Source |
| --- | --- | --- | --- | --- |
| `Action_PreSnap` | 0 | 8 | 9 | inferred_complete_timeline |
| `Action_None` | 9 | 120 | 112 | inferred_complete_timeline |

</details>

<details>
<summary>Onside_Recovery_Front7 — actor_track_id `8`</summary>

- **xml_track_id:** `8`
- **actor_track_id:** `8`
- **team_side:** `defense`
- **Visible Frames:** 0–120
- **Visible Samples:** 121

| Action | Start | End | Duration | Source |
| --- | --- | --- | --- | --- |
| `Action_PreSnap` | 0 | 8 | 9 | inferred_complete_timeline |
| `Action_None` | 9 | 120 | 112 | inferred_complete_timeline |

</details>

<details>
<summary>Onside_Recovery_Front8 — actor_track_id `3`</summary>

- **xml_track_id:** `3`
- **actor_track_id:** `3`
- **team_side:** `defense`
- **Visible Frames:** 0–100
- **Visible Samples:** 89

| Action | Start | End | Duration | Source |
| --- | --- | --- | --- | --- |
| `Action_PreSnap` | 0 | 8 | 9 | inferred_complete_timeline |
| `Action_None` | 9 | 56 | 48 | inferred_complete_timeline |
| `Action_None` | 58 | 60 | 3 | inferred_complete_timeline |
| `Action_None` | 64 | 78 | 15 | inferred_complete_timeline |
| `Action_None` | 85 | 89 | 5 | inferred_complete_timeline |
| `Action_None` | 91 | 92 | 2 | inferred_complete_timeline |
| `Action_None` | 94 | 100 | 7 | inferred_complete_timeline |

</details>

<details>
<summary>Onside_Recovery_Support1 — actor_track_id `0`</summary>

- **xml_track_id:** `0`
- **actor_track_id:** `0`
- **team_side:** `defense`
- **Visible Frames:** 0–120
- **Visible Samples:** 121

| Action | Start | End | Duration | Source |
| --- | --- | --- | --- | --- |
| `Action_PreSnap` | 0 | 8 | 9 | inferred_complete_timeline |
| `Action_None` | 9 | 120 | 112 | inferred_complete_timeline |

</details>

<details>
<summary>Onside_Recovery_Support2 — actor_track_id `4`</summary>

- **xml_track_id:** `4`
- **actor_track_id:** `4`
- **team_side:** `defense`
- **Visible Frames:** 0–89
- **Visible Samples:** 81

| Action | Start | End | Duration | Source |
| --- | --- | --- | --- | --- |
| `Action_PreSnap` | 0 | 8 | 9 | inferred_complete_timeline |
| `Action_None` | 9 | 75 | 67 | inferred_complete_timeline |
| `Action_None` | 85 | 89 | 5 | inferred_complete_timeline |

</details>

</details>

<details>
<summary><strong>Unassigned / Unknown Player Tracks</strong></summary>

| xml_track_id | actor_track_id | Position | Team | Visible Frames | Visible Samples | Action Segments | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `9` | `9` | Position_Unknown | Team_Unknown | 0–72 | 60 | 5 | Undefined position; Undefined team |
| `12` | `12` | Position_Unknown | Team_Unknown | 0–120 | 76 | 6 | Undefined position; Undefined team |
| `13` | `13` | Position_Unknown | Team_Unknown | 3–19 | 17 | 2 | Undefined position; Undefined team |
| `14` | `14` | Position_Unknown | Team_Unknown | 6–120 | 101 | 7 | Undefined position; Undefined team |
| `15` | `16` | Position_Unknown | Team_Unknown | 9–105 | 78 | 5 | Undefined position; Undefined team |
| `16` | `17` | Position_Unknown | Team_Unknown | 10–113 | 68 | 10 | Undefined position; Undefined team |
| `17` | `18` | Position_Unknown | Team_Unknown | 23–27 | 5 | 1 | Undefined position; Undefined team |
| `18` | `19` | Position_Unknown | Team_Unknown | 44–50 | 7 | 1 | Undefined position; Undefined team |
| `19` | `20` | Position_Unknown | Team_Unknown | 45–119 | 66 | 2 | Undefined position; Undefined team |
| `20` | `21` | Position_Unknown | Team_Unknown | 45–119 | 43 | 5 | Undefined position; Undefined team |
| `21` | `22` | Position_Unknown | Team_Unknown | 48–66 | 7 | 2 | Undefined position; Undefined team |
| `22` | `23` | Position_Unknown | Team_Unknown | 53–69 | 17 | 1 | Undefined position; Undefined team |
| `23` | `25` | Position_Unknown | Team_Unknown | 64–113 | 50 | 3 | Undefined position; Undefined team |
| `24` | `27` | Position_Unknown | Team_Unknown | 68–75 | 7 | 2 | Undefined position; Undefined team |
| `25` | `28` | Position_Unknown | Team_Unknown | 69–70 | 2 | 1 | Undefined position; Undefined team |
| `26` | `30` | Position_Unknown | Team_Unknown | 71–120 | 38 | 2 | Undefined position; Undefined team |
| `27` | `31` | Position_Unknown | Team_Unknown | 73–74 | 2 | 1 | Undefined position; Undefined team |
| `28` | `32` | Position_Unknown | Team_Unknown | 73–106 | 7 | 3 | Undefined position; Undefined team |
| `29` | `33` | Position_Unknown | Team_Unknown | 86–102 | 10 | 2 | Undefined position; Undefined team |
| `30` | `34` | Position_Unknown | Team_Unknown | 112–119 | 8 | 1 | Undefined position; Undefined team |

</details>

## 4. Ball Tracking Summary

*No ball tracks found.*

## 5. Issues Requiring Review

### Action Mapping Issues

- ⚠️ Ambiguous match for action `Action_KickBall` and target `14` (6 segments found)

### Track Identity Issues

- ⚠️ Player track XML ID `0` (actor_track_id `0`): `Onside_Recovery_Support1` position mapped to `defense` team
- ⚠️ Player track XML ID `1` (actor_track_id `1`): `Kick_Returner` position mapped to `defense` team
- ⚠️ Player track XML ID `2` (actor_track_id `2`): `Onside_Recovery_Front1` position mapped to `defense` team
- ⚠️ Player track XML ID `3` (actor_track_id `3`): `Onside_Recovery_Front8` position mapped to `defense` team
- ⚠️ Player track XML ID `4` (actor_track_id `4`): `Onside_Recovery_Support2` position mapped to `defense` team
- ⚠️ Player track XML ID `5` (actor_track_id `5`): `Onside_Recovery_Front5` position mapped to `defense` team
- ⚠️ Player track XML ID `6` (actor_track_id `6`): `Onside_Recovery_Front2` position mapped to `defense` team
- ⚠️ Player track XML ID `7` (actor_track_id `7`): `Onside_Recovery_Front6` position mapped to `defense` team
- ⚠️ Player track XML ID `8` (actor_track_id `8`): `Onside_Recovery_Front7` position mapped to `defense` team
- ⚠️ Player track XML ID `10` (actor_track_id `10`): `Onside_Recovery_Front4` position mapped to `defense` team
- ⚠️ Player track XML ID `11` (actor_track_id `11`): `Onside_Recovery_Front3` position mapped to `defense` team
- ⚠️ 20 player tracks have undefined position (`Position_Unknown`)
- ⚠️ 20 player tracks have undefined team (`Team_Unknown`)

### Validation Errors

- ❌ Row 35, Column 'Kick Approach': Unknown actor track ID '[?]' in entry '2,[?]'.
- ❌ Group/position target 'ALL' for action 'Action_PreSnap' at frame 0 could not be resolved to any XML tracks (position/team_side missing).

### Validation Warnings by Category

| Category | Count |
| --- | --- |
| Unknown position/team | 40 |
| Missing visible bounding boxes during action | 78 |
| Other | 1 |

<details>
<summary><strong>Detailed Validation Warnings</strong></summary>

- ⚠️ No result_frame or PlayEnd action found in CSV. Using final clip frame 239 as fallback play end.
- ⚠️ Action 'Action_None' range [9-120] for track '0' has 2 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-56] for track '1' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [58-120] for track '1' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-34] for track '2' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-56] for track '3' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [58-60] for track '3' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [64-78] for track '3' has 2 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [85-89] for track '3' has 2 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [91-92] for track '3' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [94-100] for track '3' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-75] for track '4' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [85-89] for track '4' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-120] for track '5' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-120] for track '6' has 2 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-120] for track '7' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-120] for track '8' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-24] for track '9' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [29-32] for track '9' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [34-54] for track '9' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [63-72] for track '9' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-120] for track '10' has 3 frames without a visible bounding box.
- ⚠️ Action 'Action_PreSnap' range [0-8] for track '11' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-23] for track '11' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [26-120] for track '11' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_PreSnap' range [0-8] for track '12' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' for track '12' starts at frame 9, but the player has no visible bounding box on this frame.
- ⚠️ Action 'Action_None' range [9-9] for track '12' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [12-13] for track '12' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [16-34] for track '12' has 3 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [40-44] for track '12' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [81-120] for track '12' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-19] for track '13' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_KickBall' range [9-11] for track '14' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_KickBall' range [18-19] for track '14' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_KickBall' range [22-24] for track '14' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_KickBall' range [26-35] for track '14' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_KickBall' range [37-56] for track '14' has 2 frames without a visible bounding box.
- ⚠️ Action 'Action_KickBall' range [61-120] for track '14' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [9-12] for track '15' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [17-19] for track '15' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [24-41] for track '15' has 3 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [49-75] for track '15' has 2 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [80-105] for track '15' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [10-15] for track '16' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [17-19] for track '16' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [33-35] for track '16' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [41-44] for track '16' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [46-47] for track '16' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [52-63] for track '16' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [66-67] for track '16' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [69-94] for track '16' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [96-103] for track '16' has 2 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [112-113] for track '16' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [23-27] for track '17' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [44-50] for track '18' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [45-90] for track '19' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [100-119] for track '19' has 2 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [45-51] for track '20' has 2 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [66-78] for track '20' has 4 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [88-89] for track '20' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [92-93] for track '20' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [101-119] for track '20' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [48-52] for track '21' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [65-66] for track '21' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [53-69] for track '22' has 3 frames without a visible bounding box.
- ⚠️ Action 'Action_SecureRecovery' range [71-113] for track '23' has 3 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [68-69] for track '24' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [71-75] for track '24' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [69-70] for track '25' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [71-77] for track '26' has 2 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [90-120] for track '26' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [73-74] for track '27' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [73-75] for track '28' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [100-101] for track '28' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [105-106] for track '28' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [86-89] for track '29' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [97-102] for track '29' has 1 frames without a visible bounding box.
- ⚠️ Action 'Action_None' range [112-119] for track '30' has 2 frames without a visible bounding box.
- ⚠️ Player track '9' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '9' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '12' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '12' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '13' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '13' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '14' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '14' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '15' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '15' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '16' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '16' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '17' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '17' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '18' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '18' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '19' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '19' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '20' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '20' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '21' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '21' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '22' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '22' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '23' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '23' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '24' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '24' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '25' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '25' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '26' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '26' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '27' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '27' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '28' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '28' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '29' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '29' has undefined team_side. Will map to Team_Unknown.
- ⚠️ Player track '30' has undefined position. Will map to Position_Unknown.
- ⚠️ Player track '30' has undefined team_side. Will map to Team_Unknown.

</details>