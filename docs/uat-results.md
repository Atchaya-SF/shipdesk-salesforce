# ShipDesk UAT Results

| Test | Steps | Pass when | Result | Screenshot | Notes |
|---|---|---|---|---|---|
| T1 Delay automation | Set shipment (ORD-1003) to Delayed | One High case, Delivery Issues queue, SLA by region | | screenshots/Test1.png | |
| T2 No duplicates | Save the delayed shipment again | No second case | | screenshots/Test2.png | |
| T3 Validation | Close a case without a resolution | Blocked with message | | screenshots/Test3.png | |
| T4 Security | Login As agent and integration user | Agent cannot see Setup; integration user cannot log in via UI | | screenshots/Test4.png | |
| T5 Batch | Run OverdueShipmentBatch | Overdue shipments become Delayed, cases created | | screenshots/Test5.png | |
| T6 Inbound API | curl with valid and invalid token | 200 OK vs 401 | | screenshots/Test6.png | |
| T7 Outbound API | Refresh Tracking on a shipment | Status and Last_Synced updated; failure writes a log | | screenshots/Test7.png | |
| T8 Agent | Run the 8 test utterances | All behave as expected, no data leakage | | screenshots/Test8.png | |

## Known issues


- T4: Agent could open Setup because View Setup and Configuration was enabled. (Fixed and retested / still open.)
- T7: Refresh Tracking button was not built on the Shipment page, so RefreshTrackingAction was run from Apex (Execute Anonymous). Button to be added later.
- T7: Failure path (log record on callout error) was not tested in this phase.
