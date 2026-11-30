# Play-Annotation-Generator Annotation Enrichment Validation Report

## **Summary**
- **Status**: FAILED
- **Video Name**: `OnsideKickRecovery_34`
- **Input XML**: `outputs/batch/OnsideKickRecovery/OnsideKickRecovery/OnsideKickRecovery_34/generated_base_cvat.xml`
- **Input CSV**: `data/key_actions/OnsideKickRecovery.csv`

## **Key Metrics**
| Metric | Value |
| :--- | :--- |
| Total XML Tracks | 31 |
| Player Tracks | 31 |
| Ball Tracks | 0 |
| CSV events parsed | 3 |
| Action Segments inferred | 92 |
| Invalid XML Bounding Boxes | 0 |
| Video Start Frame | 0 |
| Video Stop Frame | 239 |

## **Pipeline Errors**
> [!CAUTION]
> The following critical issues were encountered:
> - Row 35, Column 'Kick Approach': Unknown actor track ID '[?]' in entry '2,[?]'.
> - Group/position target 'ALL' for action 'Action_PreSnap' at frame 0 could not be resolved to any XML tracks (position/team_side missing).

## **Pipeline Warnings**
> [!WARNING]
> The following non-critical warnings were logged:
> - No result_frame or PlayEnd action found in CSV. Using final clip frame 239 as fallback play end.
> - Action 'Action_None' range [9-120] for track '0' has 2 frames without a visible bounding box.
> - Action 'Action_None' range [9-56] for track '1' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [58-120] for track '1' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [9-34] for track '2' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [9-56] for track '3' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [58-60] for track '3' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [64-78] for track '3' has 2 frames without a visible bounding box.
> - Action 'Action_None' range [85-89] for track '3' has 2 frames without a visible bounding box.
> - Action 'Action_None' range [91-92] for track '3' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [94-100] for track '3' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [9-75] for track '4' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [85-89] for track '4' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [9-120] for track '5' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [9-120] for track '6' has 2 frames without a visible bounding box.
> - Action 'Action_None' range [9-120] for track '7' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [9-120] for track '8' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [9-24] for track '9' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [29-32] for track '9' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [34-54] for track '9' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [63-72] for track '9' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [9-120] for track '10' has 3 frames without a visible bounding box.
> - Action 'Action_PreSnap' range [0-8] for track '11' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [9-23] for track '11' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [26-120] for track '11' has 1 frames without a visible bounding box.
> - Action 'Action_PreSnap' range [0-8] for track '12' has 1 frames without a visible bounding box.
> - Action 'Action_None' for track '12' starts at frame 9, but the player has no visible bounding box on this frame.
> - Action 'Action_None' range [9-9] for track '12' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [12-13] for track '12' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [16-34] for track '12' has 3 frames without a visible bounding box.
> - Action 'Action_None' range [40-44] for track '12' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [81-120] for track '12' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [9-19] for track '13' has 1 frames without a visible bounding box.
> - Action 'Action_KickBall' range [9-11] for track '14' has 1 frames without a visible bounding box.
> - Action 'Action_KickBall' range [18-19] for track '14' has 1 frames without a visible bounding box.
> - Action 'Action_KickBall' range [22-24] for track '14' has 1 frames without a visible bounding box.
> - Action 'Action_KickBall' range [26-35] for track '14' has 1 frames without a visible bounding box.
> - Action 'Action_KickBall' range [37-56] for track '14' has 2 frames without a visible bounding box.
> - Action 'Action_KickBall' range [61-120] for track '14' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [9-12] for track '15' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [17-19] for track '15' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [24-41] for track '15' has 3 frames without a visible bounding box.
> - Action 'Action_None' range [49-75] for track '15' has 2 frames without a visible bounding box.
> - Action 'Action_None' range [80-105] for track '15' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [10-15] for track '16' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [17-19] for track '16' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [33-35] for track '16' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [41-44] for track '16' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [46-47] for track '16' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [52-63] for track '16' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [66-67] for track '16' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [69-94] for track '16' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [96-103] for track '16' has 2 frames without a visible bounding box.
> - Action 'Action_None' range [112-113] for track '16' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [23-27] for track '17' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [44-50] for track '18' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [45-90] for track '19' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [100-119] for track '19' has 2 frames without a visible bounding box.
> - Action 'Action_None' range [45-51] for track '20' has 2 frames without a visible bounding box.
> - Action 'Action_None' range [66-78] for track '20' has 4 frames without a visible bounding box.
> - Action 'Action_None' range [88-89] for track '20' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [92-93] for track '20' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [101-119] for track '20' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [48-52] for track '21' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [65-66] for track '21' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [53-69] for track '22' has 3 frames without a visible bounding box.
> - Action 'Action_SecureRecovery' range [71-113] for track '23' has 3 frames without a visible bounding box.
> - Action 'Action_None' range [68-69] for track '24' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [71-75] for track '24' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [69-70] for track '25' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [71-77] for track '26' has 2 frames without a visible bounding box.
> - Action 'Action_None' range [90-120] for track '26' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [73-74] for track '27' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [73-75] for track '28' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [100-101] for track '28' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [105-106] for track '28' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [86-89] for track '29' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [97-102] for track '29' has 1 frames without a visible bounding box.
> - Action 'Action_None' range [112-119] for track '30' has 2 frames without a visible bounding box.
> - Player track '9' has undefined position. Will map to Position_Unknown.
> - Player track '9' has undefined team_side. Will map to Team_Unknown.
> - Player track '12' has undefined position. Will map to Position_Unknown.
> - Player track '12' has undefined team_side. Will map to Team_Unknown.
> - Player track '13' has undefined position. Will map to Position_Unknown.
> - Player track '13' has undefined team_side. Will map to Team_Unknown.
> - Player track '14' has undefined position. Will map to Position_Unknown.
> - Player track '14' has undefined team_side. Will map to Team_Unknown.
> - Player track '15' has undefined position. Will map to Position_Unknown.
> - Player track '15' has undefined team_side. Will map to Team_Unknown.
> - Player track '16' has undefined position. Will map to Position_Unknown.
> - Player track '16' has undefined team_side. Will map to Team_Unknown.
> - Player track '17' has undefined position. Will map to Position_Unknown.
> - Player track '17' has undefined team_side. Will map to Team_Unknown.
> - Player track '18' has undefined position. Will map to Position_Unknown.
> - Player track '18' has undefined team_side. Will map to Team_Unknown.
> - Player track '19' has undefined position. Will map to Position_Unknown.
> - Player track '19' has undefined team_side. Will map to Team_Unknown.
> - Player track '20' has undefined position. Will map to Position_Unknown.
> - Player track '20' has undefined team_side. Will map to Team_Unknown.
> - Player track '21' has undefined position. Will map to Position_Unknown.
> - Player track '21' has undefined team_side. Will map to Team_Unknown.
> - Player track '22' has undefined position. Will map to Position_Unknown.
> - Player track '22' has undefined team_side. Will map to Team_Unknown.
> - Player track '23' has undefined position. Will map to Position_Unknown.
> - Player track '23' has undefined team_side. Will map to Team_Unknown.
> - Player track '24' has undefined position. Will map to Position_Unknown.
> - Player track '24' has undefined team_side. Will map to Team_Unknown.
> - Player track '25' has undefined position. Will map to Position_Unknown.
> - Player track '25' has undefined team_side. Will map to Team_Unknown.
> - Player track '26' has undefined position. Will map to Position_Unknown.
> - Player track '26' has undefined team_side. Will map to Team_Unknown.
> - Player track '27' has undefined position. Will map to Position_Unknown.
> - Player track '27' has undefined team_side. Will map to Team_Unknown.
> - Player track '28' has undefined position. Will map to Position_Unknown.
> - Player track '28' has undefined team_side. Will map to Team_Unknown.
> - Player track '29' has undefined position. Will map to Position_Unknown.
> - Player track '29' has undefined team_side. Will map to Team_Unknown.
> - Player track '30' has undefined position. Will map to Position_Unknown.
> - Player track '30' has undefined team_side. Will map to Team_Unknown.

## **Recommended Fixes / Action Items**
- Fix the missing/invalid track IDs in the action CSV so they match the XML track structure.
- Resolve the overlapping action segment ranges noted above by adjusting the start frames in the CSV.
- Review players with undefined positions or team_sides. Ensure they have the correct metadata attributes in CVAT if you need precise group expansion.